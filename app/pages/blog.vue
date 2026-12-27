<template>
  <div class="relative bg-white pt-20 pb-20 overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -right-24 top-44 w-64 h-64 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <div class="absolute -left-24 bottom-24 w-72 h-72 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute top-36 left-12 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>
    <span class="absolute bottom-20 right-16 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>
    <!-- Category Filter Bar -->
    <div class="border-b border-slate-200 bg-white">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 flex items-center gap-6 overflow-x-auto py-3 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
        <button
          v-for="cat in categories"
          :key="cat"
          type="button"
          @click="activeCategory = cat"
          class="whitespace-nowrap transition-colors cursor-pointer"
          :class="activeCategory === cat ? 'text-[#0F213B] font-bold' : 'hover:text-[#1D5BD6]'"
        >
          {{ cat }}
        </button>
      </div>
    </div>

    <!-- Editorial Hero Banner -->
    <section class="max-w-6xl mx-auto px-4 sm:px-6 mt-8">
      <div class="bg-[#E6F2F5] p-8 sm:p-12 grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
        <div class="md:col-span-7">
          <h1 class="text-3xl sm:text-4xl font-extrabold text-[#0F213B] leading-tight mb-3">
            EMRC Research Insights &amp; Academic Guides
          </h1>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-6 max-w-lg">
            Practical tutorials, methodology breakdowns, and viva preparation tips written by our senior research consultants.
          </p>
          <div class="flex flex-wrap items-center gap-3">
            <a
              href="#latest-posts"
              class="px-5 py-2.5 rounded-md bg-[#0F213B] hover:bg-[#19335A] text-white text-xs font-semibold transition-colors"
            >
              Learn more
            </a>
            <NuxtLink
              to="/contact"
              class="px-5 py-2.5 rounded-md border border-[#1D5BD6] text-[#1D5BD6] hover:bg-[#1D5BD6] hover:text-white text-xs font-semibold transition-colors"
            >
              Book Coaching
            </NuxtLink>
          </div>
        </div>
        <div class="md:col-span-5 flex justify-center">
          <div class="w-full h-52 bg-[#D6DFEE] overflow-hidden">
            <img src="~/assets/images/handskake.jpg" alt="EMRC Research" class="w-full h-full object-cover" />
          </div>
        </div>
      </div>
    </section>

    <!-- Featured for Researchers (3-Column Asymmetric Grid) -->
    <section class="max-w-6xl mx-auto px-4 sm:px-6 mt-14">
      <div class="border-b border-slate-200 pb-2 mb-8">
        <h2 class="text-sm font-bold text-[#0F213B]">Featured for researchers</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <!-- Left: Large Featured Article -->
        <article class="lg:col-span-5 flex flex-col">
          <div class="h-52 bg-[#D6DFEE] mb-4 overflow-hidden">
            <img src="~/assets/images/contacthero.jpg" alt="Featured research article" class="w-full h-full object-cover" />
          </div>
          <h3 class="text-lg font-extrabold text-[#0F213B] leading-snug mb-2">
            How to Identify a Research Gap That Reviewers Respect
          </h3>
          <p class="text-xs text-slate-600 leading-relaxed mb-3">
            A step-by-step framework for synthesising recent literature and framing a defensible problem statement.
          </p>
          <p class="text-[11px] text-slate-400">EMRC Editorial &bull; 6 min read</p>
        </article>

        <!-- Middle: 2 Stacked Medium Articles -->
        <div class="lg:col-span-4 space-y-6">
          <article v-for="item in middleFeatured" :key="item.title" class="flex gap-4 items-start">
            <div class="w-24 h-24 bg-[#D6DFEE] shrink-0"></div>
            <div>
              <h3 class="text-sm font-bold text-[#0F213B] leading-snug mb-1">{{ item.title }}</h3>
              <p class="text-[11px] text-slate-500 line-clamp-2 mb-1.5">{{ item.excerpt }}</p>
              <p class="text-[10px] text-slate-400">{{ item.meta }}</p>
            </div>
          </article>
        </div>

        <!-- Right: 3 Compact Articles -->
        <div class="lg:col-span-3 space-y-5">
          <article v-for="item in rightFeatured" :key="item.title" class="flex gap-3 items-start">
            <div class="w-16 h-16 bg-[#D6DFEE] shrink-0"></div>
            <div>
              <h3 class="text-xs font-bold text-[#0F213B] leading-snug mb-1">{{ item.title }}</h3>
              <p class="text-[10px] text-slate-400">{{ item.meta }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Latest Posts + Popular Posts Sidebar -->
    <section id="latest-posts" class="max-w-6xl mx-auto px-4 sm:px-6 mt-16">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
        <!-- Left: Latest Posts 2-Column Grid -->
        <div class="lg:col-span-8">
          <div class="border-b border-slate-200 pb-2 mb-8">
            <h2 class="text-sm font-bold text-[#0F213B]">Latest Posts</h2>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-8">
            <article v-for="post in filteredPosts" :key="post.title" class="flex flex-col">
              <div class="h-44 bg-[#D6DFEE] mb-3.5"></div>
              <h3 class="text-base font-extrabold text-[#0F213B] leading-snug mb-2">
                {{ post.title }}
              </h3>
              <p class="text-xs text-slate-500 leading-relaxed mb-3 flex-1">
                {{ post.excerpt }}
              </p>
              <p class="text-[11px] text-slate-400">{{ post.category }} &bull; {{ post.meta }}</p>
            </article>
          </div>
        </div>

        <!-- Right: Popular Posts Numbered 01-05 -->
        <aside class="lg:col-span-4">
          <div class="border-b border-slate-200 pb-2 mb-6">
            <h2 class="text-sm font-bold text-[#0F213B]">Popular Posts</h2>
          </div>

          <div class="space-y-5">
            <div v-for="(pop, idx) in popularPosts" :key="pop.title" class="flex items-start gap-4">
              <span class="text-2xl font-extrabold text-slate-200 leading-none shrink-0">
                0{{ idx + 1 }}
              </span>
              <div>
                <h3 class="text-xs font-bold text-[#0F213B] leading-snug mb-1">{{ pop.title }}</h3>
                <p class="text-[10px] text-slate-400">{{ pop.meta }}</p>
              </div>
            </div>
          </div>
        </aside>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

const categories = ['ALL', 'WRITING', 'METHODS', 'DATA ANALYSIS', 'VIVA PREP', 'PUBLICATION']
const activeCategory = ref('ALL')

const middleFeatured = [
  {
    title: 'Choosing Between Quantitative and Qualitative Methods',
    excerpt: 'Match your research questions to the right design without overcomplicating your chapter three.',
    meta: 'Methods • 5 min read',
  },
  {
    title: 'Preparing for Your Mock Viva With Confidence',
    excerpt: 'Common examiner questions and how to defend your methodology and findings clearly.',
    meta: 'Viva Prep • 4 min read',
  },
]

const rightFeatured = [
  { title: 'Cleaning Survey Data in SPSS & STATA', meta: 'Data Analysis • 5 min read' },
  { title: 'Structuring Your Literature Review Matrix', meta: 'Writing • 4 min read' },
  { title: 'APA 7th Referencing Mistakes to Avoid', meta: 'Writing • 3 min read' },
]

const latestPosts = [
  {
    category: 'WRITING',
    title: 'How to Write a Strong Problem Statement',
    excerpt: 'Learn how to connect empirical evidence, policy relevance, and your study objectives.',
    meta: '5 min read',
  },
  {
    category: 'DATA ANALYSIS',
    title: 'Getting Started With SmartPLS Structural Models',
    excerpt: 'A practical checklist for outer loadings, reliability, and bootstrapping.',
    meta: '7 min read',
  },
  {
    category: 'METHODS',
    title: 'Qualitative Coding in NVivo: Step-by-Step',
    excerpt: 'Organise interview transcripts into clear themes and defensible narratives.',
    meta: '6 min read',
  },
  {
    category: 'PUBLICATION',
    title: 'Turning Your Thesis Chapter Into a Journal Article',
    excerpt: 'How to tighten your abstract, tighten tables, and target peer-reviewed journals.',
    meta: '5 min read',
  },
]

const filteredPosts = computed(() => {
  if (activeCategory.value === 'ALL') return latestPosts
  return latestPosts.filter((p) => p.category === activeCategory.value)
})

const popularPosts = [
  { title: 'How to Identify a Research Gap', meta: 'Writing • 6 min read' },
  { title: 'Choosing Between Quantitative and Qualitative Methods', meta: 'Methods • 5 min read' },
  { title: 'Preparing for Your Mock Viva', meta: 'Viva Prep • 4 min read' },
  { title: 'STATA vs SPSS: Which Should You Use?', meta: 'Data Analysis • 5 min read' },
  { title: 'Writing Consultancy & Grant Proposals', meta: 'Publication • 6 min read' },
]
</script>
