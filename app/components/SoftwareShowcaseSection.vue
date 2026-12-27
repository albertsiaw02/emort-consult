<template>
  <section class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-20 bg-[#F3F5F8] overflow-hidden">
    <div class="absolute -right-24 top-12 w-64 h-64 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <span class="absolute bottom-16 left-12 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>

    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6 relative z-10">
      <div class="text-center mb-10">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">Software &amp; Methods We Coach</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-3"></div>
      </div>

      <!-- Tabs -->
      <div class="flex flex-wrap justify-center gap-2 mb-8">
        <button
          v-for="tool in tools"
          :key="tool.name"
          type="button"
          @click="activeTool = tool.name"
          class="px-5 py-2 text-xs font-bold transition-colors cursor-pointer"
          :class="activeTool === tool.name ? 'bg-[#0F213B] text-white' : 'bg-white text-slate-600 border border-slate-200 hover:border-slate-300'"
        >
          {{ tool.name }}
        </button>
      </div>

      <!-- Active Tool Card -->
      <div class="bg-white border border-slate-200 p-8 grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
        <div class="md:col-span-7">
          <h3 class="text-xl font-extrabold text-[#0F213B] mb-2">{{ currentTool.title }}</h3>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-5">{{ currentTool.description }}</p>
          <ul class="space-y-2 mb-6">
            <li v-for="point in currentTool.points" :key="point" class="flex items-center gap-2 text-xs text-slate-700">
              <span class="text-[#E5A93C] font-bold">&check;</span> {{ point }}
            </li>
          </ul>
          <NuxtLink to="/training" class="inline-flex px-5 py-2.5 rounded-md bg-[#1D5BD6] hover:bg-[#174BB5] text-white text-xs font-semibold transition-colors">
            Book {{ currentTool.name }} Coaching
          </NuxtLink>
        </div>
        <div class="md:col-span-5 h-52 bg-[#D6DFEE] flex items-center justify-center p-6 text-center">
          <span class="text-sm font-bold text-[#0F213B]">{{ currentTool.name }} Practical Lab</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

const tools = [
  {
    name: 'STATA',
    title: 'STATA for Econometrics & Panel Data',
    description: 'Master data cleaning, regression diagnostics, panel models, and publication-ready tables.',
    points: ['Data management & do-file workflows', 'OLS, Fixed/Random Effects & IV', 'Diagnostic tests & interpretation'],
  },
  {
    name: 'SPSS',
    title: 'SPSS for Survey & Inferential Statistics',
    description: 'Ideal for MBA, MSc, and social science surveys requiring clear statistical testing.',
    points: ['Descriptive & reliability analysis', 'T-tests, ANOVA & Chi-Square', 'Correlation & multiple regression'],
  },
  {
    name: 'SmartPLS',
    title: 'SmartPLS for Structural Equation Modelling',
    description: 'Build and validate complex conceptual frameworks with PLS-SEM.',
    points: ['Measurement model assessment', 'Bootstrapping & path coefficients', 'Mediation & moderation analysis'],
  },
  {
    name: 'NVivo',
    title: 'NVivo for Qualitative & Thematic Analysis',
    description: 'Organise interview transcripts, code themes, and build defensible qualitative narratives.',
    points: ['Transcript import & coding', 'Thematic & content analysis', 'Word clouds & framework matrices'],
  },
] as const

const activeTool = ref('STATA')
const currentTool = computed(() => tools.find((t) => t.name === activeTool.value) ?? tools[0])
</script>
