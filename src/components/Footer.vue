<template>
  <footer class="bg-gray-900 text-white py-8 text-center">
    <div class="container mx-auto px-6">
      <p>
        &copy; 2025 {{ name }}. Dibuat dengan 
        <i class="fas fa-heart text-red-400"></i> 
        menggunakan Vue.js & Tailwind CSS (Component-based)
      </p>
    </div>
  </footer>
</template>

<script setup>
defineProps({
  name: {
    type: String,
    required: true
  }
})
</script>