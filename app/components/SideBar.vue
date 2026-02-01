<template>
  <div 
    v-if="!isCollapsed" 
    class="fixed inset-0 bg-black/60 backdrop-blur-sm z-40 md:hidden transition-opacity duration-500"
    @click="$emit('close')"
  ></div>

  <aside 
    class="flex flex-col h-screen backdrop-blur-xl transition-all duration-500 cubic-bezier(0.4, 0, 0.2, 1) z-50 overflow-hidden"
    :class="[
      'fixed md:relative',
      isCollapsed ? '-translate-x-full md:translate-x-0 md:w-20' : 'translate-x-0 w-64 md:border-r md:border-white/5 lg:border-none md:bg-black/20 lg:bg-transparent md:backdrop-blur-xl lg:backdrop-none'
    ]"
  >
    <!-- On mobile, sidebar should probably have its own background since App container is displaced or we want clear contrast -->
    <div class="absolute inset-0 bg-[#0d0c11] md:bg-transparent -z-10 h-full w-full"></div>

    <!-- Logo -->
    <div class="flex items-center py-8 overflow-hidden shrink-0 transition-all duration-500"
         :class="isCollapsed ? 'px-0 justify-center' : 'px-6 gap-3'">
      <div class="shrink-0 w-8 h-8 rounded-full bg-linear-to-tr from-purple-600 to-blue-500 flex items-center justify-center shadow-lg shadow-purple-500/20 relative">
        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" class="drop-shadow-sm">
          <path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/>
        </svg>
      </div>
      <h1 
        class="text-xl font-bold tracking-tight whitespace-nowrap transition-all duration-500"
        :class="isCollapsed ? 'opacity-0 -translate-x-4 pointer-events-none w-0' : 'opacity-100 translate-x-0 w-auto'"
      >
        Cretly AI
      </h1>
    </div>

    <!-- New Chat Button -->
    <div class="px-4 mb-6 shrink-0 flex justify-center">
      <button class="flex items-center justify-center py-2.5 bg-white/5 hover:bg-white/10 border border-white/10 rounded-xl transition-all group text-[13px] relative overflow-hidden"
              :class="isCollapsed ? 'w-10 h-10 gap-0' : 'w-full px-4 gap-2.5'">
        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/40 group-hover:text-white transition-colors shrink-0"><circle cx="12" cy="12" r="10"/><path d="M12 8v8"/><path d="M8 12h8"/></svg>
        <span 
          class="whitespace-nowrap transition-all duration-500 overflow-hidden"
          :class="isCollapsed ? 'opacity-0 w-0 pointer-events-none' : 'opacity-100 w-auto ml-1'"
        >
          New Chat
        </span>
      </button>
    </div>

    <!-- Sections -->
    <div class="flex-1 space-y-8 overflow-y-auto no-scrollbar py-2"
         :class="isCollapsed ? 'px-0' : 'px-3'">
      <div>
        <h2 
          class="text-[9px] font-bold text-white/20 uppercase tracking-[0.2em] mb-3 whitespace-nowrap transition-all duration-500 overflow-hidden "
          :class="isCollapsed ? 'opacity-0 h-0 m-0' : 'opacity-100 px-4'"
        >
          Features
        </h2>
        <nav class="space-y-0.5 flex flex-col items-center">
          <NavItem icon="chat" label="Chat" :active="true" :collapsed="isCollapsed" />
          <NavItem icon="archive" label="Archived" :collapsed="isCollapsed" />
          <NavItem icon="library" label="Library" :collapsed="isCollapsed" />
        </nav>
      </div>

      <div>
        <div class="flex items-center justify-between px-4 mb-3" v-if="!isCollapsed">
          <h2 class="text-[9px] font-bold text-white/20 uppercase tracking-[0.2em] whitespace-nowrap">
            Workspaces
          </h2>
          <button class="text-white/10 hover:text-white transition-colors">
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="M12 5v14"/></svg>
          </button>
        </div>
        <nav class="space-y-0.5 flex flex-col items-center">
          <NavItem icon="folder" label="Project" secondary :collapsed="isCollapsed" />
          <NavItem icon="image" label="Image" secondary :collapsed="isCollapsed" />
          <NavItem icon="presentation" label="Slides" secondary :collapsed="isCollapsed" />
          <NavItem icon="search" label="Research" secondary :collapsed="isCollapsed" />
          <NavItem icon="image" label="Asset" secondary :collapsed="isCollapsed" />
        </nav>
      </div>
    </div>

    <!-- Upgrade Card -->
    <div class="px-4 py-4 flex justify-center border-t border-white/5" v-if="showUpgradeCard">
      <div 
        class="rounded-xl transition-all duration-500 overflow-hidden relative"
        :class="isCollapsed ? 'w-10 h-10 flex items-center justify-center bg-purple-600/20 border border-purple-500/20 text-purple-400' : 'p-3.5 bg-linear-to-b from-white/10 to-transparent border border-white/10 w-full'"
      >
        <Transition
          enter-active-class="transition ease-out duration-300 delay-150"
          enter-from-class="opacity-0 translate-y-2"
          enter-to-class="opacity-100 translate-y-0"
          leave-active-class="transition ease-in duration-200"
          leave-from-class="opacity-100 translate-y-0"
          leave-to-class="opacity-0 translate-y-2"
        >
          <div v-if="!delayedCollapsed" class="relative">
            <button 
              @click="showUpgradeCard = false"
              class="absolute -top-1 -right-1 p-1 text-white/20 hover:text-white transition-colors z-10"
              title="Dismiss"
            >
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>
            </button>
            <div class="absolute -top-12 -right-12 w-24 h-24 bg-purple-500/20 blur-3xl rounded-full"></div>
            <div class="w-7 h-7 rounded-lg bg-white/5 flex items-center justify-center mb-2.5">
               <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-purple-400"><path d="m2 4 3 12h14l3-12-6 7-4-7-4 7-6-7zm3 16h14"/></svg>
            </div>
            <h3 class="text-[13px] font-semibold mb-0.5">Upgrade to premium</h3>
            <p class="text-[9px] text-white/40 leading-relaxed mb-3">Boost productivity with seamless automation.</p>
            <button class="w-full py-2 bg-white/5 hover:bg-white/10 border border-white/10 rounded-lg text-[11px] font-semibold transition-all">
              Upgrade
            </button>
          </div>
        </Transition>
        
        <Transition
          enter-active-class="transition ease-out duration-300"
          enter-from-class="opacity-0 scale-90"
          enter-to-class="opacity-100 scale-100"
          leave-active-class="transition ease-in duration-200"
          leave-from-class="opacity-100 scale-100"
          leave-to-class="opacity-0 scale-90"
        >
          <svg v-if="isCollapsed" xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m2 4 3 12h14l3-12-6 7-4-7-4 7-6-7zm3 16h14"/></svg>
        </Transition>
      </div>
    </div>

    <!-- User Profile -->
    <div class="px-4 pb-6 flex justify-center">
      <AppDropdown align="top" class="w-full">
        <template #trigger>
          <button class="flex items-center gap-3 w-full p-2 hover:bg-white/5 rounded-xl transition-colors group">
            <div class="w-8 h-8 rounded-full bg-linear-to-br from-gray-700 to-gray-900 border border-white/10 flex items-center justify-center shrink-0 overflow-hidden">
              <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=Felix" alt="User" class="w-full h-full object-cover" />
            </div>
            <div class="flex-1 text-left overflow-hidden transition-all duration-500"
                 :class="isCollapsed ? 'opacity-0 w-0' : 'opacity-100 w-auto'">
              <p class="text-[13px] font-semibold truncate leading-none mb-1">Alex Rivier</p>
              <p class="text-[10px] text-white/30 truncate leading-none">Pro Plan</p>
            </div>
          </button>
        </template>
        <template #items>
          <div class="flex flex-col min-w-[180px]">
            <div class="px-4 py-3 border-b border-white/5">
              <p class="text-xs font-semibold text-white/80">Personal Workspace</p>
            </div>
            <button class="w-full text-left px-4 py-2.5 text-sm text-white/60 hover:bg-white/5 hover:text-white transition-colors flex items-center gap-2">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
              Profile Settings
            </button>
            <button class="w-full text-left px-4 py-2.5 text-sm text-white/60 hover:bg-white/5 hover:text-white transition-colors flex items-center gap-2">
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4"/><path d="M12 8h.01"/></svg>
              Subscription
            </button>
            <div class="border-t border-white/5 mt-1 pt-1">
              <button class="w-full text-left px-4 py-2.5 text-sm text-red-400/80 hover:bg-red-400/10 hover:text-red-400 transition-colors flex items-center gap-2">
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" x2="9" y1="12" y2="12"/></svg>
                Log out
              </button>
            </div>
          </div>
        </template>
      </AppDropdown>
    </div>
  </aside>
</template>

<script setup>
import { ref, watch } from 'vue'
import NavItem from './NavItem.vue'
import AppDropdown from './AppDropdown.vue'

const props = defineProps({
  isCollapsed: Boolean
})

const delayedCollapsed = ref(props.isCollapsed)
const showUpgradeCard = ref(true)

const emit = defineEmits(['close'])

watch(() => props.isCollapsed, (newVal) => {
  if (newVal) {
    delayedCollapsed.value = true
  } else {
    setTimeout(() => {
      delayedCollapsed.value = false
    }, 500)
  }
})
</script>

<style scoped>
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
