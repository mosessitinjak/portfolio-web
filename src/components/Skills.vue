<template>
  <section id="skills" class="py-20 px-6 bg-white">
    <div class="container mx-auto max-w-5xl">
      <div class="text-center mb-12">
        <h2 class="text-4xl font-bold text-gray-800">
          Keahlian & <span class="text-indigo-600">Teknologi</span>
        </h2>
        <div class="w-20 h-1 bg-indigo-500 mx-auto mt-3 rounded-full"></div>
        <p class="text-gray-500 mt-4">Tools dan framework yang sering saya gunakan</p>
      </div>
      <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-6">
        <div 
          v-for="skill in skillsList" 
          :key="skill.name" 
          class="skill-badge bg-gray-100 hover:bg-indigo-700 hover:text-white group p-5 rounded-2xl text-center transition-all cursor-default shadow-sm"
        >
          <i :class="skill.icon + ' text-4xl mb-3 inline-block text-indigo-600 group-hover:text-white transition'"></i>
          <h3 class="font-semibold text-lg">{{ skill.name }}</h3>
          <p class="text-xs text-gray-500 group-hover:text-indigo-100">{{ skill.level }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  skillsList: {
    type: Array,
    required: true
  }
})
</script>

<style scoped>
.skill-badge {
  transition: all 0.2s;
}
.skill-badge:hover {
  transform: scale(1.03);
  background-color: #1e293b;
  color: white;
}
</style>