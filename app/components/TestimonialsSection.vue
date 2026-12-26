<template>
  <section class="min-h-[calc(100vh-4rem)] flex items-center py-20 bg-white">
    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6">
      <!-- Section Header -->
      <div class="text-center mb-10">
        <p class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider mb-1">Testimonials</p>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">What Our Clients Say</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-2.5 rounded-full"></div>
      </div>

      <!-- 3-Column Testimonials Grid -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="i in 3"
          :key="i"
          class="bg-[#F8FAFC] rounded-xl p-5 border border-slate-100"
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
    </div>
  </section>
</template>
