<template>
  <section id="certificate" class="py-20 px-6 bg-white">
    <div class="container mx-auto max-w-6xl">
      <div class="text-center mb-12">
        <h2 class="text-4xl font-bold text-gray-800">
          Sertifikasi & <span class="text-indigo-600">Penghargaan</span>
        </h2>
        <div class="w-20 h-1 bg-indigo-500 mx-auto mt-3 rounded-full"></div>
        <p class="text-gray-500 mt-4">Bukti kompetensi dan pencapaian akademik</p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
        <div 
          v-for="cert in certificatesList" 
          :key="cert.title" 
          class="cert-card bg-gray-50 hover:bg-indigo-700 group rounded-2xl overflow-hidden transition-all cursor-pointer shadow-sm border border-gray-100"
        >
          <div class="relative overflow-hidden aspect-[4/3]">
            <img 
              :src="cert.img" 
              :alt="cert.title"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
            />
            <div class="absolute top-4 right-4 bg-white/90 backdrop-blur-sm text-indigo-600 font-bold py-1 px-3 rounded-lg shadow-sm text-sm group-hover:bg-indigo-500 group-hover:text-white transition-colors">
              {{ cert.year }}
            </div>
          </div>

          <div class="p-6">
            <div class="mb-2">
              <h3 class="font-bold text-xl text-gray-800 group-hover:text-white transition-colors leading-snug">
                {{ cert.title }}
              </h3>
            </div>
            <div class="flex items-center justify-between">
              <span class="text-indigo-600 font-medium group-hover:text-indigo-200 transition-colors uppercase tracking-wider text-xs">
                {{ cert.issuer }}
              </span>
              <i class="ri-verified-badge-fill text-indigo-500 group-hover:text-white text-xl transition-colors"></i>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  certificatesList: {
    type: Array,
    required: true
  }
})
</script>

<style scoped>
.cert-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.cert-card:hover {
  transform: scale(1.03);
  background-color: #1e293b; /* Warna Slate/Dark yang sama dengan hover Skills kamu */
}

/* Menghilangkan garis halus antar elemen saat hover */
.cert-card:hover .p-6 {
  border: none;
}
</style>