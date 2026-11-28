<script setup>
import { computed, onMounted, ref } from 'vue'
import adminSidebar from '@/components/adminSidebar.vue'
import { api } from '@/lib/api'

const customers = ref([])
const loading = ref(true)
const error = ref('')
const printReport = () => window.print()
const formatAddress = customer => [
  customer.address, customer.city, customer.state, customer.zipcode, customer.country,
].filter(Boolean).join(', ') || '—'
const printDate = computed(() => new Date().toLocaleDateString('en-PH', {
  year: 'numeric', month: 'long', day: 'numeric',
}))

onMounted(async () => {
  try {
    const response = await api.get('/Admin/getCustomers')
    customers.value = response.data
  } catch (requestError) {
    error.value = requestError.response?.data?.message || 'We couldn’t load customer records. Please try again.'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <adminSidebar>
    <div class="w-full p-6 md:p-8">
      <header class="no-print mb-6 flex flex-col gap-4 border-b border-gray-200 pb-5 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h1 class="text-3xl font-bold text-gray-900">Customer records</h1>
          <p class="mt-1 text-sm text-gray-500">Customer contact and delivery details.</p>
        </div>
        <button type="button" class="rounded-lg bg-gray-900 px-4 py-2.5 text-sm font-semibold text-white transition hover:bg-gray-700 disabled:opacity-50" :disabled="loading || !customers.length" @click="printReport">Print customer records</button>
      </header>
      <p v-if="error" class="no-print mb-4 rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-800" role="alert">{{ error }}</p>
      <p v-if="loading" class="no-print py-8 text-center text-sm text-gray-500" role="status">Loading customer records…</p>

      <section class="print-area" aria-label="Customer records report">
        <div class="mb-5 hidden print:block">
          <h1 class="text-2xl font-bold">Customer Records</h1>
          <p class="mt-1 text-sm">{{ customers.length }} customers · Printed {{ printDate }}</p>
        </div>
        <div class="overflow-x-auto rounded-xl border border-gray-200 bg-white">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Customer</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Email</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Phone</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Address</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200">
              <tr v-for="customer in customers" :key="customer.id">
                <td class="whitespace-nowrap px-4 py-3 text-sm font-medium">{{ [customer.first_name, customer.last_name].filter(Boolean).join(' ') || 'Name not provided' }}</td>
                <td class="px-4 py-3 text-sm">{{ customer.email }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ customer.phone || '—' }}</td>
                <td class="px-4 py-3 text-sm">{{ formatAddress(customer) }}</td>
              </tr>
              <tr v-if="!loading && !customers.length">
                <td colspan="4" class="px-4 py-10 text-center text-sm text-gray-500">No customer records found.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </div>
  </adminSidebar>
</template>
