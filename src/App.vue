<template>
  <div>
    <Navbar :sections="sections" />
    <main class="pt-20">
      <Hero :profile="profile" />
      <About :about-text="aboutText" :location="location" :stats="stats" />
      <Pendidikan :education-list="educationList" />
      <Certificate :certificatesList="myCertificates" />
      <Skills :skills-list="skillsList" />
      <Contact 
        :contact-email="contactEmail" 
        :phone-number="phoneNumber" 
        :location="location"
        :social-links="socialLinks"
        @submit-form="handleContactSubmit"
      />
      <Footer :name="profile.name" />
    </main>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Pendidikan from './components/Pendidikan.vue'
import Certificate from './components/Certificate.vue'
import Skills from './components/Skills.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'

import python from './assets/sertifikat/python.png'
import microsoft from './assets/sertifikat/microsoft.png'
import brainstorm from './assets/sertifikat/brainstorm.jpeg'

// Data profil
const profile = reactive({
  name: 'Moses Fransheti Akwan Sitinjak',
})

const aboutText = ref(`Saya adalah mahasiswa jurusan Informatika yang selalu merasa tertarik dan ingin tahu lebih dalam mengenai segala hal yang berkaitan dengan dunia teknologi. Bagi saya, bidang ini tidak hanya berisi pelajaran yang harus diselesaikan, tetapi juga ruang yang luas untuk terus mencoba hal‑hal baru, mengembangkan kemampuan, serta mencari cara kerja yang lebih baik dan praktis.
 
Saya senang mencoba pengetahuan maupun alat yang belum pernah saya gunakan sebelumnya  baik itu dalam hal pemrograman, penyusunan tampilan, maupun cara menyusun sistem agar berjalan rapi dan mudah dipahami. Semangat untuk terus mencoba hal baru membuat saya lebih teliti, terbiasa mencari solusi sendiri, serta tidak ragu untuk belajar ulang jika ditemukan bagian yang belum tepat.
 
Kumpulan tugas dan hasil kerja dalam portofolio ini merupakan bagian dari proses belajar saya. Di sini saya berusaha menggabungkan pemahaman teori dengan latihan nyata, serta terus berusaha memperbaiki kualitas hasil kerja demi menjadi lebih baik lagi ke depannya.`)

const location = ref('Medan, Indonesia')
const contactEmail = ref('mosessitinjak6@gmail.com')
const phoneNumber = ref('0812 6567 3337')

// Stats untuk about
const stats = ref([
  { icon: 'fas fa-code', title: 'Pengalaman Koding', desc: '2+ tahun aktif mengembangkan web & aplikasi' },
  { icon: 'fas fa-rocket', title: 'Proyek Selesai', desc: 'portofolio & kolaborasi' },
  { icon: 'fas fa-heart', title: 'Minat Utama', desc: 'Html, CSS, Vue.js & Basis Data' }
])

// Pendidikan
const educationList = ref([
  { 
    degree: 'S1 Informatika', 
    institution: 'Universitas Satya Terra Bhinneka', 
    year: '2025- Sekarang', 
    description: 'IPK 3.45/4.00. Fokus: Pemrograman Web, Basis Data.' 
  },
  { 
    degree: 'SMA', 
    institution: 'SMA Negeri 4 Kota Tebing tinggi', 
    year: '2022 - 2025', 
    description: 'Jurusan IPA (Ilmu Pengetahuan Alam).' 
    },
  { 
    degree: 'SMP', 
    institution: 'SMP Negeri 2 Satu Atap Kota Tebing Tinggi', 
    year: '2019 - 2022',  
  },
  { 
    degree: 'SD', 
    institution: ' SD 104323 Mariah Padang Kota Tebing Tinggi', 
    year: '2014 - 2019',
 
  }
])

// Sertifikat
const myCertificates = [
  {
    title: "Introduction to Python",
    issuer: "sololearn",
    year: "2025",
    img: python,
  },
  {
    title: "Brainstorm with AI",
    issuer: "sololearn",
    year: "2025",
    img: brainstorm,
  },
  {
    title: "Microsoft Office",
    issuer: "prima maju",
    year: "2025",
    img: microsoft,
  }
]


// Skills
const skillsList = ref([
  { name: 'HTML5 & CSS3', icon: 'fab fa-html5' },
  { name: 'JavaScript (ES6+)', icon: 'fab fa-js' },
  { name: 'Tailwind CSS', icon: 'fas fa-wind' },
  { name: 'Vue.js', icon: 'fab fa-vuejs' },
  { name: 'Microsoft Office', icon: 'fas fa-file-excel' },
  { name: 'Git & Github', icon: 'fab fa-git-alt' },
  { name: 'Figma', icon: 'fab fa-figma' },
  { name: 'Python', icon: 'fab fa-python' },
])

// Social Links
const socialLinks = reactive({
  github: 'https://github.com/mosessitinjak',
  instagram: 'https://www.instagram.com/moses.sitinjak.3?igsh=MThobjVhc2VncDg5ag==',
})

// Navigasi section
const sections = ref([
  { id: 'hero', label: 'Beranda' },
  { id: 'about', label: 'Tentang' },
  { id: 'pendidikan', label: 'Pendidikan' },
  { id: 'certificate', label: 'Sertifikat' },
  { id: 'skills', label: 'Keahlian' },
  { id: 'contact', label: 'Kontak' }
])

// Handler submit contact
const handleContactSubmit = (formData) => {
  console.log('Pesan dari komponen contact:', formData)
  // Bisa ditambahkan integrasi API disini
}
</script>

<style>
* {
  scroll-behavior: smooth;
}
body {
  font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
}
</style>