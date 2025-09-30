<template>
  <div>
    <h1 class="text-2xl font-bold text-gray-800 mb-4">Settings</h1>
    
    <div class="bg-white rounded-lg shadow-md p-6">
      <h2 class="text-xl font-semibold text-gray-800 mb-6">Application Settings</h2>
      
      <div class="space-y-6">
        <!-- General Settings -->
        <div>
          <h3 class="text-lg font-medium text-gray-800 mb-3">General</h3>
          <div class="space-y-4">
            <div>
              <label class="block text-gray-700 font-medium mb-2">Application Name</label>
              <input 
                type="text" 
                value="A4O Assistant"
                class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
            </div>
            <div>
              <label class="block text-gray-700 font-medium mb-2">Language</label>
              <select class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option>English</option>
                <option>Spanish</option>
                <option>French</option>
              </select>
            </div>
          </div>
        </div>
        
        <!-- Notifications -->
        <div class="pt-6 border-t border-gray-200">
          <h3 class="text-lg font-medium text-gray-800 mb-3">Notifications</h3>
          <div class="space-y-3">
            <label class="flex items-center">
              <input type="checkbox" checked class="mr-3 w-4 h-4">
              <span class="text-gray-700">Email notifications</span>
            </label>
            <label class="flex items-center">
              <input type="checkbox" class="mr-3 w-4 h-4">
              <span class="text-gray-700">Push notifications</span>
            </label>
          </div>
        </div>
        
        <!-- Actions -->
        <div class="pt-6 border-t border-gray-200">
          <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg transition-colors">
            Save Changes
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>
