<template>
  <Layout>
    <div class="max-w-lg">
      <RouterLink to="/users" class="text-sm text-blue-600 hover:underline mb-4 inline-block">← Kembali ke Daftar User</RouterLink>

      <!-- Loading -->
      <div v-if="loading" class="flex items-center gap-3 text-blue-600 py-10">
        <svg class="animate-spin h-5 w-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"/>
        </svg>
        Memuat detail...
      </div>

      <!-- Error -->
      <div v-else-if="error" class="bg-red-50 border border-red-200 text-red-600 rounded-xl p-4">
        ⚠️ {{ error }}
      </div>

      <!-- User Card -->
      <div v-else-if="user" class="bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden">
        <div class="bg-gradient-to-r from-blue-600 to-blue-400 h-24"></div>
        <div class="px-6 pb-6">
          <img
            :src="user.avatar"
            :alt="user.first_name"
            class="w-24 h-24 rounded-full border-4 border-white shadow-md -mt-12 mb-4"
          />
          <h2 class="text-2xl font-bold text-gray-800">{{ user.first_name }} {{ user.last_name }}</h2>
          <p class="text-gray-500 mb-4">{{ user.email }}</p>

          <div class="bg-gray-50 rounded-xl p-4 space-y-2 text-sm">
            <div class="flex justify-between">
              <span class="text-gray-400">ID Pengguna</span>
              <span class="font-semibold text-gray-700">#{{ user.id }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-gray-400">Nama Depan</span>
              <span class="font-semibold text-gray-700">{{ user.first_name }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-gray-400">Nama Belakang</span>
              <span class="font-semibold text-gray-700">{{ user.last_name }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-gray-400">Email</span>
              <span class="font-semibold text-gray-700">{{ user.email }}</span>
            </div>
          </div>

          <p class="text-xs text-gray-400 mt-4 text-center">
            Data dari: <code class="bg-gray-100 px-1 rounded">GET https://reqres.in/api/users/{{ user.id }}</code>
          </p>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, RouterLink } from 'vue-router'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const route = useRoute()
const user = ref(null)
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const userId = route.params.id
    const res = await axios.get(`https://reqres.in/api/users/${userId}`)
    user.value = res.data.data
  } catch (err) {
    error.value = 'User tidak ditemukan atau terjadi kesalahan.'
  } finally {
    loading.value = false
  }
})
</script>
