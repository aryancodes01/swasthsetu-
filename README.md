<!doctype html>
<html lang="en" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SwasthyaSetu AI - Smart Healthcare</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&amp;family=Noto+Sans+Devanagari:wght@400;500;600&amp;display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            poppins: ['Poppins', 'sans-serif'],
            hindi: ['Noto Sans Devanagari', 'sans-serif']
          },
          colors: {
            primary: '#0D9488',
            secondary: '#F0FDF4',
            accent: '#DC2626',
            dark: '#1E293B',
            light: '#F8FAFC'
          }
        }
      }
    }
  </script>
  <style>
    html, body { height: 100%; margin: 0; }
    .app-wrapper { height: 100%; overflow-x: hidden; overflow-y: auto; }
    
    @keyframes pulse-ring {
      0% { transform: scale(0.8); opacity: 1; }
      100% { transform: scale(2); opacity: 0; }
    }
    
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      14% { transform: scale(1.1); }
      28% { transform: scale(1); }
      42% { transform: scale(1.1); }
      56% { transform: scale(1); }
    }
    
    .animate-float { animation: float 3s ease-in-out infinite; }
    .animate-slide-in { animation: slideIn 0.6s ease-out forwards; }
    .animate-heartbeat { animation: heartbeat 2s ease-in-out infinite; }
    
    .emergency-btn::before {
      content: '';
      position: absolute;
      inset: -4px;
      background: #DC2626;
      border-radius: 50%;
      animation: pulse-ring 1.5s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
      z-index: -1;
    }
    
    .gradient-mesh {
      background: 
        radial-gradient(at 40% 20%, rgba(13, 148, 136, 0.15) 0px, transparent 50%),
        radial-gradient(at 80% 0%, rgba(16, 185, 129, 0.1) 0px, transparent 50%),
        radial-gradient(at 0% 50%, rgba(13, 148, 136, 0.1) 0px, transparent 50%),
        radial-gradient(at 80% 50%, rgba(5, 150, 105, 0.08) 0px, transparent 50%),
        radial-gradient(at 0% 100%, rgba(13, 148, 136, 0.1) 0px, transparent 50%);
    }
    
    .glass-card {
      background: rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.5);
    }
    
    .hospital-marker {
      transition: all 0.3s ease;
    }
    
    .hospital-marker:hover {
      transform: scale(1.2);
      filter: drop-shadow(0 4px 12px rgba(0,0,0,0.3));
    }
    
    .nav-link {
      position: relative;
    }
    
    .nav-link::after {
      content: '';
      position: absolute;
      bottom: -4px;
      left: 0;
      width: 0;
      height: 2px;
      background: #0D9488;
      transition: width 0.3s ease;
    }
    
    .nav-link:hover::after {
      width: 100%;
    }
    
    .feature-card {
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }
    
    .feature-card:hover {
      transform: translateY(-8px);
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.15);
    }
    
    .symptom-tag {
      transition: all 0.2s ease;
    }
    
    .symptom-tag:hover {
      transform: scale(1.05);
    }
    
    .bed-status {
      transition: all 0.3s ease;
    }
    
    .bed-status:hover {
      transform: scale(1.02);
    }
    
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #F1F5F9; }
    ::-webkit-scrollbar-thumb { background: #0D9488; border-radius: 4px; }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full font-poppins bg-light text-dark">
  <div class="app-wrapper gradient-mesh"><!-- Navigation -->
   <nav class="fixed top-0 left-0 right-0 z-50 glass-card shadow-lg">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="flex items-center justify-between h-16">
      <div class="flex items-center gap-3">
       <div class="w-10 h-10 bg-gradient-to-br from-primary to-emerald-600 rounded-xl flex items-center justify-center shadow-lg">
        <svg class="w-6 h-6 text-white" fill="currentColor" viewbox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z" />
        </svg>
       </div>
       <div>
        <h1 id="nav-title" class="text-lg font-bold text-primary">SwasthyaSetu AI</h1>
        <p class="text-xs text-gray-500 font-hindi">स्वास्थ्य सेतु</p>
       </div>
      </div>
      <div class="hidden md:flex items-center gap-8"><a href="#home" class="nav-link text-sm font-medium text-gray-700 hover:text-primary">Home</a> <a href="#symptoms" class="nav-link text-sm font-medium text-gray-700 hover:text-primary">Symptom Check</a> <a href="#hospitals" class="nav-link text-sm font-medium text-gray-700 hover:text-primary">Hospital Map</a> <a href="#locker" class="nav-link text-sm font-medium text-gray-700 hover:text-primary">Health Locker</a> <a href="#analytics" class="nav-link text-sm font-medium text-gray-700 hover:text-primary">Analytics</a>
      </div>
      <div class="flex items-center gap-4"><button class="hidden sm:flex items-center gap-2 px-4 py-2 bg-primary/10 text-primary rounded-lg text-sm font-medium hover:bg-primary/20 transition-colors"> <span>हिंदी</span>
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
        </svg></button> <button id="mobile-menu-btn" class="md:hidden p-2 rounded-lg hover:bg-gray-100">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg></button>
      </div>
     </div>
    </div>
   </nav><!-- Mobile Menu -->
   <div id="mobile-menu" class="fixed inset-0 z-40 bg-black/50 hidden">
    <div class="absolute right-0 top-0 h-full w-72 bg-white shadow-2xl p-6"><button id="close-menu" class="absolute top-4 right-4 p-2 hover:bg-gray-100 rounded-lg">
      <svg class="w-6 h-6" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
      </svg></button>
     <div class="mt-12 flex flex-col gap-4"><a href="#home" class="p-3 rounded-lg hover:bg-primary/10 font-medium">Home</a> <a href="#symptoms" class="p-3 rounded-lg hover:bg-primary/10 font-medium">Symptom Check</a> <a href="#hospitals" class="p-3 rounded-lg hover:bg-primary/10 font-medium">Hospital Map</a> <a href="#locker" class="p-3 rounded-lg hover:bg-primary/10 font-medium">Health Locker</a> <a href="#analytics" class="p-3 rounded-lg hover:bg-primary/10 font-medium">Analytics</a>
     </div>
    </div>
   </div><!-- Hero Section -->
   <section id="home" class="relative pt-24 pb-16 px-4 sm:px-6 lg:px-8 min-h-screen flex items-center">
    <div class="max-w-7xl mx-auto w-full">
     <div class="grid lg:grid-cols-2 gap-12 items-center">
      <div class="animate-slide-in">
       <div class="inline-flex items-center gap-2 px-4 py-2 bg-primary/10 rounded-full text-primary text-sm font-medium mb-6"><span class="w-2 h-2 bg-primary rounded-full animate-pulse"></span> AI-Powered Healthcare for India
       </div>
       <h1 id="hero-title" class="text-4xl sm:text-5xl lg:text-6xl font-extrabold leading-tight mb-6"><span class="text-dark">Smart Healthcare</span><br><span class="bg-gradient-to-r from-primary to-emerald-500 bg-clip-text text-transparent">Access &amp; Emergency</span></h1>
       <p id="hero-tagline" class="text-lg text-gray-600 mb-8 max-w-xl">Bridging the gap between rural communities and quality healthcare through AI-driven solutions, real-time hospital data, and seamless emergency response.</p>
       <div class="flex flex-wrap gap-4 mb-8"><button onclick="scrollToSection('symptoms')" class="px-8 py-4 bg-gradient-to-r from-primary to-emerald-600 text-white rounded-xl font-semibold shadow-lg shadow-primary/30 hover:shadow-xl hover:shadow-primary/40 transition-all transform hover:-translate-y-1"> Check Symptoms </button> <button onclick="scrollToSection('hospitals')" class="px-8 py-4 bg-white text-primary border-2 border-primary rounded-xl font-semibold hover:bg-primary hover:text-white transition-all"> Find Hospitals </button>
       </div>
       <div class="flex items-center gap-8 text-sm text-gray-500">
        <div class="flex items-center gap-2">
         <svg class="w-5 h-5 text-green-500" fill="currentColor" viewbox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
         </svg><span>Multilingual Support</span>
        </div>
        <div class="flex items-center gap-2">
         <svg class="w-5 h-5 text-green-500" fill="currentColor" viewbox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
         </svg><span>Works Offline</span>
        </div>
       </div>
      </div>
      <div class="relative animate-float hidden lg:block"><!-- Hero Illustration -->
       <div class="relative w-full h-96">
        <div class="absolute inset-0 bg-gradient-to-br from-primary/20 to-emerald-500/20 rounded-3xl"></div><!-- Central Medical Cross -->
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2">
         <div class="w-32 h-32 bg-white rounded-3xl shadow-2xl flex items-center justify-center animate-heartbeat">
          <svg class="w-16 h-16 text-accent" fill="currentColor" viewbox="0 0 24 24"><path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-2 10h-4v4h-2v-4H7v-2h4V7h2v4h4v2z" />
          </svg>
         </div>
        </div><!-- Floating Cards -->
        <div class="absolute top-8 left-8 bg-white p-4 rounded-2xl shadow-xl" style="animation-delay: 0.2s">
         <div class="flex items-center gap-3">
          <div class="w-10 h-10 bg-green-100 rounded-full flex items-center justify-center"><span class="text-2xl">🏥</span>
          </div>
          <div>
           <p class="text-xs text-gray-500">Beds Available</p>
           <p class="font-bold text-green-600">24 ICU</p>
          </div>
         </div>
        </div>
        <div class="absolute top-16 right-8 bg-white p-4 rounded-2xl shadow-xl" style="animation-delay: 0.4s">
         <div class="flex items-center gap-3">
          <div class="w-10 h-10 bg-red-100 rounded-full flex items-center justify-center"><span class="text-2xl">🩸</span>
          </div>
          <div>
           <p class="text-xs text-gray-500">Blood Bank</p>
           <p class="font-bold text-red-600">O+ Ready</p>
          </div>
         </div>
        </div>
        <div class="absolute bottom-16 left-12 bg-white p-4 rounded-2xl shadow-xl" style="animation-delay: 0.6s">
         <div class="flex items-center gap-3">
          <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center"><span class="text-2xl">👨‍⚕️</span>
          </div>
          <div>
           <p class="text-xs text-gray-500">Doctors Online</p>
           <p class="font-bold text-blue-600">47 Active</p>
          </div>
         </div>
        </div>
        <div class="absolute bottom-8 right-16 bg-white p-4 rounded-2xl shadow-xl" style="animation-delay: 0.8s">
         <div class="flex items-center gap-3">
          <div class="w-10 h-10 bg-amber-100 rounded-full flex items-center justify-center"><span class="text-2xl">🚑</span>
          </div>
          <div>
           <p class="text-xs text-gray-500">Ambulances</p>
           <p class="font-bold text-amber-600">12 Nearby</p>
          </div>
         </div>
        </div>
       </div>
      </div>
     </div>
    </div><!-- Emergency Button - Fixed -->
    <div class="fixed bottom-8 right-8 z-50"><button id="emergency-btn" onclick="triggerEmergency()" class="emergency-btn relative w-20 h-20 bg-gradient-to-br from-red-500 to-red-700 rounded-full flex items-center justify-center shadow-2xl hover:scale-110 transition-transform"> <span class="text-white font-bold text-xs text-center leading-tight">SOS<br>
       🚨</span> </button>
    </div>
   </section><!-- Problems Section -->
   <section class="py-16 px-4 sm:px-6 lg:px-8 bg-white/50">
    <div class="max-w-7xl mx-auto">
     <div class="text-center mb-12">
      <h2 class="text-3xl font-bold mb-4">The Problem We're Solving</h2>
      <p class="text-gray-600 max-w-2xl mx-auto">India's healthcare challenges, especially in rural areas, demand innovative solutions</p>
     </div>
     <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
      <div class="glass-card p-6 rounded-2xl feature-card">
       <div class="w-14 h-14 bg-red-100 rounded-xl flex items-center justify-center mb-4"><span class="text-3xl">❓</span>
       </div>
       <h3 class="font-semibold mb-2">No Information</h3>
       <p class="text-sm text-gray-600">Rural patients don't know which hospital has available beds or nearby doctors</p>
      </div>
      <div class="glass-card p-6 rounded-2xl feature-card">
       <div class="w-14 h-14 bg-orange-100 rounded-xl flex items-center justify-center mb-4"><span class="text-3xl">📋</span>
       </div>
       <h3 class="font-semibold mb-2">Lost Records</h3>
       <p class="text-sm text-gray-600">No safe way to store medical history for emergency situations</p>
      </div>
      <div class="glass-card p-6 rounded-2xl feature-card">
       <div class="w-14 h-14 bg-yellow-100 rounded-xl flex items-center justify-center mb-4"><span class="text-3xl">🚨</span>
       </div>
       <h3 class="font-semibold mb-2">No Emergency System</h3>
       <p class="text-sm text-gray-600">Unified emergency response missing in small cities and villages</p>
      </div>
      <div class="glass-card p-6 rounded-2xl feature-card">
       <div class="w-14 h-14 bg-purple-100 rounded-xl flex items-center justify-center mb-4"><span class="text-3xl">⏳</span>
       </div>
       <h3 class="font-semibold mb-2">Long Queues</h3>
       <p class="text-sm text-gray-600">Hours wasted in OPD queues that could be avoided with technology</p>
      </div>
     </div>
    </div>
   </section><!-- AI Symptom Checker Section -->
   <section id="symptoms" class="py-16 px-4 sm:px-6 lg:px-8">
    <div class="max-w-7xl mx-auto">
     <div class="grid lg:grid-cols-2 gap-12 items-start">
      <div>
       <div class="inline-flex items-center gap-2 px-4 py-2 bg-primary/10 rounded-full text-primary text-sm font-medium mb-4"><span>🤖</span> AI-Powered
       </div>
       <h2 class="text-3xl font-bold mb-4">Multilingual Symptom Checker</h2>
       <p class="text-gray-600 mb-8">Describe your symptoms in any language - Hindi, English, or voice input. Our AI provides instant guidance.</p>
       <div class="glass-card p-6 rounded-2xl mb-6">
        <div class="flex items-center gap-4 mb-4">
         <div class="flex-1 relative"><input type="text" id="symptom-input" placeholder="Type your symptoms... (लक्षण टाइप करें)" class="w-full px-4 py-3 pr-24 border-2 border-gray-200 rounded-xl focus:border-primary focus:outline-none transition-colors"> <button onclick="analyzeSymptoms()" class="absolute right-2 top-1/2 -translate-y-1/2 p-2 bg-primary text-white rounded-lg hover:bg-primary/90 transition-colors">
           <svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
           </svg></button>
         </div><button onclick="startVoiceInput()" class="p-3 bg-emerald-100 text-emerald-600 rounded-xl hover:bg-emerald-200 transition-colors">
          <svg class="w-6 h-6" fill="currentColor" viewbox="0 0 24 24"><path d="M12 14c1.66 0 3-1.34 3-3V5c0-1.66-1.34-3-3-3S9 3.34 9 5v6c0 1.66 1.34 3 3 3zm-1-9c0-.55.45-1 1-1s1 .45 1 1v6c0 .55-.45 1-1 1s-1-.45-1-1V5zm6 6c0 2.76-2.24 5-5 5s-5-2.24-5-5H5c0 3.53 2.61 6.43 6 6.92V21h2v-3.08c3.39-.49 6-3.39 6-6.92h-2z" />
          </svg></button>
        </div>
        <div class="flex flex-wrap gap-2"><span class="text-xs text-gray-500 mr-2">Common:</span> <button onclick="addSymptom('fever')" class="symptom-tag px-3 py-1 bg-gray-100 rounded-full text-sm hover:bg-primary hover:text-white transition-colors">🤒 Fever</button> <button onclick="addSymptom('headache')" class="symptom-tag px-3 py-1 bg-gray-100 rounded-full text-sm hover:bg-primary hover:text-white transition-colors">🤕 Headache</button> <button onclick="addSymptom('cough')" class="symptom-tag px-3 py-1 bg-gray-100 rounded-full text-sm hover:bg-primary hover:text-white transition-colors">😷 Cough</button> <button onclick="addSymptom('body pain')" class="symptom-tag px-3 py-1 bg-gray-100 rounded-full text-sm hover:bg-primary hover:text-white transition-colors">💪 Body Pain</button> <button onclick="addSymptom('stomach ache')" class="symptom-tag px-3 py-1 bg-gray-100 rounded-full text-sm hover:bg-primary hover:text-white transition-colors">🤢 Stomach</button>
        </div>
       </div><!-- AI Response -->
       <div id="ai-response" class="hidden glass-card p-6 rounded-2xl border-l-4 border-primary">
        <div class="flex items-start gap-4">
         <div class="w-12 h-12 bg-gradient-to-br from-primary to-emerald-500 rounded-xl flex items-center justify-center flex-shrink-0"><span class="text-2xl">🤖</span>
         </div>
         <div class="flex-1">
          <h4 class="font-semibold mb-2">AI Analysis</h4>
          <div id="ai-result" class="text-sm text-gray-600"></div>
         </div>
        </div>
       </div>
      </div><!-- Nearby Hospitals Quick View -->
      <div class="glass-card p-6 rounded-2xl">
       <h3 class="font-semibold mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-primary/10 rounded-lg flex items-center justify-center">🏥</span> Nearby Hospitals</h3>
       <div class="space-y-4" id="hospital-quick-list">
        <div class="p-4 bg-green-50 rounded-xl border border-green-200 bed-status cursor-pointer hover:shadow-lg" onclick="showHospitalDetail('aiims')">
         <div class="flex items-center justify-between mb-2">
          <h4 class="font-medium">AIIMS Delhi</h4><span class="px-2 py-1 bg-green-500 text-white text-xs rounded-full">Available</span>
         </div>
         <div class="grid grid-cols-3 gap-2 text-xs">
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-green-600">12</p>
           <p class="text-gray-500">ICU</p>
          </div>
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-green-600">45</p>
           <p class="text-gray-500">General</p>
          </div>
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-red-600">O+</p>
           <p class="text-gray-500">Blood</p>
          </div>
         </div>
         <p class="text-xs text-gray-500 mt-2">📍 2.5 km away • ⏱️ 8 min</p>
        </div>
        <div class="p-4 bg-yellow-50 rounded-xl border border-yellow-200 bed-status cursor-pointer hover:shadow-lg" onclick="showHospitalDetail('safdarjung')">
         <div class="flex items-center justify-between mb-2">
          <h4 class="font-medium">Safdarjung Hospital</h4><span class="px-2 py-1 bg-yellow-500 text-white text-xs rounded-full">Limited</span>
         </div>
         <div class="grid grid-cols-3 gap-2 text-xs">
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-yellow-600">3</p>
           <p class="text-gray-500">ICU</p>
          </div>
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-green-600">28</p>
           <p class="text-gray-500">General</p>
          </div>
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-green-600">A+</p>
           <p class="text-gray-500">Blood</p>
          </div>
         </div>
         <p class="text-xs text-gray-500 mt-2">📍 4.2 km away • ⏱️ 15 min</p>
        </div>
        <div class="p-4 bg-red-50 rounded-xl border border-red-200 bed-status cursor-pointer hover:shadow-lg" onclick="showHospitalDetail('gtb')">
         <div class="flex items-center justify-between mb-2">
          <h4 class="font-medium">GTB Hospital</h4><span class="px-2 py-1 bg-red-500 text-white text-xs rounded-full">Full</span>
         </div>
         <div class="grid grid-cols-3 gap-2 text-xs">
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-red-600">0</p>
           <p class="text-gray-500">ICU</p>
          </div>
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-red-600">2</p>
           <p class="text-gray-500">General</p>
          </div>
          <div class="text-center p-2 bg-white rounded-lg">
           <p class="font-bold text-gray-400">N/A</p>
           <p class="text-gray-500">Blood</p>
          </div>
         </div>
         <p class="text-xs text-gray-500 mt-2">📍 6.8 km away • ⏱️ 22 min</p>
        </div>
       </div>
      </div>
     </div>
    </div>
   </section><!-- Hospital Map Section -->
   <section id="hospitals" class="py-16 px-4 sm:px-6 lg:px-8 bg-white/50">
    <div class="max-w-7xl mx-auto">
     <div class="text-center mb-12">
      <div class="inline-flex items-center gap-2 px-4 py-2 bg-primary/10 rounded-full text-primary text-sm font-medium mb-4"><span>🗺️</span> Live Map
      </div>
      <h2 class="text-3xl font-bold mb-4">Hospital Availability Map</h2>
      <p class="text-gray-600 max-w-2xl mx-auto">Real-time bed availability across hospitals near you</p>
     </div>
     <div class="flex flex-wrap justify-center gap-4 mb-8">
      <div class="flex items-center gap-2 px-4 py-2 bg-white rounded-full shadow"><span class="w-4 h-4 bg-green-500 rounded-full"></span> <span class="text-sm">Available</span>
      </div>
      <div class="flex items-center gap-2 px-4 py-2 bg-white rounded-full shadow"><span class="w-4 h-4 bg-yellow-500 rounded-full"></span> <span class="text-sm">Limited</span>
      </div>
      <div class="flex items-center gap-2 px-4 py-2 bg-white rounded-full shadow"><span class="w-4 h-4 bg-red-500 rounded-full"></span> <span class="text-sm">Full</span>
      </div>
     </div><!-- Map Container -->
     <div class="glass-card rounded-3xl overflow-hidden shadow-2xl">
      <div class="relative h-96 bg-gradient-to-br from-blue-100 to-green-100" id="map-container"><!-- Simulated Map Background -->
       <svg class="absolute inset-0 w-full h-full opacity-30" viewbox="0 0 800 400"><defs>
         <pattern id="grid" width="40" height="40" patternunits="userSpaceOnUse">
          <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#0D9488" stroke-width="0.5" />
         </pattern>
        </defs> <rect width="100%" height="100%" fill="url(#grid)" /> <!-- Roads --> <path d="M0,200 Q200,150 400,200 T800,180" stroke="#94A3B8" stroke-width="8" fill="none" /> <path d="M400,0 Q350,200 400,400" stroke="#94A3B8" stroke-width="6" fill="none" /> <path d="M100,0 Q150,200 100,400" stroke="#94A3B8" stroke-width="4" fill="none" /> <path d="M700,0 Q650,200 700,400" stroke="#94A3B8" stroke-width="4" fill="none" />
       </svg><!-- Hospital Markers -->
       <div class="hospital-marker absolute cursor-pointer" style="top: 25%; left: 30%;" onclick="showHospitalDetail('aiims')">
        <div class="relative">
         <div class="w-12 h-12 bg-green-500 rounded-full flex items-center justify-center shadow-lg border-4 border-white"><span class="text-xl">🏥</span>
         </div>
         <div class="absolute -bottom-6 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white px-2 py-1 rounded text-xs font-medium shadow">
          AIIMS
         </div>
        </div>
       </div>
       <div class="hospital-marker absolute cursor-pointer" style="top: 45%; left: 55%;" onclick="showHospitalDetail('safdarjung')">
        <div class="relative">
         <div class="w-12 h-12 bg-yellow-500 rounded-full flex items-center justify-center shadow-lg border-4 border-white"><span class="text-xl">🏥</span>
         </div>
         <div class="absolute -bottom-6 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white px-2 py-1 rounded text-xs font-medium shadow">
          Safdarjung
         </div>
        </div>
       </div>
       <div class="hospital-marker absolute cursor-pointer" style="top: 60%; left: 75%;" onclick="showHospitalDetail('gtb')">
        <div class="relative">
         <div class="w-12 h-12 bg-red-500 rounded-full flex items-center justify-center shadow-lg border-4 border-white"><span class="text-xl">🏥</span>
         </div>
         <div class="absolute -bottom-6 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white px-2 py-1 rounded text-xs font-medium shadow">
          GTB
         </div>
        </div>
       </div>
       <div class="hospital-marker absolute cursor-pointer" style="top: 35%; left: 80%;" onclick="showHospitalDetail('apollo')">
        <div class="relative">
         <div class="w-12 h-12 bg-green-500 rounded-full flex items-center justify-center shadow-lg border-4 border-white"><span class="text-xl">🏥</span>
         </div>
         <div class="absolute -bottom-6 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white px-2 py-1 rounded text-xs font-medium shadow">
          Apollo
         </div>
        </div>
       </div>
       <div class="hospital-marker absolute cursor-pointer" style="top: 70%; left: 20%;" onclick="showHospitalDetail('fortis')">
        <div class="relative">
         <div class="w-12 h-12 bg-green-500 rounded-full flex items-center justify-center shadow-lg border-4 border-white"><span class="text-xl">🏥</span>
         </div>
         <div class="absolute -bottom-6 left-1/2 -translate-x-1/2 whitespace-nowrap bg-white px-2 py-1 rounded text-xs font-medium shadow">
          Fortis
         </div>
        </div>
       </div><!-- User Location -->
       <div class="absolute" style="top: 50%; left: 45%;">
        <div class="relative">
         <div class="w-6 h-6 bg-blue-500 rounded-full border-4 border-white shadow-lg animate-pulse"></div>
         <div class="absolute -bottom-6 left-1/2 -translate-x-1/2 whitespace-nowrap bg-blue-500 text-white px-2 py-1 rounded text-xs font-medium">
          You
         </div>
        </div>
       </div><!-- Map Controls -->
       <div class="absolute top-4 right-4 flex flex-col gap-2"><button class="w-10 h-10 bg-white rounded-lg shadow-lg flex items-center justify-center hover:bg-gray-50 transition-colors">
         <svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
         </svg></button> <button class="w-10 h-10 bg-white rounded-lg shadow-lg flex items-center justify-center hover:bg-gray-50 transition-colors">
         <svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 12H4" />
         </svg></button> <button class="w-10 h-10 bg-white rounded-lg shadow-lg flex items-center justify-center hover:bg-gray-50 transition-colors">
         <svg class="w-5 h-5 text-blue-500" fill="currentColor" viewbox="0 0 24 24"><path d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm8.94 3A8.994 8.994 0 0013 3.06V1h-2v2.06A8.994 8.994 0 003.06 11H1v2h2.06A8.994 8.994 0 0011 20.94V23h2v-2.06A8.994 8.994 0 0020.94 13H23v-2h-2.06zM12 19c-3.87 0-7-3.13-7-7s3.13-7 7-7 7 3.13 7 7-3.13 7-7 7z" />
         </svg></button>
       </div>
      </div>
     </div>
    </div>
   </section><!-- Hospital Detail Modal -->
   <div id="hospital-modal" class="fixed inset-0 z-50 hidden">
    <div class="absolute inset-0 bg-black/50 backdrop-blur-sm" onclick="closeHospitalModal()"></div>
    <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-full max-w-lg">
     <div class="glass-card rounded-3xl p-6 m-4 shadow-2xl">
      <div class="flex items-center justify-between mb-6">
       <div class="flex items-center gap-4">
        <div class="w-14 h-14 bg-gradient-to-br from-primary to-emerald-500 rounded-xl flex items-center justify-center"><span class="text-2xl">🏥</span>
        </div>
        <div>
         <h3 id="modal-hospital-name" class="font-bold text-xl">Hospital Name</h3>
         <p id="modal-hospital-address" class="text-sm text-gray-500">Address</p>
        </div>
       </div><button onclick="closeHospitalModal()" class="p-2 hover:bg-gray-100 rounded-lg transition-colors">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg></button>
      </div>
      <div class="grid grid-cols-2 gap-4 mb-6">
       <div class="p-4 bg-green-50 rounded-xl text-center">
        <p class="text-3xl font-bold text-green-600" id="modal-icu">12</p>
        <p class="text-sm text-gray-600">ICU Beds Available</p>
       </div>
       <div class="p-4 bg-blue-50 rounded-xl text-center">
        <p class="text-3xl font-bold text-blue-600" id="modal-general">45</p>
        <p class="text-sm text-gray-600">General Beds</p>
       </div>
       <div class="p-4 bg-red-50 rounded-xl text-center">
        <p class="text-xl font-bold text-red-600" id="modal-blood">O+, A+, B+</p>
        <p class="text-sm text-gray-600">Blood Available</p>
       </div>
       <div class="p-4 bg-purple-50 rounded-xl text-center">
        <p class="text-3xl font-bold text-purple-600" id="modal-doctors">24</p>
        <p class="text-sm text-gray-600">Doctors On Duty</p>
       </div>
      </div>
      <div class="flex gap-4"><button class="flex-1 py-3 bg-gradient-to-r from-primary to-emerald-600 text-white rounded-xl font-semibold hover:shadow-lg transition-shadow"> 📞 Contact </button> <button class="flex-1 py-3 bg-primary/10 text-primary rounded-xl font-semibold hover:bg-primary/20 transition-colors"> 🗺️ Directions </button>
      </div>
     </div>
    </div>
   </div><!-- Digital Health Locker Section -->
   <section id="locker" class="py-16 px-4 sm:px-6 lg:px-8">
    <div class="max-w-7xl mx-auto">
     <div class="grid lg:grid-cols-2 gap-12 items-center">
      <div>
       <div class="inline-flex items-center gap-2 px-4 py-2 bg-primary/10 rounded-full text-primary text-sm font-medium mb-4"><span>🔐</span> Secure Storage
       </div>
       <h2 class="text-3xl font-bold mb-4">Digital Health Locker</h2>
       <p class="text-gray-600 mb-8">Store your medical records securely. Access them anytime with QR code, share with doctors instantly.</p>
       <div class="space-y-4">
        <div class="flex items-center gap-4 p-4 glass-card rounded-xl">
         <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center"><span class="text-2xl">📄</span>
         </div>
         <div class="flex-1">
          <h4 class="font-medium">Prescriptions</h4>
          <p class="text-sm text-gray-500">Upload and store all prescriptions</p>
         </div><button class="px-4 py-2 bg-primary text-white rounded-lg text-sm hover:bg-primary/90 transition-colors">Upload</button>
        </div>
        <div class="flex items-center gap-4 p-4 glass-card rounded-xl">
         <div class="w-12 h-12 bg-purple-100 rounded-xl flex items-center justify-center"><span class="text-2xl">🔬</span>
         </div>
         <div class="flex-1">
          <h4 class="font-medium">Lab Reports</h4>
          <p class="text-sm text-gray-500">Blood tests, X-rays, MRI scans</p>
         </div><button class="px-4 py-2 bg-primary text-white rounded-lg text-sm hover:bg-primary/90 transition-colors">Upload</button>
        </div>
        <div class="flex items-center gap-4 p-4 glass-card rounded-xl">
         <div class="w-12 h-12 bg-green-100 rounded-xl flex items-center justify-center"><span class="text-2xl">💊</span>
         </div>
         <div class="flex-1">
          <h4 class="font-medium">Medications</h4>
          <p class="text-sm text-gray-500">Current medication list</p>
         </div><button class="px-4 py-2 bg-primary text-white rounded-lg text-sm hover:bg-primary/90 transition-colors">Manage</button>
        </div>
       </div>
      </div>
      <div class="glass-card p-8 rounded-3xl">
       <div class="text-center mb-6">
        <h3 class="font-semibold text-lg mb-2">Your Health QR Code</h3>
        <p class="text-sm text-gray-500">Scan for emergency access to your medical info</p>
       </div><!-- QR Code Placeholder -->
       <div class="w-48 h-48 mx-auto bg-white p-4 rounded-2xl shadow-inner mb-6">
        <svg viewbox="0 0 100 100" class="w-full h-full"><rect x="10" y="10" width="25" height="25" fill="#1E293B" /> <rect x="65" y="10" width="25" height="25" fill="#1E293B" /> <rect x="10" y="65" width="25" height="25" fill="#1E293B" /> <rect x="15" y="15" width="15" height="15" fill="white" /> <rect x="70" y="15" width="15" height="15" fill="white" /> <rect x="15" y="70" width="15" height="15" fill="white" /> <rect x="18" y="18" width="9" height="9" fill="#0D9488" /> <rect x="73" y="18" width="9" height="9" fill="#0D9488" /> <rect x="18" y="73" width="9" height="9" fill="#0D9488" /> <rect x="40" y="10" width="5" height="5" fill="#1E293B" /> <rect x="50" y="10" width="5" height="5" fill="#1E293B" /> <rect x="40" y="20" width="5" height="5" fill="#1E293B" /> <rect x="40" y="30" width="5" height="5" fill="#1E293B" /> <rect x="50" y="30" width="5" height="5" fill="#1E293B" /> <rect x="10" y="40" width="5" height="5" fill="#1E293B" /> <rect x="20" y="40" width="5" height="5" fill="#1E293B" /> <rect x="30" y="40" width="5" height="5" fill="#1E293B" /> <rect x="40" y="40" width="5" height="5" fill="#0D9488" /> <rect x="50" y="40" width="5" height="5" fill="#1E293B" /> <rect x="60" y="40" width="5" height="5" fill="#1E293B" /> <rect x="70" y="40" width="5" height="5" fill="#1E293B" /> <rect x="80" y="40" width="5" height="5" fill="#1E293B" /> <rect x="40" y="50" width="5" height="5" fill="#1E293B" /> <rect x="60" y="50" width="5" height="5" fill="#1E293B" /> <rect x="70" y="50" width="5" height="5" fill="#1E293B" /> <rect x="40" y="60" width="5" height="5" fill="#1E293B" /> <rect x="50" y="60" width="5" height="5" fill="#1E293B" /> <rect x="60" y="60" width="5" height="5" fill="#1E293B" /> <rect x="40" y="70" width="5" height="5" fill="#1E293B" /> <rect x="50" y="70" width="5" height="5" fill="#1E293B" /> <rect x="60" y="70" width="5" height="5" fill="#1E293B" /> <rect x="70" y="70" width="5" height="5" fill="#1E293B" /> <rect x="80" y="70" width="5" height="5" fill="#1E293B" /> <rect x="40" y="80" width="5" height="5" fill="#1E293B" /> <rect x="60" y="80" width="5" height="5" fill="#1E293B" /> <rect x="70" y="80" width="5" height="5" fill="#0D9488" /> <rect x="80" y="80" width="5" height="5" fill="#1E293B" />
        </svg>
       </div>
       <div class="grid grid-cols-2 gap-4 mb-6">
        <div class="p-3 bg-gray-50 rounded-xl text-center">
         <p class="text-xs text-gray-500">Blood Group</p>
         <p class="font-bold text-red-600">O+</p>
        </div>
        <div class="p-3 bg-gray-50 rounded-xl text-center">
         <p class="text-xs text-gray-500">Allergies</p>
         <p class="font-bold text-orange-600">Penicillin</p>
        </div>
       </div>
       <div class="flex gap-4"><button class="flex-1 py-3 bg-primary text-white rounded-xl font-semibold hover:bg-primary/90 transition-colors"> 📤 Share </button> <button class="flex-1 py-3 border-2 border-primary text-primary rounded-xl font-semibold hover:bg-primary hover:text-white transition-colors"> ⬇️ Download </button>
       </div>
      </div>
     </div>
    </div>
   </section><!-- Emergency Mode Section -->
   <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gradient-to-br from-red-50 to-orange-50">
    <div class="max-w-7xl mx-auto">
     <div class="text-center mb-12">
      <div class="inline-flex items-center gap-2 px-4 py-2 bg-red-100 rounded-full text-red-600 text-sm font-medium mb-4"><span>🚨</span> One-Click Emergency
      </div>
      <h2 class="text-3xl font-bold mb-4">Smart Emergency Mode</h2>
      <p class="text-gray-600 max-w-2xl mx-auto">In emergency, one click sends your location and medical info to hospitals, ambulances, and family</p>
     </div>
     <div class="grid md:grid-cols-3 gap-6 mb-12">
      <div class="glass-card p-6 rounded-2xl text-center feature-card">
       <div class="w-16 h-16 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-4"><span class="text-3xl">📍</span>
       </div>
       <h3 class="font-semibold mb-2">GPS Location</h3>
       <p class="text-sm text-gray-600">Instantly shares your exact location with emergency services</p>
      </div>
      <div class="glass-card p-6 rounded-2xl text-center feature-card">
       <div class="w-16 h-16 bg-orange-100 rounded-full flex items-center justify-center mx-auto mb-4"><span class="text-3xl">🩸</span>
       </div>
       <h3 class="font-semibold mb-2">Medical Info</h3>
       <p class="text-sm text-gray-600">Blood group, allergies, and critical conditions shared automatically</p>
      </div>
      <div class="glass-card p-6 rounded-2xl text-center feature-card">
       <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4"><span class="text-3xl">👨‍👩‍👧</span>
       </div>
       <h3 class="font-semibold mb-2">Family Alert</h3>
       <p class="text-sm text-gray-600">SMS notification sent to your emergency contacts</p>
      </div>
     </div>
     <div class="glass-card p-8 rounded-3xl max-w-2xl mx-auto">
      <h3 class="font-semibold text-center mb-6">Emergency Data Preview</h3>
      <div class="grid grid-cols-2 gap-4 mb-6">
       <div class="p-4 bg-gray-50 rounded-xl">
        <p class="text-xs text-gray-500 mb-1">Patient Name</p>
        <p class="font-medium">Rahul Sharma</p>
       </div>
       <div class="p-4 bg-gray-50 rounded-xl">
        <p class="text-xs text-gray-500 mb-1">Blood Group</p>
        <p class="font-medium text-red-600">O+ Positive</p>
       </div>
       <div class="p-4 bg-gray-50 rounded-xl">
        <p class="text-xs text-gray-500 mb-1">Allergies</p>
        <p class="font-medium text-orange-600">Penicillin, Sulfa</p>
       </div>
       <div class="p-4 bg-gray-50 rounded-xl">
        <p class="text-xs text-gray-500 mb-1">Conditions</p>
        <p class="font-medium text-blue-600">Diabetes Type 2</p>
       </div>
      </div>
      <div class="p-4 bg-blue-50 rounded-xl mb-6">
       <p class="text-xs text-gray-500 mb-1">📍 Current Location</p>
       <p class="font-medium">28.6139° N, 77.2090° E</p>
       <p class="text-sm text-gray-500">Connaught Place, New Delhi</p>
      </div>
      <p class="text-center text-sm text-gray-500">This data is sent when emergency button is pressed</p>
     </div>
    </div>
   </section><!-- Offline Mode Section -->
   <section class="py-16 px-4 sm:px-6 lg:px-8">
    <div class="max-w-7xl mx-auto">
     <div class="grid lg:grid-cols-2 gap-12 items-center">
      <div class="glass-card p-8 rounded-3xl">
       <h3 class="font-semibold mb-6 flex items-center gap-3"><span class="w-10 h-10 bg-amber-100 rounded-xl flex items-center justify-center">📱</span> SMS Interface Preview</h3>
       <div class="bg-gray-900 rounded-2xl p-4 font-mono text-sm">
        <div class="flex items-center gap-2 mb-4 pb-4 border-b border-gray-700">
         <div class="w-3 h-3 bg-red-500 rounded-full"></div>
         <div class="w-3 h-3 bg-yellow-500 rounded-full"></div>
         <div class="w-3 h-3 bg-green-500 rounded-full"></div><span class="text-gray-400 text-xs ml-2">SMS Terminal</span>
        </div>
        <div class="space-y-3 text-green-400">
         <p><span class="text-gray-500">To:</span> 108</p>
         <p><span class="text-gray-500">Message:</span></p>
         <p class="pl-4">HELP FEVER</p>
         <p class="text-yellow-400 mt-4">---Response---</p>
         <p class="text-white">Reply 1 for Hospital</p>
         <p class="text-white">Reply 2 for Doctor</p>
         <p class="text-white">Reply 3 for Ambulance</p>
        </div>
       </div>
       <div class="mt-6 p-4 bg-amber-50 rounded-xl">
        <p class="text-sm text-amber-800 flex items-center gap-2"><span>💡</span> Works even with 2G network or no internet!</p>
       </div>
      </div>
      <div>
       <div class="inline-flex items-center gap-2 px-4 py-2 bg-amber-100 rounded-full text-amber-700 text-sm font-medium mb-4"><span>📶</span> Low Connectivity Mode
       </div>
       <h2 class="text-3xl font-bold mb-4">Offline Mode for Villages</h2>
       <p class="text-gray-600 mb-8">When internet is weak or unavailable, our SMS-based system ensures you still get help.</p>
       <div class="space-y-4">
        <div class="flex items-start gap-4">
         <div class="w-10 h-10 bg-primary/10 rounded-xl flex items-center justify-center flex-shrink-0"><span class="text-xl">📨</span>
         </div>
         <div>
          <h4 class="font-medium mb-1">SMS-Based Requests</h4>
          <p class="text-sm text-gray-600">Send simple text messages to get hospital info and ambulance</p>
         </div>
        </div>
        <div class="flex items-start gap-4">
         <div class="w-10 h-10 bg-primary/10 rounded-xl flex items-center justify-center flex-shrink-0"><span class="text-xl">📞</span>
         </div>
         <div>
          <h4 class="font-medium mb-1">USSD Interface</h4>
          <p class="text-sm text-gray-600">Dial *108# for menu-based healthcare access</p>
         </div>
        </div>
        <div class="flex items-start gap-4">
         <div class="w-10 h-10 bg-primary/10 rounded-xl flex items-center justify-center flex-shrink-0"><span class="text-xl">🗣️</span>
         </div>
         <div>
          <h4 class="font-medium mb-1">Voice Call Support</h4>
          <p class="text-sm text-gray-600">Call for assistance in local language</p>
         </div>
        </div>
       </div>
      </div>
     </div>
    </div>
   </section><!-- Analytics & Prediction Section -->
   <section id="analytics" class="py-16 px-4 sm:px-6 lg:px-8 bg-gradient-to-br from-indigo-50 to-purple-50">
    <div class="max-w-7xl mx-auto">
     <div class="text-center mb-12">
      <div class="inline-flex items-center gap-2 px-4 py-2 bg-indigo-100 rounded-full text-indigo-600 text-sm font-medium mb-4"><span>📊</span> Bonus Feature
      </div>
      <h2 class="text-3xl font-bold mb-4">Predictive Disease Analytics</h2>
      <p class="text-gray-600 max-w-2xl mx-auto">AI-powered disease spread prediction at district level using local health data</p>
     </div>
     <div class="grid lg:grid-cols-3 gap-6"><!-- District Heat Map -->
      <div class="lg:col-span-2 glass-card p-6 rounded-3xl">
       <h3 class="font-semibold mb-4">Disease Spread Heat Map - Delhi NCR</h3>
       <div class="relative h-64 bg-gradient-to-br from-green-100 via-yellow-100 to-red-100 rounded-2xl overflow-hidden"><!-- Simulated heat map -->
        <svg class="w-full h-full" viewbox="0 0 400 250"><!-- Districts --> <ellipse cx="100" cy="80" rx="60" ry="40" fill="rgba(34, 197, 94, 0.5)" stroke="#22C55E" stroke-width="2" /> <text x="100" y="85" text-anchor="middle" class="text-xs font-medium" fill="#166534">
          North Delhi
         </text> <ellipse cx="200" cy="60" rx="50" ry="35" fill="rgba(234, 179, 8, 0.5)" stroke="#EAB308" stroke-width="2" /> <text x="200" y="65" text-anchor="middle" class="text-xs font-medium" fill="#854D0E">
          Central
         </text> <ellipse cx="300" cy="90" rx="55" ry="45" fill="rgba(239, 68, 68, 0.5)" stroke="#EF4444" stroke-width="2" /> <text x="300" y="95" text-anchor="middle" class="text-xs font-medium" fill="#991B1B">
          East Delhi
         </text> <ellipse cx="120" cy="160" rx="65" ry="45" fill="rgba(34, 197, 94, 0.5)" stroke="#22C55E" stroke-width="2" /> <text x="120" y="165" text-anchor="middle" class="text-xs font-medium" fill="#166534">
          South Delhi
         </text> <ellipse cx="260" cy="180" rx="55" ry="40" fill="rgba(234, 179, 8, 0.5)" stroke="#EAB308" stroke-width="2" /> <text x="260" y="185" text-anchor="middle" class="text-xs font-medium" fill="#854D0E">
          Southeast
         </text>
        </svg>
       </div>
       <div class="flex justify-center gap-6 mt-4">
        <div class="flex items-center gap-2"><span class="w-4 h-4 bg-green-400 rounded"></span> <span class="text-sm">Low Risk</span>
        </div>
        <div class="flex items-center gap-2"><span class="w-4 h-4 bg-yellow-400 rounded"></span> <span class="text-sm">Medium</span>
        </div>
        <div class="flex items-center gap-2"><span class="w-4 h-4 bg-red-400 rounded"></span> <span class="text-sm">High Risk</span>
        </div>
       </div>
      </div><!-- Stats Cards -->
      <div class="space-y-4">
       <div class="glass-card p-4 rounded-2xl">
        <div class="flex items-center gap-3 mb-3">
         <div class="w-10 h-10 bg-red-100 rounded-xl flex items-center justify-center"><span class="text-xl">🤒</span>
         </div>
         <div>
          <p class="text-sm text-gray-500">Fever Cases</p>
          <p class="font-bold text-xl">2,847</p>
         </div>
        </div>
        <div class="h-2 bg-gray-100 rounded-full overflow-hidden">
         <div class="h-full bg-red-500 rounded-full" style="width: 68%"></div>
        </div>
        <p class="text-xs text-red-600 mt-2">↑ 12% from last week</p>
       </div>
       <div class="glass-card p-4 rounded-2xl">
        <div class="flex items-center gap-3 mb-3">
         <div class="w-10 h-10 bg-blue-100 rounded-xl flex items-center justify-center"><span class="text-xl">🤧</span>
         </div>
         <div>
          <p class="text-sm text-gray-500">Respiratory</p>
          <p class="font-bold text-xl">1,523</p>
         </div>
        </div>
        <div class="h-2 bg-gray-100 rounded-full overflow-hidden">
         <div class="h-full bg-blue-500 rounded-full" style="width: 45%"></div>
        </div>
        <p class="text-xs text-green-600 mt-2">↓ 5% from last week</p>
       </div>
       <div class="glass-card p-4 rounded-2xl">
        <div class="flex items-center gap-3 mb-3">
         <div class="w-10 h-10 bg-orange-100 rounded-xl flex items-center justify-center"><span class="text-xl">💧</span>
         </div>
         <div>
          <p class="text-sm text-gray-500">Dengue</p>
          <p class="font-bold text-xl">389</p>
         </div>
        </div>
        <div class="h-2 bg-gray-100 rounded-full overflow-hidden">
         <div class="h-full bg-orange-500 rounded-full" style="width: 25%"></div>
        </div>
        <p class="text-xs text-orange-600 mt-2">→ Stable</p>
       </div>
      </div>
     </div><!-- Prediction Chart -->
     <div class="mt-8 glass-card p-6 rounded-3xl">
      <h3 class="font-semibold mb-4">7-Day Disease Trend Prediction</h3>
      <div class="h-48 flex items-end justify-between gap-2">
       <div class="flex flex-col items-center gap-2 flex-1">
        <div class="w-full bg-gradient-to-t from-primary to-emerald-400 rounded-t-lg" style="height: 60%"></div><span class="text-xs text-gray-500">Mon</span>
       </div>
       <div class="flex flex-col items-center gap-2 flex-1">
        <div class="w-full bg-gradient-to-t from-primary to-emerald-400 rounded-t-lg" style="height: 75%"></div><span class="text-xs text-gray-500">Tue</span>
       </div>
       <div class="flex flex-col items-center gap-2 flex-1">
        <div class="w-full bg-gradient-to-t from-primary to-emerald-400 rounded-t-lg" style="height: 65%"></div><span class="text-xs text-gray-500">Wed</span>
       </div>
       <div class="flex flex-col items-center gap-2 flex-1">
        <div class="w-full bg-gradient-to-t from-primary to-emerald-400 rounded-t-lg" style="height: 80%"></div><span class="text-xs text-gray-500">Thu</span>
       </div>
       <div class="flex flex-col items-center gap-2 flex-1">
        <div class="w-full bg-gradient-to-t from-yellow-400 to-orange-400 rounded-t-lg opacity-60" style="height: 85%"></div><span class="text-xs text-gray-500">Fri*</span>
       </div>
       <div class="flex flex-col items-center gap-2 flex-1">
        <div class="w-full bg-gradient-to-t from-yellow-400 to-orange-400 rounded-t-lg opacity-60" style="height: 90%"></div><span class="text-xs text-gray-500">Sat*</span>
       </div>
       <div class="flex flex-col items-center gap-2 flex-1">
        <div class="w-full bg-gradient-to-t from-yellow-400 to-orange-400 rounded-t-lg opacity-60" style="height: 82%"></div><span class="text-xs text-gray-500">Sun*</span>
       </div>
      </div>
      <p class="text-xs text-gray-500 mt-4 text-center">* Predicted values based on AI analysis</p>
     </div>
    </div>
   </section><!-- Footer -->
   <footer class="py-12 px-4 sm:px-6 lg:px-8 bg-dark text-white">
    <div class="max-w-7xl mx-auto">
     <div class="grid md:grid-cols-4 gap-8 mb-8">
      <div>
       <div class="flex items-center gap-3 mb-4">
        <div class="w-10 h-10 bg-gradient-to-br from-primary to-emerald-600 rounded-xl flex items-center justify-center">
         <svg class="w-6 h-6 text-white" fill="currentColor" viewbox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z" />
         </svg>
        </div>
        <div>
         <h4 class="font-bold">SwasthyaSetu AI</h4>
         <p class="text-xs text-gray-400 font-hindi">स्वास्थ्य सेतु</p>
        </div>
       </div>
       <p class="text-sm text-gray-400">Bridging healthcare gaps with technology for every Indian citizen.</p>
      </div>
      <div>
       <h4 class="font-semibold mb-4">Quick Links</h4>
       <ul class="space-y-2 text-sm text-gray-400">
        <li><a href="#symptoms" class="hover:text-primary transition-colors">Symptom Checker</a></li>
        <li><a href="#hospitals" class="hover:text-primary transition-colors">Hospital Map</a></li>
        <li><a href="#locker" class="hover:text-primary transition-colors">Health Locker</a></li>
        <li><a href="#analytics" class="hover:text-primary transition-colors">Analytics</a></li>
       </ul>
      </div>
      <div>
       <h4 class="font-semibold mb-4">Emergency</h4>
       <ul class="space-y-2 text-sm text-gray-400">
        <li>🚑 Ambulance: 108</li>
        <li>🏥 Health Helpline: 104</li>
        <li>👮 Police: 100</li>
        <li>🔥 Fire: 101</li>
       </ul>
      </div>
      <div>
       <h4 class="font-semibold mb-4">Contact</h4>
       <ul class="space-y-2 text-sm text-gray-400">
        <li>📧 help@swasthyasetu.ai</li>
        <li>📞 1800-XXX-XXXX</li>
        <li>💬 WhatsApp Support</li>
       </ul>
      </div>
     </div>
     <div class="border-t border-gray-700 pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
      <p class="text-sm text-gray-400">© 2024 SwasthyaSetu AI. All rights reserved.</p>
      <div class="flex items-center gap-4"><span class="text-xs text-gray-500">Made with ❤️ for India</span>
      </div>
     </div>
    </div>
   </footer><!-- Emergency Modal -->
   <div id="emergency-modal" class="fixed inset-0 z-[60] hidden">
    <div class="absolute inset-0 bg-red-900/90 backdrop-blur-sm"></div>
    <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-full max-w-md">
     <div class="bg-white rounded-3xl p-8 m-4 shadow-2xl text-center">
      <div class="w-20 h-20 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-6 animate-pulse"><span class="text-5xl">🚨</span>
      </div>
      <h3 class="text-2xl font-bold text-red-600 mb-2">Emergency Activated!</h3>
      <p class="text-gray-600 mb-6">Sending your location and medical info to emergency services...</p>
      <div class="space-y-3 mb-6">
       <div class="flex items-center gap-3 p-3 bg-green-50 rounded-xl"><span class="text-green-500">✓</span> <span class="text-sm">GPS Location sent</span>
       </div>
       <div class="flex items-center gap-3 p-3 bg-green-50 rounded-xl"><span class="text-green-500">✓</span> <span class="text-sm">Nearest hospitals notified</span>
       </div>
       <div class="flex items-center gap-3 p-3 bg-yellow-50 rounded-xl"><span class="text-yellow-500 animate-spin">⏳</span> <span class="text-sm">Contacting ambulance...</span>
       </div>
       <div class="flex items-center gap-3 p-3 bg-yellow-50 rounded-xl"><span class="text-yellow-500 animate-spin">⏳</span> <span class="text-sm">Alerting family contacts...</span>
       </div>
      </div><button onclick="closeEmergencyModal()" class="w-full py-4 bg-gray-100 text-gray-700 rounded-xl font-semibold hover:bg-gray-200 transition-colors"> Cancel Emergency </button>
     </div>
    </div>
   </div>
  </div>
  <script>
    // Default configuration
    const defaultConfig = {
      main_title: 'SwasthyaSetu AI',
      tagline: 'Bridging the gap between rural communities and quality healthcare through AI-driven solutions, real-time hospital data, and seamless emergency response.',
      emergency_button_text: 'SOS',
      background_color: '#F8FAFC',
      primary_color: '#0D9488',
      text_color: '#1E293B',
      accent_color: '#DC2626',
      surface_color: '#FFFFFF'
    };
    
    let config = { ...defaultConfig };
    
    // Hospital data
    const hospitals = {
      aiims: { name: 'AIIMS Delhi', address: 'Ansari Nagar, New Delhi', icu: 12, general: 45, blood: 'O+, A+, B+', doctors: 24 },
      safdarjung: { name: 'Safdarjung Hospital', address: 'Ansari Nagar West, New Delhi', icu: 3, general: 28, blood: 'A+, B+', doctors: 18 },
      gtb: { name: 'GTB Hospital', address: 'Dilshad Garden, Delhi', icu: 0, general: 2, blood: 'N/A', doctors: 8 },
      apollo: { name: 'Apollo Hospital', address: 'Sarita Vihar, New Delhi', icu: 15, general: 52, blood: 'All Types', doctors: 32 },
      fortis: { name: 'Fortis Hospital', address: 'Vasant Kunj, New Delhi', icu: 18, general: 48, blood: 'O+, A+, B+, AB+', doctors: 28 }
    };
    
    // Element SDK initialization
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange: async (newConfig) => {
          config = { ...defaultConfig, ...newConfig };
          
          // Update title
          const navTitle = document.getElementById('nav-title');
          if (navTitle) navTitle.textContent = config.main_title || defaultConfig.main_title;
          
          // Update hero tagline
          const heroTagline = document.getElementById('hero-tagline');
          if (heroTagline) heroTagline.textContent = config.tagline || defaultConfig.tagline;
          
          // Update emergency button
          const emergencyBtn = document.getElementById('emergency-btn');
          if (emergencyBtn) {
            emergencyBtn.innerHTML = `<span class="text-white font-bold text-xs text-center leading-tight">${config.emergency_button_text || defaultConfig.emergency_button_text}<br>🚨</span>`;
          }
        },
        mapToCapabilities: (config) => ({
          recolorables: [
            {
              get: () => config.primary_color || defaultConfig.primary_color,
              set: (value) => { config.primary_color = value; window.elementSdk.setConfig({ primary_color: value }); }
            },
            {
              get: () => config.accent_color || defaultConfig.accent_color,
              set: (value) => { config.accent_color = value; window.elementSdk.setConfig({ accent_color: value }); }
            },
            {
              get: () => config.text_color || defaultConfig.text_color,
              set: (value) => { config.text_color = value; window.elementSdk.setConfig({ text_color: value }); }
            }
          ],
          borderables: [],
          fontEditable: undefined,
          fontSizeable: undefined
        }),
        mapToEditPanelValues: (config) => new Map([
          ['main_title', config.main_title || defaultConfig.main_title],
          ['tagline', config.tagline || defaultConfig.tagline],
          ['emergency_button_text', config.emergency_button_text || defaultConfig.emergency_button_text]
        ])
      });
    }
    
    // Mobile menu
    document.getElementById('mobile-menu-btn').addEventListener('click', () => {
      document.getElementById('mobile-menu').classList.remove('hidden');
    });
    
    document.getElementById('close-menu').addEventListener('click', () => {
      document.getElementById('mobile-menu').classList.add('hidden');
    });
    
    document.getElementById('mobile-menu').addEventListener('click', (e) => {
      if (e.target.tagName === 'A') {
        document.getElementById('mobile-menu').classList.add('hidden');
      }
    });
    
    // Scroll to section
    function scrollToSection(id) {
      document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
    }
    
    // Symptom checker
    function addSymptom(symptom) {
      const input = document.getElementById('symptom-input');
      input.value = input.value ? input.value + ', ' + symptom : symptom;
    }
    
    function analyzeSymptoms() {
      const input = document.getElementById('symptom-input');
      const symptoms = input.value.toLowerCase();
      const responseDiv = document.getElementById('ai-response');
      const resultDiv = document.getElementById('ai-result');
      
      if (!symptoms) return;
      
      responseDiv.classList.remove('hidden');
      
      let result = '';
      let emergency = 'Low';
      
      if (symptoms.includes('fever') || symptoms.includes('बुखार')) {
        result += '<p class="mb-2"><strong>Possible Condition:</strong> Viral Fever / Flu</p>';
        emergency = 'Medium';
      }
      if (symptoms.includes('headache') || symptoms.includes('सिरदर्द')) {
        result += '<p class="mb-2"><strong>Associated:</strong> Tension headache, possibly related to fever</p>';
      }
      if (symptoms.includes('cough') || symptoms.includes('खांसी')) {
        result += '<p class="mb-2"><strong>Note:</strong> Respiratory symptoms detected. Consider COVID test.</p>';
        emergency = 'Medium';
      }
      if (symptoms.includes('chest pain') || symptoms.includes('सीने में दर्द')) {
        result += '<p class="mb-2 text-red-600"><strong>⚠️ Warning:</strong> Chest pain requires immediate attention!</p>';
        emergency = 'High';
      }
      
      if (!result) {
        result = '<p>Based on your symptoms, we recommend consulting a general physician. Use the hospital finder below to locate the nearest available doctor.</p>';
      }
      
      const emergencyColors = { Low: 'green', Medium: 'yellow', High: 'red' };
      result += `<div class="mt-4 p-3 bg-${emergencyColors[emergency]}-50 rounded-lg border border-${emergencyColors[emergency]}-200">
        <p class="font-medium text-${emergencyColors[emergency]}-700">Emergency Level: ${emergency}</p>
      </div>`;
      
      resultDiv.innerHTML = result;
    }
    
    function startVoiceInput() {
      const input = document.getElementById('symptom-input');
      input.placeholder = '🎤 Listening... (Demo - type your symptoms)';
      setTimeout(() => {
        input.placeholder = 'Type your symptoms... (लक्षण टाइप करें)';
      }, 2000);
    }
    
    // Hospital modal
    function showHospitalDetail(hospitalId) {
      const hospital = hospitals[hospitalId];
      if (!hospital) return;
      
      document.getElementById('modal-hospital-name').textContent = hospital.name;
      document.getElementById('modal-hospital-address').textContent = hospital.address;
      document.getElementById('modal-icu').textContent = hospital.icu;
      document.getElementById('modal-general').textContent = hospital.general;
      document.getElementById('modal-blood').textContent = hospital.blood;
      document.getElementById('modal-doctors').textContent = hospital.doctors;
      
      document.getElementById('hospital-modal').classList.remove('hidden');
    }
    
    function closeHospitalModal() {
      document.getElementById('hospital-modal').classList.add('hidden');
    }
    
    // Emergency functions
    function triggerEmergency() {
      document.getElementById('emergency-modal').classList.remove('hidden');
    }
    
    function closeEmergencyModal() {
      document.getElementById('emergency-modal').classList.add('hidden');
    }
    
    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function(e) {
        e.preventDefault();
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
          target.scrollIntoView({ behavior: 'smooth' });
        }
      });
    });
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9d6a48b747031397',t:'MTc3MjU1ODEzNS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
