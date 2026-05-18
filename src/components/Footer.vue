<script setup>
const contacts = [
  {title: "Instagram", icon: "M7.75 2C4.57 2 2 4.57 2 7.75v8.5C2 19.43 4.57 22 7.75 22h8.5C19.43 22 22 19.43 22 16.25v-8.5C22 4.57 19.43 2 16.25 2h-8.5zm0 2h8.5C18.33 4 20 5.67 20 7.75v8.5C20 18.33 18.33 20 16.25 20h-8.5C5.67 20 4 18.33 4 16.25v-8.5C4 5.67 5.67 4 7.75 4zm8.75 1a1.25 1.25 0 100 2.5 1.25 1.25 0 000-2.5zM12 7a5 5 0 100 10 5 5 0 000-10zm0 2a3 3 0 110 6 3 3 0 010-6z",url:"https://www.instagram.com/_spkpoom/"},
  {title: "Facebook", icon: "M22 12.07C22 6.5 17.52 2 12 2S2 6.5 2 12.07c0 5.02 3.66 9.18 8.44 9.93v-7.03H7.9v-2.9h2.54V9.85c0-2.52 1.49-3.91 3.78-3.91 1.1 0 2.25.2 2.25.2v2.48H15.2c-1.25 0-1.64.78-1.64 1.57v1.88h2.8l-.45 2.9h-2.35V22c4.78-.75 8.44-4.91 8.44-9.93z",url:"https://www.facebook.com/supalerk.kamolnetr"},
  {title: "Github", icon: "M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z",url:"https://github.com/Supalerk06"},
  {title: "Linkedin", icon: "M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z",url:"https://www.linkedin.com/in/supalerk-kamolnetr-b525663a5/"},
]
</script>

<template>
  <footer class="bg-theme-light-surface dark:bg-theme-dark-surface py-12 border-t border-theme-light-muted/10 dark:border-theme-dark-muted/10 transition-colors duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:justify-between items-center">
        
        <div class="mb-4 md:mb-0">
          <div class="text-xl font-bold tracking-tight text-theme-light-text dark:text-theme-dark-text">
            Portfolio<span class="text-theme-cta dark:text-theme-cta-dark">.</span>
          </div>
          <p class="text-sm text-theme-light-muted dark:text-theme-dark-muted mt-2">
            Building accessible and modern digital experiences.
          </p>
        </div>

        <div class="flex space-x-6">
          <a v-for="contact in contacts" :href="contact.url" target="_blank" class="cursor-pointer text-theme-light-muted dark:text-theme-dark-muted hover:text-theme-cta dark:hover:text-theme-cta-dark transition-colors">
            <span class="sr-only">{{contact.title}}</span>
            <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
              <path fill-rule="evenodd" :d="contact.icon" clip-rule="evenodd" />
            </svg>
          </a>
        </div>
      </div>
      
      <div class="mt-8 border-t border-theme-light-muted/10 dark:border-theme-dark-muted/10 pt-8 flex flex-col md:flex-row items-center text-sm text-theme-light-muted dark:text-theme-dark-muted">
        <p>&copy; {{ new Date().getFullYear() }} Portfolio. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>
