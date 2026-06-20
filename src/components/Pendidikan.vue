<template>
  <section id="pendidikan" class="py-20 px-6 bg-gradient-to-b from-gray-50 to-white">
    <div class="container mx-auto max-w-5xl">
      <div class="text-center mb-12">
        <h2 class="text-4xl font-bold text-gray-800">
          Riwayat <span class="text-indigo-600">Pendidikan</span>
        </h2>
        <div class="w-20 h-1 bg-indigo-500 mx-auto mt-3 rounded-full"></div>
      </div>
      <div class="relative border-l-4 border-indigo-200 ml-4 md:ml-8">
        <div 
          v-for="(edu, idx) in educationList" 
          :key="idx" 
          class="mb-12 ml-6 relative"
        >
          <div class="absolute -left-10 w-6 h-6 bg-indigo-500 rounded-full border-4 border-white shadow-md"></div>
          <div class="bg-white p-6 rounded-2xl shadow-md hover-lift transition-all">
            <div class="flex flex-wrap justify-between items-start gap-2">
              <h3 class="text-xl font-bold text-gray-800">{{ edu.degree }}</h3>
              <span class="bg-indigo-100 text-indigo-700 text-sm font-semibold px-3 py-1 rounded-full">
                {{ edu.year }}
              </span>
            </div>
            <p class="text-indigo-600 font-medium mt-1">
              <i class="fas fa-university mr-2"></i>{{ edu.institution }}
            </p>
            <p class="text-gray-600 mt-3">{{ edu.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  educationList: {
    type: Array,
    required: true
  }
})
</script>

<style scoped>
.hover-lift {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.hover-lift:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 25px -12px rgba(0,0,0,0.1);
}
</style>