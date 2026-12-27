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
            SUBSCRIBE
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
        <!-- 4-Column Links + Contact Info -->
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-8 mb-14 text-xs">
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
              <li><NuxtLink to="/case-studies" class="hover:text-white transition-colors">Case studies</NuxtLink></li>
              <li><NuxtLink to="/resources" class="hover:text-white transition-colors">Free resources</NuxtLink></li>
              <li><NuxtLink to="/contact" class="hover:text-white transition-colors">Contact us</NuxtLink></li>
              <li><NuxtLink to="/blog" class="hover:text-white transition-colors">All our articles</NuxtLink></li>
              <li><NuxtLink to="/training" class="hover:text-white transition-colors">Training schedule</NuxtLink></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold uppercase tracking-wider text-white mb-4">CONTACT &amp; HOURS</h3>
            <ul class="space-y-2 text-slate-300 mb-4">
              <li>Phone: [PHONE NUMBER]</li>
              <li>WhatsApp: [WHATSAPP NUMBER]</li>
              <li>Email: [EMAIL ADDRESS]</li>
              <li>Mon - Fri: 9am - 6pm</li>
              <li>Evenings &amp; Weekends: By appointment</li>
            </ul>
            <NuxtLink
              to="/contact"
              class="inline-flex items-center justify-center px-4 py-2 rounded-full bg-[#E5A93C] hover:bg-[#D4972B] text-[#0F213B] text-[11px] font-extrabold uppercase tracking-wide transition-colors"
            >
              Book Consultation
            </NuxtLink>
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

const subscribeNewsletter = () => {
  newsletterSubscribed.value = true
  newsletterEmail.value = ''
}
</script>
