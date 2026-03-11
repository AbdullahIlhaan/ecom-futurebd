<script setup>
import { ref } from 'vue';
import { Link } from '@inertiajs/vue3';
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome';
import { faCamera } from '@fortawesome/free-regular-svg-icons';
import ApplicationLogo from '@/Components/ApplicationLogo.vue';

const query = ref('');
const country = ref('China');
</script>

<template>
  <header class="bg-white">
    <!-- Main header -->
    <div class="container mx-auto px-10">
      <div class="flex items-center py-4 gap-4">
        <!-- Logo -->
        <div class="flex-shrink-0">
          <Link href="/">
            <ApplicationLogo class="h-10 w-auto" />
          </Link>
        </div>

        <!-- Search (center) -->
        <div class="flex-1">
          <form class="w-full">
            <div class="flex items-center border-2 border-brand rounded overflow-hidden">
              <div class="hidden sm:flex items-center px-3 bg-white">
                <select v-model="country" class="bg-transparent text-sm border-none outline-none focus:ring-0 focus:border-none appearance-none">
                  <option>China</option>
                  <option>Bangladesh</option>
                </select>
              </div>

              <div class="flex items-center flex-1 px-3">
                <input
                    v-model="query"
                    type="search"
                    placeholder="Search by link, keyword, or category"
                    class="w-full text-sm placeholder-gray-400 border-none outline-none focus:ring-0 focus:border-none"
                    >
                <button type="button" class="hidden sm:inline-flex items-center ms-2 text-gray-500">
                  <!-- camera icon -->
                  <FontAwesomeIcon :icon="faCamera" />
                </button>
              </div>

              <div class="flex-shrink-0">
                <button type="submit" class="bg-orange-500 hover:bg-orange-600 text-white px-4 py-2 text-sm">
                  Search
                </button>
              </div>
            </div>
          </form>
        </div>

        <!-- Right icons -->
        <div class="flex items-center space-x-4">
          <button class="hidden sm:inline-flex items-center text-gray-600 hover:text-gray-800">
            <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
          </button>

          <Link href="#" class="text-sm text-gray-600 hover:text-gray-800 hidden sm:inline-flex">Wish List</Link>

          <button aria-label="cart" class="text-gray-600 hover:text-gray-800">
            <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4"/></svg>
          </button>

          <button aria-label="notifications" class="text-gray-600 hover:text-gray-800">
            <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6 6 0 10-12 0v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/></svg>
          </button>

          <div class="flex items-center space-x-2">
            <div class="h-8 w-8 rounded-full bg-gray-200"></div>
            <div class="hidden sm:block text-sm text-gray-700">My Account</div>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>

<style scoped>
/* ensure search input doesn't shrink too small on small screens */
input[type="search"]{min-width:120px}
</style>
