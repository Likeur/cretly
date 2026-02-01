<template>
  <div class="flex h-screen text-white font-sans overflow-hidden relative">
    <SideBar :isCollapsed="isCollapsed" @close="isCollapsed = true" />
    <div 
      class="flex-1 flex flex-col min-w-0 transition-all duration-500"
      :class="[
        'bg-bg-dark lg:bg-transparent',
        'md:my-4 md:rounded-l-3xl md:border-l md:border-t md:border-b md:border-white/5'
      ]"
    >
      <TopHeader :isCollapsed="isCollapsed" @toggleSidebar="isCollapsed = !isCollapsed" />
      <MainContent />
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import SideBar from './components/SideBar.vue'
import TopHeader from './components/TopHeader.vue'
import MainContent from './components/MainContent.vue'

const isCollapsed = ref(false)

onMounted(() => {
  if (window.innerWidth < 768) {
    isCollapsed.value = true
  }
})
</script>
