<template>
  <Layout>
    <div class="max-w-md">
      <h2 class="text-2xl font-bold text-gray-800 mb-1">Tambah Pengguna Baru</h2>
      <p class="text-gray-400 text-sm mb-6">Kirim data via: <code class="bg-gray-100 px-1 rounded">POST https://reqres.in/api/users</code></p>

      <div class="bg-white rounded-2xl border border-gray-200 shadow-sm p-6 space-y-4">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Nama</label>
          <input
            v-model="name"
            type="text"
            placeholder="Contoh: Budi Santoso"
            class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-400 focus:border-transparent"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Pekerjaan</label>
          <input
            v-model="job"
            type="text"
            placeholder="Contoh: Frontend Developer"
            class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-400 focus:border-transparent"
          />
        </div>

        <button
          @click="createUser"
          :disabled="isLoading || !name || !job"
          class="w-full bg-blue-600 hover:bg-blue-700 disabled:bg-blue-300 text-white font-semibold py-2 rounded-lg transition-colors duration-200 flex items-center justify-center gap-2"
        >
          <svg v-if="isLoading" class="animate-spin h-4 w-4" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"/>
          </svg>
          {{ isLoading ? 'Mengirim...' : 'Tambah Pengguna' }}
        </button>

        <!-- Success Response -->
        <div v-if="response" class="bg-green-50 border border-green-200 rounded-xl p-4 text-sm">
          <p class="font-semibold text-green-700 mb-2">✅ Pengguna berhasil dibuat!</p>
          <div class="space-y-1 text-gray-600">
            <p>🆔 ID: <strong>{{ response.id }}</strong></p>
            <p>👤 Nama: <strong>{{ response.name }}</strong></p>
            <p>💼 Pekerjaan: <strong>{{ response.job }}</strong></p>
            <p>📅 Dibuat: <strong>{{ new Date(response.createdAt).toLocaleString('id-ID') }}</strong></p>
          </div>
        </div>

        <!-- Error -->
        <div v-if="errorMsg" class="bg-red-50 border border-red-200 text-red-600 rounded-xl p-4 text-sm">
          ⚠️ {{ errorMsg }}
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const name = ref('')
const job = ref('')
const response = ref(null)
const isLoading = ref(false)
const errorMsg = ref(null)

const createUser = async () => {
  isLoading.value = true
  errorMsg.value = null
  response.value = null
  try {
   const res = await axios.post('https://reqres.in/api/users', {
  name: name.value,
  job: job.value
}, {
  headers: { 'x-api-key': 'reqres-free-v1' }
})
    response.value = res.data
    name.value = ''
    job.value = ''
  } catch (err) {
    errorMsg.value = 'Gagal menambahkan user: ' + err.message
  } finally {
    isLoading.value = false
  }
}
</script>
