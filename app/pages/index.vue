<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Schema
useSeoMeta({
  title: `${b.value?.title || 'Legal Services'} | Law Firm in Lahore`,
  description: 'Professional legal services in Lahore, specializing in civil, family, and corporate law. Dedicated to providing expert guidance and representation.',
  ogTitle: `${b.value?.title || 'Legal Services'} | Law Firm in Lahore`,
  ogDescription: 'Expert legal counsel in Lahore. Our team provides professional, dedicated representation for civil, criminal, and family law matters.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Legal Services'} | Law Firm in Lahore`,
  twitterDescription: 'Professional legal services in Lahore. Trusted counsel for your legal needs.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

// Helper: Normalize
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])

const businessName = computed(() => cleanString(b.value?.title))
const address = computed(() => b.value?.address || 'Lahore, Pakistan')
const phone = computed(() => b.value?.phone || '')

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (!form.value.name || !form.value.email || !form.value.message) return
  status.value = 'sending'
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-gray-900">{{ businessName }}</a>
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">Contact</a>
        </div>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <!-- Mobile Nav -->
      <div v-if="isMobileMenuOpen" class="md:hidden bg-white p-4 border-t flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#services" @click="isMobileMenuOpen = false">Services</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false" class="text-(--brand)">Contact</a>
      </div>
    </header>

    <main id="top">
      <!-- Hero -->
      <section class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6">{{ businessName }}</h1>
          <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Expert legal representation in Lahore. Dedicated to protecting your rights with integrity and professional excellence.</p>
          <div class="flex justify-center gap-4">
            <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-lg font-bold hover:bg-(--brand-dark)">Schedule Consultation</a>
            <a :href="`tel:${phone}`" class="px-8 py-4 bg-white border border-gray-200 rounded-lg font-bold hover:bg-gray-50">{{ phone }}</a>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-6">Committed to Justice</h2>
          <p class="text-gray-600 mb-4">With a deep-rooted commitment to our clients in Lahore, we provide specialized legal services across civil, corporate, and criminal matters. Our firm is built on a foundation of honesty and professional excellence.</p>
          <p class="text-gray-600">We take the time to understand the unique challenges of every case, ensuring personalized legal strategies that fight for what is right.</p>
        </div>
        <div class="bg-(--brand-soft) p-8 rounded-2xl">
          <h3 class="font-bold mb-4">Our Core Values</h3>
          <ul class="space-y-4">
            <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Dedicated client advocacy</li>
            <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Transparent communication</li>
            <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Professional legal expertise</li>
          </ul>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Legal Expertise</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="cat in b?.categories?.slice(0, 6)" :key="cat" class="p-6 bg-white rounded-xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-scale" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-lg mb-2">{{ cat }}</h3>
              <p class="text-gray-600 text-sm">Providing expert legal guidance and representation tailored to your specific case requirements.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Client Testimonials</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="review in safeArray(b?.user_reviews).slice(0, 6)" :key="review.review_id" class="p-6 bg-gray-50 rounded-xl">
            <div class="flex items-center gap-2 mb-4">
              <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="text-yellow-400 size-4" />
            </div>
            <p class="text-gray-700 italic mb-4">"{{ review.Description || review.text_original }}"</p>
            <p class="font-bold text-sm">— {{ review.Name }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8 text-center">Contact Us</h2>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 space-y-4">
            <div class="grid md:grid-cols-2 gap-4">
              <div class="flex flex-col gap-2">
                <label for="name" class="font-medium text-sm">Full Name</label>
                <input v-model="form.name" id="name" required class="p-3 border rounded-md" />
              </div>
              <div class="flex flex-col gap-2">
                <label for="email" class="font-medium text-sm">Email</label>
                <input v-model="form.email" id="email" type="email" required class="p-3 border rounded-md" />
              </div>
            </div>
            <div class="flex flex-col gap-2">
              <label for="msg" class="font-medium text-sm">Message</label>
              <textarea v-model="form.message" id="msg" required rows="4" class="p-3 border rounded-md"></textarea>
            </div>
            <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
            <button type="submit" :disabled="status === 'sending'" class="w-full py-4 bg-(--brand) text-white rounded-lg font-bold hover:bg-(--brand-dark)">
              {{ status === 'sending' ? 'Opening email...' : 'Send Enquiry' }}
            </button>
            <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t border-gray-100 text-center text-sm text-gray-500">
      <p class="mb-2">{{ businessName }}</p>
      <p>{{ address }} | {{ phone }}</p>
      <p class="mt-4">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${phone}`" class="flex-1 py-3 bg-(--brand) text-white text-center rounded-lg font-bold text-sm">Call Now</a>
      <a href="#contact" class="flex-1 py-3 bg-gray-100 text-gray-900 text-center rounded-lg font-bold text-sm">Message</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
