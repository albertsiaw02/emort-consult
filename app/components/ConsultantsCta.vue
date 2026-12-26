<template>
  <section class="py-12 bg-white">
    <div class="max-w-5xl mx-auto px-4 sm:px-6">
      <div class="bg-[#0F213B] rounded-none px-8 py-10 sm:px-12 sm:py-12 flex flex-col md:flex-row items-center justify-between gap-8 text-white">
        <div class="max-w-md">
          <h2 class="text-2xl sm:text-3xl font-extrabold leading-tight mb-3">
            Speak with Our Research Consultants Today
          </h2>
          <p class="text-xs sm:text-sm text-slate-300 leading-relaxed mb-6">
            Stuck on your topic, data or write-up? We are here to guide you.
          </p>
          <div class="flex flex-wrap items-center gap-3">
            <NuxtLink
              to="/contact"
              class="inline-flex items-center justify-center px-5 py-2.5 rounded-md bg-[#E5A93C] hover:bg-[#D4972B] text-[#0F213B] text-xs font-bold transition-colors"
            >
              Start your journey
            </NuxtLink>
            <NuxtLink
              to="/contact"
              class="inline-flex items-center justify-center px-5 py-2.5 rounded-md border border-white/25 hover:bg-white/10 text-white text-xs font-semibold transition-colors"
            >
              Contact us
            </NuxtLink>
          </div>
        </div>

        <div class="w-40 h-40 sm:w-44 sm:h-44 rounded-full overflow-hidden shrink-0 border-4 border-white/15">
          <img
            src="~/assets/images/handskake.jpg"
            alt="Research consultant handshake"
            class="w-full h-full object-cover"
          />
        </div>
      </div>
    </div>
  </section>
</template>
