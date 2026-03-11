<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head } from '@inertiajs/vue3';
</script>

<template>
  <Head title="Home" />

  <AuthenticatedLayout>
    <template #header>
      <h2 class="text-xl font-semibold leading-tight text-gray-800">Home</h2>
    </template>

    <div class="py-12">
      <div class="container mx-auto px-10">
        <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
          <div class="text-gray-900">Welcome to the main authenticated home page.</div>
        </div>
      </div>
    </div>
  </AuthenticatedLayout>
</template>
