<template>
  <Layout>
    <div class="max-w-lg">
      <h2 class="text-2xl font-bold text-gray-800 mb-1">Tentang Aplikasi</h2>
      <p class="text-gray-400 text-sm mb-6">Informasi project praktikum</p>

      <div class="bg-white rounded-2xl border border-gray-200 shadow-sm p-6 space-y-4">
        <div class="flex items-center gap-4">
          <div class="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center text-3xl">👥</div>
          <div>
            <h3 class="text-lg font-bold text-gray-800">UserHub App</h3>
            <p class="text-sm text-gray-500">Praktikum Pertemuan 15</p>
          </div>
        </div>

        <hr class="border-gray-100"/>

        <div class="space-y-3 text-sm text-gray-600">
          <div class="flex justify-between">
            <span class="text-gray-400">Framework</span>
            <span class="font-medium">Vue 3 + Vite</span>
          </div>
          <div class="flex justify-between">
            <span class="text-gray-400">Styling</span>
            <span class="font-medium">Tailwind CSS</span>
          </div>
          <div class="flex justify-between">
            <span class="text-gray-400">HTTP Client</span>
            <span class="font-medium">Axios</span>
          </div>
          <div class="flex justify-between">
            <span class="text-gray-400">Routing</span>
            <span class="font-medium">Vue Router 4</span>
          </div>
          <div class="flex justify-between">
            <span class="text-gray-400">API Source</span>
            <span class="font-medium text-blue-600">JSONPlaceholder</span>
          </div>
          <div class="flex justify-between">
            <span class="text-gray-400">Nama</span>
            <span class="font-medium">Abdul Ginanjar</span>
          </div>
          <div class="flex justify-between">
            <span class="text-gray-400">NIM</span>
            <span class="font-medium">D112411091</span>
          </div>
          <div class="flex justify-between">
            <span class="text-gray-400">Kelas</span>
            <span class="font-medium">IF-4A</span>
          </div>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'
</script>