<script setup>
import { ref } from 'vue'
import { Link } from '@inertiajs/vue3'
import { HeartIcon } from '@heroicons/vue/24/outline'

const query = ref('')
const country = ref('China')
</script>

<template>
  <header class="bg-white">
    <!-- Top thin bar -->
    <div class="bg-gray-100 border-b border-gray-200">
      <div class="container mx-auto px-10">
        
        <div class="flex items-center justify-between h-9 text-sm text-gray-600">
          
          <!-- Left -->
          <div class="flex items-center">
            <Link href="#" class="hover:text-black transition">
              Support Center
            </Link>
          </div>

          <!-- Right -->
          <div class="flex items-center space-x-4">

            <!-- Wishlist -->
            <Link href="#" class="flex items-center space-x-1 hover:text-black transition">
              <HeartIcon class="w-4 h-4" />
              <span>Wish List</span>
            </Link>

            <!-- Divider -->
            <div class="w-px h-4 bg-gray-300"></div>

            <!-- Language & Currency -->
            <div class="flex items-center space-x-2 cursor-pointer hover:text-black transition">
              <img 
                src="https://flagcdn.com/w20/bd.png" 
                alt="Bangladesh Flag"
                class="w-5 h-3 object-cover rounded-sm"
              />
              <span>English (US) / BDT</span>
            </div>

          </div>
        </div>

      </div>
    </div>
  </header>
</template>

<style scoped>
input[type="search"] {
  min-width: 120px;
}
</style>