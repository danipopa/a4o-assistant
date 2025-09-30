<template>
  <div>
    <h1 class="text-2xl font-bold text-gray-800 mb-4">Analytics</h1>
    
    <div class="grid grid-cols-1 gap-6">
      <!-- Chart Placeholder -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-xl font-semibold text-gray-800 mb-4">Traffic Overview</h2>
        <div class="h-64 flex items-center justify-center bg-gray-50 rounded-lg">
          <div class="text-center">
            <p class="text-4xl mb-2">📊</p>
            <p class="text-gray-500">Chart will be displayed here</p>
          </div>
        </div>
      </div>
      
      <!-- Metrics -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-white rounded-lg shadow-md p-6">
          <h3 class="text-gray-500 text-sm mb-2">Page Views</h3>
          <p class="text-3xl font-bold text-gray-800">25,489</p>
          <p class="text-green-600 text-sm mt-2">↑ 12% from last month</p>
        </div>
        
        <div class="bg-white rounded-lg shadow-md p-6">
          <h3 class="text-gray-500 text-sm mb-2">Unique Visitors</h3>
          <p class="text-3xl font-bold text-gray-800">8,742</p>
          <p class="text-green-600 text-sm mt-2">↑ 8% from last month</p>
        </div>
        
        <div class="bg-white rounded-lg shadow-md p-6">
          <h3 class="text-gray-500 text-sm mb-2">Bounce Rate</h3>
          <p class="text-3xl font-bold text-gray-800">42%</p>
          <p class="text-red-600 text-sm mt-2">↓ 3% from last month</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>
