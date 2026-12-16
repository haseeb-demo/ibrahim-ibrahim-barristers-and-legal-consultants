<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => `${b.value?.title || 'Legal Services'} | Law Firm in ${b.value?.complete_address?.city || 'Lahore'}`)
const description = computed(() => `Professional legal consultancy and barrister services in ${b.value?.complete_address?.city || 'Lahore'}. Dedicated to providing expert legal solutions and guidance.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: title.value
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Form Logic
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@ibrahim-ibrahim.pk'}?subject=${encodeURIComponent(`Enquiry from ${form.value.name} via the website`)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}

// Helpers
const isMobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <!-- Header -->
    <header class="fixed top-0 w-full z-50 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight text-gray-900">{{ b?.title }}</a>
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <a href="#contact" class="hidden md:block bg-(--brand) text-white px-5 py-2.5 rounded-md text-sm font-semibold hover:bg-(--brand-dark)">Consultation</a>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main class="pt-20">
      <!-- Hero -->
      <section id="hero" class="py-20 md:py-32 px-4 max-w-7xl mx-auto text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6 text-balance">{{ b?.title }}</h1>
        <p class="text-lg md:text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Providing professional legal expertise and barrister services in the heart of {{ b?.complete_address?.city || 'Lahore' }}.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-md font-semibold hover:bg-(--brand-dark)">Book Consultation</a>
          <a :href="'tel:' + b?.phone" class="border border-gray-300 px-8 py-4 rounded-md font-semibold hover:bg-gray-50 flex items-center justify-center gap-2">
            <UIcon name="i-lucide-phone" /> Call Now
          </a>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8 text-center">Our Commitment</h2>
          <div class="space-y-6 text-gray-700 leading-relaxed text-lg">
            <p>At {{ b?.title }}, we specialize in delivering high-quality legal consultancy and barrister services tailored to the needs of our clients. With a prime office location in Al Hafeez Tower, Gulberg III, we are committed to upholding the highest standards of professional integrity.</p>
            <p>Our approach is centered on clear communication, strategic analysis, and providing dedicated legal support to navigate complex issues effectively.</p>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Our Legal Expertise</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div class="p-8 border border-gray-100 rounded-xl shadow-sm hover:shadow-md transition">
            <UIcon name="i-lucide-gavel" class="size-10 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-3">Barrister Services</h3>
            <p class="text-gray-600">Expert legal representation in courts, advocacy, and specialized legal advice for both individuals and corporate clients.</p>
          </div>
          <div class="p-8 border border-gray-100 rounded-xl shadow-sm hover:shadow-md transition">
            <UIcon name="i-lucide-scroll-text" class="size-10 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-3">Legal Consultancy</h3>
            <p class="text-gray-600">Comprehensive legal guidance, contract analysis, and strategic consulting for complex legal challenges.</p>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-20 max-w-3xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8 text-center">Request a Consultation</h2>
        <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm space-y-6">
          <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" v-model="form.website">
          <div>
            <label class="block text-sm font-medium mb-1">Full Name</label>
            <input v-model="form.name" required class="w-full border border-gray-300 rounded-md p-3" placeholder="Enter your name">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email Address</label>
            <input v-model="form.email" type="email" required class="w-full border border-gray-300 rounded-md p-3" placeholder="email@example.com">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required rows="4" class="w-full border border-gray-300 rounded-md p-3" placeholder="How can we help you?"></textarea>
          </div>
          <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white py-4 rounded-md font-bold hover:bg-(--brand-dark)">Send Enquiry</button>
          <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
          <p v-if="status === 'success'" class="text-green-600 text-sm text-center">Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'info@ibrahim-ibrahim.pk' }}.</p>
        </form>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-50 py-12 border-t border-gray-100 text-sm text-center px-4">
      <div class="max-w-7xl mx-auto">
        <p class="font-bold mb-2">{{ b?.title }}</p>
        <p class="text-gray-600 mb-6">{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
        <p class="text-gray-500">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="'tel:' + b?.phone" class="flex-1 bg-(--brand) text-white py-3 rounded-md text-center font-bold">Call</a>
      <a href="#contact" class="flex-1 bg-gray-900 text-white py-3 rounded-md text-center font-bold">Consult</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
