<template>
  <header class="h-14 flex items-center justify-between px-8">
    <div class="flex items-center gap-4">
      <!-- Sidebar Toggle -->
      <button 
        @click="$emit('toggleSidebar')"
        class="p-2 hover:bg-white/5 rounded-lg text-white/40 hover:text-white transition-colors"
        title="Toggle Sidebar"
      >
        <svg v-if="isCollapsed" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2"/><path d="M9 3v18"/></svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2"/><path d="M15 3v18"/></svg>
      </button>

      <!-- Model Selector Dropdown -->
      <AppDropdown>
        <template #trigger>
          <div class="flex items-center gap-2 px-4 py-2 bg-white/5 hover:bg-white/10 border border-white/10 rounded-xl cursor-pointer transition-all">
            <span class="text-sm font-semibold text-white/80 tabular-nums">{{ selectedModel }}</span>
            <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/40"><path d="m6 9 6 6 6-6"/></svg>
          </div>
        </template>
        <template #items>
          <div class="flex flex-col">
            <button 
              v-for="model in models" 
              :key="model"
              @click="selectModel(model)"
              class="w-full text-left px-4 py-2.5 text-sm transition-colors flex items-center justify-between group"
              :class="selectedModel === model ? 'text-white bg-purple-600/20' : 'text-white/60 hover:bg-white/5 hover:text-white'"
            >
              {{ model }}
              <svg v-if="selectedModel === model" xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" class="text-purple-400"><polyline points="20 6 9 17 4 12"/></svg>
            </button>
            <div class="border-t border-white/5 mt-1 pt-1">
              <button class="w-full text-left px-4 py-2.5 text-xs text-white/30 hover:text-white transition-colors">Manage Models</button>
            </div>
          </div>
        </template>
      </AppDropdown>
    </div>

    <!-- Right Actions -->
    <div class="flex items-center gap-3">
      <button class="flex items-center gap-2 px-4 py-2.5 bg-white/5 hover:bg-white/10 border border-white/10 rounded-xl transition-all text-sm font-semibold">
        Configuration
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/40"><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></svg>
      </button>
      
      <AppDropdown align="right">
        <template #trigger>
          <button class="flex items-center gap-2 px-4 py-2.5 bg-white/5 hover:bg-white/10 border border-white/10 rounded-xl transition-all text-sm font-semibold">
            Export
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/40"><path d="m6 9 6 6 6-6"/></svg>
          </button>
        </template>
        <template #items>
          <div class="flex flex-col">
            <button class="w-full text-left px-4 py-3 text-sm text-white/70 hover:bg-white/5 hover:text-white transition-colors flex items-center justify-between">
              PDF Document <span class="text-[10px] opacity-40">.pdf</span>
            </button>
            <button class="w-full text-left px-4 py-3 text-sm text-white/70 hover:bg-white/5 hover:text-white transition-colors flex items-center justify-between">
              Image <span class="text-[10px] opacity-40">.png</span>
            </button>
            <button class="w-full text-left px-4 py-3 text-sm text-white/70 hover:bg-white/5 hover:text-white transition-colors flex items-center justify-between">
              JSON Data <span class="text-[10px] opacity-40">.json</span>
            </button>
          </div>
        </template>
      </AppDropdown>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'
import AppDropdown from './AppDropdown.vue'

defineProps({
  isCollapsed: Boolean
})

defineEmits(['toggleSidebar'])

const selectedModel = ref('ChatGPT v4.0')
const models = ['ChatGPT v4.0', 'ChatGPT v3.5', 'Cretly AI Alpha']

const selectModel = (model) => {
  selectedModel.value = model
}
</script>
