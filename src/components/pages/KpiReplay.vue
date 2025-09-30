<template>
  <div>
    <h1 class="text-2xl font-bold text-gray-800 mb-4">KPI Replay</h1>
    
    <!-- Time Range Selector -->
    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
      <div class="flex items-center justify-between mb-4">
        <h2 class="text-xl font-semibold text-gray-800">Replay Controls</h2>
        <div class="flex items-center space-x-3">
          <select class="px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
            <option>Last Hour</option>
            <option>Last 24 Hours</option>
            <option>Last 7 Days</option>
            <option>Last 30 Days</option>
            <option>Custom Range</option>
          </select>
          <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg transition-colors">
            ▶ Replay
          </button>
        </div>
      </div>
      
      <!-- Playback Progress -->
      <div class="mt-4">
        <div class="flex items-center justify-between text-sm text-gray-600 mb-2">
          <span>Progress</span>
          <span>{{ playbackProgress }}%</span>
        </div>
        <div class="w-full bg-gray-200 rounded-full h-2">
          <div 
            class="bg-blue-600 h-2 rounded-full transition-all duration-300"
            :style="{ width: playbackProgress + '%' }"
          ></div>
        </div>
      </div>
    </div>
    
    <!-- KPI Metrics Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-6">
      <div 
        v-for="kpi in kpiMetrics" 
        :key="kpi.id"
        class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow"
      >
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center">
            <span class="text-3xl mr-3">{{ kpi.icon }}</span>
            <div>
              <h3 class="text-gray-600 text-sm font-medium">{{ kpi.name }}</h3>
              <p class="text-2xl font-bold text-gray-800 mt-1">{{ kpi.value }}</p>
            </div>
          </div>
        </div>
        
        <!-- Trend Indicator -->
        <div class="flex items-center justify-between mt-3 pt-3 border-t border-gray-100">
          <span :class="[
            'text-sm font-medium',
            kpi.trend === 'up' ? 'text-green-600' : kpi.trend === 'down' ? 'text-red-600' : 'text-gray-600'
          ]">
            {{ kpi.trend === 'up' ? '↑' : kpi.trend === 'down' ? '↓' : '→' }} 
            {{ kpi.change }}
          </span>
          <span class="text-xs text-gray-500">vs previous period</span>
        </div>
        
        <!-- Mini Chart Placeholder -->
        <div class="mt-3 h-16 bg-gray-50 rounded flex items-end justify-around p-2">
          <div v-for="(bar, idx) in kpi.chartData" :key="idx" 
               :style="{ height: bar + '%' }"
               class="w-2 bg-blue-400 rounded-t transition-all hover:bg-blue-600">
          </div>
        </div>
      </div>
    </div>
    
    <!-- Timeline View -->
    <div class="bg-white rounded-lg shadow-md p-6">
      <h2 class="text-xl font-semibold text-gray-800 mb-4">KPI Timeline</h2>
      <div class="space-y-3">
        <div 
          v-for="event in timelineEvents" 
          :key="event.id"
          class="flex items-start p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition-colors"
        >
          <div class="flex-shrink-0 w-16 text-sm text-gray-500">
            {{ event.time }}
          </div>
          <div class="flex-1 ml-4">
            <div class="flex items-center justify-between">
              <h4 class="font-medium text-gray-800">{{ event.metric }}</h4>
              <span :class="[
                'px-3 py-1 rounded-full text-xs font-medium',
                event.status === 'normal' ? 'bg-green-100 text-green-700' : 
                event.status === 'warning' ? 'bg-yellow-100 text-yellow-700' : 
                'bg-red-100 text-red-700'
              ]">
                {{ event.status }}
              </span>
            </div>
            <p class="text-sm text-gray-600 mt-1">{{ event.description }}</p>
            <div class="flex items-center mt-2 text-sm">
              <span class="text-gray-500">Value: </span>
              <span class="font-semibold text-gray-800 ml-1">{{ event.value }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const playbackProgress = ref(45)

interface KpiMetric {
  id: number
  name: string
  icon: string
  value: string
  trend: 'up' | 'down' | 'stable'
  change: string
  chartData: number[]
}

interface TimelineEvent {
  id: number
  time: string
  metric: string
  description: string
  value: string
  status: 'normal' | 'warning' | 'critical'
}

const kpiMetrics = ref<KpiMetric[]>([
  { 
    id: 1, 
    name: 'Response Time', 
    icon: '⚡', 
    value: '124ms', 
    trend: 'down', 
    change: '-12%',
    chartData: [60, 70, 55, 80, 65, 50, 45, 60, 70, 55]
  },
  { 
    id: 2, 
    name: 'Success Rate', 
    icon: '✅', 
    value: '99.2%', 
    trend: 'up', 
    change: '+0.8%',
    chartData: [80, 82, 85, 83, 87, 90, 92, 89, 91, 94]
  },
  { 
    id: 3, 
    name: 'Throughput', 
    icon: '📊', 
    value: '1.2K/s', 
    trend: 'up', 
    change: '+15%',
    chartData: [50, 55, 60, 58, 65, 70, 75, 72, 78, 80]
  },
  { 
    id: 4, 
    name: 'Error Rate', 
    icon: '❌', 
    value: '0.8%', 
    trend: 'stable', 
    change: '0%',
    chartData: [20, 18, 22, 19, 21, 20, 19, 21, 20, 20]
  },
  { 
    id: 5, 
    name: 'Active Users', 
    icon: '👥', 
    value: '2,847', 
    trend: 'up', 
    change: '+23%',
    chartData: [65, 68, 72, 70, 75, 78, 82, 80, 85, 88]
  },
  { 
    id: 6, 
    name: 'CPU Usage', 
    icon: '💻', 
    value: '42%', 
    trend: 'down', 
    change: '-8%',
    chartData: [85, 80, 75, 78, 72, 68, 65, 62, 58, 55]
  },
])

const timelineEvents = ref<TimelineEvent[]>([
  {
    id: 1,
    time: '14:32',
    metric: 'Response Time',
    description: 'Average response time decreased significantly',
    value: '98ms',
    status: 'normal'
  },
  {
    id: 2,
    time: '14:28',
    metric: 'Success Rate',
    description: 'Success rate improved after optimization',
    value: '99.5%',
    status: 'normal'
  },
  {
    id: 3,
    time: '14:15',
    metric: 'Error Rate',
    description: 'Spike detected in error rate',
    value: '2.3%',
    status: 'warning'
  },
  {
    id: 4,
    time: '14:05',
    metric: 'Throughput',
    description: 'High traffic load detected',
    value: '1.5K/s',
    status: 'warning'
  },
  {
    id: 5,
    time: '13:50',
    metric: 'CPU Usage',
    description: 'CPU usage returned to normal levels',
    value: '45%',
    status: 'normal'
  },
])
</script>
