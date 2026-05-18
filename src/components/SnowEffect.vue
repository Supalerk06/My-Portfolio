<template>
  <div class="fixed inset-0 pointer-events-none z-[99] overflow-hidden">
    <div 
      v-for="n in 30" 
      :key="n"
      class="particle absolute rounded-full"
      :style="getParticleStyle(n)"
    ></div>
  </div>
</template>

<script setup>

const getParticleStyle = (index) => {
  const random = (min, max) => Math.random() * (max - min) + min;
  
  const size = random(2, 7);
  const left = random(0, 100);
  const delay = random(-20, 0);
  const duration = random(12, 28);
  const opacity = random(0.2, 0.6);
  const drift = random(-40, 40);
  const blurVal = size > 5 ? random(1, 2) : 0;
  
  return {
    width: `${size}px`,
    height: `${size}px`,
    left: `${left}%`,
    opacity: opacity,
    animationDuration: `${duration}s`,
    animationDelay: `${delay}s`,
    filter: blurVal > 0 ? `blur(${blurVal}px)` : 'none',
    '--drift': `${drift}px`
  };
};
</script>

<style scoped>
.particle {
  top: -15px;
  animation-name: fall;
  animation-iteration-count: infinite;
  animation-timing-function: linear;
  background-color: var(--color-theme-cta);
}

:global(.dark) .particle {
  background-color: #ffffff;
}

@keyframes fall {
  0% {
    transform: translateY(-15px) translateX(0);
  }
  50% {
    transform: translateY(50vh) translateX(var(--drift));
  }
  100% {
    transform: translateY(105vh) translateX(0);
  }
}
</style>
