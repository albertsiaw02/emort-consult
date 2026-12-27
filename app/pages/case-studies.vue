<template>
  <div class="relative bg-white pt-28 pb-20 overflow-hidden">
    <div class="absolute -left-24 top-40 w-64 h-64 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <div class="absolute -right-24 bottom-24 w-72 h-72 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute top-32 right-16 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>

    <div class="max-w-5xl mx-auto px-4 sm:px-6 relative z-10">
      <div class="text-center mb-12">
        <h1 class="text-3xl sm:text-4xl font-extrabold text-[#0F213B] mb-3">Client Case Studies</h1>
        <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto leading-relaxed">
          See how our one-to-one coaching, data analysis mentorship, and mock viva preparation helped researchers complete their degrees and publications.
        </p>
      </div>

      <div class="space-y-6">
        <div v-for="story in stories" :key="story.title" class="border border-slate-200 p-6 sm:p-8 bg-white">
          <p class="text-[11px] font-bold uppercase text-[#E5A93C] mb-1">{{ story.programme }}</p>
          <h2 class="text-lg sm:text-xl font-extrabold text-[#0F213B] mb-4">{{ story.title }}</h2>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-xs text-slate-600 leading-relaxed">
            <div class="bg-[#F8FAFC] p-4 border border-slate-100">
              <p class="font-bold text-[#0F213B] mb-1">Challenge</p>
              <p>{{ story.challenge }}</p>
            </div>
            <div class="bg-[#F8FAFC] p-4 border border-slate-100">
              <p class="font-bold text-[#0F213B] mb-1">EMRC Approach</p>
              <p>{{ story.approach }}</p>
            </div>
            <div class="bg-[#F8FAFC] p-4 border border-slate-100">
              <p class="font-bold text-[#0F213B] mb-1">Outcome</p>
              <p>{{ story.outcome }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const stories = [
  {
    programme: 'PhD Economics',
    title: 'From Stalled Panel Data to Successful Viva Defence',
    challenge: 'Candidate struggled with endogeneity diagnostics and interpreting fixed-effects output in STATA.',
    approach: 'Conducted 6 one-to-one STATA coaching sessions and two full mock viva rehearsals.',
    outcome: 'Passed viva with minor corrections and submitted one manuscript to a peer-reviewed journal.',
  },
  {
    programme: 'MPhil Public Health',
    title: 'Qualitative Coding & Thematic Synthesis in NVivo',
    challenge: 'Overwhelmed by 24 interview transcripts and unstructured thematic categories.',
    approach: 'Guided transcription formatting, codebook creation, and NVivo thematic matrix building.',
    outcome: 'Completed Chapter 4 ahead of schedule with clear, defensible qualitative themes.',
  },
  {
    programme: 'MBA Finance',
    title: 'SmartPLS Structural Model & Journal Manuscript',
    challenge: 'Needed to validate a multi-mediator conceptual framework using PLS-SEM.',
    approach: 'Coached on outer loadings, AVE, HTMT, bootstrapping, and APA 7th reporting.',
    outcome: 'Achieved distinction on the dissertation and prepared a conference paper.',
  },
]
</script>
