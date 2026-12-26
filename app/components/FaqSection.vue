<template>
  <section class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-20 bg-[#F3F5F8] overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -right-24 top-16 w-64 h-64 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute bottom-20 left-16 w-2.5 h-2.5 rounded-full bg-[#E84C3D]/80 pointer-events-none"></span>

    <div class="max-w-3xl w-full mx-auto px-4 sm:px-6 relative z-10">
      <!-- Section Header -->
      <div class="text-center mb-10">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">Common questions</h2>
        <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-2.5 rounded-full"></div>
      </div>

      <!-- Accordion Items -->
      <div class="space-y-3">
        <div
          v-for="(faq, index) in faqs"
          :key="faq.question"
          class="bg-white rounded-none border border-slate-100 shadow-[0_1px_4px_rgba(15,33,59,0.03)] overflow-hidden"
        >
          <button
            type="button"
            @click="toggle(index)"
            class="w-full px-5 py-4 text-left flex items-center gap-3 text-xs sm:text-sm font-bold text-[#0F213B] hover:bg-slate-50/60 transition-colors cursor-pointer"
          >
            <svg
              class="w-3 h-3 text-[#0F213B] shrink-0 transition-transform duration-200"
              :class="{ 'rotate-90': openIndex === index }"
              viewBox="0 0 24 24"
              fill="currentColor"
            >
              <path d="M8 5v14l11-7z" />
            </svg>
            <span>{{ faq.question }}</span>
          </button>
          <div
            v-show="openIndex === index"
            class="px-5 pb-4 pl-11 text-xs sm:text-sm text-slate-600 leading-relaxed border-t border-slate-50 pt-2"
          >
            {{ faq.answer }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const openIndex = ref<number | null>(null)

const toggle = (index: number) => {
  openIndex.value = openIndex.value === index ? null : index
}

const faqs = [
  {
    question: 'Do you write theses for students?',
    answer:
      'No. EMRC provides coaching, mentorship, and technical guidance so you can plan, analyse, and write your own research with confidence and academic integrity.',
  },
  {
    question: 'How much does it cost?',
    answer:
      'Fees depend on the type of support (one-to-one coaching, data analysis, editing, or group training) and scope. Contact us with your topic and timeline for a clear quote.',
  },
  {
    question: 'Is my data kept confidential?',
    answer:
      'Yes. All research topics, datasets, drafts, and personal details shared with our consultants are treated with strict confidentiality.',
  },
]
</script>
