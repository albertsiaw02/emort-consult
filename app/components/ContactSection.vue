<template>
  <section id="contact" class="relative min-h-[calc(100vh-4.5rem)] flex items-center py-20 bg-white overflow-hidden">
    <!-- Decorative circles & dots -->
    <div class="absolute -left-24 bottom-8 w-64 h-64 rounded-full border border-[#E88D82]/45 pointer-events-none"></div>
    <span class="absolute top-16 right-20 w-2.5 h-2.5 rounded-full bg-[#77B943]/80 pointer-events-none"></span>

    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6 grid grid-cols-1 md:grid-cols-2 gap-12 items-start relative z-10">
      <!-- Left: Contact Details -->
      <div>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-[#0F213B] leading-tight mb-5">
          Talk to us about your research
        </h2>
        <div class="space-y-2 text-xs sm:text-sm text-slate-600">
          <p><span class="font-medium text-slate-700">Phone:</span> [PHONE NUMBER]</p>
          <p><span class="font-medium text-slate-700">WhatsApp:</span> [WHATSAPP NUMBER]</p>
          <p><span class="font-medium text-slate-700">Email:</span> [EMAIL ADDRESS]</p>
          <p><span class="font-medium text-slate-700">Office:</span> [ADDRESS]</p>
        </div>
      </div>

      <!-- Right: Enquiry Form -->
      <div class="bg-white rounded-xl p-6 border border-slate-200 shadow-[0_4px_20px_rgba(15,33,59,0.04)]">
        <form @submit.prevent="handleSubmit" class="space-y-4">
          <div>
            <label for="name" class="block text-xs font-semibold text-[#0F213B] mb-1.5">Name</label>
            <input
              id="name"
              v-model="form.name"
              type="text"
              required
              class="w-full h-9 px-3 text-xs border border-slate-200 rounded-md focus:outline-none focus:border-[#1D5BD6]"
            />
          </div>

          <div>
            <label for="contact-info" class="block text-xs font-semibold text-[#0F213B] mb-1.5">Email or phone</label>
            <input
              id="contact-info"
              v-model="form.contact"
              type="text"
              required
              class="w-full h-9 px-3 text-xs border border-slate-200 rounded-md focus:outline-none focus:border-[#1D5BD6]"
            />
          </div>

          <div>
            <label for="message" class="block text-xs font-semibold text-[#0F213B] mb-1.5">How can we help?</label>
            <textarea
              id="message"
              v-model="form.message"
              rows="4"
              required
              class="w-full p-3 text-xs border border-slate-200 rounded-md focus:outline-none focus:border-[#1D5BD6] resize-y"
            ></textarea>
          </div>

          <button
            type="submit"
            class="w-full py-2.5 rounded-md bg-[#E5A93C] hover:bg-[#D4972B] text-[#0F213B] text-xs font-bold transition-colors cursor-pointer"
          >
            Send enquiry
          </button>

          <p v-if="submitted" class="text-xs text-emerald-600 font-medium text-center pt-1">
            Thank you! Your enquiry has been received.
          </p>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'

const form = reactive({
  name: '',
  contact: '',
  message: '',
})

const submitted = ref(false)

const handleSubmit = () => {
  submitted.value = true
  form.name = ''
  form.contact = ''
  form.message = ''
}
</script>
