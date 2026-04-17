<template>
  <header class="relative w-full h-[60vh] min-h-[400px] bg-[#050505] overflow-hidden">
    <!-- Ambient Blurred Backdrop -->
    <div class="absolute inset-0 w-full h-full">
      <img src="/assets/images/f1.png" alt="" class="w-full h-full object-cover blur-[60px] opacity-60 scale-125 saturate-150 transform-gpu" />
    </div>

    <!-- Main Image (No crop) -->
    <img src="/assets/images/f1.png" alt="Museum background" class="absolute inset-0 w-full h-full object-contain z-0" />

    <!-- Gradient Overlay for rich aesthetic and text legibility -->
    <div class="absolute inset-0 bg-gradient-to-b from-black/80 via-black/20 to-black/80 z-0"></div>
    
    <!-- Navbar -->
    <nav class="relative z-10 flex items-center justify-between px-5 md:px-10 py-6 max-w-[1400px] mx-auto text-white">
      <div class="flex items-center gap-2">
        <Icon name="mdi:bank" class="text-3xl" />
        <span class="text-xl font-bold tracking-widest uppercase">Picts</span>
      </div>
      
      <!-- Mobile Menu Placeholder Button -->
      <button class="md:hidden text-2xl hover:text-brand-accent transition-colors">
        <Icon name="ph:list" />
      </button>
      
      <ul class="hidden md:flex items-center gap-8 text-[0.8rem] font-medium tracking-wide">
        <li><a href="#" class="hover:text-brand-accent transition-colors">Home</a></li>
        <li><a href="#" class="hover:text-brand-accent transition-colors">About</a></li>
        <li><a href="#" class="hover:text-brand-accent transition-colors">Event</a></li>
        <li class="flex items-center gap-1 cursor-pointer hover:text-brand-accent transition-colors text-brand-accent">
          Gallery <Icon name="ph:caret-down-fill" class="text-[0.6rem]" />
        </li>
        <li class="flex items-center gap-1 cursor-pointer hover:text-brand-accent transition-colors">
          Pages <Icon name="ph:caret-down-fill" class="text-[0.6rem]" />
        </li>
        <li class="flex items-center gap-1 cursor-pointer hover:text-brand-accent transition-colors">
          Blog <Icon name="ph:caret-down-fill" class="text-[0.6rem]" />
        </li>
        <li><a href="#" class="hover:text-brand-accent transition-colors">Contact</a></li>
        <li class="ml-4 cursor-pointer hover:text-brand-accent transition-colors">
          <Icon name="ph:magnifying-glass" class="text-lg" />
        </li>
      </ul>
    </nav>

    <!-- Hero Content -->
    <div class="relative z-10 flex flex-col items-center justify-center h-[calc(100%-100px)] text-white text-center px-4">
      <h1 class="text-4xl md:text-5xl font-serif mb-3 md:mb-5 mt-10">Gallery Full Width</h1>
      <p class="text-[0.6rem] md:text-[0.7rem] tracking-[0.2em] font-medium uppercase text-white/80">Home / Gallery</p>
    </div>
  </header>
</template>
