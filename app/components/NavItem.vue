<template>
  <a 
    href="#" 
    class="flex items-center rounded-lg transition-all duration-200 group overflow-hidden"
    :class="[
      active ? 'bg-white/10 text-white font-semibold' : 'text-white/50 hover:bg-white/5 hover:text-white',
      collapsed ? 'w-10 h-10 justify-center p-0' : 'w-full px-3 py-2 gap-2.5'
    ]"
    :title="collapsed ? label : ''"
  >
    <div class="w-4 h-4 flex items-center justify-center opacity-60 group-hover:opacity-100 transition-opacity shrink-0">
      <template v-if="icon === 'chat'">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7.9 20A9 9 0 1 0 4 16.1L2 22Z"/></svg>
      </template>
      <template v-else-if="icon === 'archive'">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="21 8 21 21 3 21 3 8"/><rect width="20" height="5" x="2" y="3"/><line x1="10" x2="14" y1="12" y2="12"/></svg>
      </template>
      <template v-else-if="icon === 'library'">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m16 6 4 14"/><path d="M12 6v14"/><path d="M8 8v12"/><path d="M4 4v16"/></svg>
      </template>
      <template v-else-if="icon === 'folder'">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 20a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.9a2 2 0 0 1-1.69-.9L9.6 3.9A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13a2 2 0 0 0 2 2Z"/></svg>
      </template>
      <template v-else-if="icon === 'image'">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2" ry="2"/><circle cx="9" cy="9" r="2"/><path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21"/></svg>
      </template>
      <template v-else-if="icon === 'presentation'">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h20"/><path d="M21 3v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V3"/><path d="m7 21 5-5 5 5"/></svg>
      </template>
      <template v-else-if="icon === 'search'">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
      </template>
    </div>
    <span 
      class="text-[13px] font-medium whitespace-nowrap transition-all duration-500 overflow-hidden"
      :class="collapsed ? 'opacity-0 w-0 -translate-x-2 pointer-events-none' : 'opacity-100 w-auto translate-x-0'"
    >
      {{ label }}
    </span>
  </a>
</template>

<script setup>
defineProps({
  icon: String,
  label: String,
  active: Boolean,
  secondary: Boolean,
  collapsed: Boolean
})
</script>
