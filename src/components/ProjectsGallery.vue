<script setup>
import { ref, computed } from 'vue';
import ProjectModal from './ProjectModal.vue';

import project1 from "../assets/project/Kinraidee.png"
import project2 from "../assets/project/helloworld.png"
import project5 from "../assets/project/BJ21.png"
// import project2 from "../assets/project/Kinraidee.png"
// import project1 from "../assets/project/Kinraidee.png"
// import project1 from "../assets/project/Kinraidee.png"

const activeCategory = ref('All');
const categories = ['All', 'Vue', 'React', 'Vanilla JS', 'Fullstack'];

const projects = ref([
  {
    id: 1,
    title: 'Kinraidee',
    category: 'Vue',
    description: 'A Vue 3 web app that solves the daily "what to eat" dilemma by offering smart fridge-to-recipe matching, a food randomizer, and a nearby restaurant locator.',
    technologies: ['Vue', 'Tailwind v4' , 'Vite'],
    role: 'Frontend Developer',
    contribution: 'Designed the complete state management architecture with Pinia, created real-time line/bar chart visualization components, and implemented the automated system dark mode toggle.',
    liveUrl: 'https://int-250-g04-spongebob-kinraidee-rec.vercel.app',
    githubUrl: 'https://github.com/Supalerk06/INT250-G04-spongebob-Kinraidee-recovery.git',
    image: project1
  },
  {
    id: 2,
    title: 'SIT Room Booking System',
    category: 'React',
    description: 'A responsive social media application with real-time messaging, post interactions, and infinite scrolling feeds.',
    technologies: ['React', 'Next.js', 'Tailwind', 'Firebase'],
    role: 'UI Designer & Frontend Engineer',
    contribution: 'Crafted the fully responsive infinite scroll feed grid, integrated real-time message notifications using WebSockets, and built customizable user settings page structures.',
    liveUrl: '#',
    githubUrl: '#',
    image: project2
  },
  // {
    // id: 3,
    // title: 'Integrated Project',
    // category: 'Vanilla JS',
    // description: 'ITB-eCoRS is a specialized reservation system designed for IT-Bangmod students to easily browse and secure slots for elective courses.',
    // technologies: ['HTML', 'CSS', 'JavaScript', 'Vite', 'Express'],
    // role: 'Fullstack Developer',
    // contribution: 'This project was developed collaboratively by **Team TT1** using the Agile methodology across 4 Sprints. Every team member actively contributed to the system analysis, feature implementation, and testing phases. Detailed individual tasks and deliverables are documented in our [Sprint Commitments](commitments/).',
    // liveUrl: '#',
    // githubUrl: '#',
    // image: project3
  // },
  // {
  //   id: 4,
  //   title: 'Task Management System',
  //   category: 'Fullstack',
  //   description: 'Full-stack Kanban board with drag-and-drop functionality, secure authentication, and a scalable Node.js backend.',
  //   technologies: ['Vue', 'Node.js', 'Express', 'MongoDB'],
  //   role: 'Full-Stack Developer',
  //   contribution: 'Engineered the Node.js / Express backend routing system, set up MongoDB databases, and designed the drag-and-drop interactive project task boards.',
  //   liveUrl: '#',
  //   githubUrl: '#',
  //   // image: project
  // },
  {
    id: 5,
    title: 'Black-Jack-21 game',
    category: 'Vue',
    description: 'Black Jack 21 is a kid-friendly casual card game designed to train strategic decision-making through a "Hit or Stand" mechanic as players score points to defeat bosses and clear stages.',
    technologies: ['Vue', 'Tailwind v4' , 'Vite'],
    role: 'Frontend Developer',
    contribution: 'Constructed the base HTML structure, learned clean responsive layout techniques using Flexbox, and integrated custom Vue components for contact information submission.',
    liveUrl: 'https://black-jack-21-games-for-fun.vercel.app',
    githubUrl: 'https://github.com/Supalerk06/Black-Jack-21-Games-For-Fun.git',
    image: project5
  },
]);

const filteredProjects = computed(() => {
  if (activeCategory.value === 'All') {
    return projects.value;
  }
  return projects.value.filter(project => project.category === activeCategory.value);
});


const isModalOpen = ref(false);
const selectedProject = ref(null);

const openModal = (project) => {
  selectedProject.value = project;
  isModalOpen.value = true;
};

const closeModal = () => {
  isModalOpen.value = false;

  setTimeout(() => {
    if (!isModalOpen.value) selectedProject.value = null;
  }, 300);
};
</script>

<template>
  <section id="projects" class="py-20 bg-theme-light-surface dark:bg-theme-dark-surface transition-colors duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">


      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-extrabold text-theme-light-text dark:text-theme-dark-text mb-4">
          Featured Projects
        </h2>
        <div class="w-20 h-1 mx-auto bg-theme-cta dark:bg-theme-cta-dark rounded-full mb-8"></div>


        <div class="flex flex-wrap justify-center gap-2 sm:gap-4">
          <button v-for="category in categories" :key="category" @click="activeCategory = category" :class="[
            'cursor-pointer px-5 py-2 rounded-full text-sm font-semibold transition-all duration-300 focus:outline-none focus:ring-2 focus:ring-offset-2 dark:focus:ring-offset-theme-dark-surface',
            activeCategory === category
              ? 'bg-theme-cta dark:bg-theme-cta-dark text-white shadow-md focus:ring-theme-cta dark:focus:ring-theme-cta-dark'
              : 'bg-theme-light-bg dark:bg-theme-dark-bg text-theme-light-muted dark:text-theme-dark-muted hover:text-theme-light-text dark:hover:text-theme-dark-text hover:shadow focus:ring-theme-light-muted dark:focus:ring-theme-dark-muted'
          ]">
            {{ category }}
          </button>
        </div>
      </div>


      <TransitionGroup name="project-list" tag="div" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="project in filteredProjects" :key="project.id"
          class="group relative bg-theme-light-bg dark:bg-theme-dark-bg rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2 cursor-pointer border border-theme-light-muted/10 dark:border-theme-dark-muted/10 flex flex-col"
          @click="openModal(project)">

          <div class="relative h-48 sm:h-56 overflow-hidden bg-theme-light-muted/5 dark:bg-theme-dark-muted/5">

            <div
              class="absolute inset-0 flex items-center justify-center text-theme-light-muted/50 dark:text-theme-dark-muted/50 font-medium">
              <img :src="project.image" class="w-full h-full object-cover" alt="">
            </div>


            <div
              class="absolute inset-0 bg-theme-cta/80 dark:bg-theme-cta-dark/90 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-center justify-center z-10">
              <span
                class="text-white font-bold tracking-wider transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                View Details
              </span>
            </div>
          </div>

          <div class="p-6 flex-1 flex flex-col">
            <h3
              class="text-xl font-bold text-theme-light-text dark:text-theme-dark-text mb-2 group-hover:text-theme-cta dark:group-hover:text-theme-cta-dark transition-colors">
              {{ project.title }}
            </h3>
            <p class="text-sm text-theme-light-muted dark:text-theme-dark-muted line-clamp-2 mb-4 flex-1">
              {{ project.description }}
            </p>


            <div class="flex flex-wrap gap-2 mt-auto">
              <span v-for="(tech, index) in project.technologies.slice(0, 3)" :key="index"
                class="px-2.5 py-1 text-[10px] font-bold uppercase tracking-wider rounded-md bg-theme-light-muted/10 dark:bg-theme-dark-muted/10 text-theme-light-text dark:text-theme-dark-text">
                {{ tech }}
              </span>
              <span v-if="project.technologies.length > 3"
                class="px-2.5 py-1 text-[10px] font-bold uppercase tracking-wider rounded-md bg-theme-light-muted/10 dark:bg-theme-dark-muted/10 text-theme-light-muted dark:text-theme-dark-muted">
                +{{ project.technologies.length - 3 }}
              </span>
            </div>
          </div>
        </div>
      </TransitionGroup>


      <div v-if="filteredProjects.length === 0" class="text-center py-12">
        <p class="text-theme-light-muted dark:text-theme-dark-muted text-lg">No projects found in this category.</p>
      </div>

    </div>



    <Teleport to="body">
      <ProjectModal :is-open="isModalOpen" :project="selectedProject" @close="closeModal" />
    </Teleport>
  </section>
</template>

<style scoped>

.project-list-move,

.project-list-enter-active,
.project-list-leave-active {
  transition: all 0.5s cubic-bezier(0.55, 0, 0.1, 1);
}

.project-list-enter-from,
.project-list-leave-to {
  opacity: 0;
  transform: scaleY(0.01) translate(30px, 0);
}


.project-list-leave-active {
  position: absolute;
}
</style>