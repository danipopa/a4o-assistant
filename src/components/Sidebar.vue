<template>
  <aside class="w-64 bg-gray-800 text-white flex flex-col">
    <!-- Logo/Brand -->
    <div class="p-4 border-b border-gray-700">
      <h2 class="text-xl font-bold">Admin Panel</h2>
    </div>
    
    <!-- Menu Items -->
    <nav class="flex-1 overflow-y-auto p-4">
      <ul class="space-y-2">
        <li v-for="item in menuItems" :key="item.id">
          <a 
            href="#" 
            @click.prevent="selectMenuItem(item)"
            :class="[
              'flex items-center px-4 py-3 rounded-lg transition-colors',
              activeItem === item.id 
                ? 'bg-blue-600 text-white' 
                : 'text-gray-300 hover:bg-gray-700 hover:text-white'
            ]"
          >
            <span class="mr-3 text-xl">{{ item.icon }}</span>
            <span>{{ item.label }}</span>
          </a>
        </li>
      </ul>
    </nav>
    
    <!-- Footer -->
    <div class="p-4 border-t border-gray-700">
      <p class="text-sm text-gray-400">v1.0.0</p>
    </div>
  </aside>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface MenuItem {
  id: string
  label: string
  icon: string
}

const emit = defineEmits(['menuSelect'])

const activeItem = ref('dashboard')

const menuItems = ref<MenuItem[]>([
  { id: 'dashboard', label: 'Dashboard', icon: '📊' },
  { id: 'kpiReplay', label: 'KPI Replay', icon: '🔄' },
  { id: 'users', label: 'Users', icon: '👥' },
  { id: 'settings', label: 'Settings', icon: '⚙️' },
  { id: 'reports', label: 'Reports', icon: '📈' },
  { id: 'analytics', label: 'Analytics', icon: '📉' },
])

const selectMenuItem = (item: MenuItem) => {
  activeItem.value = item.id
  console.log('Sidebar: Selected menu item:', item.id, item.label)
  emit('menuSelect', item.id, item.label)
}
</script>
