<template>
  <section id="hero" class="min-h-screen flex items-center justify-center px-6 py-20 bg-gradient-to-br from-indigo-50 via-white to-purple-50">
    <div class="container mx-auto flex flex-col md:flex-row items-center justify-between gap-12">
      <div class="flex-1 text-center md:text-left">
        <div class="inline-block px-3 py-1 rounded-full bg-indigo-100 text-indigo-700 text-sm font-semibold mb-4">
          👋 Halo, Saya
        </div>
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight text-gray-900">
          {{ profile.name }}
        </h1>
        <p class="text-2xl md:text-3xl font-medium text-indigo-600 mt-3">
          {{ profile.title }}
        </p>
        <p class="text-gray-600 mt-6 max-w-lg mx-auto md:mx-0">
          {{ profile.bio }}
        </p>
        <div class="mt-8 flex gap-4 justify-center md:justify-start">
          <a href="#contact" class="px-6 py-3 bg-indigo-600 text-white rounded-xl font-semibold shadow-lg hover:bg-indigo-700 transition transform hover:scale-105 inline-flex items-center gap-2">
            Hubungi Saya <i class="fas fa-arrow-right"></i>
          </a>
          <a href="#skills" class="px-6 py-3 border border-indigo-300 text-indigo-700 rounded-xl font-semibold hover:bg-indigo-50 transition">
            Lihat Keahlian
          </a>
        </div>
      </div>
      <div class="flex-1 flex justify-center">
        <div class="relative w-64 h-64 md:w-80 md:h-80 rounded-full overflow-hidden border-8 border-white shadow-2xl bg-gradient-to-tr from-indigo-200 to-purple-200 flex items-center justify-center">
          <img :src="image" :alt="profile.name">
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import image from "./../assets/image.png";

defineProps({
  profile: {
    type: Object,
    required: true
  }
})
</script>