<template>
  <div class="relative bg-white overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -left-24 top-[108vh] w-64 h-64 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <div class="absolute -right-24 bottom-80 w-72 h-72 rounded-full border border-[#68C38E]/45 pointer-events-none"></div>
    <span class="absolute top-[112vh] right-16 w-2.5 h-2.5 rounded-full bg-[#F5A623]/80 pointer-events-none"></span>
    <span class="absolute bottom-96 left-14 w-2.5 h-2.5 rounded-full bg-[#19A9E5]/80 pointer-events-none"></span>
    <!-- Full-Screen Hero Banner with contacthero.jpg -->
    <section class="relative min-h-screen flex items-center justify-center text-white text-center overflow-hidden">
      <img
        src="~/assets/images/contacthero.jpg"
        alt="Contact EMRC Research Consultants"
        class="absolute inset-0 w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-[#0B1B32]/70"></div>
      <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 pt-16">
        <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight mb-4">Contact</h1>
        <p class="text-sm sm:text-base text-slate-200 max-w-xl mx-auto">
          Speak with our research consultants for thesis coaching, data analysis, and organisational training.
        </p>
      </div>
    </section>

    <!-- Contact Info 4 Cards -->
    <section class="py-16 bg-white">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 text-center">
        <p class="text-[11px] font-bold uppercase tracking-widest text-[#E5A93C] mb-2">
          &bull; CONTACT INFO &bull;
        </p>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] mb-2">
          <span class="text-[#1D5BD6]">Contact</span> &amp; Join Together
        </h2>
        <p class="text-xs sm:text-sm text-slate-500 max-w-lg mx-auto mb-10">
          Have questions about thesis coaching, data analysis, or group training? Reach out to our team.
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5 text-left">
          <div class="bg-white border border-slate-200 p-6 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-9 h-9 bg-[#0F213B] text-white flex items-center justify-center shrink-0">
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
              </span>
              <div>
                <p class="text-[10px] uppercase tracking-wider text-slate-400">Location..</p>
                <p class="text-sm font-bold text-[#0F213B]">Visit Us At</p>
              </div>
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">[ADDRESS]</p>
          </div>

          <div class="bg-white border border-slate-200 p-6 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-9 h-9 bg-[#0F213B] text-white flex items-center justify-center shrink-0">
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                </svg>
              </span>
              <div>
                <p class="text-[10px] uppercase tracking-wider text-slate-400">24*7 SERVICE..</p>
                <p class="text-sm font-bold text-[#0F213B]">Call Us On</p>
              </div>
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">
              Tel: [PHONE NUMBER]<br />
              WhatsApp: [WHATSAPP NUMBER]
            </p>
          </div>

          <div class="bg-white border border-slate-200 p-6 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-9 h-9 bg-[#0F213B] text-white flex items-center justify-center shrink-0">
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </span>
              <div>
                <p class="text-[10px] uppercase tracking-wider text-slate-400">DROP A LINE..</p>
                <p class="text-sm font-bold text-[#0F213B]">Mail Address</p>
              </div>
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">[EMAIL ADDRESS]</p>
          </div>

          <div class="bg-white border border-slate-200 p-6 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <span class="w-9 h-9 bg-[#0F213B] text-white flex items-center justify-center shrink-0">
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
              </span>
              <div>
                <p class="text-[10px] uppercase tracking-wider text-slate-400">OFFICE HOURS..</p>
                <p class="text-sm font-bold text-[#0F213B]">Opening Time</p>
              </div>
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">
              Mon - Fri: 9am - 6pm<br />
              Weekends: By appointment
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Reach & Get In Touch With Us -->
    <section class="py-16 bg-[#F8FAFC]">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        <!-- Left: Chat Card + Consultant Photo Placeholder -->
        <div class="lg:col-span-6 flex flex-col sm:flex-row items-center gap-6">
          <div class="bg-[#1D5BD6] text-white p-6 w-full sm:w-56 text-center shadow-md shrink-0">
            <div class="w-12 h-12 mx-auto mb-3 bg-white/15 flex items-center justify-center">
              <svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z" />
              </svg>
            </div>
            <h3 class="text-sm font-bold mb-2">Chat With Live !</h3>
            <p class="text-[11px] text-white/85 leading-relaxed mb-4">
              Speak directly with an EMRC research consultant about your topic or data.
            </p>
            <a
              href="#contact-form"
              class="inline-block px-4 py-2 bg-white text-[#0F213B] text-[11px] font-bold uppercase tracking-wide"
            >
              LET'S CHAT
            </a>
          </div>

          
        </div>

        <!-- Right: Form -->
        <div id="contact-form" class="lg:col-span-6">
          <p class="text-[11px] font-bold uppercase tracking-widest text-[#E5A93C] mb-2">
            &bull; CONTACT US &bull;
          </p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] mb-6">
            <span class="text-[#1D5BD6]">Reach</span> &amp; Get In Touch With Us !
          </h2>

          <form @submit.prevent="handleSubmit" class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <input
                v-model="form.name"
                type="text"
                required
                placeholder="Your Name*"
                class="w-full h-10 px-4 text-xs bg-white border border-slate-200 focus:outline-none focus:border-[#1D5BD6]"
              />
              <input
                v-model="form.email"
                type="email"
                required
                placeholder="Your Email*"
                class="w-full h-10 px-4 text-xs bg-white border border-slate-200 focus:outline-none focus:border-[#1D5BD6]"
              />
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <input
                v-model="form.phone"
                type="text"
                required
                placeholder="Your number*"
                class="w-full h-10 px-4 text-xs bg-white border border-slate-200 focus:outline-none focus:border-[#1D5BD6]"
              />
              <input
                v-model="form.subject"
                type="text"
                required
                placeholder="Your Subject*"
                class="w-full h-10 px-4 text-xs bg-white border border-slate-200 focus:outline-none focus:border-[#1D5BD6]"
              />
            </div>
            <textarea
              v-model="form.message"
              rows="4"
              required
              placeholder="Enter message"
              class="w-full p-4 text-xs bg-white border border-slate-200 focus:outline-none focus:border-[#1D5BD6] resize-y"
            ></textarea>

            <button
              type="submit"
              class="px-7 py-3 bg-[#E5A93C] hover:bg-[#D4972B] text-[#0F213B] text-xs font-extrabold uppercase tracking-wide transition-colors cursor-pointer"
            >
              SEND MESSAGE
            </button>

            <p v-if="submitted" class="text-xs text-emerald-600 font-medium pt-1">
              Thank you! Your message has been sent.
            </p>
          </form>
        </div>
      </div>
    </section>

    <!-- What Happens Next Strip -->
    <section class="py-16 bg-white border-t border-slate-100">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 text-center">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] mb-3">What Happens After You Reach Out?</h2>
        <p class="text-xs sm:text-sm text-slate-500 max-w-xl mx-auto mb-10">
          Our consultation process is simple, confidential, and tailored to your academic or organisational timeline.
        </p>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-left">
          <div class="p-6 border border-slate-200 bg-[#F8FAFC]">
            <p class="text-xs font-extrabold text-[#1D5BD6] mb-2">01. Initial Review</p>
            <h3 class="text-sm font-bold text-[#0F213B] mb-1.5">We Assess Your Needs</h3>
            <p class="text-xs text-slate-600 leading-relaxed">
              A senior consultant reviews your topic, dataset, or training request within 24 hours.
            </p>
          </div>
          <div class="p-6 border border-slate-200 bg-[#F8FAFC]">
            <p class="text-xs font-extrabold text-[#1D5BD6] mb-2">02. Discovery Call</p>
            <h3 class="text-sm font-bold text-[#0F213B] mb-1.5">Agree Scope &amp; Schedule</h3>
            <p class="text-xs text-slate-600 leading-relaxed">
              We align on milestones, preferred evening or weekend sessions, and transparent pricing.
            </p>
          </div>
          <div class="p-6 border border-slate-200 bg-[#F8FAFC]">
            <p class="text-xs font-extrabold text-[#1D5BD6] mb-2">03. Mentorship Begins</p>
            <h3 class="text-sm font-bold text-[#0F213B] mb-1.5">Work With Your Mentor</h3>
            <p class="text-xs text-slate-600 leading-relaxed">
              Start one-to-one coaching, data analysis walkthroughs, or group training with full confidentiality.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Full-Width Map Placeholder -->
    <section class="w-full h-72 bg-[#D6DFEE] flex items-center justify-center border-t border-slate-200">
      <span class="text-xs font-medium text-slate-600">Map: EMRC Office Location</span>
    </section>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'

const form = reactive({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: '',
})

const submitted = ref(false)

const handleSubmit = () => {
  submitted.value = true
  form.name = ''
  form.email = ''
  form.phone = ''
  form.subject = ''
  form.message = ''
}
</script>
