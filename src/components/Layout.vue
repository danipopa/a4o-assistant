<template>
  <div class="flex h-screen bg-gray-100">
    <!-- Sidebar -->
    <Sidebar @menu-select="handleMenuSelect" />
    
    <!-- Main Content Area -->
    <div class="flex-1 flex flex-col overflow-hidden">
      <!-- Navbar -->
      <Navbar />
      
      <!-- Page Content -->
      <main class="flex-1 overflow-x-hidden overflow-y-auto bg-gray-100 p-6">
        <component :is="currentComponent" />
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, markRaw } from 'vue'
import Sidebar from './Sidebar.vue'
import Navbar from './Navbar.vue'
import Dashboard from './pages/Dashboard.vue'
import KpiReplay from './pages/KpiReplay.vue'
import Users from './pages/Users.vue'
import Settings from './pages/Settings.vue'
import Reports from './pages/Reports.vue'
import Analytics from './pages/Analytics.vue'

const currentPageTitle = ref('Dashboard')
const currentComponent = ref(markRaw(Dashboard))

const pageComponents: Record<string, any> = {
  dashboard: markRaw(Dashboard),
  kpiReplay: markRaw(KpiReplay),
  users: markRaw(Users),
  settings: markRaw(Settings),
  reports: markRaw(Reports),
  analytics: markRaw(Analytics),
}

const handleMenuSelect = (menuId: string, label: string) => {
  console.log('Layout: Received menu selection:', menuId, label)
  currentPageTitle.value = label
  currentComponent.value = pageComponents[menuId] || markRaw(Dashboard)
  console.log('Layout: Current component set to:', currentComponent.value)
}
</script>
