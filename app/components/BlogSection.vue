<template>
  <section id="blog" class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-20 bg-white overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -right-24 top-12 w-64 h-64 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute bottom-16 left-12 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>

    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6 relative z-10">
      <!-- Section Header -->
      <div class="text-center mb-10">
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
          <div class="h-44 rounded-none bg-[#D6DFEE] flex items-center justify-center mb-4">
            <span class="text-xs font-medium text-slate-600">Photo</span>
          </div>
          <p class="text-[11px] text-slate-400 mb-1.5">
            {{ post.category }} &bull; [DATE]
          </p>
          <h3 class="text-sm font-bold text-[#0F213B] leading-snug mb-4 flex-1">
            {{ post.title }}
          </h3>
          <div>
            <NuxtLink
              to="/blog"
              class="inline-flex items-center justify-center px-4 py-1.5 rounded-md bg-[#0F213B] hover:bg-[#19335A] text-white text-[11px] font-semibold transition-colors"
            >
              Read more
            </NuxtLink>
          </div>
        </article>
      </div>

      <div class="text-center mt-10">
        <NuxtLink
          to="/resources"
          class="inline-flex items-center justify-center px-6 py-2.5 rounded-md border border-[#0F213B] text-[#0F213B] hover:bg-[#0F213B] hover:text-white text-xs font-semibold transition-colors"
        >
          Browse Free Resources &rarr;
        </NuxtLink>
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
