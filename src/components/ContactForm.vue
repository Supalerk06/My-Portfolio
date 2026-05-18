<template>
  <section id="contact" class="py-20 bg-theme-light-bg dark:bg-theme-dark-bg transition-colors duration-300">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-extrabold text-theme-light-text dark:text-theme-dark-text mb-4">
          Get In Touch
        </h2>
        <div class="w-20 h-1 mx-auto bg-theme-cta dark:bg-theme-cta-dark rounded-full mb-8"></div>
        <p class="text-theme-light-muted dark:text-theme-dark-muted">
          Have a question or want to work together? Leave your details and I'll get back to you as soon as possible.
        </p>
      </div>

      <div class="bg-theme-light-surface dark:bg-theme-dark-surface rounded-2xl shadow-xl border border-theme-light-muted/10 dark:border-theme-dark-muted/10 p-6 sm:p-10">
        <form @submit.prevent="submitForm" class="space-y-6">
          
        
          <div>
            <label for="name" class="block text-sm font-medium text-theme-light-text dark:text-theme-dark-text mb-2">
              Full Name
            </label>
            <div class="relative">
              <input 
                type="text" 
                id="name" 
                v-model="form.name"
                @blur="v$.name.$touch()"
                :class="[
                  'block w-full rounded-lg px-4 py-3 bg-theme-light-bg dark:bg-theme-dark-bg border text-theme-light-text dark:text-theme-dark-text transition-colors focus:outline-none focus:ring-2',
                  v$.name.$error 
                    ? 'border-red-500 focus:border-red-500 focus:ring-red-500/20' 
                    : 'border-theme-light-muted/20 dark:border-theme-dark-muted/20 focus:border-theme-primary focus:ring-theme-primary/20 hover:border-theme-light-muted/40 dark:hover:border-theme-dark-muted/40'
                ]"
                placeholder="John Doe"
              >
              <div v-if="v$.name.$error" class="absolute inset-y-0 right-0 pr-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-red-500" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7 4a1 1 0 11-2 0 1 1 0 012 0zm-1-9a1 1 0 00-1 1v4a1 1 0 102 0V6a1 1 0 00-1-1z" clip-rule="evenodd" />
                </svg>
              </div>
            </div>
            <p v-if="v$.name.$error" class="mt-2 text-sm text-red-500">
              Name is required and must be at least 3 characters.
            </p>
          </div>

        
          <div>
            <label for="email" class="block text-sm font-medium text-theme-light-text dark:text-theme-dark-text mb-2">
              Email Address
            </label>
            <div class="relative">
              <input 
                type="email" 
                id="email" 
                v-model="form.email"
                @blur="v$.email.$touch()"
                :class="[
                  'block w-full rounded-lg px-4 py-3 bg-theme-light-bg dark:bg-theme-dark-bg border text-theme-light-text dark:text-theme-dark-text transition-colors focus:outline-none focus:ring-2',
                  v$.email.$error 
                    ? 'border-red-500 focus:border-red-500 focus:ring-red-500/20' 
                    : 'border-theme-light-muted/20 dark:border-theme-dark-muted/20 focus:border-theme-primary focus:ring-theme-primary/20 hover:border-theme-light-muted/40 dark:hover:border-theme-dark-muted/40'
                ]"
                placeholder="john@example.com"
              >
              <div v-if="v$.email.$error" class="absolute inset-y-0 right-0 pr-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-red-500" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7 4a1 1 0 11-2 0 1 1 0 012 0zm-1-9a1 1 0 00-1 1v4a1 1 0 102 0V6a1 1 0 00-1-1z" clip-rule="evenodd" />
                </svg>
              </div>
            </div>
            <p v-if="v$.email.$error" class="mt-2 text-sm text-red-500">
              Please enter a valid email address.
            </p>
          </div>

        
          <div>
            <label for="message" class="block text-sm font-medium text-theme-light-text dark:text-theme-dark-text mb-2">
              Message
            </label>
            <div class="relative">
              <textarea 
                id="message" 
                rows="4"
                v-model="form.message"
                @blur="v$.message.$touch()"
                :class="[
                  'block w-full rounded-lg px-4 py-3 bg-theme-light-bg dark:bg-theme-dark-bg border text-theme-light-text dark:text-theme-dark-text transition-colors focus:outline-none focus:ring-2 resize-none',
                  v$.message.$error 
                    ? 'border-red-500 focus:border-red-500 focus:ring-red-500/20' 
                    : 'border-theme-light-muted/20 dark:border-theme-dark-muted/20 focus:border-theme-primary focus:ring-theme-primary/20 hover:border-theme-light-muted/40 dark:hover:border-theme-dark-muted/40'
                ]"
                placeholder="How can I help you?"
              ></textarea>
            </div>
            <p v-if="v$.message.$error" class="mt-2 text-sm text-red-500">
              Message cannot be empty.
            </p>
          </div>

        
          <button 
            type="submit" 
            :disabled="isSubmitting"
            :class="[
              'w-full flex cursor-pointer justify-center items-center py-3.5 px-4 border border-transparent rounded-lg text-base font-bold text-white transition-all duration-300 focus:outline-none focus:ring-2 focus:ring-offset-2 dark:focus:ring-offset-theme-dark-surface',
              isSubmitting || v$.$invalid
                ? 'bg-theme-light-muted/50 dark:bg-theme-dark-muted/50 cursor-not-allowed'
                : 'bg-theme-cta dark:bg-theme-cta-dark hover:shadow-lg hover:-translate-y-1 focus:ring-theme-cta dark:focus:ring-theme-cta-dark'
            ]"
          >
            <svg v-if="isSubmitting" class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
            </svg>
            {{ isSubmitting ? 'Sending...' : 'Send Message' }}
          </button>
          
          <transition enter-active-class="transition duration-300 ease-out" enter-from-class="opacity-0 translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-200 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 translate-y-2">
            <div v-if="submitSuccess" class="mt-4 p-4 rounded-lg bg-green-50 dark:bg-green-900/30 border border-green-200 dark:border-green-800 flex items-center">
              <svg class="h-5 w-5 text-green-500 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
              <span class="text-sm text-green-700 dark:text-green-300">Message sent successfully! We'll be in touch soon.</span>
            </div>
          </transition>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive, ref, computed } from 'vue';

// Very basic custom validation composable substitute
// Since we don't have Vuelidate installed, we'll implement a simple manual validation
const form = reactive({
  name: '',
  email: '',
  message: ''
});

const isSubmitting = ref(false);
const submitSuccess = ref(false);
const touched = reactive({
  name: false,
  email: false,
  message: false
});

const rules = {
  name: (val) => val && val.length >= 3,
  email: (val) => val && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(val),
  message: (val) => val && val.length > 0
};

// Emulate Vuelidate interface
const v$ = computed(() => {
  const nameError = touched.name && !rules.name(form.name);
  const emailError = touched.email && !rules.email(form.email);
  const messageError = touched.message && !rules.message(form.message);
  
  return {
    name: { $error: nameError, $touch: () => touched.name = true },
    email: { $error: emailError, $touch: () => touched.email = true },
    message: { $error: messageError, $touch: () => touched.message = true },
    $invalid: !rules.name(form.name) || !rules.email(form.email) || !rules.message(form.message)
  };
});

const submitForm = async () => {
  touched.name = true;
  touched.email = true;
  touched.message = true;
  
  if (v$.value.$invalid) return;

  isSubmitting.value = true;
  
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 1500));
  
  isSubmitting.value = false;
  submitSuccess.value = true;
  
  // Reset form
  form.name = '';
  form.email = '';
  form.message = '';
  touched.name = false;
  touched.email = false;
  touched.message = false;
  
  setTimeout(() => {
    submitSuccess.value = false;
  }, 5000);
};
</script>
