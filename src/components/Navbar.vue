<template>
  <header class="bg-white shadow-sm h-16 flex items-center justify-between px-6">
    <!-- Left side - could add breadcrumbs or page title -->
    <div class="flex items-center">
      <h1 class="text-lg font-semibold text-gray-800">A4O Assistant</h1>
    </div>
    
    <!-- Right side - user menu and actions -->
    <div class="flex items-center space-x-4">
      <!-- Notifications -->
      <button class="relative p-2 text-gray-600 hover:text-gray-800 hover:bg-gray-100 rounded-lg transition-colors">
        <span class="text-xl">🔔</span>
        <span class="absolute top-1 right-1 w-2 h-2 bg-red-500 rounded-full"></span>
      </button>
      
      <!-- Search -->
      <button class="p-2 text-gray-600 hover:text-gray-800 hover:bg-gray-100 rounded-lg transition-colors">
        <span class="text-xl">🔍</span>
      </button>
      
      <!-- User Menu -->
      <div class="flex items-center space-x-3 pl-4 border-l border-gray-200">
        <div class="text-right">
          <p class="text-sm font-medium text-gray-800">{{ userName }}</p>
          <p class="text-xs text-gray-500">{{ userRole }}</p>
        </div>
        <button class="w-10 h-10 bg-blue-600 text-white rounded-full flex items-center justify-center font-semibold hover:bg-blue-700 transition-colors">
          {{ userInitials }}
        </button>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const userName = ref('Admin User')
const userRole = ref('Administrator')
const userInitials = ref('AU')
</script>
