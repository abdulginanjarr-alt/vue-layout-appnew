<template>
  <aside class="bg-gray-800 text-white w-full md:w-60 min-h-screen p-6 shadow-lg">
    <p class="text-xs font-semibold text-gray-400 uppercase tracking-widest mb-4">Menu Navigasi</p>
    <nav class="space-y-2">
      <RouterLink
        to="/"
        class="flex items-center gap-3 px-3 py-2 rounded-lg text-gray-300 hover:bg-blue-600 hover:text-white transition-colors duration-200"
        active-class="bg-blue-600 text-white"
      >
        <span>🏠</span> Home
      </RouterLink>
      <RouterLink
        to="/users"
        class="flex items-center gap-3 px-3 py-2 rounded-lg text-gray-300 hover:bg-blue-600 hover:text-white transition-colors duration-200"
        active-class="bg-blue-600 text-white"
      >
        <span>👥</span> Daftar User
      </RouterLink>
      <RouterLink
        to="/create"
        class="flex items-center gap-3 px-3 py-2 rounded-lg text-gray-300 hover:bg-blue-600 hover:text-white transition-colors duration-200"
        active-class="bg-blue-600 text-white"
      >
        <span>➕</span> Tambah User
      </RouterLink>
      <RouterLink
        to="/about"
        class="flex items-center gap-3 px-3 py-2 rounded-lg text-gray-300 hover:bg-blue-600 hover:text-white transition-colors duration-200"
        active-class="bg-blue-600 text-white"
      >
        <span>ℹ️</span> About
      </RouterLink>
    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>
