<template>
  <!-- Root wrapper for the application -->
  <div class="min-h-screen flex flex-col bg-theme-light-bg dark:bg-theme-dark-bg transition-colors duration-300">
    
    <!-- Subtle Snow/Particle falling effect -->
    <SnowEffect />

    <!-- Sticky Navbar with Dark Mode Toggle Event -->
    <Navbar :is-dark="isDark" @toggle-dark="toggleDark" />

    <!-- Main Content Area -->
    <main class="flex-grow">
      
      <!-- Hero Section: Catchy typography & Entrance Animations -->
      <HeroSection />

      <!-- About Me Section -->
      <AboutSection />

      <!-- Skills Section -->
      <SkillsSection />

      <!-- Experience & Activities Section -->
      <ExperienceSection />

      <!-- Projects Section: Interactive Grid & TransitionGroup Filters -->
      <ProjectsGallery />

      <!-- Contact Section: Lazy Loaded via defineAsyncComponent -->
      <AsyncContactForm />

    </main>

    <!-- Semantic Footer -->
    <Footer />
  </div>
</template>

<script setup>
import { ref, onMounted, defineAsyncComponent } from 'vue';

// Static Imports
import Navbar from './components/Navbar.vue';
import HeroSection from './components/HeroSection.vue';
import AboutSection from './components/AboutSection.vue';
import SkillsSection from './components/SkillsSection.vue';
import ExperienceSection from './components/ExperienceSection.vue';
import ProjectsGallery from './components/ProjectsGallery.vue';
import Footer from './components/Footer.vue';
import SnowEffect from './components/SnowEffect.vue';


// Lazy load the Contact Form for better performance as it's below the fold
const AsyncContactForm = defineAsyncComponent({
  loader: () => import('./components/ContactForm.vue'),
  delay: 200,
  timeout: 3000
});

// --- Dark Mode State Management ---
// Using Tailwind's class-based strategy (.dark class on root element)
const isDark = ref(false);

const updateTheme = (dark) => {
  isDark.value = dark;
  if (dark) {
    document.documentElement.classList.add('dark');
    localStorage.setItem('theme', 'dark');
  } else {
    document.documentElement.classList.remove('dark');
    localStorage.setItem('theme', 'light');
  }
};

const toggleDark = () => {
  updateTheme(!isDark.value);
};

// Initialize theme on mount based on localStorage or system preference
onMounted(() => {
  const savedTheme = localStorage.getItem('theme');
  if (savedTheme) {
    updateTheme(savedTheme === 'dark');
  } else {
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    updateTheme(prefersDark);
  }
});
</script>
