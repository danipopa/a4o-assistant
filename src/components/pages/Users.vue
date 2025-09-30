<template>
  <div>
    <h1 class="text-2xl font-bold text-gray-800 mb-4">Users</h1>
    
    <div class="bg-white rounded-lg shadow-md p-6">
      <div class="flex justify-between items-center mb-4">
        <h2 class="text-xl font-semibold text-gray-800">User Management</h2>
        <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg transition-colors">
          Add User
        </button>
      </div>
      
      <!-- Users Table -->
      <div class="overflow-x-auto">
        <table class="w-full">
          <thead>
            <tr class="border-b border-gray-200">
              <th class="text-left py-3 px-4 text-gray-600 font-semibold">Name</th>
              <th class="text-left py-3 px-4 text-gray-600 font-semibold">Email</th>
              <th class="text-left py-3 px-4 text-gray-600 font-semibold">Role</th>
              <th class="text-left py-3 px-4 text-gray-600 font-semibold">Status</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in users" :key="user.id" class="border-b border-gray-100 hover:bg-gray-50">
              <td class="py-3 px-4 text-gray-800">{{ user.name }}</td>
              <td class="py-3 px-4 text-gray-600">{{ user.email }}</td>
              <td class="py-3 px-4">
                <span class="px-3 py-1 bg-blue-100 text-blue-700 rounded-full text-sm">{{ user.role }}</span>
              </td>
              <td class="py-3 px-4">
                <span :class="[
                  'px-3 py-1 rounded-full text-sm',
                  user.status === 'active' ? 'bg-green-100 text-green-700' : 'bg-gray-100 text-gray-700'
                ]">{{ user.status }}</span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface User {
  id: number
  name: string
  email: string
  role: string
  status: string
}

const users = ref<User[]>([
  { id: 1, name: 'John Doe', email: 'john@example.com', role: 'Admin', status: 'active' },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com', role: 'User', status: 'active' },
  { id: 3, name: 'Bob Johnson', email: 'bob@example.com', role: 'User', status: 'inactive' },
])
</script>
