<template>
  <div class="flex items-center justify-center gap-1 h-12 w-full">
    <div v-for="i in 20" :key="i" 
         class="w-1.5 bg-purple-500/60 rounded-full animate-wave"
         :style="{ height: heights[i-1] + '%', animationDelay: (i * 0.1) + 's' }">
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const heights = ref(Array.from({ length: 20 }, () => Math.random() * 60 + 20))
let interval

onMounted(() => {
  interval = setInterval(() => {
    heights.value = heights.value.map(() => Math.random() * 80 + 20)
  }, 150)
})

onUnmounted(() => {
  clearInterval(interval)
})
</script>

<style scoped>
@keyframes wave {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-2px); }
}
.animate-wave {
  animation: wave 1s ease-in-out infinite;
  transition: height 0.2s ease-in-out;
}
</style>
