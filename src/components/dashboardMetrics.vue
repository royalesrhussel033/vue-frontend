<script setup>
import { RouterLink } from 'vue-router'

defineProps({
  data: Object
});
</script>

<template>
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
    <!-- Revenue Card -->
    <RouterLink :to="{ name: 'Sales', query: { period: 'all' } }" class="group rounded-2xl border border-stone-200 bg-white p-6 shadow-sm transition hover:-translate-y-0.5 hover:border-stone-400 hover:shadow-md focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-stone-600">
      <p class="text-gray-500 text-sm">Total Revenue</p>
      <p class="text-3xl font-bold text-gray-900">₱{{ Number(data.totalRevenue).toLocaleString() }}</p>
      <p class="mt-2 text-xs text-gray-500 group-hover:text-gray-900">Lifetime sales · View sales records →</p>
    </RouterLink>

    <!-- Orders Card -->
    <RouterLink :to="{ name: 'Orders' }" class="group rounded-2xl border border-stone-200 bg-white p-6 shadow-sm transition hover:-translate-y-0.5 hover:border-stone-400 hover:shadow-md focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-stone-600">
      <p class="text-gray-500 text-sm">Total Orders</p>
      <p class="text-3xl font-bold text-gray-900">{{ data.totalOrders }}</p>
      <p class="mt-2 text-xs text-amber-700 group-hover:text-amber-900">Completed orders · {{ data.pendingOrders }} awaiting fulfillment · View orders →</p>
    </RouterLink>

    <!-- Products Card -->
    <RouterLink :to="{ name: 'manageproducts' }" class="group rounded-2xl border border-stone-200 bg-white p-6 shadow-sm transition hover:-translate-y-0.5 hover:border-stone-400 hover:shadow-md focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-stone-600">
      <p class="text-gray-500 text-sm">Products</p>
      <p class="text-3xl font-bold text-gray-900">{{ data.totalProducts }}</p>
      <p class="mt-2 text-xs text-gray-500 group-hover:text-gray-900">Pieces currently listed · Manage products →</p>
    </RouterLink>

    <!-- Users Card -->
    <RouterLink :to="{ name: 'adminCustomers' }" class="group rounded-2xl border border-stone-200 bg-white p-6 shadow-sm transition hover:-translate-y-0.5 hover:border-stone-400 hover:shadow-md focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-stone-600">
      <p class="text-gray-500 text-sm">Active Users</p>
      <p class="text-3xl font-bold text-gray-900">{{ data.activeUsers }}</p>
      <p class="mt-2 text-xs text-gray-500 group-hover:text-gray-900">Registered shoppers · View customers →</p>
    </RouterLink>
  </div>
</template>