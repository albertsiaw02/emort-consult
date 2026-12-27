<template>
  <div class="relative bg-white overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -left-24 top-[62vh] w-64 h-64 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <div class="absolute -right-24 bottom-40 w-72 h-72 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute top-[68vh] right-16 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>
    <span class="absolute bottom-24 left-16 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>
    <!-- Hero Banner -->
    <section class="relative min-h-[55vh] flex items-center justify-center text-white text-center overflow-hidden">
      <img
        src="~/assets/images/handskake.jpg"
        alt="EMRC Services"
        class="absolute inset-0 w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-[#0B1B32]/75"></div>
      <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 pt-16">
        <h1 class="text-4xl sm:text-5xl font-extrabold tracking-tight mb-3">Services</h1>
        <p class="text-xs text-slate-300">
          <NuxtLink to="/" class="hover:text-white">Home</NuxtLink> &rarr; <span class="text-[#E5A93C] font-semibold">Services</span>
        </p>
      </div>
    </section>

    <!-- What We Do Overview -->
    <section class="py-16 bg-white">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
        <div class="lg:col-span-5">
          <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] leading-tight">
            We Offer Customized Research &amp; Training Services
          </h2>
        </div>
        <div class="lg:col-span-7 space-y-4">
          <p class="text-sm text-slate-600 leading-relaxed">
            We offer the following services to our dear customers with flexible scheduling and strict academic integrity:
          </p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs sm:text-sm text-[#0F213B] font-medium">
            <div class="flex items-start gap-2.5">
              <span class="text-[#E5A93C] font-bold">&check;</span>
              <span>Customized services for individuals and groups.</span>
            </div>
            <div class="flex items-start gap-2.5">
              <span class="text-[#E5A93C] font-bold">&check;</span>
              <span>Provision of face-to-face training to groups.</span>
            </div>
            <div class="flex items-start gap-2.5">
              <span class="text-[#E5A93C] font-bold">&check;</span>
              <span>Award certification of participation on completion of training.</span>
            </div>
            <div class="flex items-start gap-2.5">
              <span class="text-[#E5A93C] font-bold">&check;</span>
              <span>Trainings organized at your convenience, preferably evenings or weekends.</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-16 bg-[#F3F5F8]">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        <div class="lg:col-span-6">
          <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] leading-tight mb-6">
            Why Choose Us for Your Research Journey?
          </h2>
          <div class="h-64 sm:h-72 bg-[#D6DFEE] overflow-hidden">
            <img src="~/assets/images/contacthero.jpg" alt="EMRC Research Mentorship" class="w-full h-full object-cover" />
          </div>
        </div>

        <div class="lg:col-span-6 space-y-4">
          <div v-for="reason in reasons" :key="reason.title" class="bg-white p-5 border border-slate-200 flex items-start gap-4">
            <span class="w-10 h-10 bg-[#0F213B] text-[#E5A93C] flex items-center justify-center shrink-0 font-bold text-sm">
              &check;
            </span>
            <div>
              <h3 class="text-sm font-bold text-[#0F213B] mb-1">{{ reason.title }}</h3>
              <p class="text-xs text-slate-600 leading-relaxed">{{ reason.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Research and Consultancy Services Grid -->
    <section class="py-20 bg-white">
      <div class="max-w-6xl mx-auto px-4 sm:px-6">
        <div class="text-center mb-12">
          <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B]">Research and Consultancy Services</h2>
          <div class="w-8 h-0.5 bg-[#E5A93C] mx-auto mt-3"></div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="item in researchServices"
            :key="item.title"
            class="bg-white border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow"
          >
            <div class="p-5">
              <div class="flex items-start justify-between gap-2 mb-3">
                <h3 class="text-xs sm:text-sm font-bold text-[#0F213B] leading-snug">{{ item.title }}</h3>
                <NuxtLink to="/contact" class="w-6 h-6 border border-slate-200 flex items-center justify-center text-slate-500 hover:text-[#1D5BD6] shrink-0 text-xs">
                  &nearr;
                </NuxtLink>
              </div>
              <p class="text-[11px] text-slate-500 leading-relaxed">{{ item.category }}</p>
            </div>
            <div class="h-36 bg-[#D6DFEE] overflow-hidden">
              <img :src="item.image" :alt="item.title" class="w-full h-full object-cover" />
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const reasons = [
  {
    title: 'Customized Individual & Group Support',
    desc: 'Tailored mentorship for PhD, DBA, DBL, MPhil, MBA, MSc, and MA candidates.',
  },
  {
    title: 'Face-to-Face Group Training',
    desc: 'Interactive in-person workshops designed for organisations, teams, and student cohorts.',
  },
  {
    title: 'Certificate of Participation',
    desc: 'Participants receive an official certificate of participation upon completion of training.',
  },
  {
    title: 'Evening & Weekend Convenience',
    desc: 'Sessions scheduled at your convenience, preferably evenings or weekends.',
  },
]

const img1 = 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=600&q=75'
const img2 = 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=600&q=75'
const img3 = 'https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=600&q=75'
const img4 = 'https://images.unsplash.com/photo-1434030216411-0b793f4b4173?auto=format&fit=crop&w=600&q=75'

const researchServices = [
  { title: 'PhD, DBA, DBL, MPhil, MBA, MSc, MA Topic Formulation & Discussion', category: 'Thesis & Topic', image: img4 },
  { title: 'Supervision of MPhil, DBA, PhD, MBA Thesis', category: 'Supervision', image: img1 },
  { title: 'Review of MPhil, DBA, PhD, MBA Thesis', category: 'Thesis Review', image: img4 },
  { title: 'Organizing MPhil, PhD Mock Viva', category: 'Viva Preparation', image: img3 },
  { title: 'Data Collection Plan (Quant & Qual) Discussion', category: 'Research Design', image: img2 },
  { title: 'Writing Transcriptions from Interviews', category: 'Qualitative Support', image: img4 },
  { title: 'Developing Manuscripts from Thesis', category: 'Publication', image: img1 },
  { title: 'Writing in Ranked Academic Journals (Coaching or Review)', category: 'Journal Writing', image: img4 },
  { title: 'Academic Proposal Writing (Coaching or Review)', category: 'Proposals', image: img1 },
  { title: 'Consultancy Proposal Writing', category: 'Consultancy', image: img3 },
  { title: 'Formatting, Copyediting & Proofreading Services', category: 'Editing', image: img4 },
  { title: 'Literature Review / Theory / Model / Matrix Development', category: 'Literature Review', image: img1 },
  { title: 'In-Text Citations & List of References (Discussion)', category: 'Referencing', image: img4 },
  { title: 'Methodology (Discussion)', category: 'Methodology', image: img2 },
  { title: 'Methodology Writing (Coaching)', category: 'Methodology', image: img4 },
  { title: 'Research Problem Formation & Research Gap Identification', category: 'Research Gap', image: img1 },
  { title: 'Data Analysis (Discussion)', category: 'Data Analysis', image: img2 },
  { title: 'Writing Discussion of Results, Conclusion & Implications', category: 'Thesis Writing', image: img4 },
  { title: 'Developing Research or Conceptual Model / Framework (Quant & Qual)', category: 'Conceptual Model', image: img2 },
  { title: 'Data Analysis for Inferential / Non-Inferential Statistics (STATA, SPSS, SmartPLS)', category: 'Quantitative Analysis', image: img2 },
  { title: 'Qualitative Data Coding, Thematic or Content Analysis — NVivo', category: 'Qualitative Analysis', image: img2 },
  { title: 'Training of Employees', category: 'Organisational Training', image: img3 },
  { title: 'Conducting Market Survey & Social Research', category: 'Surveys & Research', image: img3 },
]
</script>
