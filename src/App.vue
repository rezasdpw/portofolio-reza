<script setup>
import { ref, onMounted } from 'vue';

// --- 1. Sistem Tema (Dark/Light) ---
const isDark = ref(true);
onMounted(() => {
  const savedTheme = localStorage.getItem('theme');
  if (savedTheme === 'light') {
    isDark.value = false;
    document.documentElement.classList.remove('dark');
  } else {
    isDark.value = true;
    document.documentElement.classList.add('dark');
  }
});
const toggleTheme = () => {
  isDark.value = !isDark.value;
  if (isDark.value) {
    document.documentElement.classList.add('dark');
    localStorage.setItem('theme', 'dark');
  } else {
    document.documentElement.classList.remove('dark');
    localStorage.setItem('theme', 'light');
  }
};

// --- 2. Sistem Kartu Profil 3D (Flip Card) ---
// Ketika bernilai true, kartu akan berputar memperlihatkan sisi belakang (biodata)
const isCardFlipped = ref(false);

// --- 3. Sistem Galeri Dokumentasi (Hero Slider) ---
const currentDocIndex = ref(0);
// Masukkan link foto-foto dokumentasi Anda di sini
const documentations = ref([
  'https://images.unsplash.com/photo-1587202372634-32705e3bf49c?auto=format&fit=crop&q=80&w=800', // Foto 1 (Rakit PC)
  'https://images.unsplash.com/photo-1597872200969-2b65d56bd16b?auto=format&fit=crop&q=80&w=800', // Foto 2 (Bongkar Laptop)
  'https://images.unsplash.com/photo-1629654297299-c8506221ca97?auto=format&fit=crop&q=80&w=800', // Foto 3 (Setup Windows)
]);

// Fungsi untuk mengganti foto secara otomatis setiap 3 detik
onMounted(() => {
  setInterval(() => {
    currentDocIndex.value = (currentDocIndex.value + 1) % documentations.value.length;
  }, 3000);
});

// --- 4. Data Proyek & Layanan ---
const projects = ref([
  {
    id: 1,
    title: 'Custom PC Build & Cable Management',
    category: 'Hardware Assembly',
    desc: 'Perakitan PC High-End untuk gaming dan workstation dengan sirkulasi udara maksimal dan manajemen kabel tingkat militer yang sangat rapi.',
    tools: ['Airflow Optimization', 'Cable Routing', 'Thermal Paste'],
    image: 'https://images.unsplash.com/photo-1587202372634-32705e3bf49c?auto=format&fit=crop&q=80&w=800'
  },
  {
    id: 2,
    title: 'OS Hardening & Clean Install',
    category: 'Windows System',
    desc: 'Instalasi ulang Windows 10/11 murni tanpa bloatware, disertai konfigurasi sistem mendalam untuk menghasilkan performa yang kencang, responsif, dan stabil.',
    tools: ['Windows 11', 'Registry Tweaking', 'Debloating'],
    image: 'https://images.unsplash.com/photo-1629654297299-c8506221ca97?auto=format&fit=crop&q=80&w=800'
  },
  {
    id: 3,
    title: 'Konsultasi & Jastip Laptop PTP',
    category: 'Purchasing',
    desc: 'Membantu Anda menemukan laptop dengan Price-to-Performance (PTP) terbaik sesuai ketersediaan budget. Mencegah Anda dari kesalahan membeli spesifikasi yang kurang tepat.',
    tools: ['Hardware Analytics', 'Market Research', 'Budgeting'],
    image: 'https://images.unsplash.com/photo-1597872200969-2b65d56bd16b?auto=format&fit=crop&q=80&w=800'
  }
]);

// --- 5. Form ke WhatsApp ---
const clientName = ref('');
const clientNeed = ref('');
const waNumber = '6281359675672';
const sendToWhatsApp = () => {
  if (!clientName.value || !clientNeed.value) {
    alert('Mohon isi nama dan kendala Anda terlebih dahulu.');
    return;
  }
  const text = `Halo Mas Reza, perkenalkan saya *${clientName.value}*.\n\nSaya ingin konsultasi / menggunakan jasa Anda terkait:\n_${clientNeed.value}_`;
  window.open(`https://wa.me/${waNumber}?text=${encodeURIComponent(text)}`, '_blank');
};
const directWhatsApp = () => {
  window.open(`https://wa.me/${waNumber}?text=Halo Mas Reza, saya melihat website portofolio Anda...`, '_blank');
};

// --- 6. Smooth Scroll dengan Efek Blur Sinematik ---
const isScrolling = ref(false); // State untuk memicu efek blur

const scrollTo = (id) => {
  const element = document.getElementById(id);
  if (element) {
    // 1. Aktifkan efek blur
    isScrolling.value = true;
    
    // 2. Scroll ke target
    const offset = 80;
    const offsetPosition = element.getBoundingClientRect().top + window.pageYOffset - offset;
    window.scrollTo({ top: offsetPosition, behavior: 'smooth' });

    // 3. Matikan efek blur setelah animasi scroll selesai (sekitar 800ms)
    setTimeout(() => {
      isScrolling.value = false;
    }, 800);
  }
};
</script>

<template>
  <div class="min-h-screen bg-slate-50 dark:bg-slate-950 font-serif text-slate-700 dark:text-slate-300 selection:bg-cyan-500 selection:text-white overflow-x-hidden relative transition-colors duration-500 font-keren">
    
    <div :class="[
      'fixed top-0 left-0 w-full h-full pointer-events-none z-0 overflow-hidden bg-slate-50 dark:bg-slate-950 transition-all duration-700 ease-in-out',
      isScrolling ? 'blur-md scale-105 brightness-75' : 'blur-0 scale-100 brightness-100'
    ]">
      <div class="absolute top-[-10%] left-[-10%] w-[50vw] h-[50vw] rounded-full bg-cyan-400/20 dark:bg-cyan-900/30 blur-[120px] mix-blend-multiply dark:mix-blend-screen animate-pulse-slow"></div>
      <div class="absolute bottom-[-10%] right-[-10%] w-[60vw] h-[60vw] rounded-full bg-blue-300/20 dark:bg-blue-900/30 blur-[150px] mix-blend-multiply dark:mix-blend-screen animate-pulse-slow delay-1000"></div>
      <div class="absolute inset-0 bg-[url('https://grainy-gradients.vercel.app/noise.svg')] opacity-20 dark:opacity-40 mix-blend-overlay"></div>
      <div class="particles-container">
          <div class="particle"></div><div class="particle"></div><div class="particle"></div><div class="particle"></div><div class="particle"></div>
          <div class="particle"></div><div class="particle"></div><div class="particle"></div><div class="particle"></div><div class="particle"></div>
      </div>
    </div>

    <nav class="fixed top-0 w-full px-6 py-4 bg-white/70 dark:bg-slate-950/70 backdrop-blur-xl border-b border-slate-200/50 dark:border-slate-800/50 z-50 transition-colors duration-500 shadow-sm">
      <div class="max-w-7xl mx-auto flex justify-between items-center">
        <div class="text-2xl md:text-3xl font-bold font-keren text-slate-900 dark:text-white tracking-widest cursor-pointer hover:scale-105 transition-transform" @click="scrollTo('home')">
          REZA<span class="text-cyan-500">.</span>
        </div>
        
        <div class="flex items-center gap-6">
          <div class="hidden md:flex gap-8 text-sm md:text-base font-semibold tracking-widest uppercase text-slate-600 dark:text-slate-400 items-center">
            <button @click="scrollTo('about')" class="hover:text-cyan-600 dark:hover:text-cyan-400 transition-colors relative group">
              Profil
              <span class="absolute -bottom-1 left-0 w-0 h-0.5 bg-cyan-500 transition-all group-hover:w-full"></span>
            </button>
            <button @click="scrollTo('skills')" class="hover:text-cyan-600 dark:hover:text-cyan-400 transition-colors relative group">
              Keahlian
              <span class="absolute -bottom-1 left-0 w-0 h-0.5 bg-cyan-500 transition-all group-hover:w-full"></span>
            </button>
            <button @click="scrollTo('projects')" class="hover:text-cyan-600 dark:hover:text-cyan-400 transition-colors relative group">
              Proyek
              <span class="absolute -bottom-1 left-0 w-0 h-0.5 bg-cyan-500 transition-all group-hover:w-full"></span>
            </button>
          </div>
          
          <button @click="toggleTheme" class="p-2.5 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:text-cyan-600 dark:hover:text-cyan-400 transition-all shadow-inner">
            <svg v-if="isDark" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
            <svg v-else class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
          </button>

          <button @click="scrollTo('contact')" class="hidden md:flex items-center gap-2 px-6 py-2.5 bg-slate-900 dark:bg-white/5 border border-transparent dark:border-white/10 text-white rounded-full hover:bg-cyan-600 dark:hover:bg-cyan-500 transition-all shadow-lg text-sm font-semibold tracking-wider">
            Hubungi Saya
          </button>
        </div>
      </div>
    </nav>

    <div :class="['relative z-10 pt-20 transition-all duration-700 ease-in-out', isScrolling ? 'blur-[2px] opacity-80' : 'blur-0 opacity-100']">

      <section id="home" class="max-w-7xl mx-auto px-6 pt-12 md:pt-24 pb-32 flex flex-col-reverse lg:flex-row items-center justify-between gap-16 min-h-[90vh]">
        
        <div class="w-full lg:w-1/2 flex flex-col items-start text-left fade-up">
          <div class="inline-flex items-center gap-3 px-5 py-2.5 rounded-full bg-cyan-100 dark:bg-cyan-950/60 border border-cyan-200 dark:border-cyan-500/30 text-cyan-700 dark:text-cyan-400 text-xs font-bold tracking-widest uppercase mb-10 shadow-sm backdrop-blur-sm">
            <span class="w-2.5 h-2.5 rounded-full bg-cyan-500 animate-pulse"></span>
            Siap Menerima Klien
          </div>
          
          <h1 class="text-6xl md:text-8xl font-bold text-slate-900 dark:text-white leading-[1.1] mb-8 tracking-tighter">
            Arsitek <br />
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-600 via-blue-600 to-indigo-600 dark:from-cyan-400 dark:via-blue-500 dark:to-indigo-500">
              Hardware & OS.
            </span>
          </h1>
          
          <p class="text-xl md:text-2xl text-slate-600 dark:text-slate-400 leading-relaxed mb-12 max-w-lg text-justify border-l-4 border-cyan-500 pl-6 fade-up delay-100 font-medium italic">
            Halo, saya Reza. Spesialis perakitan PC Custom, Jastip Laptop Price-to-Performance (PTP), dan optimalisasi Windows secara komprehensif.
          </p>
          
          <div class="flex flex-wrap gap-5 fade-up delay-200">
            <button @click="directWhatsApp" class="px-8 py-4 bg-cyan-600 hover:bg-cyan-700 text-white rounded-xl font-bold transition-all duration-300 shadow-[0_10px_20px_rgba(6,182,212,0.2)] hover:-translate-y-1 flex items-center gap-3 text-lg tracking-wide">
              Konsultasi Langsung
            </button>
            <button @click="scrollTo('about')" class="px-8 py-4 bg-white/50 dark:bg-transparent border-2 border-slate-300 dark:border-slate-700 hover:border-cyan-600 text-slate-700 dark:text-slate-300 rounded-xl font-bold transition-all duration-300 backdrop-blur-sm text-lg tracking-wide hover:-translate-y-1">
              Eksplorasi Layanan
            </button>
          </div>
        </div>

        <div class="w-full lg:w-1/2 flex justify-center lg:justify-end mt-10 lg:mt-0 fade-up delay-200">
          <div class="relative w-80 h-80 md:w-[500px] md:h-[500px] group">
            <div class="absolute inset-0 border-2 border-cyan-500/40 rounded-3xl rotate-6 transition-transform group-hover:rotate-0 duration-700"></div>
            
            <div class="absolute inset-0 bg-slate-200 dark:bg-slate-800 rounded-3xl overflow-hidden -rotate-3 transition-transform group-hover:rotate-0 duration-700 shadow-2xl z-10">
              <transition-group name="fade" tag="div" class="relative w-full h-full">
                <img v-for="(img, index) in documentations" :key="img" v-show="currentDocIndex === index" :src="img" alt="Dokumentasi Reza" class="absolute inset-0 w-full h-full object-cover opacity-90 group-hover:opacity-100 group-hover:scale-110 transition-transform duration-[2s] ease-out" />
              </transition-group>
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900/90 via-transparent to-transparent z-10"></div>
            </div>
            
            <div class="absolute bottom-6 left-1/2 -translate-x-1/2 z-20 flex gap-2">
              <span v-for="(img, index) in documentations" :key="index" :class="['w-2 h-2 rounded-full transition-all duration-300', currentDocIndex === index ? 'bg-cyan-400 w-6' : 'bg-slate-400/50']"></span>
            </div>

            <div class="absolute -bottom-10 -left-10 bg-white/95 dark:bg-slate-900/95 backdrop-blur-xl p-6 rounded-2xl border border-slate-200 dark:border-slate-700 shadow-2xl flex items-center gap-5 z-20 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500 delay-100">
              <div class="w-16 h-16 rounded-full bg-cyan-100 dark:bg-cyan-500/20 border border-cyan-200 dark:border-cyan-500/30 flex items-center justify-center text-cyan-600 dark:text-cyan-400">
                <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
              </div>
              <div>
                <div class="text-slate-900 dark:text-white font-bold text-xl tracking-wide">Dokumentasi</div>
                <div class="text-cyan-600 dark:text-cyan-400 text-sm font-bold tracking-[0.2em] uppercase mt-1">Live Update</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="max-w-7xl mx-auto px-6 py-24 fade-up delay-100 scroll-mt-20">
        
        <div class="flex items-center justify-center gap-4 mb-16">
          <div class="h-px w-24 bg-gradient-to-r from-transparent to-cyan-500"></div>
          <h2 class="text-sm font-bold text-cyan-600 dark:text-cyan-500 tracking-[0.3em] uppercase transition-colors duration-500">System Information</h2>
          <div class="h-px w-24 bg-gradient-to-l from-transparent to-cyan-500"></div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-16 items-start">
          
          <div class="lg:col-span-4 flex justify-center perspective-1000">
            <div :class="[
              'relative w-72 h-[400px] cursor-pointer preserve-3d transition-transform duration-1000 ease-in-out group',
              isCardFlipped ? 'rotate-y-180' : ''
            ]" @click="isCardFlipped = !isCardFlipped">
              
              <div class="absolute inset-0 backface-hidden rounded-3xl border border-slate-200 dark:border-slate-700 shadow-2xl overflow-hidden bg-white dark:bg-slate-900">
                 <div class="absolute inset-0 bg-gradient-to-b from-cyan-500 to-blue-600 opacity-0 group-hover:opacity-20 transition-opacity duration-500 z-0"></div>
                 
                 <img src="/profilsaya.jpeg" 
                      alt="Reza Saputro" 
                      class="w-full h-full object-cover relative z-10 grayscale hover:grayscale-0 transition-all duration-700 ease-out" />
                 
                 <div class="absolute bottom-0 left-0 w-full p-6 bg-gradient-to-t from-slate-950 via-slate-900/80 to-transparent z-20 text-center">
                   <p class="text-white font-bold text-xl tracking-wide mb-1">Ketuk untuk Identitas</p>
                   <p class="text-cyan-400 text-xs tracking-widest uppercase animate-pulse">>>> Accessing Data <<<</p>
                 </div>
              </div>

              <div class="absolute inset-0 backface-hidden rotate-y-180 rounded-3xl border border-cyan-500/50 shadow-[0_0_30px_rgba(6,182,212,0.3)] bg-white dark:bg-slate-900 p-8 flex flex-col justify-center text-center">
                 <div class="w-16 h-16 mx-auto bg-cyan-100 dark:bg-cyan-900/50 rounded-full flex items-center justify-center text-cyan-600 dark:text-cyan-400 mb-6 border border-cyan-300 dark:border-cyan-500/50">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path></svg>
                 </div>
                 <h4 class="text-2xl font-bold text-slate-900 dark:text-white mb-2 font-keren">Reza Saputro Dwi Prastyo Widodo.</h4>
                 <div class="h-px w-12 bg-cyan-500 mx-auto mb-6"></div>
                 <p class="text-slate-600 dark:text-slate-400 text-sm leading-relaxed text-justify font-medium">
                   Saya mendedikasikan diri pada ekosistem Windows dan optimalisasi perangkat keras. Spesialisasi saya mencakup pengadaan Laptop PTP terbaik, instalasi sistem murni, peningkatan kapasitas komponen, hingga <i>tuning</i> performa PC pada level <i>bare-metal</i> yang presisi.
                 </p>
              </div>

            </div>
          </div>

          <div class="lg:col-span-8">
              <div class="text-left mb-10 text-center md:text-left">
                <h3 class="text-5xl md:text-6xl font-bold text-slate-900 dark:text-white tracking-tighter transition-colors duration-500">Domain <span class="text-cyan-600 dark:text-cyan-500 font-light">&</span> Keahlian</h3>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-8" id="skills">
                <div class="bg-white/60 dark:bg-slate-900/40 backdrop-blur-md border border-slate-200/50 dark:border-slate-800/50 rounded-3xl p-8 hover:border-cyan-500/50 transition-colors shadow-xl dark:shadow-none relative overflow-hidden group">
                   <div class="absolute top-0 right-0 w-32 h-32 bg-blue-500/10 rounded-full blur-2xl group-hover:bg-blue-500/20 transition-colors"></div>
                   <div class="w-14 h-14 bg-blue-50 dark:bg-blue-900/30 rounded-2xl flex items-center justify-center text-blue-600 dark:text-blue-400 mb-6 border border-blue-200 dark:border-blue-500/30 shadow-inner">
                     <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 17V7m0 10a2 2 0 01-2 2H5a2 2 0 01-2-2V7a2 2 0 012-2h2a2 2 0 012 2m0 10a2 2 0 002 2h2a2 2 0 002-2M9 7a2 2 0 012-2h2a2 2 0 012 2m0 10V7m0 10a2 2 0 002 2h2a2 2 0 002-2V7a2 2 0 00-2-2h-2a2 2 0 00-2 2"></path></svg>
                   </div>
                   <h4 class="text-2xl font-bold text-slate-900 dark:text-white mb-5 tracking-tight font-keren">Windows Architect</h4>
                   <ul class="text-slate-600 dark:text-slate-400 text-base space-y-4 font-semibold">
                     <li class="flex items-center gap-4"><span class="text-cyan-500 text-lg">✦</span> Clean Install Murni</li>
                     <li class="flex items-center gap-4"><span class="text-cyan-500 text-lg">✦</span> Resolusi BSOD & Error</li>
                     <li class="flex items-center gap-4"><span class="text-cyan-500 text-lg">✦</span> Tuning Registry Lanjutan</li>
                     <li class="flex items-center gap-4"><span class="text-cyan-500 text-lg">✦</span> Instalasi Paket Produktivitas</li>
                   </ul>
                </div>

                <div class="bg-white/60 dark:bg-slate-900/40 backdrop-blur-md border border-slate-200/50 dark:border-slate-800/50 rounded-3xl p-8 hover:border-cyan-500/50 transition-colors shadow-xl dark:shadow-none relative overflow-hidden group">
                   <div class="absolute top-0 right-0 w-32 h-32 bg-cyan-500/10 rounded-full blur-2xl group-hover:bg-cyan-500/20 transition-colors"></div>
                   <div class="w-14 h-14 bg-cyan-50 dark:bg-cyan-900/30 rounded-2xl flex items-center justify-center text-cyan-600 dark:text-cyan-400 mb-6 border border-cyan-200 dark:border-cyan-500/30 shadow-inner">
                     <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
                   </div>
                   <h4 class="text-2xl font-bold text-slate-900 dark:text-white mb-5 tracking-tight font-keren">Hardware Consultant</h4>
                   <ul class="text-slate-600 dark:text-slate-400 text-base space-y-4 font-semibold">
                     <li class="flex items-center gap-4 text-cyan-700 dark:text-cyan-400 font-bold"><span class="text-cyan-500 text-lg">✦</span> Jastip Laptop PTP Terbaik</li>
                     <li class="flex items-center gap-4"><span class="text-cyan-500 text-lg">✦</span> Perakitan Desktop High-End</li>
                     <li class="flex items-center gap-4"><span class="text-cyan-500 text-lg">✦</span> Re-paste Thermal Maksimal</li>
                     <li class="flex items-center gap-4"><span class="text-cyan-500 text-lg">✦</span> Manajemen Kabel & Upgrade</li>
                   </ul>
                </div>
              </div>
          </div>

        </div>
      </section>

      <section id="projects" class="max-w-7xl mx-auto px-6 py-24 fade-up scroll-mt-20">
        <div class="text-center mb-20">
          <div class="flex items-center justify-center gap-4 mb-4">
            <div class="h-px w-12 bg-gradient-to-r from-transparent to-cyan-500"></div>
            <h2 class="text-sm font-bold text-cyan-600 dark:text-cyan-500 tracking-[0.3em] uppercase">Showcase</h2>
            <div class="h-px w-12 bg-gradient-to-l from-transparent to-cyan-500"></div>
          </div>
          <h3 class="text-5xl md:text-6xl font-bold text-slate-900 dark:text-white tracking-tighter">Proyek <span class="text-cyan-600 dark:text-cyan-500 font-light">&</span> Layanan</h3>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
          <div v-for="project in projects" :key="project.id" class="bg-white/80 dark:bg-slate-900/60 backdrop-blur-lg border border-slate-200 dark:border-slate-800 rounded-[2rem] overflow-hidden group hover:border-cyan-500 dark:hover:border-cyan-500 transition-all duration-500 shadow-xl dark:shadow-none hover:-translate-y-2 cursor-default flex flex-col">
            <div class="h-56 relative overflow-hidden flex-shrink-0">
              <img :src="project.image" :alt="project.title" class="w-full h-full object-cover opacity-90 dark:opacity-70 group-hover:opacity-100 group-hover:scale-110 transition-transform duration-[1.5s] ease-out" />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900/90 via-slate-900/20 to-transparent"></div>
              <div class="absolute top-5 left-5 bg-white/90 dark:bg-cyan-950/80 border border-slate-200 dark:border-cyan-500/50 text-slate-900 dark:text-cyan-300 text-xs font-bold px-4 py-1.5 rounded-full backdrop-blur-md shadow-lg tracking-wider uppercase">
                {{ project.category }}
              </div>
            </div>
            <div class="p-8 flex flex-col flex-grow">
              <h4 class="text-2xl font-bold text-slate-900 dark:text-white mb-4 leading-snug">{{ project.title }}</h4>
              <p class="text-base text-slate-600 dark:text-slate-400 mb-8 text-justify leading-relaxed font-medium flex-grow">
                {{ project.desc }}
              </p>
              <div class="flex flex-wrap gap-2.5 mt-auto">
                <span v-for="tool in project.tools" :key="tool" class="text-xs font-bold tracking-wide uppercase bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 px-3 py-1.5 rounded-lg border border-slate-200 dark:border-slate-700">
                  {{ tool }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-6 py-24 pb-32 fade-up scroll-mt-20">
        <div class="bg-white/80 dark:bg-slate-900/60 backdrop-blur-xl border border-slate-200 dark:border-slate-800 rounded-[3rem] p-10 md:p-20 flex flex-col md:flex-row gap-16 items-center shadow-2xl dark:shadow-none overflow-hidden relative">
          
          <div class="absolute top-0 right-0 w-64 h-64 bg-cyan-500/10 dark:bg-cyan-500/5 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2 pointer-events-none"></div>
          
          <div class="w-full md:w-1/2 z-10">
            <div class="flex items-center gap-4 mb-4">
              <div class="h-px w-12 bg-cyan-500"></div>
              <h2 class="text-sm font-bold text-cyan-600 dark:text-cyan-500 tracking-[0.3em] uppercase">Initiate Connection</h2>
            </div>
            <h3 class="text-5xl md:text-6xl font-bold text-slate-900 dark:text-white tracking-tighter mb-8 leading-tight">Konsultasi <br/><span class="text-cyan-600 dark:text-cyan-500 font-light">Setup & Upgrade</span></h3>
            <p class="text-slate-600 dark:text-slate-400 mb-10 text-xl leading-relaxed font-medium text-justify pr-0 md:pr-10">
              Apakah Anda bingung memilih spesifikasi laptop yang tepat? Berencana merakit PC impian? Atau perangkat kesayangan Anda mulai melambat? Silakan isi formulir di samping untuk terhubung langsung dengan saya secara privat.
            </p>
            <div class="space-y-6 font-semibold text-lg">
              <div class="flex items-center gap-5 text-slate-700 dark:text-slate-300">
                <div class="w-12 h-12 bg-slate-100 dark:bg-slate-800 rounded-full flex items-center justify-center text-cyan-600 dark:text-cyan-400 shadow-inner">📍</div>
                Bengkalis, Riau
              </div>
              <div class="flex items-center gap-5 text-slate-700 dark:text-slate-300">
                <div class="w-12 h-12 bg-slate-100 dark:bg-slate-800 rounded-full flex items-center justify-center text-cyan-600 dark:text-cyan-400 shadow-inner">📱</div>
                WhatsApp: +62 813-5967-5672
              </div>
            </div>
          </div>

          <div class="w-full md:w-1/2 bg-white dark:bg-slate-950 p-10 rounded-[2rem] border border-slate-200 dark:border-slate-800 relative shadow-2xl z-10">
            <div class="absolute top-0 left-0 w-full h-1.5 bg-gradient-to-r from-cyan-400 via-blue-500 to-indigo-600 rounded-t-[2rem]"></div>
            <form class="space-y-6 mt-2" @submit.prevent="sendToWhatsApp">
              <div>
                <label class="block text-sm font-bold text-slate-500 dark:text-slate-400 uppercase tracking-[0.15em] mb-3">Nama Lengkap</label>
                <input v-model="clientName" type="text" required class="w-full bg-slate-50 dark:bg-slate-900/50 border border-slate-200 dark:border-slate-700 rounded-xl px-5 py-4 text-slate-900 dark:text-white focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500 transition-all font-medium text-lg" placeholder="Masukkan nama Anda...">
              </div>
              <div>
                <label class="block text-sm font-bold text-slate-500 dark:text-slate-400 uppercase tracking-[0.15em] mb-3">Rincian Kebutuhan</label>
                <textarea v-model="clientNeed" rows="5" required class="w-full bg-slate-50 dark:bg-slate-900/50 border border-slate-200 dark:border-slate-700 rounded-xl px-5 py-4 text-slate-900 dark:text-white focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500 transition-all font-medium text-lg resize-none" placeholder="Deskripsikan kendala atau rencana rakit/beli laptop Anda..."></textarea>
              </div>
              <button type="submit" class="w-full bg-slate-900 dark:bg-cyan-600 hover:bg-slate-800 dark:hover:bg-cyan-500 text-white font-bold tracking-widest uppercase py-4 rounded-xl transition-all shadow-xl hover:shadow-2xl hover:-translate-y-1 mt-6 flex justify-center items-center gap-3 text-sm">
                Kirim Pesan via WhatsApp
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>
              </button>
            </form>
          </div>
        </div>
      </section>

      <footer class="border-t border-slate-200/60 dark:border-slate-800/60 py-10 text-center text-slate-500 dark:text-slate-500 text-sm font-medium tracking-wide">
        <p>© 2026 Reza Saputro D. P. W.</p>
        <p class="mt-2 text-slate-400 dark:text-slate-600">Architecting Performance, Assuring Stability.</p>
      </footer>

    </div>
    
    <button @click="directWhatsApp" class="fixed bottom-10 right-10 bg-[#25D366] hover:bg-[#128C7E] text-white p-4 rounded-full shadow-[0_10px_30px_rgba(37,211,102,0.4)] hover:scale-110 transition-transform duration-300 z-[60] flex items-center justify-center">
      <svg class="w-9 h-9" fill="currentColor" viewBox="0 0 24 24"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448l-6.305 1.654zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.5-.669-.51l-.57-.01c-.198 0-.52.074-.792.347-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.876 1.213 3.074.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/></svg>
    </button>

  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400&display=swap');

/* Font Global */
.font-keren, h1, h2, h3, h4, p, span, a, button, input, textarea, div {
  font-family: 'Playfair Display', serif;
}

html {
  scroll-behavior: smooth;
  scrollbar-width: thin;
  scrollbar-color: #06b6d4 #0f172a;
}

/* Transisi Fade untuk Slider Dokumentasi */
.fade-enter-active, .fade-leave-active {
  transition: opacity 1s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Animasi Fade Up Elements */
.fade-up {
  animation: fadeUp 1.2s cubic-bezier(0.16, 1, 0.3, 1) forwards;
  opacity: 0;
  transform: translateY(50px);
}
.delay-100 { animation-delay: 0.15s; }
.delay-200 { animation-delay: 0.3s; }
@keyframes fadeUp {
  to { opacity: 1; transform: translateY(0); }
}

/* Cahaya Latar */
@keyframes pulse-slow {
  0%, 100% { opacity: 0.6; transform: scale(1); }
  50% { opacity: 1; transform: scale(1.05); }
}
.animate-pulse-slow { animation: pulse-slow 8s ease-in-out infinite; }

/* --- CSS UNTUK KARTU 3D SPIN (FLIP CARD) --- */
.perspective-1000 {
  perspective: 1000px;
}
.preserve-3d {
  transform-style: preserve-3d;
}
.backface-hidden {
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}
.rotate-y-180 {
  transform: rotateY(180deg);
}

/* --- CSS PARTIKEL MENGAMBANG --- */
.particles-container {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%; overflow: hidden; z-index: 1;
}
.particle {
  position: absolute; border-radius: 50%; background: rgba(6, 182, 212, 0.4); animation: float-up infinite linear;
}
.dark .particle { background: rgba(6, 182, 212, 0.2); }

.particle:nth-child(1) { width: 4px; height: 4px; left: 10%; bottom: -10px; animation-duration: 15s; animation-delay: 0s; }
.particle:nth-child(2) { width: 6px; height: 6px; left: 25%; bottom: -10px; animation-duration: 25s; animation-delay: 2s; }
.particle:nth-child(3) { width: 3px; height: 3px; left: 40%; bottom: -10px; animation-duration: 20s; animation-delay: 4s; }
.particle:nth-child(4) { width: 8px; height: 8px; left: 55%; bottom: -10px; animation-duration: 30s; animation-delay: 1s; }
.particle:nth-child(5) { width: 5px; height: 5px; left: 70%; bottom: -10px; animation-duration: 22s; animation-delay: 6s; }
.particle:nth-child(6) { width: 7px; height: 7px; left: 85%; bottom: -10px; animation-duration: 28s; animation-delay: 3s; }
.particle:nth-child(7) { width: 4px; height: 4px; left: 15%; bottom: -10px; animation-duration: 18s; animation-delay: 8s; }
.particle:nth-child(8) { width: 6px; height: 6px; left: 35%; bottom: -10px; animation-duration: 26s; animation-delay: 5s; }
.particle:nth-child(9) { width: 3px; height: 3px; left: 65%; bottom: -10px; animation-duration: 19s; animation-delay: 7s; }
.particle:nth-child(10) { width: 5px; height: 5px; left: 90%; bottom: -10px; animation-duration: 24s; animation-delay: 9s; }

@keyframes float-up {
  0% { transform: translateY(0) rotate(0deg); opacity: 0; }
  20% { opacity: 1; }
  80% { opacity: 1; }
  100% { transform: translateY(-100vh) rotate(360deg); opacity: 0; }
}
</style>