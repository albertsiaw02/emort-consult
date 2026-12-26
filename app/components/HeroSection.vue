<template>
  <section id="home" class="relative min-h-screen flex flex-col justify-between pb-6">
    <!-- Hero Background starting from exact top of page -->
    <div class="relative flex-1 flex items-center bg-linear-to-r from-[#0B1B32] via-[#102542] to-[#16345E] text-white overflow-hidden pt-16">
      <!-- Subtle decorative radial glow -->
      <div class="absolute inset-0 bg-[radial-gradient(circle_at_75%_35%,rgba(29,91,214,0.22),transparent_55%)] pointer-events-none"></div>

      <!-- Left / Right Carousel Arrows -->
      <button
        type="button"
        @click="prevSlide"
        aria-label="Previous slide"
        class="hidden md:flex absolute left-4 lg:left-6 top-1/2 -translate-y-1/2 z-10 w-9 h-9 rounded-full border border-white/20 bg-white/5 hover:bg-white/15 items-center justify-center text-white/80 transition-colors cursor-pointer"
      >
        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
        </svg>
      </button>

      <button
        type="button"
        @click="nextSlide"
        aria-label="Next slide"
        class="hidden md:flex absolute right-4 lg:right-6 top-1/2 -translate-y-1/2 z-10 w-9 h-9 rounded-full border border-white/20 bg-white/5 hover:bg-white/15 items-center justify-center text-white/80 transition-colors cursor-pointer"
      >
        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
        </svg>
      </button>

      <!-- Hero Content -->
      <div class="max-w-6xl mx-auto px-4 sm:px-6 pt-16 pb-28 md:pt-20 md:pb-32 relative z-10">
        <div class="max-w-xl">
          <p class="text-[11px] font-semibold tracking-[0.18em] uppercase text-slate-300 mb-3">
            {{ activeSlide.eyebrow }}
          </p>
          <h1 class="text-4xl sm:text-5xl font-extrabold leading-[1.12] tracking-tight mb-4">
            {{ activeSlide.title }}
          </h1>
          <p class="text-sm sm:text-base text-slate-300 leading-relaxed mb-7 max-w-md">
            {{ activeSlide.subtitle }}
          </p>
          <a
            href="#services"
            class="inline-flex items-center justify-center px-6 py-2.5 rounded-md bg-[#1D5BD6] hover:bg-[#174BB5] text-white text-xs sm:text-sm font-semibold transition-colors shadow-sm"
          >
            Our services
          </a>
        </div>

        <!-- Subtle background photo caption -->
        <p class="hidden sm:block absolute right-6 bottom-16 text-[11px] text-white/40 italic">
          Background photo: campus or library
        </p>
      </div>
    </div>

    <!-- Floating 3-Card Feature Strip -->
    <div class="max-w-5xl mx-auto px-4 sm:px-6 -mt-14 relative z-20">
      <div class="bg-white rounded-none shadow-[0_12px_35px_rgba(15,33,59,0.08)] border border-slate-100 grid grid-cols-1 md:grid-cols-3 divide-y md:divide-y-0 md:divide-x divide-slate-100">
        <!-- Card 1 -->
        <div class="p-6 flex items-start gap-4">
          <div class="w-10 h-10 rounded-lg bg-[#1D5BD6]/10 text-[#1D5BD6] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
            </svg>
          </div>
          <div>
            <h3 class="text-sm font-bold text-[#0F213B] mb-1">Thesis Coaching</h3>
            <p class="text-xs text-slate-500 leading-relaxed mb-2.5">
              Guidance from topic formulation to mock viva.
            </p>
            <a href="#services" class="inline-flex items-center gap-1 text-xs font-semibold text-[#1D5BD6] hover:underline">
              Learn More <span aria-hidden="true">&rarr;</span>
            </a>
          </div>
        </div>

        <!-- Card 2 -->
        <div class="p-6 flex items-start gap-4">
          <div class="w-10 h-10 rounded-lg bg-[#1D5BD6]/10 text-[#1D5BD6] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
            </svg>
          </div>
          <div>
            <h3 class="text-sm font-bold text-[#0F213B] mb-1">Data Analysis</h3>
            <p class="text-xs text-slate-500 leading-relaxed mb-2.5">
              Coaching in STATA, SPSS, SmartPLS and NVivo.
            </p>
            <a href="#services" class="inline-flex items-center gap-1 text-xs font-semibold text-[#1D5BD6] hover:underline">
              Learn More <span aria-hidden="true">&rarr;</span>
            </a>
          </div>
        </div>

        <!-- Card 3 -->
        <div class="p-6 flex items-start gap-4">
          <div class="w-10 h-10 rounded-lg bg-[#1D5BD6]/10 text-[#1D5BD6] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
          </div>
          <div>
            <h3 class="text-sm font-bold text-[#0F213B] mb-1">Training Services</h3>
            <p class="text-xs text-slate-500 leading-relaxed mb-2.5">
              Face-to-face sessions, evenings or weekends.
            </p>
            <a href="#training" class="inline-flex items-center gap-1 text-xs font-semibold text-[#1D5BD6] hover:underline">
              Learn More <span aria-hidden="true">&rarr;</span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

const slides = [
  {
    eyebrow: 'EMORT RESEARCH CONSULT',
    title: "Together We'll Achieve Quality Research",
    subtitle: 'Research focus and consultancy solutions that yield quality results.',
  },
  {
    eyebrow: 'ACADEMIC & DATA MENTORSHIP',
    title: 'Confidence From Topic to Mock Viva',
    subtitle: 'Practical one-to-one coaching in quantitative, qualitative, and mixed methods.',
  },
] as const

const currentSlide = ref(0)
const activeSlide = computed(() => slides[currentSlide.value] ?? slides[0])

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % slides.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + slides.length) % slides.length
}
</script>
