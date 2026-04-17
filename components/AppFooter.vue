<template>
  <footer class="bg-brand-light text-brand-dark pt-12 md:pt-20 pb-8 mt-8 md:mt-12">
    <div class="max-w-[1400px] mx-auto px-5 md:px-10">
      <!-- Footer Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 lg:gap-8 mb-12 md:mb-16">
        
        <!-- Col 1: Brand Info -->
        <div>
          <div class="flex items-center gap-2 mb-6">
            <Icon name="mdi:bank" class="text-3xl" />
            <span class="text-xl font-bold tracking-widest uppercase">Picts</span>
          </div>
          <p class="text-[0.7rem] text-gray-500 leading-relaxed mb-6 pe-4">
            just our photos❤️
          </p>
          <div class="flex gap-4 text-gray-400 text-lg">
            <a href="#" class="hover:text-black transition-colors"><Icon name="uil:facebook-f" /></a>
            <a href="#" class="hover:text-black transition-colors"><Icon name="uil:twitter" /></a>
            <a href="#" class="hover:text-black transition-colors"><Icon name="uil:google" /></a>
            <a href="#" class="hover:text-black transition-colors"><Icon name="uil:dribbble" /></a>
            <a href="#" class="hover:text-black transition-colors"><Icon name="uil:pinterest-p" /></a>
          </div>
        </div>

        <!-- Col 2: Quick Links -->
        <div class="lg:pl-8">
          <h4 class="font-serif text-[1.1rem] mb-6 tracking-wide">Quick Link</h4>
          <ul class="flex flex-col gap-3 text-[0.75rem] font-medium text-gray-500">
            <li><a href="#" class="hover:text-black transition-colors">About</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Event</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Gallery</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Pages</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Blog</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Contact</a></li>
          </ul>
        </div>

        <!-- Col 3: Contact Us -->
        <div>
          <h4 class="font-serif text-[1.1rem] mb-6 tracking-wide">Contact Us</h4>
          <ul class="flex flex-col gap-5 text-[0.75rem] text-gray-500">
            <li class="flex items-start gap-4">
              <Icon name="ph:map-pin" class="text-lg text-brand-accent mt-0.5" />
              <span class="leading-relaxed">contact not available</span>
            </li>
          </ul>
        </div>

        <!-- Col 4: User Satisfaction Rating -->
        <div>
          <h4 class="font-serif text-[1.1rem] mb-6 tracking-wide">your experience?</h4>
          <div class="flex items-center justify-between lg:justify-start gap-2 md:gap-4 mt-2">
            <button class="flex flex-col items-center gap-2 group cursor-pointer">
              <div class="w-12 h-12 rounded-full bg-white border border-gray-200 shadow-sm flex items-center justify-center text-2xl group-hover:bg-red-50 group-hover:border-red-200 group-hover:scale-110 group-hover:-translate-y-1 transition-all duration-300">
                😞
              </div>
              <span class="text-[0.6rem] text-gray-400 font-medium group-hover:text-red-500 transition-colors uppercase tracking-wider text-center">Not<br>Happy</span>
            </button>
            
            <button class="flex flex-col items-center gap-2 group cursor-pointer">
              <div class="w-12 h-12 rounded-full bg-white border border-gray-200 shadow-sm flex items-center justify-center text-2xl group-hover:bg-yellow-50 group-hover:border-yellow-200 group-hover:scale-110 group-hover:-translate-y-1 transition-all duration-300">
                😊
              </div>
              <span class="text-[0.6rem] text-gray-400 font-medium group-hover:text-yellow-500 transition-colors uppercase tracking-wider text-center">Happy<br>&nbsp;</span>
            </button>
            
            <button class="flex flex-col items-center gap-2 group cursor-pointer">
              <div class="w-12 h-12 rounded-full bg-white border border-gray-200 shadow-sm flex items-center justify-center text-2xl group-hover:bg-green-50 group-hover:border-green-200 group-hover:scale-110 group-hover:-translate-y-1 transition-all duration-300">
                😍
              </div>
              <span class="text-[0.6rem] text-gray-400 font-medium group-hover:text-green-500 transition-colors uppercase tracking-wider text-center">Very<br>Happy</span>
            </button>
          </div>
        </div>
        
      </div>

      <!-- Footer Bottom -->
      <div class="border-t border-gray-200 pt-6 mt-10 text-center text-[0.7rem] text-gray-500 font-medium">
        © Copyright 2026 
        <a href="https://www.instagram.com/dimasadhyaksa_"><b>DYMZ</b></a>
        . All Rights Reserved
      </div>
    </div>
  </footer>
</template>
