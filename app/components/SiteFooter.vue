<template>
  <footer class="relative overflow-hidden text-white">
    <!-- Top Newsletter Section -->
    <div class="bg-[#0F2C4C] pt-16 pb-20 px-4 sm:px-6 text-center relative">
      <div class="max-w-2xl mx-auto relative z-10">
        <h2 class="text-4xl sm:text-5xl font-black tracking-tight uppercase mb-3">
          NEWSLETTER
        </h2>
        <p class="text-xs sm:text-sm text-slate-200 leading-relaxed mb-1">
          EMRC also has a newsletter!
        </p>
        <p class="text-xs sm:text-sm text-slate-300 leading-relaxed mb-6">
          On the agenda: research tips, data analysis guides and academic mentorship delivered to your inbox.
        </p>
        <p class="text-xs font-semibold text-white mb-3">Sign up for free!</p>

        <form @submit.prevent="subscribeNewsletter" class="flex flex-col sm:flex-row items-center justify-center gap-2.5 max-w-md mx-auto">
          <input
            v-model="newsletterEmail"
            type="email"
            required
            placeholder="E-mail*"
            class="w-full sm:flex-1 h-10 px-5 rounded-full bg-white text-slate-800 placeholder-slate-400 text-xs focus:outline-none"
          />
          <button
            type="submit"
            class="w-full sm:w-auto h-10 px-6 rounded-full bg-[#E5A93C] hover:bg-[#D4972B] text-[#0F213B] text-xs font-extrabold uppercase tracking-wide transition-colors cursor-pointer shrink-0"
          >
            SUBSCRIBE ME
          </button>
        </form>
        <p v-if="newsletterSubscribed" class="text-xs text-emerald-300 mt-2">
          Thank you for subscribing!
        </p>
        <p class="text-[10px] text-slate-400 mt-2.5">
          By signing up, you agree to our privacy policy.
        </p>
      </div>
    </div>

    <!-- Curved Wave Divider -->
    <div class="bg-[#0F2C4C] -mb-px">
      <svg viewBox="0 0 1440 70" class="w-full h-10 sm:h-14 block" preserveAspectRatio="none">
        <path
          d="M0,35 C360,80 1080,-10 1440,35 L1440,70 L0,70 Z"
          fill="#0B1B32"
        />
      </svg>
    </div>

    <!-- Main Dark Footer -->
    <div class="bg-[#0B1B32] pt-10 pb-8 px-4 sm:px-6">
      <div class="max-w-6xl mx-auto">
        <!-- 4-Column Links + Club Form -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8 mb-14 text-xs">
          <div>
            <h3 class="font-bold uppercase tracking-wider text-white mb-4">SERVICES</h3>
            <ul class="space-y-2 text-slate-300">
              <li><a href="/#services" class="hover:text-white transition-colors">Thesis Coaching</a></li>
              <li><a href="/#services" class="hover:text-white transition-colors">Data Analysis</a></li>
              <li><a href="/#services" class="hover:text-white transition-colors">Publication &amp; Proposals</a></li>
              <li><a href="/#services" class="hover:text-white transition-colors">Editing &amp; Referencing</a></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold uppercase tracking-wider text-white mb-4">SOLUTIONS</h3>
            <ul class="space-y-2 text-slate-300">
              <li><a href="/#services" class="hover:text-white transition-colors">STATA &amp; SPSS Coaching</a></li>
              <li><a href="/#services" class="hover:text-white transition-colors">SmartPLS &amp; NVivo</a></li>
              <li><a href="/#services" class="hover:text-white transition-colors">Mock Viva Preparation</a></li>
              <li><a href="/#services" class="hover:text-white transition-colors">Market &amp; Social Surveys</a></li>
              <li><a href="/#training" class="hover:text-white transition-colors">Organisational Training</a></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold uppercase tracking-wider text-white mb-4">EMRC</h3>
            <ul class="space-y-2 text-slate-300">
              <li><a href="/#about" class="hover:text-white transition-colors">About us</a></li>
              <li><a href="/#vision" class="hover:text-white transition-colors">Vision &amp; Mission</a></li>
              <li><NuxtLink to="/contact" class="hover:text-white transition-colors">Contact us</NuxtLink></li>
              <li><a href="/#blog" class="hover:text-white transition-colors">All our articles</a></li>
              <li><a href="/#training" class="hover:text-white transition-colors">Training schedule</a></li>
            </ul>
          </div>

          <div class="col-span-2 md:col-span-1">
            <h3 class="font-bold uppercase tracking-wider text-white mb-3">JOIN THE EMRC CLUB</h3>
            <p class="text-[11px] text-slate-300 leading-relaxed mb-3">
              Receive exclusive research tips and mentorship updates from EMRC. It's free!
            </p>
            <form @submit.prevent="subscribeClub" class="flex items-center gap-2 mb-2">
              <input
                v-model="clubEmail"
                type="email"
                required
                placeholder="E-mail"
                class="w-full h-8 px-3 rounded-full bg-white/10 border border-white/15 text-white placeholder-slate-400 text-[11px] focus:outline-none focus:border-[#E5A93C]"
              />
              <button
                type="submit"
                class="h-8 px-4 rounded-full bg-[#E5A93C] hover:bg-[#D4972B] text-[#0F213B] text-[10px] font-extrabold uppercase transition-colors cursor-pointer shrink-0"
              >
                SUBMIT
              </button>
            </form>
            <p v-if="clubSubscribed" class="text-[11px] text-emerald-300 mb-1">Joined!</p>
            <p class="text-[10px] text-slate-400">By signing up, you agree to our privacy policy.</p>
          </div>
        </div>

        <!-- Giant Wordmark -->
        <div class="text-center py-4 select-none">
          <span class="text-6xl sm:text-8xl md:text-9xl font-black tracking-tight text-white leading-none">
            EMRC
          </span>
        </div>

        <!-- Bottom Legal Bar -->
        <div class="pt-6 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-4 text-[10px] text-slate-400">
          <p>&copy; 2027 EMort Research Consult (EMRC). All rights reserved. Integrity, learning and teamwork.</p>
          <div class="flex items-center gap-5">
            <a href="#" class="hover:text-white transition-colors">Legal notices</a>
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const newsletterEmail = ref('')
const newsletterSubscribed = ref(false)
const clubEmail = ref('')
const clubSubscribed = ref(false)

const subscribeNewsletter = () => {
  newsletterSubscribed.value = true
  newsletterEmail.value = ''
}

const subscribeClub = () => {
  clubSubscribed.value = true
  clubEmail.value = ''
}
</script>
