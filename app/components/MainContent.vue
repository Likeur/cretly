<template>
  <main class="flex-1 flex flex-col items-center justify-center relative px-4 overflow-y-auto custom-scrollbar">
    <!-- Glowing Orb Section -->
    <div class="mb-8 md:mb-12 relative mt-16 md:mt-24">
      <div class="w-20 md:w-24 opacity-0 h-20 md:h-24 rounded-full bg-linear-to-br from-purple-500 via-blue-400 to-indigo-600 animate-pulse-slow relative z-10 overflow-hidden">
        <div class="absolute inset-0 bg-white/20 backdrop-blur-sm"></div>
        <div class="absolute -inset-2 bg-purple-500/30 blur-2xl animate-spin-slow"></div>
      </div>
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-40 md:w-48 h-40 md:h-48 bg-purple-500/10 blur-[80px] rounded-full -z-10"></div>
    </div>

    <h2 class="text-2xl md:text-4xl font-semibold mb-8 md:mb-12 tracking-tight text-center px-4">Ready to Create Something New?</h2>

    <!-- Quick Actions -->
    <div class="flex flex-wrap justify-center gap-2 md:gap-3 mb-8">
      <QuickActionButton label="Create Image" icon="image" />
      <QuickActionButton label="Brainstorm" icon="lightbulb" />
      <QuickActionButton label="Make a plan" icon="clipboard" />
    </div>

    <!-- Chat Input Area -->
    <div class="max-w-3xl w-full px-2 md:px-0">
      <div class="bg-black/20 backdrop-blur-2xl border border-white/10 rounded-2xl p-3 md:p-4 shadow-2xl relative group transition-all"
           :class="isRecording ? 'border-purple-500/50 ring-1 ring-purple-500/20' : 'focus-within:border-purple-500/50'">
        <div class="flex items-start gap-2 md:gap-3 mb-6 md:mb-8 min-h-[100px] md:min-h-[128px]">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-purple-400 mt-1 animate-pulse"><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"/></svg>
          
          <div v-if="isRecording" class="flex-1 flex flex-col items-center justify-center py-4">
            <VoiceWaveform />
            <div class="mt-4 flex flex-col md:flex-row items-center gap-3 md:gap-4">
              <span class="text-xs font-mono text-purple-400 tabular-nums">{{ formattedTime }}</span>
              <div class="flex items-center gap-2">
                <button @click="stopRecording" class="px-3 py-1 bg-white/5 hover:bg-white/10 rounded-lg text-[10px] font-medium transition-colors">Stop</button>
                <button @click="stopRecording" class="px-3 py-1 bg-purple-600 hover:bg-purple-500 rounded-lg text-[10px] font-medium transition-colors">Record Audio</button>
              </div>
            </div>
          </div>
          <textarea 
            v-else
            class="flex-1 bg-transparent border-none outline-none resize-none text-base md:text-lg placeholder:text-white/20 py-1 h-24 md:h-32"
            placeholder="Ask Anything..."
          ></textarea>
        </div>

        <div class="flex items-center justify-between">
          <div class="flex items-center gap-0.5 md:gap-1">
            <AppDropdown>
              <template #trigger>
                <InputTool icon="attach" label="Attach" class="scale-90 md:scale-100" />
              </template>
              <template #items>
                <button 
                  v-for="option in attachOptions" 
                  :key="option.id"
                  @click="selectAttach(option)"
                  class="w-full text-left px-4 py-3 text-sm transition-colors flex items-center gap-3 cursor-pointer"
                  :class="selectedAttach === option.id ? 'text-white bg-purple-600/20' : 'text-white/60 hover:bg-white/5 hover:text-white'"
                >
                  <div v-if="option.id === 'image'" class="w-4 h-4 shrink-0 opacity-60">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2" ry="2"/><circle cx="9" cy="9" r="2"/><path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21"/></svg>
                  </div>
                  <div v-else-if="option.id === 'pdf'" class="w-4 h-4 shrink-0 opacity-60">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"/><polyline points="14 2 14 8 20 8"/></svg>
                  </div>
                  <div v-else-if="option.id === 'photo'" class="w-4 h-4 shrink-0 opacity-60">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
                  </div>
                  {{ option.label }}
                </button>
              </template>
            </AppDropdown>
            <InputTool icon="settings" label="Settings" class="scale-90 md:scale-100" />
            <InputTool icon="options" label="Options" class="scale-90 md:scale-100" />
          </div>
          <div class="flex items-center gap-1.5 md:gap-2">
             <button @click="startRecording" class="p-2 md:p-2.5 rounded-xl transition-colors" :class="isRecording ? 'bg-purple-600/20 text-purple-400' : 'hover:bg-white/5 text-white/40'">
               <svg xmlns="http://www.w3.org/2000/svg" width="18" md:width="20" height="18" md:height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" x2="12" y1="19" y2="22"/></svg>
             </button>
             <button class="p-2 md:p-2.5 rounded-xl bg-purple-600 hover:bg-purple-500 transition-all shadow-lg shadow-purple-900/20 group">
               <svg xmlns="http://www.w3.org/2000/svg" width="18" md:width="20" height="18" md:height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" class="group-hover:-translate-y-0.5 transition-transform"><path d="m5 12 7-7 7 7"/><path d="M12 19V5"/></svg>
             </button>
          </div>
        </div>
      </div>

      <!-- Bottom Feature Cards -->
      <div class="max-w-5xl w-full grid grid-cols-1 md:grid-cols-3 gap-4 md:gap-6 mt-12 md:mt-16 pb-8 md:pb-12">
        <FeatureCard 
          title="Image Generator" 
          description="Create high-quality images instantly from text."
          badge="Create Image"
          icon="image"
        />
        <FeatureCard 
          title="AI Presentation" 
          description="Turn ideas into engaging, professional presentations."
          badge="Make Slides"
          icon="presentation"
        />
        <FeatureCard 
          title="Dev Assistant" 
          description="Generate clean, production ready code in seconds."
          badge="Generate Code"
          icon="code"
        />
      </div>
    </div>

    
  </main>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'
import QuickActionButton from './QuickActionButton.vue'
import InputTool from './InputTool.vue'
import FeatureCard from './FeatureCard.vue'
import AppDropdown from './AppDropdown.vue'
import VoiceWaveform from './VoiceWaveform.vue'

const isRecording = ref(false)
const recordingTime = ref(0)
let timer

const startRecording = () => {
  if (isRecording.value) return
  isRecording.value = true
  recordingTime.value = 0
  timer = setInterval(() => {
    recordingTime.value++
  }, 1000)
}

const stopRecording = () => {
  isRecording.value = false
  clearInterval(timer)
}

const formattedTime = computed(() => {
  const mins = Math.floor(recordingTime.value / 60)
  const secs = recordingTime.value % 60
  return `${mins}:${secs.toString().padStart(2, '0')}`
})

const selectedAttach = ref(null)
const attachOptions = [
  { id: 'image', label: 'Image' },
  { id: 'pdf', label: 'Document PDF' },
  { id: 'photo', label: 'Prendre une photo' }
]

const selectAttach = (option) => {
  selectedAttach.value = option.id
  // Add additional logic here if needed (e.g. triggering file input)
}

onUnmounted(() => {
  clearInterval(timer)
})
</script>

<style scoped>
@keyframes pulse-slow {
  0%, 100% { transform: scale(1); filter: brightness(1); }
  50% { transform: scale(1.05); filter: brightness(1.2); }
}

@keyframes spin-slow {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.animate-pulse-slow {
  animation: pulse-slow 4s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

.animate-spin-slow {
  animation: spin-slow 10s linear infinite;
}

.custom-scrollbar::-webkit-scrollbar {
  width: 6px;
}
.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}
.custom-scrollbar::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
}
.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.1);
}
</style>
