<script setup>
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
import { Link } from '@inertiajs/vue3';
import { faWhatsapp } from '@fortawesome/free-brands-svg-icons';
</script>

<template>
  <footer class="bg-white text-gray-700">
    <div class="border-t border-gray-200">
      <div class="container mx-auto px-10">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-8">
          <!-- Logo + About -->
          <div class="lg:col-span-2">
            <div class="flex items-start gap-4">
              <div class="flex-shrink-0">
                <ApplicationLogo class="h-12 w-auto" />
              </div>
              <div>
                <p class="text-sm text-gray-600">Smart Shopping With BDT</p>
                <p class="mt-4 text-sm text-gray-600">
                  The platform to get product from AliExpress to Bangladesh. You can pay product price in Bangladeshi Taka (BDT).
                </p>

                <div class="mt-4 space-y-3 text-sm text-gray-700">
                  <div class="flex items-start gap-3">
                    <span class="inline-flex items-center justify-center h-8 w-8 rounded bg-orange-100 text-orange-600">📍</span>
                    <div>
                      <div class="italic">Plot 1020, Road 9, Avenue 9,</div>
                      <div class="italic">Mirpur DOHS, Dhaka, Bangladesh.</div>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <span class="inline-flex items-center justify-center h-8 w-8 rounded bg-orange-100 text-orange-600">📞</span>
                    <div>+88 09666 78 3333 (10am - 6pm)</div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Company -->
          <div>
            <h4 class="font-semibold mb-3">Company</h4>
            <ul class="space-y-2 text-sm">
              <li><Link href="#" class="text-gray-600 hover:text-gray-900">About Us</Link></li>
              <li><Link href="#" class="text-gray-600 hover:text-gray-900">About MoveOn - Ship For Me</Link></li>
            </ul>
          </div>

          <!-- Support -->
          <div>
            <h4 class="font-semibold mb-3">Support</h4>
            <ul class="space-y-2 text-sm">
              <li><Link href="#" class="text-gray-600 hover:text-gray-900">Help Center</Link></li>
              <li><Link href="#" class="text-gray-600 hover:text-gray-900">Terms and Conditions</Link></li>
              <li><Link href="#" class="text-gray-600 hover:text-gray-900">Privacy Policy</Link></li>
              <li><Link href="#" class="text-gray-600 hover:text-gray-900">Refund Policy</Link></li>
            </ul>
          </div>

          <!-- Follow + Payment -->
          <div>
            <h4 class="font-semibold mb-3">Follow Us</h4>
            <div class="flex items-center gap-2 mb-4">
              <a href="#" class="inline-flex items-center justify-center h-8 w-8 bg-blue-600 text-white rounded">f</a>
              <a href="#" class="inline-flex items-center justify-center h-8 w-8 bg-red-600 text-white rounded">▶</a>
              <a href="#" class="inline-flex items-center justify-center h-8 w-8 bg-sky-500 text-white rounded">t</a>
            </div>

            <h4 class="font-semibold mb-3">Payment Method</h4>
            <div class="grid grid-cols-4 gap-2">
              <div class="h-10 flex items-center justify-center border rounded bg-white">bKash</div>
              <div class="h-10 flex items-center justify-center border rounded bg-white">Rocket</div>
              <div class="h-10 flex items-center justify-center border rounded bg-white">VISA</div>
              <div class="h-10 flex items-center justify-center border rounded bg-white">Master</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="bg-gray-100">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-6 text-center text-sm text-gray-600">
        © 2018-2025 Ali2BD. All rights reserved.
      </div>
    </div>

    <!-- Floating WhatsApp chat button -->
    <div class="fixed bottom-6 right-6">
      <a
        href="https://wa.me/8801335989463
" 
        target="_blank"
        rel="noopener noreferrer"
        class="h-12 w-12 flex items-center justify-center rounded-full bg-green-500 text-white shadow-lg hover:bg-green-600 transition"
        aria-label="Chat on WhatsApp"
      >
        <FontAwesomeIcon :icon="faWhatsapp"  class="w-8 h-8"/>
      </a>
    </div>
  </footer>
</template>

<style scoped>
.bg-white a{color:inherit}
</style>
