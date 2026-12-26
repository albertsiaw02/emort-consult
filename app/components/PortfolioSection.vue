<template>
  <section class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-16 bg-white overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -left-24 top-16 w-64 h-64 rounded-full border border-[#E88D82]/50 pointer-events-none"></div>
    <div class="absolute -right-20 bottom-12 w-56 h-56 rounded-full border border-[#68C38E]/50 pointer-events-none"></div>
    <span class="absolute top-20 right-16 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>
    <span class="absolute bottom-24 left-16 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>

    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6 relative z-10">
      <!-- Section Header (no tiny eyebrow) -->
      <div class="text-center mb-8">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] max-w-md mx-auto leading-tight">
          Research Support That Delivers Quality Results
        </h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-3 rounded-full"></div>
      </div>

      <!-- Filter Tabs with tiny orange corner dot & chevron active state -->
      <div class="flex flex-wrap items-center justify-center gap-2.5 mb-10">
        <button
          v-for="tab in tabs"
          :key="tab"
          type="button"
          @click="activeTab = tab"
          class="relative px-4 py-1.5 text-xs font-semibold transition-colors cursor-pointer"
          :class="
            activeTab === tab
              ? 'bg-[#0F213B] text-white rounded-l-md pr-5 [clip-path:polygon(0_0,88%_0,100%_50%,88%_100%,0_100%)]'
              : 'bg-white text-slate-600 border border-slate-200 rounded-md hover:border-slate-300'
          "
        >
          <span class="absolute top-0.5 left-0.5 w-1.5 h-1.5 bg-[#E5A93C] rounded-[1px]"></span>
          {{ tab }}
        </button>
      </div>

      <!-- 2x2 Gallery Grid with Outer-Corner Cutouts & Central EMRC Logo (no card) -->
      <div class="relative max-w-3xl mx-auto">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div
            v-for="(item, idx) in items"
            :key="item.label"
            class="relative h-48 sm:h-56 rounded-3xl bg-[#D6DFEE] flex items-center justify-center p-4 text-center overflow-hidden transition-opacity duration-200"
            :class="activeTab === 'All' || activeTab === item.category ? 'opacity-100' : 'opacity-35'"
          >
            <!-- Outer corner white cutout notches matching the UI (deeper) -->
            <span
              v-if="idx === 0"
              class="hidden sm:block absolute top-0 left-0 w-16 h-10 bg-white rounded-br-3xl"
            ></span>
            <span
              v-if="idx === 1"
              class="hidden sm:block absolute top-0 right-0 w-16 h-10 bg-white rounded-bl-3xl"
            ></span>
            <span
              v-if="idx === 2"
              class="hidden sm:block absolute bottom-0 left-0 w-16 h-10 bg-white rounded-tr-3xl"
            ></span>
            <span
              v-if="idx === 3"
              class="hidden sm:block absolute bottom-0 right-0 w-16 h-10 bg-white rounded-tl-3xl"
            ></span>

            <span class="text-xs font-medium text-slate-600 relative z-10">{{ item.label }}</span>
          </div>
        </div>

        <!-- Central EMRC Logo (no card/shadow, sits directly in the middle) -->
        <div class="hidden sm:flex absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 bg-white rounded-2xl px-6 py-4 items-center gap-3 z-10">
          <span class="w-9 h-9 rounded-lg bg-[#0F213B] text-[#E5A93C] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
            </svg>
          </span>
          <div class="leading-none">
            <span class="block text-base font-extrabold text-[#0F213B] tracking-tight">EMRC</span>
            <span class="block text-[9px] font-bold tracking-wider text-[#B47B17] uppercase mt-0.5">Research Consult</span>
          </div>
        </div>
      </div>

      <!-- Pagination Dots -->
      <div class="flex items-center justify-center gap-1.5 mt-8">
        <span class="w-1.5 h-1.5 rounded-full bg-slate-300"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-[#0F213B]"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-slate-300"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-slate-300"></span>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

const tabs = ['All', 'Training', 'Coaching', 'Data analysis', 'Field research']
const activeTab = ref('All')

const items = [
  { label: 'Photo: training session', category: 'Training' },
  { label: 'Photo: one-to-one coaching', category: 'Coaching' },
  { label: 'Photo: data analysis workshop', category: 'Data analysis' },
  { label: 'Photo: field survey', category: 'Field research' },
]

const filteredItems = computed(() => {
  if (activeTab.value === 'All') return items
  return items.filter((item) => item.category === activeTab.value)
})
</script>
