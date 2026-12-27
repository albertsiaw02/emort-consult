<template>
  <div class="relative bg-white pt-28 pb-20 overflow-hidden">
    <div class="absolute -right-24 top-32 w-64 h-64 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <div class="absolute -left-24 bottom-24 w-72 h-72 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <span class="absolute bottom-20 left-16 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>

    <div class="max-w-5xl mx-auto px-4 sm:px-6 relative z-10">
      <div class="text-center mb-12">
        <h1 class="text-3xl sm:text-4xl font-extrabold text-[#0F213B] mb-3">Free Research Resources</h1>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto leading-relaxed">
          Practical checklists, templates, and reference guides curated by EMRC consultants to help you structure your proposal, literature review, and mock viva.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-16">
        <div v-for="guide in guides" :key="guide.title" class="border border-slate-200 p-6 bg-[#F8FAFC] flex flex-col justify-between">
          <div>
            <p class="text-[11px] font-bold uppercase text-[#1D5BD6] mb-1">{{ guide.type }}</p>
            <h2 class="text-base font-extrabold text-[#0F213B] mb-2">{{ guide.title }}</h2>
            <p class="text-xs text-slate-600 leading-relaxed mb-4">{{ guide.desc }}</p>
            <p class="text-[11px] text-slate-500 mb-5">Format: {{ guide.format }}</p>
          </div>
          <NuxtLink to="/contact" class="inline-flex justify-center px-4 py-2.5 rounded-md bg-[#0F213B] hover:bg-[#19335A] text-white text-xs font-semibold transition-colors">
            Request Guide
          </NuxtLink>
        </div>
      </div>

      <div class="bg-[#0F213B] text-white p-8 sm:p-10 flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
        <div>
          <h2 class="text-xl font-extrabold mb-1.5">Need One-to-One Guidance on Your Draft?</h2>
          <p class="text-xs sm:text-sm text-slate-300">Book a 30-minute diagnostic review with an EMRC research consultant.</p>
        </div>
        <NuxtLink to="/contact" class="shrink-0 px-6 py-2.5 rounded-md bg-[#E5A93C] text-[#0F213B] text-xs font-bold">
          Book Review
        </NuxtLink>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const guides = [
  { type: 'Checklist', title: 'Thesis Proposal Readiness Checklist', desc: 'Ensure your problem statement, research gap, and objectives are aligned before submission.', format: 'PDF • 4 Pages' },
  { type: 'Template', title: 'Literature Review Synthesis Matrix', desc: 'Organise 30+ journal articles by theme, method, theoretical lens, and key findings.', format: 'Excel / Word' },
  { type: 'Guide', title: 'Mock Viva Defence Preparation', desc: 'Top 20 examiner questions and structured ways to defend your methodology and results.', format: 'PDF • 8 Pages' },
]
</script>
