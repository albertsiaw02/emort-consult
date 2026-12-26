<template>
  <section id="vision" class="min-h-[calc(100vh-4.5rem)] flex items-center py-8 bg-white overflow-hidden">
    <div class="max-w-6xl w-full mx-auto px-4 sm:px-6 grid grid-cols-1 lg:grid-cols-2 gap-8 lg:gap-12 items-center">
      <!-- Left: Compact Vision, Mission, Values -->
      <div>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] leading-tight mb-2">
          Better research begins with better skills
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 pb-3 border-b border-slate-100">
          Building research capacity across Sub-Saharan Africa.
        </p>

        <div class="divide-y divide-slate-100 mb-5">
          <div class="py-3">
            <h3 class="text-xs font-bold text-[#0F213B] mb-1">Our vision</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              To be the leading institution for improving research skills and technology applications in social research within Sub-Saharan Africa.
            </p>
          </div>
          <div class="py-3">
            <h3 class="text-xs font-bold text-[#0F213B] mb-1">Our mission</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              To provide research education and mentorship to our customers.
            </p>
          </div>
          <div class="pt-3">
            <h3 class="text-xs font-bold text-[#0F213B] mb-1">Our values</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              Integrity, learning and teamwork.
            </p>
          </div>
        </div>

        <a
          href="#contact"
          class="inline-flex items-center justify-center px-6 py-2.5 rounded-full bg-[#0F213B] hover:bg-[#19335A] text-white text-xs font-semibold transition-colors"
        >
          Work with us
        </a>
      </div>

      <!-- Right: Exact Geometric Africa Map -->
      <div class="relative flex items-center justify-center">
        <!-- Decorative dots -->
        <span class="absolute top-8 left-8 w-3 h-3 rounded-full bg-[#F5A623]"></span>
        <span class="absolute top-28 right-4 w-2.5 h-2.5 rounded-full bg-[#E84C3D]"></span>
        <span class="absolute bottom-16 left-12 w-2.5 h-2.5 rounded-full bg-[#19A9E5]"></span>
        <span class="absolute bottom-6 right-14 w-2.5 h-2.5 rounded-full bg-[#77B943]"></span>

        <div class="relative w-full max-w-md flex items-center justify-center">
          <svg viewBox="0 0 500 500" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
            <!-- North Africa (warm stone/beige) -->
            <path
              d="M128 38 L242 30 L254 62 L352 62 L392 84 L412 138 L322 152 L272 130 L215 132 L145 145 L62 152 L72 110 L102 72 Z"
              fill="#EAE6DF"
            />
            <!-- Sub-Saharan Africa (deep navy blue) -->
            <path
              d="M62 152 L145 145 L215 132 L272 130 L322 152 L412 138 L442 178 L492 178 L472 222 L418 288 L432 332 L395 398 L342 458 L295 468 L262 422 L245 362 L262 325 L242 268 L225 222 L195 212 L122 228 L82 188 L55 162 Z"
              fill="#1F4373"
            />
            <!-- Madagascar -->
            <path
              d="M448 368 L480 326 L486 358 L468 408 L446 408 Z"
              fill="#1F4373"
            />
          </svg>
          <span class="absolute top-[52%] left-[58%] -translate-x-1/2 -translate-y-1/2 text-xs font-medium text-white/95 text-center whitespace-nowrap">
            Photo: researchers or trainees
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
