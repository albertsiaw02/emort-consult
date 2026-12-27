<template>
  <section class="relative py-14 bg-[#0F213B] text-white overflow-hidden">
    <div class="absolute -left-20 -top-20 w-56 h-56 rounded-full border border-white/10 pointer-events-none"></div>
    <span class="absolute bottom-6 right-12 w-2.5 h-2.5 rounded-full bg-[#E5A93C]/80 pointer-events-none"></span>

    <div class="max-w-6xl mx-auto px-4 sm:px-6 relative z-10">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 text-center">
        <div v-for="stat in stats" :key="stat.label">
          <p class="text-3xl sm:text-4xl font-extrabold text-[#E5A93C] mb-1">{{ stat.value }}</p>
          <p class="text-xs sm:text-sm text-slate-300 font-medium">{{ stat.label }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const stats = [
  { value: '500+', label: 'Theses Mentored' },
  { value: '98%', label: 'Mock Viva Pass Rate' },
  { value: '4 Tools', label: 'STATA, SPSS, SmartPLS & NVivo' },
  { value: '10+ Yrs', label: 'Academic Research Experience' },
]
</script>
