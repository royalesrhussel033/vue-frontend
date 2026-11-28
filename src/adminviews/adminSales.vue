<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { storeToRefs } from 'pinia'
import adminSidebar from '@/components/adminSidebar.vue'
import { orderStore } from '@/stores/orders'

const salesStore = orderStore()
const { sales, salesSummary, salesLoading, salesError } = storeToRefs(salesStore)
const period = ref('monthly')
const dateFrom = ref('')
const dateTo = ref('')
const periodOptions = [
  { value: 'daily', label: 'Daily' },
  { value: 'weekly', label: 'Weekly' },
  { value: 'monthly', label: 'Monthly' },
  { value: 'yearly', label: 'Yearly' },
  { value: 'custom', label: 'Custom range' },
  { value: 'all', label: 'All time' },
]

const canLoad = computed(() => period.value !== 'custom' || (dateFrom.value && dateTo.value))
const filterParams = () => ({
  period: period.value,
  ...(period.value === 'custom' ? { date_from: dateFrom.value, date_to: dateTo.value } : {}),
})
const loadSales = () => {
  if (!canLoad.value) return salesStore.invalidateAdminSales()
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

watch([period, dateFrom, dateTo], loadSales)
onMounted(loadSales)
</script>

<template>
  <adminSidebar>
    <div class="w-full p-6 md:p-8">
      <header class="no-print mb-6 flex flex-col gap-4 border-b border-gray-200 pb-5 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h1 class="text-3xl font-bold text-gray-900">Sales records</h1>
          <p class="mt-1 text-sm text-gray-500">Review completed sales, items sold, and payment status.</p>
        </div>
        <button type="button" class="rounded-lg bg-gray-900 px-4 py-2.5 text-sm font-semibold text-white transition hover:bg-gray-700 disabled:opacity-50" :disabled="salesLoading || !canLoad || !sales.length" @click="printReport">
          Print report
        </button>
      </header>

      <section class="no-print mb-6 flex flex-wrap items-end gap-3 rounded-xl border border-gray-200 bg-white p-4">
        <label class="min-w-48 text-sm font-medium text-gray-700">
          Date range
          <select v-model="period" class="mt-1 block w-full rounded-lg border border-gray-300 bg-white px-3 py-2">
            <option v-for="option in periodOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
          </select>
        </label>
        <template v-if="period === 'custom'">
          <label class="text-sm font-medium text-gray-700">From<input v-model="dateFrom" type="date" class="mt-1 block rounded-lg border border-gray-300 px-3 py-2" /></label>
          <label class="text-sm font-medium text-gray-700">To<input v-model="dateTo" type="date" :min="dateFrom" class="mt-1 block rounded-lg border border-gray-300 px-3 py-2" /></label>
          <p v-if="!canLoad" class="text-xs text-gray-500">Choose both dates to apply this range.</p>
        </template>
      </section>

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
