<template>
  <main class="max-w-[1400px] mx-auto px-5 md:px-10 py-12 md:py-24">
    <!-- Title & Filters -->
    <div class="flex flex-col lg:flex-row justify-between items-start lg:items-end mb-8 md:mb-12">
      <div class="flex flex-col">
        <div class="flex items-center gap-2 mb-2 text-gray-400">
          <div class="w-4 md:w-6 h-[1.5px] bg-gray-300"></div>
          <span class="text-[0.55rem] md:text-[0.65rem] uppercase tracking-widest font-medium">At Our Grand Floors</span>
        </div>
        <h2 class="text-3xl md:text-[2.5rem] font-serif tracking-tight">From Our Gallery</h2>
      </div>
      
      <div class="w-full lg:w-auto overflow-x-auto no-scrollbar mt-6 lg:mt-0">
        <ul class="flex flex-nowrap lg:flex-wrap gap-5 md:gap-6 text-[0.7rem] md:text-[0.75rem] font-medium tracking-wide text-gray-400 capitalize lg:pb-2 w-max">
          <li class="text-black border-b-[2px] border-black pb-1 cursor-pointer">All</li>
          <li class="hover:text-black transition-colors cursor-pointer pb-1">Ancient Statue</li>
          <li class="hover:text-black transition-colors cursor-pointer pb-1">Modern Art</li>
          <li class="hover:text-black transition-colors cursor-pointer pb-1">Others</li>
          <li class="hover:text-black transition-colors cursor-pointer pb-1 pr-4 lg:pr-0">Vintage Art</li>
        </ul>
      </div>
    </div>

    <!-- Masonry Grid Layout -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6">
      
      <!-- Column 1 -->
      <div class="flex flex-col gap-4 md:gap-6">
        <!-- Dinosaur skeleton -->
        <div class="w-full aspect-[4/5] bg-gray-100 overflow-hidden group cursor-pointer relative">
          <img src="/assets/images/f2.jpeg" alt="Dinosaur Skeleton" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
          <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </div>
        <!-- Colosseum -->
        <div class="w-full h-[240px] md:h-[380px] bg-gray-100 overflow-hidden group cursor-pointer relative">
          <img src="/assets/images/f6.jpeg" alt="Colosseum" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
          <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </div>
        <!-- Hall/Stairs -->
        <div class="w-full h-[200px] md:h-[320px] bg-gray-100 overflow-hidden group cursor-pointer relative">
          <img src="/assets/images/f7.jpeg" alt="Museum Hall" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
          <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </div>
      </div>

      <!-- Column 2 -->
      <div class="flex flex-col gap-4 md:gap-6">
        <!-- Elephant block -->
        <div class="w-full flex flex-col group cursor-pointer">
          <div class="w-full h-[320px] md:h-[540px] bg-gray-100 overflow-hidden relative">
            <img src="/assets/images/f3.jpeg" alt="Elephant Exhibit" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
            <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
          </div>
          <!-- Caption box -->
          <div class="p-6 md:p-8 pb-6 md:pb-8 text-center border-b-[4px] border-gray-100 group-hover:border-black transition-colors duration-300 bg-white drop-shadow-sm min-h-[120px] md:min-h-[140px] flex flex-col justify-center items-center -mt-2">
             <Icon name="ph:link-simple" class="text-gray-400 text-lg mb-2 md:mb-3 rotate-45 transform" />
             <h3 class="font-serif text-[1rem] md:text-[1.1rem] text-brand-dark px-2 leading-snug">Original Picture. ramadhan 2026</h3>
          </div>
        </div>
        <!-- Entrance (Video) -->
        <div class="w-full h-[250px] md:h-[400px] bg-gray-100 overflow-hidden group cursor-pointer relative">
          <video 
            src="assets/video/v1.mp4" 
            autoplay loop muted playsinline 
            class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
          ></video>
          <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </div>
      </div>

      <!-- Columns 3 & 4 (Span 2) -->
      <div class="flex flex-col gap-4 md:gap-6 md:col-span-2">
        <!-- Top wide: Big Ben -->
        <div class="w-full h-[200px] md:h-[280px] bg-gray-100 overflow-hidden group cursor-pointer relative">
           <img src="/assets/images/f4.jpeg" alt="Big Ben" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
           <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </div>
        
        <!-- Middle row: two col -->
        <div class="flex flex-col sm:flex-row gap-4 md:gap-6">
          <!-- Statue -->
          <div class="w-full sm:w-1/2 h-[260px] md:h-[460px] bg-gray-100 overflow-hidden group cursor-pointer relative">
             <video 
            src="assets/video/WhatsApp Video 2026-04-17 at 12.28.58 PM.mp4" 
            autoplay loop muted playsinline 
            class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
          ></video>
            <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
          </div>
          <!-- Street -->
          <div class="w-full sm:w-1/2 h-[260px] md:h-[460px] bg-gray-100 overflow-hidden group cursor-pointer relative">
            <img src="assets/images/f2.jpeg" alt="City Street" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
            <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
          </div>
        </div>

        <!-- Bottom wide: Modern Hall / People -->
        <div class="w-full h-[200px] md:h-[310px] bg-gray-100 overflow-hidden group cursor-pointer relative">
          <img src="assets/images/f8.jpeg" alt="People walking" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
          <div class="absolute inset-0 bg-black/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </div>
      </div>

    </div>
  </main>
</template>
