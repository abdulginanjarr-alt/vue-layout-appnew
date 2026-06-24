<template>
  <Layout>
    <div class="max-w-lg">
      <RouterLink to="/users" class="text-sm text-blue-600 hover:underline mb-4 inline-block">← Kembali ke Daftar User</RouterLink>

      <div v-if="loading" class="text-blue-600 py-10">Memuat detail...</div>

      <div v-else-if="error" class="bg-red-50 border border-red-200 text-red-600 rounded-xl p-4">
        ⚠️ {{ error }}
      </div>

      <div v-else-if="user" class="bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden">
        <div class="bg-gradient-to-r from-blue-600 to-blue-400 h-24"></div>
        <div class="px-6 pb-6">
          <img :src="user.avatar" :alt="user.first_name" class="w-24 h-24 rounded-full border-4 border-white shadow-md -mt-12 mb-4" />
          <h2 class="text-2xl font-bold text-gray-800">{{ user.first_name }} {{ user.last_name }}</h2>
          <p class="text-gray-500 mb-4">{{ user.email }}</p>
          <div class="bg-gray-50 rounded-xl p-4 space-y-2 text-sm">
            <div class="flex justify-between">
              <span class="text-gray-400">ID</span>
              <span class="font-semibold">#{{ user.id }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-gray-400">Phone</span>
              <span class="font-semibold">{{ user.phone }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-gray-400">Website</span>
              <span class="font-semibold">{{ user.website }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-gray-400">Company</span>
              <span class="font-semibold">{{ user.company }}</span>
            </div>
          </div>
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
    const res = await axios.get(`https://jsonplaceholder.typicode.com/users/${userId}`)
    const u = res.data
    user.value = {
      id: u.id,
      first_name: u.name.split(' ')[0],
      last_name: u.name.split(' ').slice(1).join(' '),
      email: u.email,
      phone: u.phone,
      website: u.website,
      company: u.company.name,
      avatar: `https://i.pravatar.cc/150?img=${u.id}`
    }
  } catch (err) {
    error.value = 'User tidak ditemukan.'
  } finally {
    loading.value = false
  }
})
</script>