<template>
  <div>
    <h1 class="text-2xl font-bold text-gray-800 mb-4">Dashboard</h1>
    
    <!-- Stats Cards -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-6">
      <div class="bg-white rounded-lg shadow-md p-6">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-gray-500 text-sm">Total Users</p>
            <p class="text-2xl font-bold text-gray-800 mt-1">1,234</p>
          </div>
          <div class="text-4xl">👥</div>
        </div>
      </div>
      
      <div class="bg-white rounded-lg shadow-md p-6">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-gray-500 text-sm">Revenue</p>
            <p class="text-2xl font-bold text-gray-800 mt-1">$45,678</p>
          </div>
          <div class="text-4xl">💰</div>
        </div>
      </div>
      
      <div class="bg-white rounded-lg shadow-md p-6">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-gray-500 text-sm">Active Projects</p>
            <p class="text-2xl font-bold text-gray-800 mt-1">42</p>
          </div>
          <div class="text-4xl">📁</div>
        </div>
      </div>
      
      <div class="bg-white rounded-lg shadow-md p-6">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-gray-500 text-sm">Tasks</p>
            <p class="text-2xl font-bold text-gray-800 mt-1">89</p>
          </div>
          <div class="text-4xl">✅</div>
        </div>
      </div>
    </div>
    
    <!-- Recent Activity -->
    <div class="bg-white rounded-lg shadow-md p-6">
      <h2 class="text-xl font-semibold text-gray-800 mb-4">Recent Activity</h2>
      <div class="space-y-3">
        <div class="flex items-center p-3 bg-gray-50 rounded">
          <span class="text-2xl mr-3">📝</span>
          <div>
            <p class="text-gray-800 font-medium">New task created</p>
            <p class="text-gray-500 text-sm">2 minutes ago</p>
          </div>
        </div>
        <div class="flex items-center p-3 bg-gray-50 rounded">
          <span class="text-2xl mr-3">👤</span>
          <div>
            <p class="text-gray-800 font-medium">User John Doe registered</p>
            <p class="text-gray-500 text-sm">1 hour ago</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>
