<template>
  <section id="experience" class="py-24 bg-theme-light-bg dark:bg-theme-dark-bg transition-colors duration-300 relative overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      
      <div class="text-center mb-10">
        <h2 class="text-3xl md:text-4xl font-extrabold text-theme-light-text dark:text-theme-dark-text mb-4">
          Experience & Activities
        </h2>
        <div class="w-20 h-1 mx-auto bg-theme-cta dark:bg-theme-cta-dark rounded-full"></div>
      </div>

      <div class="max-w-4xl mx-auto mb-16 text-center">
        <p class="text-base md:text-lg text-theme-light-muted dark:text-theme-dark-muted leading-relaxed">
          Information Technology student with hands-on full-stack development and deployment experience using React, Vue.js, Express.js, MySQL, and Docker within an Agile/Scrum environment. Proven success as a Back-end Developer for a real-time fraud prevention mobile application, complemented by practical Front-end project experience. Proficient in AI Prompt Engineering to optimize code efficiency and accelerate the development lifecycle. Seeking a Full-stack Developer internship to build secure, robust, and business-driven software solutions.
        </p>
      </div>

      <div class="relative border-l-2 border-theme-light-muted/20 dark:border-theme-dark-muted/20 ml-4 md:ml-8 space-y-12">
        
        <div 
          v-for="(item, index) in timelineData" 
          :key="index"
          class="relative pl-8 sm:pl-10 group"
        >
          <div 
            class="absolute -left-[11px] top-1.5 w-5 h-5 rounded-full bg-theme-light-bg dark:bg-theme-dark-bg border-4 group-hover:scale-125 transition-transform duration-300"
            :class="item.bulletClass"
          ></div>
          
          <div class="bg-theme-light-surface dark:bg-theme-dark-surface p-6 sm:p-8 rounded-3xl border border-theme-light-muted/10 dark:border-theme-dark-muted/10 shadow-sm hover:shadow-md transition-shadow duration-300">
            <span 
              class="inline-block px-3 py-1 rounded-full text-xs font-bold mb-4"
              :class="item.badgeClass"
            >
              {{ item.date }}
            </span>
            <h3 class="text-xl font-bold text-theme-light-text dark:text-theme-dark-text mb-2">{{ item.title }}</h3>
            <p class="text-sm font-semibold text-theme-light-muted dark:text-theme-dark-muted mb-4">{{ item.role }}</p>
            
            <ul class="list-disc pl-5 space-y-2 text-base text-theme-light-muted dark:text-theme-dark-muted leading-relaxed">
              <li v-for="(bullet, bIndex) in item.bullets" :key="bIndex">
                <span v-html="highlightKeywords(bullet)"></span>
              </li>
            </ul>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

// ข้อมูล Timeline เรียงจากล่าสุดไปอดีต
const timelineData = ref([
  {
    date: 'January 2026',
    title: 'SAMSUNG x KBTG DIGITAL FRAUD CYBERSECURITY HACKATHON',
    role: 'Backend Developer',
    badgeClass: 'bg-emerald-500/10 text-emerald-500',
    bulletClass: 'border-emerald-500',
    bullets: [
      'Database & API Development: Designed database schema and developed RESTful APIs (Express.js) for secure mobile-to-backend data communication.',
      'AI Integration & Risk Scoring: Integrated AI models to analyze contextual data, generating real-time fraud probability scores for automated decision-making.',
      'Real-time Notification: Implemented Firebase Cloud Messaging (FCM) for event-driven, cross-device push notifications to alert users of potential threats instantly.'
    ]
  },
  {
    date: 'November 2025',
    title: 'INTEGRATED PROJECT (STUDY PLAN & TRACK MANAGEMENT SYSTEM)',
    role: 'Frontend Developer & Backend Contributor',
    badgeClass: 'bg-cyan-500/10 text-cyan-500',
    bulletClass: 'border-cyan-500',
    bullets: [
      'Built a user-centric and fully functional frontend interface, enabling IT students to seamlessly navigate and select their academic tracks.',
      'Co-developed the backend infrastructure using Express.js to support a study plan management system, collaborating closely within an Agile team environment.',
      'Implemented core backend logic and APIs for essential features, including reservation period restrictions, course bookings, and booking modification systems.'
    ]
  },
  {
    date: 'July 2025',
    title: 'IT#31 STARTER PACK',
    role: 'IT Fundamental Instructor',
    badgeClass: 'bg-purple-500/10 text-purple-500',
    bulletClass: 'border-purple-500',
    bullets: [
      'Selected as a student instructor for the IT Fundamentals course for first-year students in a foundational onboarding program, aimed at facilitating a smooth transition into university-level IT studies.',
      'Delivered core instructional content covering essential technical concepts required for new IT students prior to starting formal coursework.',
      'Designed and implemented in-class learning activities and educational games to enhance student engagement and improve understanding of the subject matter.'
    ]
  },
  {
    date: 'August 2024 - Present',
    title: 'B.S. in Information Technology, KMUTT',
    role: 'Undergraduate Student (Bangkok, Thailand)',
    badgeClass: 'bg-theme-cta/10 text-theme-cta dark:text-theme-cta-dark',
    bulletClass: 'border-theme-cta dark:border-theme-cta-dark',
    bullets: [
      'Cumulative GPAX: 3.35 (3 semesters)',
      'Relevant hands-on projects and studies in Web Application Development, Database Management Systems, and Software Engineering methodologies.'
    ]
  }
]);


const highlightKeywords = (text) => {
  const colonIndex = text.indexOf(':');
  if (colonIndex !== -1 && colonIndex < 40) { 
    const strongText = text.substring(0, colonIndex + 1);
    const restText = text.substring(colonIndex + 1);
    return `<strong>${strongText}</strong>${restText}`;
  }
  return text;
};
</script>