<template>
  <div class="flex h-screen text-white font-sans overflow-hidden">
    <SideBar :isCollapsed="isCollapsed" />
    <div class="flex-1 flex flex-col min-w-0 border-l border-t border-b border-white/5 rounded-l-3xl my-4">
      <TopHeader :isCollapsed="isCollapsed" @toggleSidebar="isCollapsed = !isCollapsed" />
      <MainContent />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import SideBar from './components/SideBar.vue'
import TopHeader from './components/TopHeader.vue'
import MainContent from './components/MainContent.vue'

const isCollapsed = ref(false)
</script>
