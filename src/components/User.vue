<template>
  <div class="users-container">
    <h2>Список пользователей</h2>

    <button @click="fetchUsers" :disabled="loading" class="refresh-btn">
      {{ loading ? 'Загрузка...' : 'Обновить' }}
    </button>

    <div v-if="loading" class="loading">Загрузка данных...</div>
    <div v-if="error" class="error">Ошибка: {{ error }}</div>

    <table v-if="!loading && !error && users.length" class="users-table">
      <thead>
      <tr>
        <th>ID</th>
        <th>Имя</th>
        <th>Почта</th>
        <th>Возраст</th>
        <th>Дата создания</th>
        <th>Дата обновления</th>
      </tr>
      </thead>
      <tbody>
      <tr v-for="user in users" :key="user.id">
        <td>{{ user.id }}</td>
        <td>{{ user.name }}</td>
        <td>{{ user.email }}</td>
        <td>{{ user.age }}</td>
        <td>{{ user.created_at }}</td>
        <td>{{ user.updated_at }}</td>
      </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import './style.css'

const users = ref([])
const loading = ref(false)
const error = ref(null)

const fetchUsers = async () => {
  try {
    loading.value = true
    error.value = null

    const response = await axios.get('http://localhost:4000/users')

    users.value = response.data

  } catch (err) {
    error.value = err.response?.data?.message || err.message || 'Произошла ошибка'
    console.error('Ошибка загрузки:', err)
  } finally {
    loading.value = false
  }
}

onMounted(fetchUsers)
</script>
