<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { storeToRefs } from 'pinia'
import { useRoute } from 'vue-router'
import adminSidebar from '@/components/adminSidebar.vue'
import { orderStore } from '@/stores/orders'

const salesStore = orderStore()
const route = useRoute()
const { sales, salesSummary, salesLoading, salesError } = storeToRefs(salesStore)
const periodOptions = [
  { value: 'daily', label: 'Daily' },
  { value: 'weekly', label: 'Weekly' },
  { value: 'monthly', label: 'Monthly' },
  { value: 'yearly', label: 'Yearly' },
  { value: 'custom', label: 'Custom range' },
  { value: 'all', label: 'All time' },
]
const initialPeriod = periodOptions.some(option => option.value === route.query.period) ? route.query.period : 'monthly'
const period = ref(initialPeriod)
const dateFrom = ref('')
const dateTo = ref('')
const appliedCustomRange = ref('')

const hasDateRange = computed(() => Boolean(dateFrom.value && dateTo.value && dateTo.value >= dateFrom.value))
const customRangeKey = computed(() => `${dateFrom.value}:${dateTo.value}`)
const canLoad = computed(() => period.value !== 'custom' || (hasDateRange.value && appliedCustomRange.value === customRangeKey.value))
const filterParams = () => ({
  period: period.value,
  ...(period.value === 'custom' ? { date_from: dateFrom.value, date_to: dateTo.value } : {}),
})
const loadSales = () => {
  if (!canLoad.value) return salesStore.invalidateAdminSales()
  return salesStore.fetchAdminSales(filterParams())
}
const applyCustomRange = () => {
  if (!hasDateRange.value) return
  appliedCustomRange.value = customRangeKey.value
  return salesStore.fetchAdminSales(filterParams())
}
const formatDate = value => new Date(value).toLocaleString('en-PH', {
  year: 'numeric', month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit',
})
const money = value => Number(value || 0).toLocaleString('en-PH', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
const reportPeriod = computed(() => period.value === 'custom' && dateFrom.value && dateTo.value
  ? `${dateFrom.value} to ${dateTo.value}`
  : periodOptions.find(option => option.value === period.value)?.label)
const printReport = () => window.print()

watch([period, dateFrom, dateTo], () => {
  if (period.value !== 'custom') loadSales()
  else if (appliedCustomRange.value !== customRangeKey.value) salesStore.invalidateAdminSales()
})
onMounted(loadSales)
</script>

<template>
  <adminSidebar>
    <div class="w-full p-6 md:p-8">
      <header class="no-print mb-4 flex flex-col gap-4 border-b border-gray-200 pb-5 lg:flex-row lg:items-end lg:justify-between">
        <div>
          <h1 class="text-3xl font-bold text-gray-900">Sales records</h1>
          <p class="mt-1 text-sm text-gray-500">Review completed sales, items sold, and payment status.</p>
        </div>
        <div class="flex flex-wrap items-end gap-2">
          <label class="text-xs font-medium text-gray-600">
            Period
            <select v-model="period" class="mt-1 block rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm text-gray-900">
              <option v-for="option in periodOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
            </select>
          </label>
          <template v-if="period === 'custom'">
            <label class="text-xs font-medium text-gray-600">From<input v-model="dateFrom" type="date" class="mt-1 block rounded-lg border border-gray-300 px-2 py-2 text-sm text-gray-900" /></label>
            <label class="text-xs font-medium text-gray-600">To<input v-model="dateTo" type="date" :min="dateFrom" class="mt-1 block rounded-lg border border-gray-300 px-2 py-2 text-sm text-gray-900" /></label>
            <button type="button" class="rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm font-semibold text-gray-700 transition hover:bg-gray-50 disabled:opacity-50" :disabled="!hasDateRange || salesLoading" @click="applyCustomRange">Apply</button>
          </template>
          <button type="button" class="rounded-lg bg-gray-900 px-4 py-2 text-sm font-semibold text-white transition hover:bg-gray-700 disabled:opacity-50" :disabled="salesLoading || !canLoad || !sales.length" @click="printReport">
            Print report
          </button>
        </div>
      </header>

      <p v-if="period === 'custom' && !canLoad" class="no-print mb-4 text-xs text-gray-500">Choose a valid start and end date, then apply the range.</p>

      <section class="print-area" aria-label="Sales report">
        <div class="mb-5 hidden print:block">
          <h1 class="text-2xl font-bold">Sales Report</h1>
          <p class="mt-1 text-sm">Period: {{ reportPeriod }} · Printed {{ formatDate(new Date()) }}</p>
        </div>

        <div class="mb-5 grid gap-3 sm:grid-cols-3">
          <article class="rounded-xl border border-gray-200 bg-white p-4">
            <p class="text-xs font-semibold uppercase tracking-wide text-gray-500">Total sales</p>
            <p class="mt-1 text-xl font-bold text-gray-900">₱{{ money(salesSummary.total_sales) }}</p>
          </article>
          <article class="rounded-xl border border-gray-200 bg-white p-4">
            <p class="text-xs font-semibold uppercase tracking-wide text-gray-500">Transactions</p>
            <p class="mt-1 text-xl font-bold text-gray-900">{{ salesSummary.transactions }}</p>
          </article>
          <article class="rounded-xl border border-gray-200 bg-white p-4">
            <p class="text-xs font-semibold uppercase tracking-wide text-gray-500">Items sold</p>
            <p class="mt-1 text-xl font-bold text-gray-900">{{ salesSummary.items_sold }}</p>
          </article>
        </div>

        <p v-if="salesError" class="no-print mb-4 rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-800" role="alert">{{ salesError }}</p>
        <div v-if="salesLoading" class="no-print py-8 text-center text-sm text-gray-500" role="status">Loading sales records…</div>

        <div v-if="canLoad" class="overflow-x-auto rounded-xl border border-gray-200 bg-white">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Sale / Order</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Customer / Product</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Quantity</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Total earnings</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Payment status</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Date</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200">
              <tr v-for="sale in sales" :key="sale.id">
                <td class="whitespace-nowrap px-4 py-3 text-sm">#{{ sale.id }} / #{{ sale.order_id }}</td>
                <td class="px-4 py-3 text-sm"><span class="block font-medium">{{ sale.customer_name || sale.customer_email || 'Customer unavailable' }}</span><span class="text-gray-500">{{ sale.product_name || `Product #${sale.product_id}` }}</span></td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ sale.quantity }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm font-semibold">₱{{ money(sale.total_price) }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ sale.payment_status || 'Not recorded' }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ formatDate(sale.created_at) }}</td>
              </tr>
              <tr v-if="!salesLoading && !sales.length">
                <td colspan="6" class="px-4 py-10 text-center text-sm text-gray-500">No sales found for this period.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </div>
  </adminSidebar>
</template>
