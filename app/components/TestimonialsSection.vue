<template>
  <section class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-20 bg-white overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -left-20 bottom-10 w-56 h-56 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <span class="absolute top-16 right-16 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>

    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6 relative z-10">
      <!-- Section Header -->
      <div class="text-center mb-10">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">What Our Clients Say</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-2.5 rounded-full"></div>
      </div>

      <!-- 3-Column Testimonials Grid -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="i in 3"
          :key="i"
          class="bg-[#F8FAFC] rounded-none p-5 border border-slate-100"
        >
          <div class="flex items-center gap-3 mb-3">
            <div class="w-10 h-10 rounded-full bg-[#D6DFEE] flex items-center justify-center text-[10px] font-medium text-slate-600 shrink-0">
              Photo
            </div>
            <div>
              <p class="text-xs font-bold text-[#0F213B]">[CLIENT NAME]</p>
              <p class="text-[10px] text-slate-400 uppercase tracking-wide">[PROGRAMME OR ROLE]</p>
            </div>
          </div>
          <p class="text-xs text-slate-600 leading-relaxed">
            [A real quote from a client, used with their permission].
          </p>
        </div>
      </div>

      <div class="text-center mt-10">
        <NuxtLink
          to="/case-studies"
          class="inline-flex items-center justify-center px-6 py-2.5 rounded-md bg-[#0F213B] hover:bg-[#19335A] text-white text-xs font-semibold transition-colors"
        >
          View Case Studies &rarr;
        </NuxtLink>
      </div>
    </div>
  </section>
</template>
