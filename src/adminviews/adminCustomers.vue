<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import adminSidebar from '@/components/adminSidebar.vue'
import { api } from '@/lib/api'

const customers = ref([])
const printCustomers = ref(null)
const loading = ref(false)
const printing = ref(false)
const error = ref('')
const search = ref('')
const currentPage = ref(1)
const lastPage = ref(1)
const totalCustomers = ref(0)
const verifiedCustomers = ref(0)
let requestSequence = 0
let searchTimer
const printReport = async () => {
  printing.value = true
  try {
    const response = await api.get('/Admin/getCustomers', {
      params: { search: search.value.trim() || undefined, export: 1 },
    })
    printCustomers.value = response.data.data
    await nextTick()
    window.addEventListener('afterprint', () => {
      printCustomers.value = null
      printing.value = false
    }, { once: true })
    window.print()
  } catch (requestError) {
    error.value = requestError.response?.data?.message || 'We couldn’t prepare customer records for printing.'
    printing.value = false
  }
}
const formatAddress = customer => [
  customer.address, customer.city, customer.state, customer.zipcode, customer.country,
].filter(Boolean).join(', ') || '—'
const printDate = computed(() => new Date().toLocaleDateString('en-PH', {
  year: 'numeric', month: 'long', day: 'numeric',
}))
const formatDate = value => new Date(value).toLocaleDateString('en-PH', {
  year: 'numeric', month: 'short', day: 'numeric',
})

async function loadCustomers() {
  const sequence = ++requestSequence
  loading.value = true
  error.value = ''
  try {
    const response = await api.get('/Admin/getCustomers', {
      params: { page: currentPage.value, search: search.value.trim() || undefined },
    })
    if (sequence !== requestSequence) return
    customers.value = response.data.data
    currentPage.value = response.data.current_page
    lastPage.value = response.data.last_page
    totalCustomers.value = response.data.total
    verifiedCustomers.value = response.data.verified_customers
  } catch (requestError) {
    if (sequence === requestSequence) {
      error.value = requestError.response?.data?.message || 'We couldn’t load customer records. Please try again.'
    }
  } finally {
    if (sequence === requestSequence) loading.value = false
  }
}

function changePage(page) {
  if (page < 1 || page > lastPage.value) return
  currentPage.value = page
  loadCustomers()
}

watch(search, () => {
  clearTimeout(searchTimer)
  currentPage.value = 1
  searchTimer = setTimeout(loadCustomers, 250)
})

onMounted(loadCustomers)
onUnmounted(() => {
  clearTimeout(searchTimer)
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
        <button type="button" class="rounded-lg bg-gray-900 px-4 py-2.5 text-sm font-semibold text-white transition hover:bg-gray-700 disabled:opacity-50" :disabled="loading || printing || !totalCustomers" @click="printReport">{{ printing ? 'Preparing…' : 'Print customer records' }}</button>
      </header>
      <div class="no-print mb-6 grid gap-3 sm:grid-cols-2">
        <article class="rounded-xl border border-gray-200 bg-white p-4">
          <p class="text-xs font-semibold uppercase tracking-wide text-gray-500">Registered customers</p>
          <p class="mt-1 text-2xl font-bold text-gray-900">{{ totalCustomers }}</p>
        </article>
        <article class="rounded-xl border border-gray-200 bg-white p-4">
          <p class="text-xs font-semibold uppercase tracking-wide text-gray-500">Verified accounts<span v-if="search"> matching search</span></p>
          <p class="mt-1 text-2xl font-bold text-gray-900">{{ verifiedCustomers }}</p>
        </article>
      </div>
      <div class="no-print mb-4 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <label class="relative block w-full sm:max-w-sm">
          <span class="sr-only">Search customers</span>
          <input v-model="search" type="search" placeholder="Search name, email, or phone" class="w-full rounded-xl border border-gray-200 bg-white px-4 py-3 text-sm shadow-sm outline-none transition focus:border-stone-500 focus:ring-2 focus:ring-stone-200" />
        </label>
        <p class="text-sm text-gray-500">{{ totalCustomers }} {{ totalCustomers === 1 ? 'customer' : 'customers' }}<span v-if="search"> matching “{{ search }}”</span></p>
      </div>
      <p v-if="error" class="no-print mb-4 rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-800" role="alert">{{ error }}</p>
      <p v-if="loading" class="no-print py-8 text-center text-sm text-gray-500" role="status">Loading customer records…</p>

      <section class="print-area" aria-label="Customer records report">
        <div class="mb-5 hidden print:block">
          <h1 class="text-2xl font-bold">Customer Records</h1>
          <p class="mt-1 text-sm">{{ printCustomers?.length ?? totalCustomers }} customers<span v-if="search"> matching “{{ search }}”</span> · Printed {{ printDate }}</p>
        </div>
        <div v-if="!loading || customers.length" class="overflow-x-auto rounded-xl border border-gray-200 bg-white">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Customer</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Email</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Phone</th>
                <th class="px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Address</th>
                <th class="no-print px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Orders</th>
                <th class="no-print px-4 py-3 text-left text-xs font-semibold uppercase tracking-wide text-gray-500">Account</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200">
              <tr v-for="customer in (printCustomers ?? customers)" :key="customer.id">
                <td class="whitespace-nowrap px-4 py-3 text-sm font-medium">{{ [customer.first_name, customer.last_name].filter(Boolean).join(' ') || 'Name not provided' }}</td>
                <td class="px-4 py-3 text-sm">{{ customer.email }}</td>
                <td class="whitespace-nowrap px-4 py-3 text-sm">{{ customer.phone || '—' }}</td>
                <td class="px-4 py-3 text-sm">{{ formatAddress(customer) }}</td>
                <td class="no-print px-4 py-3 text-sm">{{ customer.orders_count }}</td>
                <td class="no-print px-4 py-3 text-sm">
                  <span :class="customer.email_verified_at ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-700'" class="inline-flex rounded-full px-2.5 py-1 text-xs font-semibold">
                    {{ customer.email_verified_at ? 'Verified' : 'Unverified' }}
                  </span>
                  <span class="mt-1 block text-xs text-gray-500">Joined {{ formatDate(customer.created_at) }}</span>
                </td>
              </tr>
              <tr v-if="!loading && !customers.length">
                <td colspan="6" class="px-4 py-10 text-center text-sm text-gray-500">{{ search ? 'No customers match your search.' : 'No customer records found.' }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-if="lastPage > 1" class="no-print mt-4 flex flex-wrap items-center justify-between gap-3">
          <p class="text-sm text-gray-500">Page {{ currentPage }} of {{ lastPage }}</p>
          <div class="flex gap-2">
            <button type="button" :disabled="currentPage === 1 || loading" class="rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm font-medium disabled:opacity-50" @click="changePage(currentPage - 1)">Previous</button>
            <button type="button" :disabled="currentPage === lastPage || loading" class="rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm font-medium disabled:opacity-50" @click="changePage(currentPage + 1)">Next</button>
          </div>
        </div>
      </section>
    </div>
  </adminSidebar>
</template>
