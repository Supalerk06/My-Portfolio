<script setup>
import { ref } from 'vue';
import profile from '../assets/profile/profile2.png';

const hoveredTech = ref(null);

const techStack = [
  { 
    name: 'HTML5', 
    level: 95, 
    color: '#E34F26', 
    category: 'Frontend Core', 
    desc: 'Semantic markup elements, advanced search engine optimization (SEO), metadata, schema, and strict web accessibility (WCAG) compliance.',
    icon: 'html' 
  },
  { 
    name: 'CSS3', 
    level: 92, 
    color: '#1572B6', 
    category: 'Layout & Design', 
    desc: 'Modern layout models (Flexbox, CSS Grid), responsive layouts, custom transitions, animations, and unified styling systems.',
    icon: 'css' 
  },
  { 
    name: 'JavaScript', 
    level: 88, 
    color: '#EBC225', 
    category: 'Core Language', 
    desc: 'Core JavaScript (ES6+), functional design, asynchronous flow control (async/await, promises), client-side logic, and rich event-driven programming.',
    icon: 'js' 
  },
  { 
    name: 'Vue.js', 
    level: 90, 
    color: '#4FC08D', 
    category: 'Frontend Framework', 
    desc: 'Reactive applications using Vue 3 Composition API, single-file components (SFC), custom hooks, reactive state patterns, and vue-router.',
    icon: 'vue' 
  },
  { 
    name: 'React.js', 
    level: 85, 
    color: '#61DAFB', 
    category: 'Frontend Library', 
    desc: 'Dynamic SPA interfaces, React components structure, local/global state hooks (useState, useEffect), and efficient virtual DOM calculations.',
    icon: 'react' 
  },
  { 
    name: 'Tailwind CSS', 
    level: 95, 
    color: '#06B6D4', 
    category: 'CSS Framework', 
    desc: 'Extremely rapid UI structuring via utility-first styling classes, fully custom CSS variables integration, neon color mapping, and responsive utilities.',
    icon: 'tailwind' 
  },
  { 
    name: 'Express.js', 
    level: 82, 
    color: '#828282', 
    category: 'Backend Framework', 
    desc: 'Lightweight REST API backend servers using Node.js, middleware injection, custom endpoint routing, CORS handling, and database integration layer.',
    icon: 'express' 
  },
  { 
    name: 'MySQL', 
    level: 85, 
    color: '#00758F', 
    category: 'Relational DB', 
    desc: 'Database administration, structure creation, safe transaction methods, data mapping constraints, optimized index tables, and fast storage procedures.',
    icon: 'mysql' 
  },
  { 
    name: 'GitHub', 
    level: 88, 
    color: '#465292', 
    category: 'Version Control', 
    desc: 'Git versioning control, collaborative review flows, visual branch topologies, merge operations, action automation, and repository configurations.',
    icon: 'github' 
  }
];

const handleHover = (tech) => {
  hoveredTech.value = tech;
};

const handleLeave = () => {
  hoveredTech.value = null;
};
</script>

<template>
  <section id="skills" class="py-24 bg-theme-light-surface dark:bg-theme-dark-surface transition-colors duration-300 relative overflow-hidden">
    
    <div class="absolute inset-0 z-0 opacity-15 dark:opacity-10 pointer-events-none">
      <div class="absolute top-1/4 left-1/4 w-80 h-80 rounded-full bg-theme-primary blur-3xl filter animate-blob"></div>
      <div class="absolute bottom-1/4 right-1/4 w-80 h-80 rounded-full bg-theme-cta dark:bg-theme-cta-dark blur-3xl filter animate-blob animation-delay-2000"></div>
    </div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      
      
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-extrabold text-theme-light-text dark:text-theme-dark-text mb-4">
          Professional Skills
        </h2>
        <div class="w-20 h-1 mx-auto bg-theme-cta dark:bg-theme-cta-dark rounded-full"></div>
        <p class="mt-4 text-theme-light-muted dark:text-theme-dark-muted max-w-2xl mx-auto text-sm sm:text-base">
          Interactive tech stack ecosystem. Hover over any technology node to explore details.
        </p>
      </div>

      
      <div class="flex flex-col lg:flex-row items-center justify-center gap-16 lg:gap-24">
        
        
        <div class="orbit-system relative w-[320px] h-[320px] sm:w-[460px] sm:h-[460px] md:w-[500px] md:h-[500px] lg:w-[560px] lg:h-[560px] xl:w-[600px] xl:h-[600px] flex items-center justify-center">
          
          
          <div class="orbit-ring-outer absolute border border-dashed border-theme-light-muted/15 dark:border-theme-dark-muted/15 rounded-full pointer-events-none"></div>
          
          <div class="orbit-ring-inner absolute border border-dashed border-theme-light-muted/10 dark:border-theme-dark-muted/10 rounded-full pointer-events-none"></div>

          
          <div class="absolute w-full h-full animate-orbit">
            
            <div 
              v-for="(tech, index) in techStack" 
              :key="tech.name"
              class="orbit-node-container absolute left-1/2 top-1/2 -ml-6 -mt-6 sm:-ml-10 sm:-mt-10 lg:-ml-12 lg:-mt-12 w-12 h-12 sm:w-20 sm:h-20 lg:w-24 lg:h-24"
              :style="{
                '--angle': `${(index * 360) / techStack.length}deg`
              }"
            >
              
              <div 
                class="orbit-node-upright w-full h-full"
                :style="{
                  transform: `rotate(calc(-1 * var(--angle)))`
                }"
              >
                
                <div 
                  class="animate-counter-orbit w-full h-full flex flex-col items-center justify-center rounded-full bg-theme-light-bg dark:bg-theme-dark-bg border border-theme-light-muted/15 dark:border-theme-dark-muted/15 shadow-md hover:scale-115 hover:shadow-xl transition-all duration-300 cursor-pointer group tech-node"
                  :style="{
                    '--brand-color': tech.color
                  }"
                  @mouseenter="handleHover(tech)"
                  @mouseleave="handleLeave"
                >
                  
                  <div class="w-6 h-6 sm:w-10 sm:h-10 text-theme-light-muted dark:text-theme-dark-muted group-hover:text-[var(--brand-color)] transition-colors duration-300 flex items-center justify-center">
                    
                    <svg v-if="tech.icon === 'html'" viewBox="0 0 24 24" class="w-full h-full fill-current">
                      <path d="M1.5 0h21l-1.9 21.2L12 24 3.4 21.2zm16.1 6H7.1l.3 3h9.8l-.3 3.6-2.9.8-2.9-.8-.2-2h-3l.4 4.8 5.7 1.6 5.7-1.6z"/>
                    </svg>
                    <svg v-else-if="tech.icon === 'css'" viewBox="0 0 24 24" class="w-full h-full fill-current">
                      <path d="M1.5 0h21l-1.9 21.2L12 24 3.4 21.2zm16 6H6.8l.2 2.5h9l-.3 3.3-3.7 1-3.7-1-.2-2.3h-2.5l.3 4.8 6.1 1.7 6.1-1.7z"/>
                    </svg>
                    <svg v-else-if="tech.icon === 'vue'" viewBox="0 0 256 221" class="w-full h-full fill-current">
                      <path d="M204.8 0H256L128 220.8L0 0H51.2L128 132.48L204.8 0Z" class="group-hover:text-[#41B883] transition-colors duration-300"/>
                      <path d="M153.6 0H204.8L128 132.48L51.2 0H102.4L128 44.16L153.6 0Z" class="opacity-75 group-hover:opacity-100 group-hover:text-[#35495E] transition-colors duration-300"/>
                    </svg>
                    <svg v-else-if="tech.icon === 'js'" viewBox="0 0 24 24" class="w-full h-full fill-current">
                      <path d="M0 0h24v24H0V0zm21.6 18.6c0-1.4-.8-2.3-2.6-3.1-.9-.4-1.6-.7-2-1-.3-.2-.5-.5-.5-.8 0-.4.3-.7.9-.7.6 0 .9.3 1.1.9h2.3c-.2-1.8-1.5-2.8-3.4-2.8-1.9 0-3.3 1.1-3.3 2.8 0 1.3.8 2.1 2.3 2.7.9.4 1.8.7 2.1 1 .4.3.5.6.5.9 0 .5-.4.8-1.1.8-.8 0-1.3-.4-1.5-1.1h-2.4c.3 2.1 1.7 3 3.9 3 2.2 0 3.7-1.1 3.7-3zM12 11.2h2.4v9.6H12v-9.6z"/>
                    </svg>
                    <svg v-else-if="tech.icon === 'react'" viewBox="0 0 100 100" class="w-full h-full stroke-current fill-none" stroke-width="5.5">
                      <ellipse cx="50" cy="50" rx="16" ry="43" transform="rotate(30 50 50)" />
                      <ellipse cx="50" cy="50" rx="16" ry="43" transform="rotate(90 50 50)" />
                      <ellipse cx="50" cy="50" rx="16" ry="43" transform="rotate(150 50 50)" />
                      <circle cx="50" cy="50" r="8" class="fill-current stroke-none" />
                    </svg>
                    <svg v-else-if="tech.icon === 'sql'" viewBox="0 0 24 24" class="w-full h-full stroke-current fill-none" stroke-width="2">
                      <ellipse cx="12" cy="5" rx="9" ry="3"/>
                      <path d="M3 5v6c0 1.66 4 3 9 3s9-1.34 9-3V5"/>
                      <path d="M3 11v6c0 1.66 4 3 9 3s9-1.34 9-3v-6"/>
                    </svg>
                    <svg v-else-if="tech.icon === 'express'" viewBox="0 0 24 24" class="w-full h-full stroke-current fill-none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <rect x="2" y="2" width="20" height="8" rx="2" ry="2" />
                      <rect x="2" y="14" width="20" height="8" rx="2" ry="2" />
                      <line x1="6" y1="6" x2="6.01" y2="6" />
                      <line x1="6" y1="18" x2="6.01" y2="18" />
                      <path d="M13 6h5" />
                      <path d="M13 18h5" />
                    </svg>
                    <svg v-else-if="tech.icon === 'tailwind'" viewBox="0 0 24 24" class="w-full h-full fill-current">
                      <path d="M12 6.09c-2.3 0-3.64 1.15-4 3.45 1.15-.57 2.1-.48 2.85.26.85.83 1.5 1.76 3.15 1.76 2.3 0 3.64-1.15 4-3.45-1.15.57-2.1.48-2.85-.26-.84-.83-1.5-1.76-3.15-1.76zM8 12.09c-2.3 0-3.64 1.15-4 3.45 1.15-.57 2.1-.48 2.85.26.85.83 1.5 1.76 3.15 1.76 2.3 0 3.64-1.15 4-3.45-1.15.57-2.1.48-2.85-.26-.84-.83-1.5-1.76-3.15-1.76z" />
                    </svg>
                    <svg v-else-if="tech.icon === 'mysql'" viewBox="0 0 24 24" class="w-full h-full stroke-current fill-none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <ellipse cx="12" cy="6" rx="8" ry="3" />
                      <path d="M4 6v6c0 1.66 3.58 3 8 3s8-1.34 8-3V6" />
                      <path d="M4 12v6c0 1.66 3.58 3 8 3s8-1.34 8-3v-6" />
                      <path d="M12 12c-2.2 0-4-1.8-4-4" />
                      <path d="M12 18c-2.2 0-4-1.8-4-4" />
                    </svg>
                    <svg v-else-if="tech.icon === 'github'" viewBox="0 0 24 24" class="w-full h-full fill-current">
                      <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.477 2 12c0 4.42 2.87 8.17 6.84 9.5.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34-.46-1.16-1.11-1.47-1.11-1.47-.9-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.9 1.52 2.34 1.07 2.91.83.09-.65.35-1.09.63-1.34-2.22-.25-4.55-1.11-4.55-4.92 0-1.11.38-2 1.03-2.71-.1-.25-.45-1.29.1-2.64 0 0 .84-.27 2.75 1.02.79-.22 1.65-.33 2.5-.33.85 0 1.71.11 2.5.33 1.91-1.29 2.75-1.02 2.75-1.02.55 1.35.2 2.39.1 2.64.65.71 1.03 1.6 1.03 2.71 0 3.82-2.34 4.66-4.57 4.91.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0012 2z"/>
                    </svg>
                  </div>
                  
                  <span class="absolute -bottom-7 bg-theme-light-text/90 dark:bg-theme-dark-text/95 text-theme-light-bg dark:text-theme-dark-bg text-xxs font-bold px-2 py-0.5 rounded shadow opacity-0 scale-90 group-hover:opacity-100 group-hover:scale-100 transition-all duration-200 pointer-events-none whitespace-nowrap z-50">
                    {{ tech.name }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          
          <div class="relative w-28 h-28 sm:w-40 sm:h-40 md:w-44 md:h-44 lg:w-52 lg:h-52 rounded-full bg-theme-light-bg dark:bg-theme-dark-bg p-2 shadow-2xl z-20 border-2 border-theme-cta dark:border-theme-cta-dark animate-breathe flex items-center justify-center overflow-hidden group">
            <div class="relative w-full h-full rounded-full overflow-hidden bg-theme-light-surface dark:bg-theme-dark-surface flex items-center justify-center">
              
              <img :src="profile" alt="Supalerk Portrait" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
              
            </div>
          </div>
        </div>

        
        <div class="w-full max-w-lg lg:max-w-md xl:max-w-lg min-h-[200px] flex items-stretch">
          <div class="w-full bg-theme-light-bg/80 dark:bg-theme-dark-bg/75 backdrop-blur-md p-8 rounded-3xl border border-theme-light-muted/15 dark:border-theme-dark-muted/15 shadow-xl flex flex-col justify-between transition-all duration-300 hover:shadow-2xl">
            
            <div v-if="hoveredTech" class="space-y-6 animate-fadeIn">
              
              <div class="flex items-center gap-4">
                <div 
                  class="w-14 h-14 rounded-2xl flex items-center justify-center text-white shadow-lg transition-transform duration-300 scale-105"
                  :style="{
                    backgroundColor: hoveredTech.color,
                    boxShadow: `0 8px 24px -6px ${hoveredTech.color}a0`
                  }"
                >
                  
                  <svg v-if="hoveredTech.icon === 'html'" viewBox="0 0 24 24" class="w-7 h-7 fill-current">
                    <path d="M1.5 0h21l-1.9 21.2L12 24 3.4 21.2zm16.1 6H7.1l.3 3h9.8l-.3 3.6-2.9.8-2.9-.8-.2-2h-3l.4 4.8 5.7 1.6 5.7-1.6z"/>
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'css'" viewBox="0 0 24 24" class="w-7 h-7 fill-current">
                    <path d="M1.5 0h21l-1.9 21.2L12 24 3.4 21.2zm16 6H6.8l.2 2.5h9l-.3 3.3-3.7 1-3.7-1-.2-2.3h-2.5l.3 4.8 6.1 1.7 6.1-1.7z"/>
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'vue'" viewBox="0 0 256 221" class="w-7 h-7">
                    <path d="M204.8 0H256L128 220.8L0 0H51.2L128 132.48L204.8 0Z" fill="#FFF"/>
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'js'" viewBox="0 0 24 24" class="w-7 h-7 fill-current">
                    <path d="M0 0h24v24H0V0zm21.6 18.6c0-1.4-.8-2.3-2.6-3.1-.9-.4-1.6-.7-2-1-.3-.2-.5-.5-.5-.8 0-.4.3-.7.9-.7.6 0 .9.3 1.1.9h2.3c-.2-1.8-1.5-2.8-3.4-2.8-1.9 0-3.3 1.1-3.3 2.8 0 1.3.8 2.1 2.3 2.7.9.4 1.8.7 2.1 1 .4.3.5.6.5.9 0 .5-.4.8-1.1.8-.8 0-1.3-.4-1.5-1.1h-2.4c.3 2.1 1.7 3 3.9 3 2.2 0 3.7-1.1 3.7-3zM12 11.2h2.4v9.6H12v-9.6z"/>
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'react'" viewBox="0 0 100 100" class="w-7 h-7 stroke-current fill-none" stroke-width="5.5">
                    <ellipse cx="50" cy="50" rx="16" ry="43" transform="rotate(30 50 50)" />
                    <ellipse cx="50" cy="50" rx="16" ry="43" transform="rotate(90 50 50)" />
                    <ellipse cx="50" cy="50" rx="16" ry="43" transform="rotate(150 50 50)" />
                    <circle cx="50" cy="50" r="8" class="fill-current stroke-none" />
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'sql'" viewBox="0 0 24 24" class="w-7 h-7 stroke-current fill-none" stroke-width="2">
                    <ellipse cx="12" cy="5" rx="9" ry="3"/>
                    <path d="M3 5v6c0 1.66 4 3 9 3s9-1.34 9-3V5"/>
                    <path d="M3 11v6c0 1.66 4 3 9 3s9-1.34 9-3v-6"/>
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'express'" viewBox="0 0 24 24" class="w-7 h-7 stroke-current fill-none" stroke-width="2">
                    <rect x="2" y="2" width="20" height="8" rx="2" ry="2" />
                    <rect x="2" y="14" width="20" height="8" rx="2" ry="2" />
                    <line x1="6" y1="6" x2="6.01" y2="6" />
                    <line x1="6" y1="18" x2="6.01" y2="18" />
                    <path d="M13 6h5" />
                    <path d="M13 18h5" />
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'tailwind'" viewBox="0 0 24 24" class="w-7 h-7 fill-current">
                    <path d="M12 6.09c-2.3 0-3.64 1.15-4 3.45 1.15-.57 2.1-.48 2.85.26.85.83 1.5 1.76 3.15 1.76 2.3 0 3.64-1.15 4-3.45-1.15.57-2.1.48-2.85-.26-.84-.83-1.5-1.76-3.15-1.76zM8 12.09c-2.3 0-3.64 1.15-4 3.45 1.15-.57 2.1-.48 2.85.26.85.83 1.5 1.76 3.15 1.76 2.3 0 3.64-1.15 4-3.45-1.15.57-2.1.48-2.85-.26-.84-.83-1.5-1.76-3.15-1.76z" />
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'mysql'" viewBox="0 0 24 24" class="w-7 h-7 stroke-current fill-none" stroke-width="2">
                    <ellipse cx="12" cy="6" rx="8" ry="3" />
                    <path d="M4 6v6c0 1.66 3.58 3 8 3s8-1.34 8-3V6" />
                    <path d="M4 12v6c0 1.66 3.58 3 8 3s8-1.34 8-3v-6" />
                  </svg>
                  <svg v-else-if="hoveredTech.icon === 'github'" viewBox="0 0 24 24" class="w-7 h-7 fill-current">
                    <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.477 2 12c0 4.42 2.87 8.17 6.84 9.5.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34-.46-1.16-1.11-1.47-1.11-1.47-.9-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.9 1.52 2.34 1.07 2.91.83.09-.65.35-1.09.63-1.34-2.22-.25-4.55-1.11-4.55-4.92 0-1.11.38-2 1.03-2.71-.1-.25-.45-1.29.1-2.64 0 0 .84-.27 2.75 1.02.79-.22 1.65-.33 2.5-.33.85 0 1.71.11 2.5.33 1.91-1.29 2.75-1.02 2.75-1.02.55 1.35.2 2.39.1 2.64.65.71 1.03 1.6 1.03 2.71 0 3.82-2.34 4.66-4.57 4.91.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0012 2z"/>
                  </svg>
                </div>
                <div>
                  <h3 class="text-2xl font-bold text-theme-light-text dark:text-theme-dark-text">
                    {{ hoveredTech.name }}
                  </h3>
                  <span class="text-xs font-semibold uppercase tracking-wider px-2 py-0.5 rounded bg-theme-light-surface dark:bg-theme-dark-surface text-theme-light-muted dark:text-theme-dark-muted">
                    {{ hoveredTech.category }}
                  </span>
                </div>
              </div>


              
              <p class="text-theme-light-muted dark:text-theme-dark-muted text-base leading-relaxed">
                {{ hoveredTech.desc }}
              </p>
            </div>

            
            <div v-else class="flex flex-col justify-center items-center text-center space-y-6 h-full select-none animate-fadeIn">
              <div class="w-16 h-16 rounded-full bg-theme-cta/10 dark:bg-theme-cta-dark/10 flex items-center justify-center text-theme-cta dark:text-theme-cta-dark animate-pulse">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
  <path stroke-linecap="round" stroke-linejoin="round" d="M15.042 21.672 13.684 16.6m0 0-2.51 2.225.569-9.47 5.227 7.917-3.286-.672ZM12 2.25V4.5m5.834.166-1.591 1.591M20.25 10.5H18M7.757 14.743l-1.59 1.59M6 10.5H3.75m4.007-4.243-1.59-1.59" />
</svg>

              </div>
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-theme-light-text dark:text-theme-dark-text">
                  Ecosystem Overview
                </h3>
                <p class="text-sm text-theme-light-muted dark:text-theme-dark-muted max-w-xs">
                  Hover over any technology circle on the left orbit system to reveal detailed technical summaries.
                </p>
              </div>
            </div>

          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>

.orbit-node-container {
  
  --orbit-radius: 105px;
}

@media (min-width: 640px) {
  .orbit-node-container {
    --orbit-radius: 160px;
  }
}

@media (min-width: 768px) {
  .orbit-node-container {
    --orbit-radius: 185px;
  }
}

@media (min-width: 1024px) {
  .orbit-node-container {
    --orbit-radius: 230px;
  }
}

@media (min-width: 1280px) {
  .orbit-node-container {
    --orbit-radius: 250px;
  }
}


.orbit-ring-outer {
  width: calc(2 * var(--orbit-radius));
  height: calc(2 * var(--orbit-radius));
}
.orbit-ring-inner {
  width: calc(1.15 * var(--orbit-radius));
  height: calc(1.15 * var(--orbit-radius));
}


.orbit-node-container {
  transform: rotate(var(--angle)) translate(var(--orbit-radius));
}


@keyframes orbit-cw {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.animate-orbit {
  animation: orbit-cw 36s linear infinite;
}


@keyframes orbit-ccw {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(-360deg);
  }
}

.animate-counter-orbit {
  animation: orbit-ccw 36s linear infinite;
}


.orbit-system:hover .animate-orbit,
.orbit-system:hover .animate-counter-orbit {
  animation-play-state: paused;
}


.tech-node:hover {
  border-color: var(--brand-color);
  box-shadow: 0 0 15px var(--brand-color), inset 0 0 8px rgba(255, 255, 255, 0.05);
}

.dark .tech-node:hover {
  box-shadow: 0 0 25px var(--brand-color);
}


@keyframes breathe {
  0%, 100% {
    transform: scale(1);
    box-shadow: 0 0 15px rgba(255, 46, 35, 0.15);
  }
  50% {
    transform: scale(1.04);
    box-shadow: 0 0 30px rgba(255, 46, 35, 0.35);
  }
}

.animate-breathe {
  animation: breathe 5s ease-in-out infinite;
}


@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(6px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fadeIn {
  animation: fadeIn 0.4s ease-out forwards;
}


@keyframes blob {
  0% {
    transform: translate(0px, 0px) scale(1);
  }
  33% {
    transform: translate(30px, -50px) scale(1.1);
  }
  66% {
    transform: translate(-20px, 20px) scale(0.9);
  }
  100% {
    transform: translate(0px, 0px) scale(1);
  }
}

.animate-blob {
  animation: blob 8s infinite;
}

.animation-delay-2000 {
  animation-delay: 2s;
}
</style>
