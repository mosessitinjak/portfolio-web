<template>
  <section id="contact" class="py-20 px-6 bg-indigo-50/30">
    <div class="container mx-auto max-w-4xl">
      <div class="text-center mb-10">
        <h2 class="text-4xl font-bold text-gray-800">
          Hubungi <span class="text-indigo-600">Saya</span>
        </h2>
        <div class="w-20 h-1 bg-indigo-500 mx-auto mt-3 rounded-full"></div>
        <p class="text-gray-600 mt-4">Tertarik bekerja sama? Kirim pesan atau temui saya di sosial media</p>
      </div>
      <div class="grid md:grid-cols-2 gap-8">
        <!-- Form -->
        <div class="bg-white p-7 rounded-2xl shadow-md">
          <form @submit.prevent="submitForm" class="space-y-5">
            <div>
              <label class="block text-gray-700 font-medium mb-1">Nama Lengkap</label>
              <input 
                type="text" 
                v-model="formData.name" 
                required 
                class="w-full border border-gray-300 rounded-xl px-4 py-3 focus:ring-2 focus:ring-indigo-300 focus:border-indigo-400 outline-none transition"
              >
            </div>
            <div>
              <label class="block text-gray-700 font-medium mb-1">Email</label>
              <input 
                type="email" 
                v-model="formData.email" 
                required 
                class="w-full border border-gray-300 rounded-xl px-4 py-3 focus:ring-2 focus:ring-indigo-300 focus:border-indigo-400 outline-none transition"
              >
            </div>
            <div>
              <label class="block text-gray-700 font-medium mb-1">Pesan</label>
              <textarea 
                rows="4" 
                v-model="formData.message" 
                required 
                class="w-full border border-gray-300 rounded-xl px-4 py-3 focus:ring-2 focus:ring-indigo-300 focus:border-indigo-400 outline-none transition"
              ></textarea>
            </div>
            <button 
              type="submit" 
              class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-3 rounded-xl transition shadow-md flex items-center justify-center gap-2"
            >
              <i class="fas fa-paper-plane"></i> Kirim Pesan
            </button>
            <p 
              v-if="alertMsg" 
              class="text-green-600 text-sm text-center bg-green-50 p-2 rounded-lg" 
              :class="{'text-red-600 bg-red-50': alertType === 'error'}"
            >
              {{ alertMsg }}
            </p>
          </form>
        </div>
        
        <!-- Info Kontak -->
        <div class="space-y-6">
          <div class="bg-white p-6 rounded-2xl shadow-md">
            <h3 class="text-xl font-bold mb-4 flex items-center gap-2">
              <i class="fas fa-address-card text-indigo-500"></i> Kontak Langsung
            </h3>
            <div class="space-y-3">
              <p class="flex items-center gap-3">
                <i class="fas fa-envelope w-6 text-indigo-500"></i> 
                <span>{{ contactEmail }}</span>
              </p>
              <p class="flex items-center gap-3">
                <i class="fab fa-whatsapp w-6 text-green-500"></i> 
                <span>{{ phoneNumber }}</span>
              </p>
            </div>
          </div>
          
          <div class="bg-white p-6 rounded-2xl shadow-md">
            <h3 class="text-xl font-bold mb-4 flex items-center gap-2">
              <i class="fas fa-share-alt text-indigo-500"></i> Sosial Media
            </h3>
            <div class="flex gap-6 flex-wrap">
              <a 
                :href="socialLinks.github" 
                target="_blank" 
                class="bg-gray-100 hover:bg-gray-200 p-3 rounded-full text-gray-700 hover:text-indigo-600 transition text-2xl"
              >
                <i class="fab fa-github"></i>
              </a>
              <a 
                :href="socialLinks.linkedin" 
                target="_blank" 
                class="bg-gray-100 hover:bg-gray-200 p-3 rounded-full text-gray-700 hover:text-indigo-600 transition text-2xl"
              >
                <i class="fab fa-linkedin-in"></i>
              </a>
              <a 
                :href="socialLinks.instagram" 
                target="_blank" 
                class="bg-gray-100 hover:bg-gray-200 p-3 rounded-full text-gray-700 hover:text-pink-500 transition text-2xl"
              >
                <i class="fab fa-instagram"></i>
              </a>
              <a 
                :href="socialLinks.twitter" 
                target="_blank" 
                class="bg-gray-100 hover:bg-gray-200 p-3 rounded-full text-gray-700 hover:text-sky-500 transition text-2xl"
              >
                <i class="fab fa-twitter"></i>
              </a>
            </div>
          </div>
          
          <div class="bg-indigo-100/40 p-6 rounded-2xl text-center">
            <i class="fas fa-map-pin text-indigo-500 text-2xl mb-2"></i>
            <p class="text-gray-700">📍 {{ location }}</p>
            <p class="text-sm text-gray-500 mt-2">Siap untuk remote / freelance / kolaborasi</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive, ref } from 'vue'

// Props
defineProps({
  contactEmail: {
    type: String,
    required: true
  },
  phoneNumber: {
    type: String,
    required: true
  },
  location: {
    type: String,
    required: true
  },
  socialLinks: {
    type: Object,
    required: true
  }
})

// Emits
const emit = defineEmits(['submit-form'])

// State
const formData = reactive({
  name: '',
  email: '',
  message: ''
})

const alertMsg = ref('')
const alertType = ref('success')

// Methods
const submitForm = () => {
  if (formData.name && formData.email && formData.message) {
    emit('submit-form', { ...formData })
    alertMsg.value = `✅ Terima kasih ${formData.name}, pesan Anda telah terkirim!`
    alertType.value = 'success'
    formData.name = ''
    formData.email = ''
    formData.message = ''
    setTimeout(() => {
      alertMsg.value = ''
    }, 4000)
  } else {
    alertMsg.value = '⚠️ Harap isi semua field sebelum mengirim.'
    alertType.value = 'error'
    setTimeout(() => {
      alertMsg.value = ''
    }, 3000)
  }
}
</script>