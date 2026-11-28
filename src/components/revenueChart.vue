<script setup>
import { ref, watch } from 'vue';
import { Line } from 'vue-chartjs';
import { Chart as ChartJS, CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend, Filler } from 'chart.js';
import { api } from '@/lib/api'
import { TrendingUp } from '@lucide/vue'

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend, Filler);

const chartData = ref(null);
const isLoading = ref(false);
const errorMessage = ref('');
const period = ref('daily');
let requestId = 0;
const periodOptions = [
  { value: 'daily', label: 'Days' },
  { value: 'weekly', label: 'Weeks' },
  { value: 'monthly', label: 'Months' },
  { value: 'yearly', label: 'Years' },
];

async function fetchRevenueData() {
  const currentRequestId = ++requestId;
  isLoading.value = true;
  errorMessage.value = '';
  try {
    const response = await api.get('/Admin/revenue-stats', {
      params: { period: period.value },
    });
    const data = response.data
    if (currentRequestId === requestId) {
      chartData.value = {
        labels: data.dates,
        datasets: [
          {
            label: 'Revenue',
            data: data.revenues,
            borderColor: '#4f46e5',
            backgroundColor: 'rgba(79, 70, 229, 0.1)',
            borderWidth: 2,
            tension: 0.4,
            fill: true,
            pointRadius: 4,
            pointBackgroundColor: '#4f46e5',
            pointBorderColor: '#fff',
            pointBorderWidth: 2
          }
        ]
      };
    }
  } catch (error) {
    if (currentRequestId === requestId) {
      errorMessage.value = error.response?.data?.message || 'Revenue data isn’t available right now.';
      chartData.value = null;
    }
    console.error('Error fetching revenue data:', error.response?.data || error.message)
  } finally {
    if (currentRequestId === requestId) isLoading.value = false;
  }
}

watch(period, fetchRevenueData, { immediate: true });

const chartOptions = {
  responsive: true,
  maintainAspectRatio: true,
  plugins: {
    legend: {
      display: true,
      labels: {
        font: { size: 14 },
        color: '#6b7280'
      }
    },
    title: {
      display: false
    }
  },
  scales: {
    y: {
      beginAtZero: true,
      ticks: {
        callback: function(value) {
          return '₱' + value.toLocaleString();
        }
      }
    }
  }
};
</script>

<template>
  <div class="bg-white rounded-lg shadow p-6">
    <div class="mb-4 flex flex-wrap items-center justify-between gap-3">
      <h2 class="flex items-center gap-2 text-lg font-semibold text-gray-900"><TrendingUp :size="19" /> Revenue trend</h2>
      <div class="inline-flex rounded-lg border border-gray-200 bg-stone-50 p-1" role="group" aria-label="Revenue trend interval">
        <button
          v-for="option in periodOptions"
          :key="option.value"
          type="button"
          :aria-pressed="period === option.value"
          :class="period === option.value ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-500 hover:text-gray-900'"
          class="rounded-md px-2.5 py-1.5 text-xs font-medium transition"
          @click="period = option.value"
        >
          {{ option.label }}
        </button>
      </div>
    </div>
    
    <div v-if="isLoading" class="text-center py-8 text-gray-500">
      Loading revenue…
    </div>
    
    <Line 
      v-else-if="chartData" 
      :data="chartData" 
      :options="chartOptions"
      style="height: 300px;"
    />
    
    <div v-else class="text-center py-8 text-gray-500" role="alert">
      {{ errorMessage || 'Revenue data isn’t available right now.' }}
    </div>
  </div>
</template>