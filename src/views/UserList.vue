<template>
  <Layout>
    <div>
      <h2 class="text-2xl font-bold text-gray-800 mb-1">Daftar Pengguna</h2>
      <p class="text-gray-400 text-sm mb-6">Data dari: JSONPlaceholder API</p>

      <div v-if="loading" class="text-blue-600 py-10">Memuat data...</div>

      <div v-else-if="error" class="bg-red-50 border border-red-200 text-red-600 rounded-xl p-4">
        ⚠️ {{ error }}
      </div>

      <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <div v-for="user in users" :key="user.id" class="bg-white border border-gray-200 rounded-xl p-4 shadow-sm hover:shadow-md transition-shadow">
          <div class="flex items-center gap-4 mb-3">
            <img :src="user.avatar" :alt="user.first_name" class="w-14 h-14 rounded-full border-2 border-blue-200" />
            <div>
              <p class="font-semibold text-gray-800">{{ user.first_name }} {{ user.last_name }}</p>
              <p class="text-sm text-gray-500">{{ user.email }}</p>
            </div>
          </div>
          <RouterLink :to="`/users/${user.id}`" class="block text-center text-sm bg-blue-600 hover:bg-blue-700 text-white py-1.5 rounded-lg transition-colors">
            Lihat Detail →
          </RouterLink>
        </div>
      </div>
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
    const res = await axios.get('https://jsonplaceholder.typicode.com/users')
    users.value = res.data.map(u => ({
      id: u.id,
      first_name: u.name.split(' ')[0],
      last_name: u.name.split(' ').slice(1).join(' '),
      email: u.email,
      avatar: `https://i.pravatar.cc/150?img=${u.id}`
    }))
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
})
</script>