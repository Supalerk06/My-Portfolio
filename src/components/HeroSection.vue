<template>
  <section id="home"
    class="relative min-h-[90vh] flex items-center justify-center overflow-hidden bg-theme-light-bg dark:bg-theme-dark-bg transition-colors duration-300">
  
    <div class="absolute inset-0 z-0 opacity-20 dark:opacity-10 pointer-events-none">
      <div
        class="absolute -top-40 -left-40 w-96 h-96 rounded-full bg-theme-primary blur-3xl mix-blend-multiply filter animate-blob">
      </div>
      <div
        class="absolute top-0 -right-40 w-96 h-96 rounded-full bg-theme-cta dark:bg-theme-cta-dark blur-3xl mix-blend-multiply filter animate-blob animation-delay-2000">
      </div>
      <div
        class="absolute bottom-25 left-20 w-96 h-30 rounded-full bg-blue-300 dark:bg-blue-600 blur-3xl mix-blend-multiply filter animate-blob animation-delay-4000">
      </div>
    </div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
      
        <transition appear enter-active-class="transition duration-1000 ease-out delay-100"
          enter-from-class="transform translate-y-12 opacity-0" enter-to-class="transform translate-y-0 opacity-100">
          <div class="space-y-8 text-center lg:text-left order-2 lg:order-1">
            <p
              class="flex gap-2 items-center justify-center lg:justify-start text-sm md:text-base font-semibold tracking-widest text-theme-cta dark:text-theme-cta-dark uppercase">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
                stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round"
                  d="M9 17.25v1.007a3 3 0 0 1-.879 2.122L7.5 21h9l-.621-.621A3 3 0 0 1 15 18.257V17.25m6-12V15a2.25 2.25 0 0 1-2.25 2.25H5.25A2.25 2.25 0 0 1 3 15V5.25m18 0A2.25 2.25 0 0 0 18.75 3H5.25A2.25 2.25 0 0 0 3 5.25m18 0V12a2.25 2.25 0 0 1-2.25 2.25H5.25A2.25 2.25 0 0 1 3 12V5.25" />
              </svg>
              Fullstack Developer
            </p>

            <h1
              class="text-5xl md:text-7xl font-extrabold tracking-tight text-theme-light-text dark:text-theme-dark-text">
              SUPALERK KAMOLNETR
              <span
                class="block text-transparent bg-clip-text bg-gradient-to-r from-theme-cta to-theme-primary dark:from-theme-cta-dark dark:to-theme-primary mt-2">
                PORTFOLIO
              </span>
            </h1>

            <p class="max-w-2xl mx-auto lg:mx-0 text-lg md:text-xl text-theme-light-muted dark:text-theme-dark-muted">
              School of Information Technology, King Mongkut's University of Technology Thonburi
            </p>

            <div class="flex flex-col sm:flex-row justify-center lg:justify-start items-center gap-4 pt-8">
              <a href="#projects"
                class="group relative inline-flex items-center justify-center px-8 py-3.5 text-base font-bold text-white bg-theme-cta dark:bg-theme-cta-dark rounded-full overflow-hidden transition-all duration-300 hover:scale-105 hover:shadow-lg hover:shadow-theme-cta/30 dark:hover:shadow-theme-cta-dark/30 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-theme-cta dark:focus:ring-theme-cta-dark dark:focus:ring-offset-theme-dark-bg cursor-pointer animate-pulse-cta">
                <span
                  class="absolute inset-1 w-full h-full -mt-1 rounded-lg opacity-30 bg-gradient-to-b from-transparent via-transparent to-black"></span>
                <span class="relative">View My Work</span>
              </a>

              <a href="#contact"
                class="inline-flex items-center justify-center px-8 py-3.5 text-base font-bold text-theme-light-text dark:text-theme-dark-text bg-theme-light-surface dark:bg-theme-dark-surface border border-theme-light-muted/20 dark:border-theme-dark-muted/20 rounded-full transition-all duration-300 hover:scale-105 hover:bg-theme-light-muted/10 dark:hover:bg-theme-dark-muted/10 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-theme-light-muted dark:focus:ring-theme-dark-muted dark:focus:ring-offset-theme-dark-bg cursor-pointer">
                Contact Me
              </a>
            </div>
          </div>
        </transition>

      
        <transition appear enter-active-class="transition duration-1000 ease-out"
          enter-from-class="transform scale-95 opacity-0" enter-to-class="transform scale-100 opacity-100">
          <div class="flex justify-center lg:justify-end order-1 lg:order-2 relative mt-10 lg:mt-0">
          
            <div class="relative w-72 h-72 sm:w-96 sm:h-96 z-10 [perspective:1000px] animate-breathe cursor-pointer">
            
              <div
                class="w-full h-full relative transition-transform duration-700 [transform-style:preserve-3d] animate-card-flip shadow-2xl rounded-full border-4 border-theme-light-surface dark:border-theme-dark-surface">

              
                <div class="absolute inset-0 w-full h-full [backface-visibility:hidden] rounded-full overflow-hidden">
                  <img src="../assets/profile/profile1.png" alt="My Profile Front"
                    class="w-full h-full object-cover object-top" />
                </div>

              
                <div
                  class="absolute inset-0 w-full h-full [backface-visibility:hidden] [transform:rotateY(180deg)] rounded-full overflow-hidden">
                  <img src="../assets/profile/profile4.png" alt="My Profile Back"
                    class="w-full h-full object-cover object-top" />
                </div>

              </div>
            </div>

          
            <div
              class="absolute w-72 h-72 sm:w-96 sm:h-96 rounded-full border-2 border-theme-primary/50 dark:border-theme-primary/30 scale-110 -z-10 animate-pulse">
            </div>
          </div>
        </transition>
      </div>
    </div>
  </section>
</template>

<style scoped>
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

@keyframes breathe {

  0%,
  100% {
    transform: scale(1);
  }

  50% {
    transform: scale(1.04);
  }
}

@keyframes pulse-cta {

  0%,
  100% {
    transform: scale(1);
  }

  8% {
    transform: scale(1.08);
  }

  16% {
    transform: scale(0.96);
  }

  24% {
    transform: scale(1.05);
  }

  32%,
  90% {
    transform: scale(1);
  }
}

@keyframes card-flip {

  0%,
  45% {
    transform: rotateY(0deg);
  }

  50%,
  95% {
    transform: rotateY(180deg);
  }

  100% {
    transform: rotateY(360deg);
  }
}

.animate-blob {
  animation: blob 7s infinite;
}

.animate-breathe {
  animation: breathe 5s ease-in-out infinite;
}

.animate-pulse-cta {
  animation: pulse-cta 5s ease-in-out infinite;
}

.animate-card-flip {
  animation: card-flip 8s cubic-bezier(0.4, 0, 0.2, 1) infinite;
}

.animation-delay-2000 {
  animation-delay: 2s;
}

.animation-delay-4000 {
  animation-delay: 4s;
}
</style>
