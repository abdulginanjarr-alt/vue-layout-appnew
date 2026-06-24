<template>
  <Layout>
    <div class="max-w-2xl">
      <h2 class="text-3xl font-bold text-gray-800 mb-2">Selamat Datang di UserHub 👋</h2>
      <p class="text-gray-500 mb-8">Aplikasi manajemen pengguna berbasis Vue 3 + Tailwind CSS + reqres.in API</p>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
        <div class="bg-blue-50 border border-blue-200 rounded-xl p-5 text-center">
          <div class="text-3xl mb-1">👥</div>
          <p class="font-semibold text-blue-700">Daftar User</p>
          <p class="text-xs text-gray-500 mt-1">Lihat semua pengguna dari API</p>
        </div>
        <div class="bg-green-50 border border-green-200 rounded-xl p-5 text-center">
          <div class="text-3xl mb-1">➕</div>
          <p class="font-semibold text-green-700">Tambah User</p>
          <p class="text-xs text-gray-500 mt-1">Buat pengguna baru via POST</p>
        </div>
        <div class="bg-purple-50 border border-purple-200 rounded-xl p-5 text-center">
          <div class="text-3xl mb-1">🔍</div>
          <p class="font-semibold text-purple-700">Detail User</p>
          <p class="text-xs text-gray-500 mt-1">Lihat detail per pengguna</p>
        </div>
      </div>

      <div class="bg-white rounded-xl border border-gray-200 p-5">
        <h3 class="font-semibold text-gray-700 mb-2">📚 Konsep yang Diterapkan</h3>
        <ul class="text-sm text-gray-600 space-y-1 list-disc list-inside">
          <li>Layout dengan Header, Sidebar, dan konten utama (Pertemuan 14)</li>
          <li>Vue Router untuk navigasi SPA tanpa reload</li>
          <li>Tailwind CSS utility-first untuk styling responsif</li>
          <li>Konsumsi REST API dengan Axios — GET, POST (Pertemuan 13)</li>
          <li>Composition API (<code class="bg-gray-100 px-1 rounded">script setup</code>, <code class="bg-gray-100 px-1 rounded">ref</code>, <code class="bg-gray-100 px-1 rounded">onMounted</code>)</li>
        </ul>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'
</script>
