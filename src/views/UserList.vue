<template>
  <Layout>
    <div class="flex justify-between items-center mb-4">
      <h2 class="text-2xl font-bold">Daftar User</h2>
      <router-link
        to="/add"
        class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded"
      >
        + Tambah User
      </router-link>
    </div>

    <div v-if="loading" class="text-center text-gray-500 py-4">
      Memuat data pengguna...
    </div>

    <table v-else class="table-auto w-full border border-collapse text-sm">
      <thead class="bg-gray-200">
        <tr>
          <th class="px-4 py-2 border">Avatar</th>
          <th class="px-4 py-2 border">Nama</th>
          <th class="px-4 py-2 border">Email</th>
          <th class="px-4 py-2 border">Aksi</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="user in users" :key="user.id" class="hover:bg-gray-50 transition">
          <td class="px-4 py-2 border text-center">
            <img :src="user.avatar" class="w-10 h-10 rounded-full mx-auto" />
          </td>
          <td class="px-4 py-2 border">{{ user.name }}</td>
          <td class="px-4 py-2 border">{{ user.email }}</td>
          <td class="px-4 py-2 border text-center space-x-2">
            <button @click="editUser(user.id)" class="text-blue-600 hover:underline">Edit</button>
            <button @click="deleteUser(user.id)" class="text-red-600 hover:underline">Hapus</button>
          </td>
        </tr>

        <tr v-if="!users.length">
          <td colspan="4" class="text-center text-gray-400 py-4">Belum ada data user.</td>
        </tr>
      </tbody>
    </table>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'
import { API_URL } from '../api'

const users = ref([])
const loading = ref(true)
const router = useRouter()

onMounted(async () => {
  try {
    const res = await fetch(API_URL)
    users.value = await res.json()
  } catch (err) {
    console.error('Gagal mengambil data user:', err)
  } finally {
    loading.value = false
  }
})

const editUser = (id) => {
  router.push(`/edit/${id}`)
}

const deleteUser = async (id) => {
  if (confirm('Yakin ingin menghapus user ini?')) {
    await fetch(`${API_URL}/${id}`, { method: 'DELETE' })
    users.value = users.value.filter((u) => u.id !== id)
  }
}
</script>
