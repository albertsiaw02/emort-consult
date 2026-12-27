<template>
  <section id="services" class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-20 bg-[#F3F5F8] overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -right-24 -top-16 w-72 h-72 rounded-full border border-[#E88D82]/40 pointer-events-none"></div>
    <div class="absolute -left-20 -bottom-16 w-60 h-60 rounded-full border border-[#68C38E]/40 pointer-events-none"></div>
    <span class="absolute top-16 left-12 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>
    <span class="absolute bottom-16 right-16 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>

    <div class="max-w-6xl w-full mx-auto px-4 sm:px-6 relative z-10">
      <!-- Section Header -->
      <div class="text-center mb-12">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">Our services</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-2.5 rounded-full"></div>
      </div>

      <!-- 3x2 Services Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="service in services"
          :key="service.title"
          class="bg-white rounded-none p-6 shadow-[0_2px_12px_rgba(15,33,59,0.04)] border border-slate-100 hover:shadow-[0_8px_24px_rgba(15,33,59,0.08)] transition-shadow flex flex-col justify-between"
        >
          <div>
            <div class="w-10 h-10 rounded-lg bg-[#FDF3E3] text-[#C88A22] flex items-center justify-center mb-4">
              <span v-html="service.icon" class="w-5 h-5 flex items-center justify-center"></span>
            </div>
            <h3 class="text-sm font-bold text-[#0F213B] mb-2">{{ service.title }}</h3>
            <p class="text-xs text-slate-500 leading-relaxed mb-5">
              {{ service.description }}
            </p>
          </div>
          <div>
            <NuxtLink to="/services" class="inline-flex items-center gap-1 text-xs font-semibold text-[#1D5BD6] hover:underline">
              Enquire <span aria-hidden="true">&rarr;</span>
            </NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const services = [
  {
    title: 'Thesis and dissertation coaching',
    description: 'Topic formulation, research gap, literature review, models and mock viva.',
    icon: `<svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8"><path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z" /><path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" /></svg>`,
  },
  {
    title: 'Data analysis coaching',
    description: 'STATA, SPSS, SmartPLS and NVivo for quantitative and qualitative data.',
    icon: `<svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8"><path stroke-linecap="round" stroke-linejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" /></svg>`,
  },
  {
    title: 'Publication and proposals',
    description: 'Coaching and review for journal writing, academic and consultancy proposals.',
    icon: `<svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" /></svg>`,
  },
  {
    title: 'Editing and referencing',
    description: 'Formatting, copyediting, proofreading, citations and reference lists.',
    icon: `<svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8"><path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" /></svg>`,
  },
  {
    title: 'Consultancy and surveys',
    description: 'Market surveys, social research and policy document research.',
    icon: `<svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" /></svg>`,
  },
  {
    title: 'Organisational training',
    description: 'Employee training and customised sessions for groups.',
    icon: `<svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8"><path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" /></svg>`,
  },
]
</script>
