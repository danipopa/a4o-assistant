<template>
  <div>
    <h1 class="text-2xl font-bold text-gray-800 mb-4">Reports</h1>
    
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-xl font-semibold text-gray-800 mb-4">Monthly Report</h2>
        <div class="space-y-3">
          <div class="flex justify-between items-center p-3 bg-gray-50 rounded">
            <span class="text-gray-700">January 2025</span>
            <button class="text-blue-600 hover:text-blue-700">Download</button>
          </div>
          <div class="flex justify-between items-center p-3 bg-gray-50 rounded">
            <span class="text-gray-700">February 2025</span>
            <button class="text-blue-600 hover:text-blue-700">Download</button>
          </div>
          <div class="flex justify-between items-center p-3 bg-gray-50 rounded">
            <span class="text-gray-700">March 2025</span>
            <button class="text-blue-600 hover:text-blue-700">Download</button>
          </div>
        </div>
      </div>
      
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-xl font-semibold text-gray-800 mb-4">Generate Report</h2>
        <div class="space-y-4">
          <div>
            <label class="block text-gray-700 font-medium mb-2">Report Type</label>
            <select class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option>Sales Report</option>
              <option>User Activity</option>
              <option>Financial Summary</option>
            </select>
          </div>
          <div>
            <label class="block text-gray-700 font-medium mb-2">Date Range</label>
            <input 
              type="date"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
          </div>
          <button class="w-full bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg transition-colors">
            Generate
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>
