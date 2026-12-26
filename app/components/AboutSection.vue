<template>
  <section id="about" class="min-h-[calc(100vh-4rem)] flex items-center py-20 bg-white overflow-hidden">
    <div class="max-w-6xl w-full mx-auto px-4 sm:px-6 grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
      <!-- Left: Exact Photo Collage with Concentric Rings -->
      <div class="relative flex items-center justify-center w-full">
        <!-- Large coral/salmon ring & medium green ring behind left photos -->
        <div class="absolute -bottom-10 left-0 sm:left-4 w-72 h-72 sm:w-80 sm:h-80 rounded-full border border-[#E88D82] pointer-events-none"></div>
        <div class="absolute bottom-2 left-12 sm:left-16 w-48 h-48 sm:w-52 sm:h-52 rounded-full border border-[#68C38E] pointer-events-none"></div>
        <!-- Small green arc at top-right of tall photo -->
        <div class="hidden sm:block absolute top-6 right-2 w-12 h-12 rounded-full border-2 border-[#2EAD67] border-t-transparent border-l-transparent rotate-45 pointer-events-none"></div>

        <div class="grid grid-cols-12 gap-4 w-full max-w-xl relative z-10 items-start">
          <!-- Left column: 2 stacked rectangular photos -->
          <div class="col-span-5 flex flex-col gap-4">
            <div class="h-52 sm:h-60 bg-[#D6DFEE] flex items-center justify-center p-4 text-center">
              <span class="text-xs font-medium text-slate-600">Photo: student reading</span>
            </div>
            <div class="h-36 sm:h-40 w-4/5 ml-auto bg-[#D6DFEE] flex items-center justify-center p-4 text-center">
              <span class="text-xs font-medium text-slate-600">Photo: campus</span>
            </div>
          </div>
          <!-- Right column: 1 tall rectangular photo -->
          <div class="col-span-7">
            <div class="h-[400px] sm:h-[460px] bg-[#D6DFEE] flex items-center justify-center p-6 text-center">
              <span class="text-xs font-medium text-slate-600">Photo: two researchers</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Right: About Copy -->
      <div>
        <p class="text-xs font-semibold text-[#1D5BD6] mb-2">About EMRC</p>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-[#0F213B] leading-tight mb-5">
          Research Support in Various Academic Disciplines
        </h2>
        <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-7">
          EMRC is a registered research service company that trains and mentors researchers and students conducting academic research.
        </p>

        <ul class="space-y-3.5 mb-8">
          <li class="flex items-center gap-3 text-sm text-slate-700">
            <span class="w-5 h-5 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
              <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
            </span>
            Quantitative, qualitative and mixed methods support
          </li>
          <li class="flex items-center gap-3 text-sm text-slate-700">
            <span class="w-5 h-5 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
              <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
            </span>
            Training for individuals and groups
          </li>
          <li class="flex items-center gap-3 text-sm text-slate-700">
            <span class="w-5 h-5 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
              <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
            </span>
            Market surveys and social research
          </li>
        </ul>

        <a
          href="#vision"
          class="inline-flex items-center justify-center px-6 py-3 rounded-md bg-[#1D5BD6] hover:bg-[#174BB5] text-white text-xs sm:text-sm font-semibold transition-colors"
        >
          Read More
        </a>
      </div>
    </div>
  </section>
</template>
