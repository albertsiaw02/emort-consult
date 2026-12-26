<template>
  <section id="blog" class="min-h-[calc(100vh-4rem)] flex items-center py-20 bg-white">
    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6">
      <!-- Section Header -->
      <div class="text-center mb-10">
        <p class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider mb-1">Blog</p>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] max-w-md mx-auto leading-tight">
          Insights, Tips, and the Latest in Research
        </h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-3 rounded-full"></div>
      </div>

      <!-- 3-Column Blog Grid -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <article
          v-for="post in posts"
          :key="post.title"
          class="flex flex-col"
        >
          <div class="h-44 rounded-xl bg-[#D6DFEE] flex items-center justify-center mb-4">
            <span class="text-xs font-medium text-slate-600">Photo</span>
          </div>
          <p class="text-[11px] text-slate-400 mb-1.5">
            {{ post.category }} &bull; [DATE]
          </p>
          <h3 class="text-sm font-bold text-[#0F213B] leading-snug mb-4 flex-1">
            {{ post.title }}
          </h3>
          <div>
            <a
              href="#contact"
              class="inline-flex items-center justify-center px-4 py-1.5 rounded-md bg-[#0F213B] hover:bg-[#19335A] text-white text-[11px] font-semibold transition-colors"
            >
              Read more
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const posts = [
  {
    category: 'Writing',
    title: 'How to Identify a Research Gap',
  },
  {
    category: 'Methods',
    title: 'Choosing Between Quantitative and Qualitative Methods',
  },
  {
    category: 'Viva',
    title: 'Preparing for Your Mock Viva',
  },
]
</script>
