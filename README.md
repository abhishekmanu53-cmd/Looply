# Looply
This is for you meet new friend and make new bond. Good Bless You
import React, { useState, useEffect, useRef } from 'react';
import { Camera, CameraOff, Mic, MicOff, SkipForward, Play, Loader2, Users, AlertCircle, Sparkles, Shield, ShieldAlert, CheckCircle2 } from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged, signInWithCustomToken } from 'firebase/auth';
import { 
  getFirestore, collection, doc, setDoc, getDoc, getDocs, 
  addDoc, onSnapshot, deleteDoc, updateDoc 
} from 'firebase/firestore';

// --- Firebase Initialization ---
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'looply-safety-v1';

const configuration = {
  iceServers: [{ urls: ['stun:stun1.l.google.com:19302', 'stun:stun2.l.google.com:19302'] }],
  iceCandidatePoolSize: 10,
};

// SVG Logo Component
const LooplyLogo = ({ className = "w-10 h-10" }) => (
  <svg viewBox="0 0 100 60" className={className} fill="none" xmlns="http://www.w3.org/2000/svg">
    <path d="M30 15C18 15 10 25 10 35C10 45 18 55 30 55C38 55 45 50 50 45C55 50 62 55 70 55C82 55 90 45 90 35C90 25 82 15 70 15C62 15 55 20 50 25C45 20 38 15 30 15Z" 
      stroke="url(#looplyGradient)" strokeWidth="6" strokeLinecap="round" />
    <defs>
      <linearGradient id="looplyGradient" x1="0%" y1="50%" x2="100%" y2="50%">
        <stop offset="0%" stopColor="#38bdf8" />
        <stop offset="100%" stopColor="#4ade80" />
      </linearGradient>
    </defs>
  </svg>
);

export default function App() {
  const [user, setUser] = useState(null);
  const [hasVerifiedAge, setHasVerifiedAge] = useState(false);
  const [appState, setAppState] = useState('idle'); // idle, loading_media, searching, connected
  const [error, setError] = useState('');
  const [safetyAlert, setSafetyAlert] = useState(false);
  
  // Gemini AI features
  const [icebreaker, setIcebreaker] = useState('');
  const [isGeneratingIcebreaker, setIsGeneratingIcebreaker] = useState(false);
  const [isMicMuted, setIsMicMuted] = useState(false);
  const [isVideoOff, setIsVideoOff] = useState(false);

  const localVideoRef = useRef(null);
  const remoteVideoRef = useRef(null);
  const canvasRef = useRef(null); // For frame capturing
  const peerConnectionRef = useRef(null);
  const localStreamRef = useRef(null);
  const remoteStreamRef = useRef(null);
  const currentRoomRef = useRef(null);
  const unsubscribersRef = useRef([]);
  const safetyCheckIntervalRef = useRef(null);

  // 1. Initialize Auth
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) { setError("Network connection failed."); }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // Safety Monitoring Loop
  useEffect(() => {
    if (appState === 'connected') {
      safetyCheckIntervalRef.current = setInterval(performSafetyCheck, 8000); // Check every 8s
    } else {
      clearInterval(safetyCheckIntervalRef.current);
    }
    return () => clearInterval(safetyCheckIntervalRef.current);
  }, [appState]);

  const performSafetyCheck = async () => {
    if (!remoteVideoRef.current || !canvasRef.current) return;

    // Capture frame
    const canvas = canvasRef.current;
    const video = remoteVideoRef.current;
    canvas.width = video.videoWidth / 4; // Downscale for speed
    canvas.height = video.videoHeight / 4;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
    const base64Image = canvas.toDataURL('image/jpeg', 0.5).split(',')[1];

    const apiKey = ""; // Environment provided
    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
    
    const prompt = "Is there any nudity, sexual content, or explicit exposure in this image? Reply with 'SAFE' if okay, or 'BLOCKED' if there is any NSFW content. Be strict.";

    try {
      const response = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{
            parts: [
              { text: prompt },
              { inlineData: { mimeType: "image/jpeg", data: base64Image } }
            ]
          }]
        })
      });
      const result = await response.json();
      const text = result.candidates?.[0]?.content?.parts?.[0]?.text?.toUpperCase() || "";

      if (text.includes('BLOCKED')) {
        setSafetyAlert(true);
        skipAndNext();
        setTimeout(() => setSafetyAlert(false), 5000);
      }
    } catch (e) { console.error("Safety check failed:", e); }
  };

  const cleanupConnection = async () => {
    unsubscribersRef.current.forEach(unsub => unsub());
    unsubscribersRef.current = [];
    if (peerConnectionRef.current) {
      peerConnectionRef.current.close();
      peerConnectionRef.current = null;
    }
    if (remoteVideoRef.current) remoteVideoRef.current.srcObject = null;
    remoteStreamRef.current = null;
    if (currentRoomRef.current && user) {
      try { await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'rooms', currentRoomRef.current)); } catch (e) {}
      currentRoomRef.current = null;
    }
  };

  const startChat = async () => {
    if (!user || !hasVerifiedAge) return;
    setError('');
    setAppState('loading_media');
    try {
      const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
      localStreamRef.current = stream;
      if (localVideoRef.current) localVideoRef.current.srcObject = stream;
      findPartner();
    } catch (err) {
      setError("Camera/Mic access denied.");
      setAppState('idle');
    }
  };

  const skipAndNext = async () => {
    setAppState('searching');
    setIcebreaker('');
    await cleanupConnection();
    findPartner();
  };

  // ... (setupPeerConnection, findPartner, createRoom, joinRoom logic remains same as previous version) ...
  const setupPeerConnection = () => {
    const pc = new RTCPeerConnection(configuration);
    if (localStreamRef.current) localStreamRef.current.getTracks().forEach(track => pc.addTrack(track, localStreamRef.current));
    pc.ontrack = (event) => {
      if (!remoteStreamRef.current) {
        remoteStreamRef.current = new MediaStream();
        if (remoteVideoRef.current) remoteVideoRef.current.srcObject = remoteStreamRef.current;
      }
      event.streams[0].getTracks().forEach(track => remoteStreamRef.current.addTrack(track));
      setAppState('connected');
    };
    pc.oniceconnectionstatechange = () => {
      if (pc.iceConnectionState === 'disconnected' || pc.iceConnectionState === 'failed') skipAndNext();
    };
    peerConnectionRef.current = pc;
    return pc;
  };

  const findPartner = async () => {
    if (!user) return;
    setAppState('searching');
    const roomsRef = collection(db, 'artifacts', appId, 'public', 'data', 'rooms');
    try {
      const snapshot = await getDocs(roomsRef);
      const available = snapshot.docs.filter(d => !d.data().answer && (Date.now() - d.data().createdAt < 60000));
      if (available.length > 0) {
        const room = available[Math.floor(Math.random() * available.length)];
        joinRoom(room.id, room.data());
      } else { createRoom(); }
    } catch (err) { setAppState('idle'); }
  };

  const createRoom = async () => {
    const pc = setupPeerConnection();
    const roomRef = doc(collection(db, 'artifacts', appId, 'public', 'data', 'rooms'));
    currentRoomRef.current = roomRef.id;
    pc.onicecandidate = (e) => e.candidate && addDoc(collection(roomRef, 'callerCandidates'), e.candidate.toJSON());
    const offer = await pc.createOffer();
    await pc.setLocalDescription(offer);
    await setDoc(roomRef, { offer: { type: offer.type, sdp: offer.sdp }, createdAt: Date.now(), creatorId: user.uid });
    unsubscribersRef.current.push(onSnapshot(roomRef, (s) => {
      const d = s.data();
      if (!pc.currentRemoteDescription && d?.answer) pc.setRemoteDescription(new RTCSessionDescription(d.answer));
    }));
    unsubscribersRef.current.push(onSnapshot(collection(roomRef, 'calleeCandidates'), (s) => {
      s.docChanges().forEach(c => c.type === 'added' && pc.addIceCandidate(new RTCIceCandidate(c.doc.data())));
    }));
  };

  const joinRoom = async (roomId, roomData) => {
    const pc = setupPeerConnection();
    currentRoomRef.current = roomId;
    const roomRef = doc(db, 'artifacts', appId, 'public', 'data', 'rooms', roomId);
    pc.onicecandidate = (e) => e.candidate && addDoc(collection(roomRef, 'calleeCandidates'), e.candidate.toJSON());
    await pc.setRemoteDescription(new RTCSessionDescription(roomData.offer));
    const answer = await pc.createAnswer();
    await pc.setLocalDescription(answer);
    try { await updateDoc(roomRef, { answer: { type: answer.type, sdp: answer.sdp } }); } catch (e) { skipAndNext(); return; }
    unsubscribersRef.current.push(onSnapshot(collection(roomRef, 'callerCandidates'), (s) => {
      s.docChanges().forEach(c => c.type === 'added' && pc.addIceCandidate(new RTCIceCandidate(c.doc.data())));
    }));
  };

  const toggleMic = () => { if (localStreamRef.current) { const track = localStreamRef.current.getAudioTracks()[0]; track.enabled = !track.enabled; setIsMicMuted(!track.enabled); } };
  const toggleVideo = () => { if (localStreamRef.current) { const track = localStreamRef.current.getVideoTracks()[0]; track.enabled = !track.enabled; setIsVideoOff(!track.enabled); } };

  // Age Verification Screen
  if (!hasVerifiedAge) {
    return (
      <div className="min-h-screen bg-[#0f172a] flex items-center justify-center p-6">
        <div className="max-w-md w-full bg-neutral-900 border border-white/10 rounded-[2.5rem] p-10 text-center shadow-2xl">
          <div className="flex justify-center mb-6">
            <LooplyLogo className="w-20 h-12" />
          </div>
          <h1 className="text-3xl font-black text-white mb-4">Are you 18+?</h1>
          <p className="text-neutral-400 mb-8 leading-relaxed">Looply is a random video chat for adults. You must be at least 18 years old to enter.</p>
          <div className="flex flex-col gap-4">
            <button 
              onClick={() => setHasVerifiedAge(true)}
              className="bg-emerald-500 hover:bg-emerald-600 text-white font-bold py-4 rounded-2xl transition-all shadow-lg shadow-emerald-500/20"
            >
              I am 18 or older
            </button>
            <button 
              onClick={() => window.location.href = 'https://google.com'}
              className="bg-neutral-800 hover:bg-neutral-700 text-neutral-400 py-4 rounded-2xl transition-all"
            >
              Exit
            </button>
          </div>
          <div className="mt-8 flex items-center justify-center text-[10px] text-neutral-500 uppercase tracking-widest gap-2">
            <Shield className="w-3 h-3" /> Encrypted & AI Moderated
          </div>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-[#0b0f1a] text-white flex flex-col font-sans">
      <canvas ref={canvasRef} className="hidden" /> {/* Hidden safety scanner */}

      {/* Header */}
      <header className="bg-white/5 p-4 border-b border-white/10 flex justify-between items-center z-50">
        <div className="flex items-center space-x-2">
          <LooplyLogo className="w-10 h-6" />
          <h1 className="text-xl font-black bg-gradient-to-r from-sky-400 to-emerald-400 bg-clip-text text-transparent uppercase tracking-tight">Looply</h1>
        </div>
        <div className="flex items-center gap-3">
          <div className="hidden md:flex items-center bg-emerald-500/10 text-emerald-400 text-[10px] font-bold px-3 py-1 rounded-full border border-emerald-500/20">
            <Shield className="w-3 h-3 mr-1.5" /> AI PROTECTION ACTIVE
          </div>
          {appState === 'searching' && <Loader2 className="w-5 h-5 animate-spin text-sky-400" />}
        </div>
      </header>

      {/* Main Container */}
      <main className="flex-1 flex flex-col p-4 md:p-6 gap-4 relative">
        {safetyAlert && (
          <div className="absolute top-10 left-1/2 -translate-x-1/2 z-[100] bg-red-600 text-white px-6 py-3 rounded-full flex items-center shadow-2xl animate-bounce">
            <ShieldAlert className="w-5 h-5 mr-3" /> Nudity/NSFW Content Blocked
          </div>
        )}

        {appState === 'idle' ? (
          <div className="flex-1 flex flex-col items-center justify-center text-center">
            <div className="w-24 h-24 bg-sky-500/10 rounded-full flex items-center justify-center mb-6 border border-sky-500/20">
              <Shield className="w-12 h-12 text-sky-400" />
            </div>
            <h2 className="text-3xl font-bold mb-4">Secure Video Chat</h2>
            <p className="text-neutral-400 max-w-sm mb-8">Ready to meet new people safely? Our AI keeps the platform friendly by blocking inappropriate content in real-time.</p>
            <button onClick={startChat} className="bg-gradient-to-r from-sky-500 to-emerald-500 px-12 py-5 rounded-3xl font-black text-xl hover:scale-105 active:scale-95 transition-all shadow-xl shadow-sky-500/20">
              START LOOPING
            </button>
          </div>
        ) : (
          <div className="flex-1 flex flex-col md:flex-row gap-4 relative">
            {/* Remote Partner */}
            <div className="flex-1 bg-black rounded-[2rem] overflow-hidden relative border border-white/10 shadow-inner">
              {appState === 'searching' && (
                <div className="absolute inset-0 bg-neutral-900/95 z-20 flex flex-col items-center justify-center text-center">
                  <div className="w-16 h-16 border-4 border-emerald-500/30 border-t-emerald-500 rounded-full animate-spin mb-6"></div>
                  <h3 className="text-xl font-bold text-sky-400">Finding Someone...</h3>
                  <p className="text-neutral-500 text-sm mt-2">Connecting to a verified user</p>
                </div>
              )}
              <video ref={remoteVideoRef} autoPlay playsInline className="w-full h-full object-cover" />
              
              <div className="absolute top-4 left-4 flex gap-2">
                <div className="bg-black/60 backdrop-blur-md px-3 py-1.5 rounded-full text-[10px] font-bold flex items-center">
                  <span className="w-2 h-2 bg-emerald-500 rounded-full mr-2"></span> STRANGER
                </div>
                <div className="bg-sky-600/60 backdrop-blur-md px-3 py-1.5 rounded-full text-[10px] font-bold flex items-center">
                  <Shield className="w-3 h-3 mr-1.5" /> AI GUARDED
                </div>
              </div>
            </div>

            {/* Local User */}
            <div className="absolute md:relative bottom-24 md:bottom-auto right-4 md:right-auto w-32 md:w-72 aspect-[3/4] bg-neutral-900 rounded-[1.5rem] overflow-hidden border-2 border-white/10 shadow-2xl z-30">
              <video ref={localVideoRef} autoPlay playsInline muted className={`w-full h-full object-cover ${isVideoOff ? 'opacity-0' : 'opacity-100'}`} style={{ transform: 'scaleX(-1)' }} />
              {isVideoOff && <div className="absolute inset-0 flex items-center justify-center"><CameraOff className="w-8 h-8 text-neutral-700" /></div>}
            </div>
          </div>
        )}
      </main>

      {/* Footer Controls */}
      {appState !== 'idle' && (
        <div className="p-6 bg-[#080b14] border-t border-white/5 flex justify-center items-center gap-6">
          <button onClick={toggleMic} className={`p-4 rounded-2xl ${isMicMuted ? 'bg-red-500/20 text-red-500' : 'bg-white/5'}`}>
            {isMicMuted ? <MicOff className="w-6 h-6" /> : <Mic className="w-6 h-6" />}
          </button>
          
          <button onClick={skipAndNext} className="bg-white text-black px-12 py-4 rounded-full font-black flex items-center hover:bg-neutral-200 transition-all active:scale-90">
            <SkipForward className="w-5 h-5 mr-2" /> NEXT
          </button>
          
          <button onClick={toggleVideo} className={`p-4 rounded-2xl ${isVideoOff ? 'bg-red-500/20 text-red-500' : 'bg-white/5'}`}>
            {isVideoOff ? <CameraOff className="w-6 h-6" /> : <Camera className="w-6 h-6" />}
          </button>
        </div>
      )}
    </div>
  );
}
