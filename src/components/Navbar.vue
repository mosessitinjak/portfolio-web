<template>
  <header class="fixed top-0 w-full bg-white/80 backdrop-blur-md shadow-sm z-50 transition-all duration-300">
    <div class="container mx-auto px-6 py-4 flex justify-between items-center flex-wrap">
      <a href="#" class="text-2xl font-bold bg-gradient-to-r from-indigo-600 to-purple-600 bg-clip-text text-transparent">
        Portofolio<span class="text-indigo-600">.</span>
      </a>
      <nav class="space-x-6 text-gray-700 font-medium hidden md:block">
        <a 
          v-for="sec in sections" 
          :key="sec.id" 
          :href="'#'+sec.id" 
          class="hover:text-indigo-600 transition"
        >
          {{ sec.label }}
        </a>
      </nav>
      <div class="md:hidden">
        <button @click="toggleMobile" class="text-gray-700 focus:outline-none text-2xl">
          <i :class="mobileOpen ? 'fas fa-times' : 'fas fa-bars'"></i>
        </button>
      </div>
    </div>
    <!-- Mobile menu -->
    <div v-if="mobileOpen" class="md:hidden bg-white/95 backdrop-blur-lg px-6 pt-2 pb-4 shadow-lg border-t border-gray-100">
      <div class="flex flex-col space-y-3">
        <a 
          v-for="sec in sections" 
          :key="sec.id" 
          :href="'#'+sec.id" 
          @click="closeMenu" 
          class="py-2 text-gray-700 hover:text-indigo-600 font-medium"
        >
          {{ sec.label }}
        </a>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'

// Props
defineProps({
  sections: {
    type: Array,
    required: true
  }
})

// State
const mobileOpen = ref(false)

// Methods
const toggleMobile = () => {
  mobileOpen.value = !mobileOpen.value
}

const closeMenu = () => {
  mobileOpen.value = false
}
</script>