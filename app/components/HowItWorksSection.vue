<template>
  <section class="min-h-[calc(100vh-4rem)] flex items-center py-20 bg-white">
    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6">
      <!-- Section Header -->
      <div class="text-center mb-14">
        <p class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider mb-1">Simple steps</p>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">How it works</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-2.5 rounded-full"></div>
      </div>

      <!-- 4-Step Timeline -->
      <div class="relative grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
        <!-- Connecting horizontal line (desktop) -->
        <div class="hidden lg:block absolute top-5 left-[12.5%] right-[12.5%] h-px bg-slate-200 z-0"></div>

        <div
          v-for="step in steps"
          :key="step.number"
          class="relative z-10 flex flex-col items-center text-center"
        >
          <div class="w-10 h-10 rounded-full bg-[#0F213B] text-white text-sm font-bold flex items-center justify-center mb-4 shadow-sm ring-4 ring-white">
            {{ step.number }}
          </div>
          <h3 class="text-sm font-bold text-[#0F213B] mb-1.5">{{ step.title }}</h3>
          <p class="text-xs text-slate-500 leading-relaxed max-w-[200px]">
            {{ step.description }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const steps = [
  {
    number: 1,
    title: 'Enquire',
    description: 'Send a message or call us.',
  },
  {
    number: 2,
    title: 'Discuss',
    description: 'Tell us your topic, time and challenge.',
  },
  {
    number: 3,
    title: 'Plan',
    description: 'Agree the support and schedule.',
  },
  {
    number: 4,
    title: 'Get coaching',
    description: 'Work through your research with a mentor.',
  },
]
</script>
