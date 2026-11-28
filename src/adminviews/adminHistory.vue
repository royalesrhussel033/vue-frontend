<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import adminSidebar from '@/components/adminSidebar.vue'
import { api } from '@/lib/api'

const period = ref('monthly')
const dateFrom = ref('')
const dateTo = ref('')
const appliedCustomRange = ref('')
const records = ref([])
const loading = ref(false)
const error = ref('')
let requestSequence = 0
const options = [
  { value: 'daily', label: 'Daily' },
  { value: 'weekly', label: 'Weekly' },
  { value: 'monthly', label: 'Monthly' },
  { value: 'yearly', label: 'Yearly' },
  { value: 'custom', label: 'Custom range' },
  { value: 'all', label: 'All time' },
]
const hasDateRange = computed(() => Boolean(dateFrom.value && dateTo.value && dateTo.value >= dateFrom.value))
const customRangeKey = computed(() => `${dateFrom.value}:${dateTo.value}`)
const canLoad = computed(() => period.value !== 'custom' || (hasDateRange.value && appliedCustomRange.value === customRangeKey.value))
const params = () => ({
  period: period.value,
  ...(period.value === 'custom' ? { date_from: dateFrom.value, date_to: dateTo.value } : {}),
})
const formatDate = value => value ? new Date(value).toLocaleString('en-PH', {
  year: 'numeric', month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit',
}) : '—'
const money = value => Number(value || 0).toLocaleString('en-PH', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
const totalValue = computed(() => records.value.reduce((sum, record) => sum + Number(record.total || 0), 0))
const periodLabel = computed(() => period.value === 'custom' && dateFrom.value && dateTo.value
  ? `${dateFrom.value} to ${dateTo.value}`
  : options.find(option => option.value === period.value)?.label)
const printReport = () => window.print()
const applyCustomRange = () => {
  if (!hasDateRange.value) return
  appliedCustomRange.value = customRangeKey.value
  return loadHistory()
}

async function loadHistory() {
  if (!canLoad.value) {
    requestSequence++
    records.value = []
    loading.value = false
    error.value = ''
    return
  }
  const sequence = ++requestSequence
  loading.value = true
  error.value = ''
  try {
    const response = await api.get('/Admin/getHistory', { params: params() })
    if (sequence === requestSequence) records.value = response.data
  } catch (requestError) {
    if (sequence === requestSequence) {
      error.value = requestError.response?.data?.message || 'We couldn’t load transaction history. Please try again.'
    }
  } finally {
    if (sequence === requestSequence) loading.value = false
  }
}

watch([period, dateFrom, dateTo], () => {
  if (period.value !== 'custom') loadHistory()
  else if (appliedCustomRange.value !== customRangeKey.value) loadHistory()
})
onMounted(loadHistory)
</script>

<template>
  <adminSidebar>
    <div class="w-full p-6 md:p-8">
      <header class="no-print mb-4 flex flex-col gap-4 border-b border-gray-200 pb-5 lg:flex-row lg:items-end lg:justify-between">
        <div>
          <h1 class="text-3xl font-bold text-gray-900">Transaction history</h1>
          <p class="mt-1 text-sm text-gray-500">Review customer orders and their fulfillment status by date.</p>
        </div>
        <div class="flex flex-wrap items-end gap-2">
          <label class="text-xs font-medium text-gray-600">
            Period
            <select v-model="period" class="mt-1 block rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm text-gray-900">
              <option v-for="option in options" :key="option.value" :value="option.value">{{ option.label }}</option>
            </select>
          </label>
          <template v-if="period === 'custom'">
            <label class="text-xs font-medium text-gray-600">From<input v-model="dateFrom" type="date" class="mt-1 block rounded-lg border border-gray-300 px-2 py-2 text-sm text-gray-900" /></label>
            <label class="text-xs font-medium text-gray-600">To<input v-model="dateTo" type="date" :min="dateFrom" class="mt-1 block rounded-lg border border-gray-300 px-2 py-2 text-sm text-gray-900" /></label>
            <button type="button" class="rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm font-semibold text-gray-700 transition hover:bg-gray-50 disabled:opacity-50" :disabled="!hasDateRange || loading" @click="applyCustomRange">Apply</button>
          </template>
          <button type="button" class="rounded-lg bg-gray-900 px-4 py-2 text-sm font-semibold text-white transition hover:bg-gray-700 disabled:opacity-50" :disabled="loading || !canLoad || !records.length" @click="printReport">Print history</button>
        </div>
      </header>

      <p v-if="period === 'custom' && !canLoad" class="no-print mb-4 text-xs text-gray-500">Choose a valid start and end date, then apply the range.</p>

      <section class="print-area" aria-label="Transaction history report">
        <div class="mb-5 hidden print:block">
          <h1 class="text-2xl font-bold">Transaction History</h1>
          <p class="mt-1 text-sm">Period: {{ periodLabel }} · Printed {{ formatDate(new Date()) }}</p>
          <p class="mt-1 text-sm">Transactions: {{ records.length }} · Order value: ₱{{ money(totalValue) }}</p>
        </div>
        <div v-if="canLoad" class="mb-5 grid gap-3 sm:grid-cols-2">
          <article class="rounded-xl border border-gray-200 bg-white p-4">
            <p class="text-xs font-semibold uppercase tracking-wide text-gray-500">Transactions</p>
            <p class="mt-1 text-xl font-bold text-gray-900">{{ records.length }}</p>
          </article>
          <article class="rounded-xl border border-gray-200 bg-white p-4">
            <p class="text-xs font-semibold uppercase tracking-wide text-gray-500">Order value</p>
            <p class="mt-1 text-xl font-bold text-gray-900">₱{{ money(totalValue) }}</p>
          </article>
        </div>
        <p v-if="error" class="no-print mb-4 rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-800" role="alert">{{ error }}</p>
        <p v-if="loading" class="no-print py-8 text-center text-sm text-gray-500" role="status">Loading transaction history…</p>
        <div v-if="canLoad" class="overflow-x-auto rounded-xl border border-gray-200 bg-white">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Order</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Customer</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Product</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Qty</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Order total</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Status</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Placed</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Completed</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200">
              <tr v-for="record in records" :key="record.id">
                <td class="whitespace-nowrap px-4 py-3 text-sm font-medium">#{{ record.id }}</td>
                <td class="px-4 py-3 text-sm"><span class="block font-medium">{{ record.customer_name || 'Customer unavailable' }}</span><span class="text-gray-500">{{ record.customer_email }}</span></td>
                <td class="px-4 py-3 text-sm">{{ record.product_name || 'Product unavailable' }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ record.quantity }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm font-semibold">₱{{ money(record.total) }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ record.status }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ formatDate(record.created_at) }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ formatDate(record.completed_at) }}</td>
              </tr>
              <tr v-if="!loading && !records.length">
                <td colspan="8" class="px-4 py-10 text-center text-sm text-gray-500">No transactions found for this period.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </div>
  </adminSidebar>
</template>
