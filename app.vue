<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-brand-accent selection:text-white">
    <!-- Overlay Sampul/Cover -->
    <CoverScreen />

    <!-- Hero / Header Section -->
    <AppHeader />

    <!-- Main Content: Gallery Section -->
    <GallerySection />

    <!-- Footer -->
    <AppFooter />
  </div>
</template>

<script setup>
// In Nuxt 3 components in the ~/components directory are automatically imported
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&family=Inter:wght@300;400;500;600;700&display=swap');

body {
  font-family: 'Inter', sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom scrollbar styling */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8f9fa; 
}
::-webkit-scrollbar-thumb {
  background: #d1d5db; 
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #9ca3af; 
}

/* Hide scrollbar for overflow-x but keep functionality */
.no-scrollbar::-webkit-scrollbar {
  height: 0px;
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
