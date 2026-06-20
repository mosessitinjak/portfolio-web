<template>
  <section id="about" class="py-20 px-6 bg-white">
    <div class="container mx-auto max-w-5xl">
      <div class="text-center mb-12">
        <h2 class="text-4xl font-bold text-gray-800">
          Tentang <span class="text-indigo-600">Saya</span>
        </h2>
        <div class="w-20 h-1 bg-indigo-500 mx-auto mt-3 rounded-full"></div>
      </div>
      <div class="grid md:grid-cols-2 gap-12 items-start">
        <div class="bg-gray-50 p-6 rounded-2xl shadow-sm">
          <i class="fas fa-quote-left text-indigo-400 text-3xl mb-3"></i>
          <p class="text-gray-700 leading-relaxed text-lg">{{ aboutText }}</p>
          <div class="mt-6 flex items-center gap-3 text-indigo-600">
            <i class="fas fa-map-marker-alt"></i>
            <span>{{ location }}</span>
          </div>
        </div>
        <div class="space-y-4">
          <div 
            v-for="stat in stats" 
            :key="stat.title" 
            class="flex items-center gap-4 p-3 rounded-xl bg-indigo-50/40"
          >
            <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center text-indigo-600">
              <i :class="stat.icon + ' text-xl'"></i>
            </div>
            <div>
              <h3 class="font-bold">{{ stat.title }}</h3>
              <p class="text-gray-600">{{ stat.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  aboutText: {
    type: String,
    required: true
  },
  location: {
    type: String,
    required: true
  },
  stats: {
    type: Array,
    required: true
  }
})
</script>