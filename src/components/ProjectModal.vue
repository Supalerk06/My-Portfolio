<script setup>
import { watch, onMounted, onUnmounted } from 'vue';

const props = defineProps({
  isOpen: {
    type: Boolean,
    required: true
  },
  project: {
    type: Object,
    default: null
  }
});

const emit = defineEmits(['close']);

const closeModal = () => {
  emit('close');
};

const handleKeydown = (e) => {
  if (e.key === 'Escape' && props.isOpen) {
    closeModal();
  }
};

onMounted(() => {
  document.addEventListener('keydown', handleKeydown);
});

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydown);
});

watch(() => props.isOpen, (newVal) => {
  if (newVal) {
    document.body.style.overflow = 'hidden';
  } else {
    document.body.style.overflow = '';
  }
});
</script>


<template>
  <transition
    enter-active-class="transition duration-300 ease-out"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition duration-200 ease-in"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <div v-if="isOpen" class="fixed inset-0 z-[100] flex items-center justify-center p-4 sm:p-6">
    
      <div 
        class="cursor-pointer absolute inset-0 bg-theme-light-bg/80 dark:bg-theme-dark-bg/80 backdrop-blur-sm transition-opacity"
        @click="closeModal"
      ></div>

    
      <transition
        enter-active-class="transition duration-300 ease-out delay-100"
        enter-from-class="opacity-0 translate-y-8 sm:translate-y-0 sm:scale-95"
        enter-to-class="opacity-100 translate-y-0 sm:scale-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="opacity-100 translate-y-0 sm:scale-100"
        leave-to-class="opacity-0 translate-y-8 sm:translate-y-0 sm:scale-95"
      >
        <div 
          v-if="isOpen"
          class="relative w-full max-w-2xl max-h-[90vh] sm:max-h-[85vh] bg-theme-light-surface dark:bg-theme-dark-surface rounded-2xl shadow-2xl border border-theme-light-muted/20 dark:border-theme-dark-muted/20 overflow-hidden flex flex-col animate-fadeIn"
          role="dialog" 
          aria-modal="true"
        >
        
        
          <button 
            @click="closeModal"
            class="cursor-pointer absolute top-4 right-4 p-2 rounded-full bg-theme-light-surface/80 dark:bg-theme-dark-surface/80 hover:bg-theme-light-muted/20 dark:hover:bg-theme-dark-muted/20 text-theme-light-muted dark:text-theme-dark-muted hover:text-theme-light-text dark:hover:text-theme-dark-text transition-colors focus:outline-none focus:ring-2 focus:ring-theme-primary z-20 shadow-sm border border-theme-light-muted/10 dark:border-theme-dark-muted/10"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
          </button>

        
          <div class="overflow-y-auto flex-1 custom-scrollbar">
          
            <div class="w-full h-48 sm:h-64 relative bg-theme-light-muted/10 dark:bg-theme-dark-muted/10 overflow-hidden">
              <img 
                v-if="project?.image" 
                :src="project.image" 
                :alt="project.title" 
                class="w-full h-full object-cover"
              />
              <div v-else class="w-full h-full flex items-center justify-center text-theme-light-muted dark:text-theme-dark-muted bg-gradient-to-tr from-theme-light-surface to-theme-light-bg dark:from-theme-dark-surface dark:to-theme-dark-bg">
                <svg class="w-12 h-12 opacity-30 animate-pulse" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 15.75l5.159-5.159a2.25 2.25 0 013.182 0l5.159 5.159m-1.5-1.5l1.409-1.409a2.25 2.25 0 013.182 0l2.909 2.909m-18 3.75h16.5a1.5 1.5 0 001.5-1.5V6a1.5 1.5 0 00-1.5-1.5H3.75A1.5 1.5 0 002.25 6v12a1.5 1.5 0 001.5 1.5zm10.5-11.25h.008v.008h-.008V8.25zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z" />
                </svg>
              </div>
            </div>

          
            <div class="p-6 sm:p-8 pb-4">
              <h3 class="text-2xl sm:text-3xl font-extrabold text-theme-light-text dark:text-theme-dark-text mb-3">
                {{ project?.title }}
              </h3>
              
            
              <div class="flex flex-wrap gap-2 mb-6">
                <span 
                  v-for="tech in project?.technologies" 
                  :key="tech"
                  class="px-3 py-1 text-xs font-bold rounded-md bg-theme-light-muted/10 dark:bg-theme-dark-muted/10 text-theme-light-text dark:text-theme-dark-text border border-theme-light-muted/15 dark:border-theme-dark-muted/15"
                >
                  {{ tech }}
                </span>
              </div>
              
              <p class="text-theme-light-muted dark:text-theme-dark-muted leading-relaxed text-sm sm:text-base mb-6">
                {{ project?.description }}
              </p>

            
              <div v-if="project?.role" class="mb-6 p-5 rounded-2xl bg-theme-light-bg dark:bg-theme-dark-bg border border-theme-light-muted/10 dark:border-theme-dark-muted/10">
                <h4 class="text-xs font-bold uppercase tracking-wider text-theme-cta dark:text-theme-cta-dark mb-2">My Role & Contribution</h4>
                <p class="text-sm font-extrabold text-theme-light-text dark:text-theme-dark-text mb-1">{{ project.role }}</p>
                <p class="text-sm text-theme-light-muted dark:text-theme-dark-muted leading-relaxed">{{ project.contribution }}</p>
              </div>
            </div>
          </div>

        
          <div class="p-4 sm:px-8 sm:pb-6 sm:pt-4 bg-theme-light-surface/90 dark:bg-theme-dark-surface/90 backdrop-blur-md border-t border-theme-light-muted/10 dark:border-theme-dark-muted/10 flex gap-4 z-10">
            <a 
              v-if="project?.liveUrl && project.liveUrl !== '#'"
              :href="project.liveUrl" 
              target="_blank"
              class="cursor-pointer flex-1 inline-flex justify-center items-center gap-2 px-4 py-2.5 text-sm font-bold text-white bg-theme-cta dark:bg-theme-cta-dark rounded-lg hover:opacity-90 transition-opacity focus:outline-none focus:ring-2 focus:ring-theme-cta dark:focus:ring-theme-cta-dark shadow-md"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 6H5.25A2.25 2.25 0 0 0 3 8.25v10.5A2.25 2.25 0 0 0 5.25 21h10.5A2.25 2.25 0 0 0 18 18.75V10.5m-10.5 6L21 3m0 0h-5.25M21 3v5.25" />
              </svg>
              View Live Demo
            </a>
            <a 
              v-if="project?.githubUrl && project.githubUrl !== '#'"
              :href="project.githubUrl" 
              target="_blank"
              class="cursor-pointer flex-1 inline-flex justify-center items-center gap-2 px-4 py-2.5 text-sm font-bold text-theme-light-text dark:text-theme-dark-text bg-theme-light-bg dark:bg-theme-dark-bg border border-theme-light-muted/20 dark:border-theme-dark-muted/20 rounded-lg hover:bg-theme-light-muted/10 dark:hover:bg-theme-dark-muted/10 transition-colors focus:outline-none focus:ring-2 focus:ring-theme-light-muted dark:focus:ring-theme-dark-muted"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.25 6.75 22.5 12l-5.25 5.25m-10.5 0L1.5 12l5.25-5.25m7.5-3-4.5 16.5" />
              </svg>
              Source Code
            </a>
          </div>

        </div>
      </transition>
    </div>
  </transition>
</template>

<style scoped>
/* Beautiful Tailored Scrollbar styling for modal content scroll */
.custom-scrollbar::-webkit-scrollbar {
  width: 6px;
}
.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}
.custom-scrollbar::-webkit-scrollbar-thumb {
  background: rgba(156, 163, 175, 0.2);
  border-radius: 9999px;
}
.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: rgba(156, 163, 175, 0.35);
}

.dark .custom-scrollbar::-webkit-scrollbar-thumb {
  background: rgba(156, 163, 175, 0.15);
}
.dark .custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: rgba(156, 163, 175, 0.25);
}
</style>