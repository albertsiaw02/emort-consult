<template>
  <header class="fixed top-3 left-0 right-0 z-50 px-4 sm:px-6 pointer-events-none">
    <div class="max-w-6xl mx-auto flex items-center justify-between gap-4">
      <!-- Logo on its own (left) -->
      <NuxtLink
        to="/"
        class="pointer-events-auto flex items-center gap-2 bg-white/95 backdrop-blur-md px-3.5 py-2 rounded-full border border-slate-200/80 shadow-sm shrink-0"
      >
        <span class="w-6 h-6 rounded-md bg-[#1D5BD6]/10 flex items-center justify-center text-[#1D5BD6]">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 3L1 9l4 2.18v6L12 21l7-3.82v-6l2-1.09V17h2V9L12 3zm6.82 6L12 12.72 5.18 9 12 5.28 18.82 9zM17 15.99l-5 2.73-5-2.73v-3.72L12 15l5-2.73v3.72z"/>
          </svg>
        </span>
        <span class="text-sm font-extrabold tracking-tight text-[#0F213B]">EMRC</span>
      </NuxtLink>

        <!-- Compact Nav Pill on its own (center) -->
        <nav class="pointer-events-auto hidden md:flex items-center gap-5 bg-white/95 backdrop-blur-md px-5 py-2 rounded-full border border-slate-200/80 shadow-sm text-xs font-medium text-slate-600">
          <NuxtLink to="/" class="text-[#0F213B] font-semibold hover:text-[#1D5BD6] transition-colors">Home</NuxtLink>
          <a href="/#about" class="hover:text-[#1D5BD6] transition-colors">About</a>
          <div class="relative group">
            <NuxtLink to="/services" class="inline-flex items-center gap-1 hover:text-[#1D5BD6] transition-colors">
              Services
              <svg class="w-3 h-3 text-slate-400 group-hover:text-[#1D5BD6] transition-colors" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </NuxtLink>
            <div class="absolute left-0 top-full mt-2 w-52 bg-white rounded-xl shadow-lg border border-slate-100 py-2 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-150">
              <NuxtLink to="/services" class="block px-4 py-1.5 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Thesis &amp; Dissertation Coaching</NuxtLink>
              <NuxtLink to="/services" class="block px-4 py-1.5 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Data Analysis Coaching</NuxtLink>
              <NuxtLink to="/services" class="block px-4 py-1.5 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Publication &amp; Proposals</NuxtLink>
              <NuxtLink to="/services" class="block px-4 py-1.5 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Editing &amp; Referencing</NuxtLink>
              <NuxtLink to="/services" class="block px-4 py-1.5 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Consultancy &amp; Surveys</NuxtLink>
              <NuxtLink to="/services" class="block px-4 py-1.5 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Organisational Training</NuxtLink>
            </div>
          </div>
          <NuxtLink to="/training" class="hover:text-[#1D5BD6] transition-colors">Training</NuxtLink>
          <NuxtLink to="/blog" class="hover:text-[#1D5BD6] transition-colors">Blog</NuxtLink>
          <NuxtLink to="/contact" class="hover:text-[#1D5BD6] transition-colors">Contact</NuxtLink>
        </nav>

      <!-- Search Icon & Mobile Menu Button (right, large tap targets) -->
      <div class="pointer-events-auto flex items-center gap-2.5 shrink-0">
        <div class="relative flex items-center">
          <input
            v-if="searchOpen"
            v-model="searchQuery"
            type="text"
            placeholder="Search..."
            autofocus
            class="hidden sm:block w-48 h-10 pl-4 pr-10 text-xs bg-white/95 backdrop-blur-md border border-slate-200/80 rounded-full text-slate-700 placeholder-slate-400 shadow-sm focus:outline-none focus:border-[#1D5BD6]"
          />
          <button
            type="button"
            @click="searchOpen = !searchOpen"
            aria-label="Toggle search"
            class="w-10 h-10 rounded-full bg-white/95 backdrop-blur-md border border-slate-200/80 shadow-sm flex items-center justify-center text-slate-600 hover:text-[#1D5BD6] transition-colors cursor-pointer"
            :class="searchOpen ? 'sm:absolute sm:right-0 sm:border-transparent sm:bg-transparent sm:shadow-none' : ''"
          >
            <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
            </svg>
          </button>
        </div>

        <!-- Mobile menu button -->
        <button
          type="button"
          @click="mobileOpen = !mobileOpen"
          class="md:hidden w-10 h-10 rounded-full bg-white/95 backdrop-blur-md border border-slate-200/80 shadow-sm flex items-center justify-center text-slate-600 cursor-pointer"
          aria-label="Toggle navigation"
        >
          <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path v-if="!mobileOpen" stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            <path v-else stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Search Bar Dropdown -->
    <div v-if="searchOpen" class="pointer-events-auto sm:hidden mt-2 max-w-6xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-lg p-3">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search services, blog, training..."
        autofocus
        class="w-full h-10 px-4 text-xs bg-slate-50 border border-slate-200 rounded-full text-slate-700 placeholder-slate-400 focus:outline-none focus:border-[#1D5BD6]"
      />
    </div>

    <!-- Mobile Nav -->
    <div v-if="mobileOpen" class="pointer-events-auto md:hidden mt-2 max-w-6xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-lg px-4 py-3 space-y-2 text-sm">
      <NuxtLink to="/" @click="mobileOpen = false" class="block py-2 font-semibold text-[#0F213B]">Home</NuxtLink>
      <a href="/#about" @click="mobileOpen = false" class="block py-2 text-slate-600">About</a>
      <NuxtLink to="/services" @click="mobileOpen = false" class="block py-2 text-slate-600">Services</NuxtLink>
      <NuxtLink to="/training" @click="mobileOpen = false" class="block py-2 text-slate-600">Training</NuxtLink>
      <NuxtLink to="/blog" @click="mobileOpen = false" class="block py-2 text-slate-600">Blog</NuxtLink>
      <NuxtLink to="/contact" @click="mobileOpen = false" class="block py-2 text-slate-600">Contact</NuxtLink>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const searchQuery = ref('')
const searchOpen = ref(false)
const mobileOpen = ref(false)
</script>
