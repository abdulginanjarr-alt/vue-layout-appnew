<template>
  <Layout>
    <div>
      <h2 class="text-2xl font-bold text-gray-800 mb-1">Daftar Pengguna</h2>
      <p class="text-gray-400 text-sm mb-6">Data dari: <code class="bg-gray-100 px-1 rounded">GET https://reqres.in/api/users</code></p>

      <!-- Loading State -->
      <div v-if="loading" class="flex items-center gap-3 text-blue-600 py-10">
        <svg class="animate-spin h-5 w-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"/>
        </svg>
        Memuat data...
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="bg-red-50 border border-red-200 text-red-600 rounded-xl p-4">
        ⚠️ Gagal mengambil data: {{ error }}
      </div>

      <!-- User Grid -->
      <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <div
          v-for="user in users"
          :key="user.id"
          class="bg-white border border-gray-200 rounded-xl p-4 shadow-sm hover:shadow-md transition-shadow duration-200"
        >
          <div class="flex items-center gap-4 mb-3">
            <img :src="user.avatar" :alt="user.first_name" class="w-14 h-14 rounded-full border-2 border-blue-200" />
            <div>
              <p class="font-semibold text-gray-800">{{ user.first_name }} {{ user.last_name }}</p>
              <p class="text-sm text-gray-500">{{ user.email }}</p>
            </div>
          </div>
          <RouterLink
            :to="`/users/${user.id}`"
            class="block text-center text-sm bg-blue-600 hover:bg-blue-700 text-white py-1.5 rounded-lg transition-colors"
          >
            Lihat Detail →
          </RouterLink>
        </div>
      </div>

      <!-- Pagination Info -->
      <p v-if="!loading && !error" class="text-xs text-gray-400 mt-6 text-right">
        Menampilkan {{ users.length }} pengguna dari halaman 1
      </p>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const users = ref([])
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const res = await axios.get('https://reqres.in/api/users')
    users.value = res.data.data
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
})
</script>
