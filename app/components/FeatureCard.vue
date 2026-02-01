<template>
  <div class="p-6 rounded-2xl bg-white/5 border border-white/5 hover:border-white/10 hover:bg-white/10 transition-all group flex flex-col h-full">
    <div class="flex items-center justify-between mb-6">
      <div class="w-10 h-10 rounded-xl bg-white/5 flex items-center justify-center group-hover:bg-purple-500/20 transition-colors">
        <template v-if="icon === 'image'">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/60 group-hover:text-purple-400 transition-colors"><rect width="18" height="18" x="3" y="3" rx="2" ry="2"/><circle cx="9" cy="9" r="2"/><path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21"/></svg>
        </template>
        <template v-else-if="icon === 'presentation'">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/60 group-hover:text-purple-400 transition-colors"><path d="M2 3h20"/><path d="M21 3v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V3"/><path d="m7 21 5-5 5 5"/></svg>
        </template>
        <template v-else-if="icon === 'code'">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/60 group-hover:text-purple-400 transition-colors"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
        </template>
      </div>
      <span class="px-2.5 py-1 rounded-lg bg-white/5 text-[10px] font-semibold uppercase tracking-wider text-white/40 group-hover:bg-white/10 group-hover:text-white transition-all">{{ badge }}</span>
    </div>
    <h3 class="text-lg font-semibold mb-2 group-hover:text-white transition-colors">{{ title }}</h3>
    <p class="text-sm text-white/40 leading-relaxed group-hover:text-white/60 transition-colors">{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  description: String,
  badge: String,
  icon: String
})
</script>
