<template>
  <div 
    class="fixed inset-0 z-[100] bg-[#050505] flex flex-col items-center justify-center transition-transform duration-1000 ease-in-out touch-none"
    :class="{ '-translate-y-full': !showCover }"
    @touchstart="handleTouchStart"
    @touchend="handleTouchEnd"
  >
    <!-- Background Music -->
    <audio ref="bgMusic" src="/assets/audio/m2.mp3" loop></audio>

    <!-- Ambient Background -->
    <img src="/assets/images/f1.png" class="absolute inset-0 w-full h-full object-cover opacity-40 blur-[20px] scale-110 pointer-events-none" />
    <div class="absolute inset-0 bg-gradient-to-t from-black via-black/80 to-black/40 pointer-events-none"></div>
    
    <!-- Content -->
    <div class="relative z-10 text-center text-white flex flex-col items-center px-4">
      <Icon name="mdi:bank" class="text-6xl mb-6 text-white/90 drop-shadow-md" />
      <h1 class="text-4xl md:text-6xl font-serif mb-4 tracking-wide drop-shadow-md">Picts Museum</h1>
      <p class="text-[0.7rem] md:text-sm tracking-[0.3em] uppercase text-gray-300 mb-12 drop-shadow-sm">Exclusive Collection 2026</p>
      
      <button 
        @click="closeCover"
        class="px-8 py-3 bg-white/10 hover:bg-white hover:text-black border border-white/20 backdrop-blur-md transition-all duration-300 rounded-full uppercase tracking-widest text-[0.65rem] font-semibold flex items-center gap-3"
      >
        Masuk ke Galeri <Icon name="ph:arrow-right" class="text-lg" />
      </button>
    </div>

    <!-- Scroll / Swipe Indicator -->
    <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 flex flex-col items-center animate-bounce opacity-70 cursor-pointer" @click="closeCover">
      <Icon name="ph:arrows-up-line" class="text-2xl mb-2" />
      <span class="text-[0.55rem] tracking-[0.2em] uppercase">Geser Ke Atas</span>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const showCover = ref(true)
const bgMusic = ref(null)
let touchStartY = 0

const closeCover = () => {
  if (!showCover.value) return
  showCover.value = false
  document.body.style.overflow = 'auto'
  
  // Play music when cover is opened
  if (bgMusic.value) {
    bgMusic.value.play().catch((err) => {
      console.warn("Autoplay prevented by browser. User must interact with the page first.", err)
    })
  }
}

const startMusic = () => {
  if (bgMusic.value) {
    bgMusic.value.play().catch(() => {})
    // Remove listeners once music starts
    window.removeEventListener('click', startMusic)
    window.removeEventListener('touchstart', startMusic)
  }
}

const handleTouchStart = (e) => {
  touchStartY = e.touches[0].clientY
  startMusic()
}

const handleTouchEnd = (e) => {
  const touchEndY = e.changedTouches[0].clientY
  if (touchStartY - touchEndY > 50) {
    closeCover()
  }
}

onMounted(() => {
  document.body.style.overflow = 'hidden'
  
  // Listen for any interaction to start music early if possible
  window.addEventListener('click', startMusic)
  window.addEventListener('touchstart', startMusic)
  
  // Auto slide up after 8 seconds (longer for user to interact)
  setTimeout(() => {
    closeCover()
  }, 8000)
  
  window.addEventListener('wheel', (e) => {
    if (showCover.value && e.deltaY > 0) {
      startMusic()
      closeCover()
    }
  }, { passive: true })
})
</script>
