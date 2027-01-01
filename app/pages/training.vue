<template>
  <div class="relative bg-white overflow-hidden">
    <div class="absolute -left-24 top-[60vh] w-64 h-64 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <div class="absolute -right-24 bottom-40 w-72 h-72 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute bottom-24 right-16 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>

    <!-- Editorial Hero Banner (matching Blog Hero) -->
    <section class="max-w-6xl mx-auto px-4 sm:px-6 pt-24">
      <div class="bg-[#E6F2F5] p-8 sm:p-12 grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
        <div class="md:col-span-7">
          <h1 class="text-3xl sm:text-4xl font-extrabold text-[#0F213B] leading-tight mb-3">
            Training &amp; Workshops
          </h1>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-6 max-w-lg">
            Face-to-face group training at your convenience, preferably evenings or weekends. Every participant receives an official Certificate of Participation upon completion.
          </p>
          <div class="flex flex-wrap items-center gap-3">
            <a
              href="#cohorts"
              class="px-5 py-2.5 rounded-md bg-[#0F213B] hover:bg-[#19335A] text-white text-xs font-semibold transition-colors"
            >
              View Cohorts
            </a>
            <NuxtLink
              to="/contact"
              class="px-5 py-2.5 rounded-md border border-[#1D5BD6] text-[#1D5BD6] hover:bg-[#1D5BD6] hover:text-white text-xs font-semibold transition-colors"
            >
              Reserve Seat
            </NuxtLink>
          </div>
        </div>
        <div class="md:col-span-5 flex justify-center">
          <div class="w-full h-52 bg-[#D6DFEE] overflow-hidden">
            <img src="~/assets/images/contacthero.jpg" alt="EMRC Training & Workshops" class="w-full h-full object-cover" />
          </div>
        </div>
      </div>
    </section>

    <!-- Upcoming Cohorts -->
    <section id="cohorts" class="py-16 max-w-6xl mx-auto px-4 sm:px-6">
      <div class="text-center mb-10">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">Upcoming Training Cohorts</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-3"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div v-for="cohort in cohorts" :key="cohort.title" class="border border-slate-200 p-6 bg-white flex flex-col justify-between">
          <div>
            <p class="text-[11px] font-bold uppercase text-[#1D5BD6] mb-1">{{ cohort.schedule }}</p>
            <h3 class="text-base font-extrabold text-[#0F213B] mb-2">{{ cohort.title }}</h3>
            <p class="text-xs text-slate-600 leading-relaxed mb-4">{{ cohort.desc }}</p>
            <ul class="space-y-1.5 mb-6">
              <li v-for="item in cohort.topics" :key="item" class="text-xs text-slate-700 flex items-center gap-2">
                <span class="text-[#E5A93C] font-bold">&check;</span> {{ item }}
              </li>
            </ul>
          </div>
          <NuxtLink to="/contact" class="inline-flex justify-center px-4 py-2.5 rounded-md bg-[#E5A93C] hover:bg-[#D4972B] text-[#0F213B] text-xs font-bold transition-colors">
            Reserve Seat
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Corporate & Certificate Strip -->
    <section class="py-16 bg-[#F3F5F8]">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
        <div>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] mb-3">Organisational &amp; Custom Group Training</h2>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-5">
            We design tailored workshops for universities, NGOs, and corporate research teams. Sessions can be hosted at your office or our training centre.
          </p>
          <NuxtLink to="/contact" class="inline-flex px-6 py-2.5 rounded-md bg-[#0F213B] text-white text-xs font-semibold">
            Request Group Quote
          </NuxtLink>
        </div>
        <div class="bg-white border border-slate-200 p-8 text-center">
          <p class="text-[11px] font-bold uppercase tracking-widest text-[#E5A93C] mb-2">Included With Every Course</p>
          <h3 class="text-lg font-extrabold text-[#0F213B] mb-2">Certificate of Participation</h3>
          <p class="text-xs text-slate-600 leading-relaxed">
            Awarded to all participants who complete the practical exercises and attend the full workshop.
          </p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const cohorts = [
  {
    title: 'STATA & Econometrics Bootcamp',
    schedule: 'Weekends • 4 Weeks',
    desc: 'Hands-on data cleaning, regression, and panel data analysis.',
    topics: ['Do-file automation', 'OLS & Panel Models', 'Diagnostic testing'],
  },
  {
    title: 'SPSS & Survey Analysis',
    schedule: 'Evenings • 3 Weeks',
    desc: 'From questionnaire coding to inferential statistics and reporting.',
    topics: ['Reliability & validity', 'ANOVA & Regression', 'APA table formatting'],
  },
  {
    title: 'NVivo Qualitative Coding',
    schedule: 'Weekends • 2 Weeks',
    desc: 'Interview transcription, thematic coding, and qualitative synthesis.',
    topics: ['Transcript preparation', 'Thematic & content coding', 'Framework matrices'],
  },
]
</script>
