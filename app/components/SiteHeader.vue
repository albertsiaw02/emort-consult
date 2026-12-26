<template>
  <header class="sticky top-0 z-50 bg-white border-b border-slate-100 shadow-[0_1px_3px_rgba(15,33,59,0.04)]">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <!-- Logo -->
      <a href="#home" class="flex items-center gap-2 shrink-0">
        <span class="w-8 h-8 rounded-lg bg-[#1D5BD6]/10 flex items-center justify-center text-[#1D5BD6]">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 3L1 9l4 2.18v6L12 21l7-3.82v-6l2-1.09V17h2V9L12 3zm6.82 6L12 12.72 5.18 9 12 5.28 18.82 9zM17 15.99l-5 2.73-5-2.73v-3.72L12 15l5-2.73v3.72z"/>
          </svg>
        </span>
        <span class="text-lg font-extrabold tracking-tight text-[#0F213B]">EMRC</span>
      </a>

      <!-- Desktop Navigation -->
      <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600">
        <a href="#home" class="text-[#0F213B] font-semibold hover:text-[#1D5BD6] transition-colors">Home</a>
        <a href="#about" class="hover:text-[#1D5BD6] transition-colors">About</a>
        <div class="relative group">
          <a href="#services" class="inline-flex items-center gap-1 hover:text-[#1D5BD6] transition-colors py-2">
            Services
            <svg class="w-3.5 h-3.5 text-slate-400 group-hover:text-[#1D5BD6] transition-colors" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </a>
          <div class="absolute left-0 top-full w-56 bg-white rounded-xl shadow-lg border border-slate-100 py-2 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-150">
            <a href="#services" class="block px-4 py-2 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Thesis &amp; Dissertation Coaching</a>
            <a href="#services" class="block px-4 py-2 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Data Analysis Coaching</a>
            <a href="#services" class="block px-4 py-2 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Publication &amp; Proposals</a>
            <a href="#services" class="block px-4 py-2 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Editing &amp; Referencing</a>
            <a href="#services" class="block px-4 py-2 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Consultancy &amp; Surveys</a>
            <a href="#services" class="block px-4 py-2 text-xs text-slate-600 hover:bg-slate-50 hover:text-[#1D5BD6]">Organisational Training</a>
          </div>
        </div>
        <a href="#training" class="hover:text-[#1D5BD6] transition-colors">Training</a>
        <a href="#blog" class="hover:text-[#1D5BD6] transition-colors">Blog</a>
        <a href="#contact" class="hover:text-[#1D5BD6] transition-colors">Contact</a>
      </nav>

      <!-- Search -->
      <div class="hidden sm:flex items-center relative w-48 lg:w-56">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Search..."
          class="w-full h-9 pl-3.5 pr-9 text-xs bg-slate-50 border border-slate-200 rounded-md text-slate-700 placeholder-slate-400 focus:outline-none focus:border-[#1D5BD6] focus:bg-white transition-colors"
        />
        <svg class="w-4 h-4 text-slate-400 absolute right-3 pointer-events-none" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
        </svg>
      </div>

      <!-- Mobile menu button -->
      <button
        type="button"
        @click="mobileOpen = !mobileOpen"
        class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100"
        aria-label="Toggle navigation"
      >
        <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path v-if="!mobileOpen" stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          <path v-else stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile Nav -->
    <div v-if="mobileOpen" class="md:hidden border-t border-slate-100 bg-white px-4 py-3 space-y-2 text-sm">
      <a href="#home" @click="mobileOpen = false" class="block py-1.5 font-medium text-[#0F213B]">Home</a>
      <a href="#about" @click="mobileOpen = false" class="block py-1.5 text-slate-600">About</a>
      <a href="#services" @click="mobileOpen = false" class="block py-1.5 text-slate-600">Services</a>
      <a href="#training" @click="mobileOpen = false" class="block py-1.5 text-slate-600">Training</a>
      <a href="#blog" @click="mobileOpen = false" class="block py-1.5 text-slate-600">Blog</a>
      <a href="#contact" @click="mobileOpen = false" class="block py-1.5 text-slate-600">Contact</a>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const searchQuery = ref('')
const mobileOpen = ref(false)
</script>
