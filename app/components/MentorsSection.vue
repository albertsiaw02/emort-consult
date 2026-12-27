<template>
  <section class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-20 bg-white overflow-hidden">
    <div class="absolute -left-24 top-16 w-64 h-64 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute top-20 right-16 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>

    <div class="max-w-6xl w-full mx-auto px-4 sm:px-6 relative z-10">
      <div class="text-center mb-12">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">Meet Our Lead Consultants</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-3"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div v-for="mentor in mentors" :key="mentor.name" class="border border-slate-200 bg-white">
          <div class="h-56 bg-[#D6DFEE] overflow-hidden">
            <img src="~/assets/images/handskake.jpg" :alt="mentor.name" class="w-full h-full object-cover" />
          </div>
          <div class="p-6">
            <p class="text-[11px] font-bold uppercase tracking-wider text-[#1D5BD6] mb-1">{{ mentor.role }}</p>
            <h3 class="text-base font-extrabold text-[#0F213B] mb-2">{{ mentor.name }}</h3>
            <p class="text-xs text-slate-600 leading-relaxed">{{ mentor.bio }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const mentors = [
  {
    name: 'Dr. Kwame Mensah',
    role: 'Lead Quantitative Consultant',
    bio: 'PhD in Economics. Specialises in STATA, econometric modelling, and PhD/DBA thesis supervision.',
  },
  {
    name: 'Dr. Abena Osei',
    role: 'Qualitative & Viva Specialist',
    bio: 'PhD in Social Policy. Coaches MPhil and PhD candidates in NVivo, methodology, and mock viva.',
  },
  {
    name: 'Samuel Boateng, MPhil',
    role: 'Senior Data & SEM Analyst',
    bio: 'Expert in SPSS, SmartPLS, survey design, and organisational research training.',
  },
]
</script>
