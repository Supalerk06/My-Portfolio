<script setup>
import { ref } from 'vue';

defineProps({
  isDark: {
    type: Boolean,
    required: true
  }
});

defineEmits(['toggle-dark']);

const isMobileMenuOpen = ref(false);
const navItems = [
  { name: 'Home', href: '#home' },
  { name: 'About', href: '#about' },
  { name: 'Skills', href: '#skills' },
  { name: 'Experience', href: '#experience' },
  { name: 'Projects', href: '#projects' },
  { name: 'Contact', href: '#contact' },
];
</script>


<template>
  <nav class="sticky top-0 z-50 w-full backdrop-blur-md bg-theme-light-surface/80 dark:bg-theme-dark-surface/80 border-b border-theme-light-muted/20 dark:border-theme-dark-muted/20 transition-colors duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
      
        <div class="flex-shrink-0 cursor-pointer text-xl font-bold tracking-tight text-theme-light-text dark:text-theme-dark-text">
          Portfolio<span class="text-theme-cta dark:text-theme-cta-dark">.</span>
        </div>
        
      
        <div class="hidden md:flex md:items-center md:space-x-8">
          <a v-for="item in navItems" :key="item.name" :href="item.href" class="cursor-pointer text-sm font-medium text-theme-light-text dark:text-theme-dark-text hover:text-theme-cta dark:hover:text-theme-cta-dark transition-colors duration-200">
            {{ item.name }}
          </a>
          
        
          <button @click="$emit('toggle-dark')" class="cursor-pointer p-2 rounded-full bg-theme-light-muted/10 dark:bg-theme-dark-muted/10 hover:bg-theme-light-muted/20 dark:hover:bg-theme-dark-muted/20 transition-colors focus:outline-none focus:ring-2 focus:ring-theme-primary">
          
            <svg v-if="isDark" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-theme-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
               <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
          
            <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-theme-dark-surface" fill="none" viewBox="0 0 24 24" stroke="currentColor">
               <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
            </svg>
          </button>
        </div>

      
        <div class="flex items-center md:hidden">
          <button @click="$emit('toggle-dark')" class="cursor-pointer p-2 mr-2 rounded-full bg-theme-light-muted/10 dark:bg-theme-dark-muted/10 focus:outline-none">
            <svg v-if="isDark" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-theme-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
               <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
            <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-theme-dark-surface" fill="none" viewBox="0 0 24 24" stroke="currentColor">
               <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
            </svg>
          </button>
          
          <button @click="isMobileMenuOpen = !isMobileMenuOpen" type="button" class="cursor-pointer inline-flex items-center justify-center p-2 rounded-md text-theme-light-text dark:text-theme-dark-text hover:bg-theme-light-muted/10 dark:hover:bg-theme-dark-muted/10 focus:outline-none" aria-controls="mobile-menu" aria-expanded="false">
            <span class="sr-only">Open main menu</span>
            <svg v-if="!isMobileMenuOpen" class="block h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
            <svg v-else class="block h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>
    </div>

  
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="transform -translate-y-4 opacity-0"
      enter-to-class="transform translate-y-0 opacity-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="transform translate-y-0 opacity-100"
      leave-to-class="transform -translate-y-4 opacity-0"
    >
      <div v-show="isMobileMenuOpen" class="md:hidden" id="mobile-menu">
        <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3 bg-theme-light-surface dark:bg-theme-dark-surface shadow-lg">
          <a v-for="item in navItems" :key="item.name" :href="item.href" @click="isMobileMenuOpen = false" class="cursor-pointer block px-3 py-2 rounded-md text-base font-medium text-theme-light-text dark:text-theme-dark-text hover:bg-theme-light-muted/10 dark:hover:bg-theme-dark-muted/10">
            {{ item.name }}
          </a>
        </div>
      </div>
    </transition>
  </nav>
</template>