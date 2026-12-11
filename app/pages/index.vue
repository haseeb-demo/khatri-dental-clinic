<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Constants
const BRAND_COLOR = '#0ea5e9' // sky-600
const BRAND_DARK = '#0284c7' // sky-700
const BRAND_SOFT = '#f0f9ff' // sky-50
const BRAND_INK = '#0369a1' // sky-700

// Types & Helpers
interface Review {
  review_id: string
  Name: string
  Rating: number
  text_original?: string
  Description?: string
  published_at?: string
}

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

// Data Fetching
const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

// SEO & Head
const title = computed(() => `${b.value?.title || 'Clinic'} | ${b.value?.category || 'Dental Clinic'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => `Visit ${b.value?.title || 'our dental clinic'} in ${b.value?.complete_address?.city || 'Karachi'} for professional dental care. Rating: ${b.value?.review_rating || '4.4'}/5. Open 6-10 PM daily.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  link: [{ rel: 'canonical', href: b.value?.link || '' }]
})

// UI State
const mobileMenuOpen = ref(false)
const todayHours = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const day = days[new Date().getDay()]
  const hours = b.value?.open_hours?.[day]
  todayHours.value = Array.isArray(hours) ? hours.join(', ') : 'Closed'
})

// Computed Helpers
const reviews = computed(() => {
  const all = safeArray<Review>(b.value?.user_reviews)
  return all.filter(r => cleanString(r.text_original || r.Description).length > 0).slice(0, 6)
})

const address = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900"
    :style="{
      '--brand': BRAND_COLOR,
      '--brand-dark': BRAND_DARK,
      '--brand-soft': BRAND_SOFT,
      '--brand-ink': BRAND_INK
    }"
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold text-slate-900">{{ b?.title || 'Khatri Dental Clinic' }}</div>
        
        <div class="hidden md:flex gap-8">
          <a href="#about" class="text-sm hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${b?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden absolute w-full bg-white border-b border-slate-100 p-4 flex flex-col gap-4">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip">
      <!-- Hero -->
      <section class="container mx-auto px-4 py-20 md:py-32 text-center">
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 text-balance">
          Quality Dental Care in <span class="text-(--brand)">{{ b?.complete_address?.city || 'Karachi' }}</span>
        </h1>
        <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">Providing professional dental services with care and precision.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
          <UButton href="#contact" variant="outline" size="xl">Get Directions</UButton>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-(--brand-soft) py-16">
        <div class="container mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating || '4.4' }}</div>
            <div class="text-sm text-slate-600">Rating</div>
          </div>
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count || '5' }}</div>
            <div class="text-sm text-slate-600">Reviews</div>
          </div>
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.category || 'Doctor' }}</div>
            <div class="text-sm text-slate-600">Specialty</div>
          </div>
          <div>
            <div class="text-3xl font-bold text-(--brand-ink)">{{ todayHours || '6-10 PM' }}</div>
            <div class="text-sm text-slate-600">Today</div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="container mx-auto px-4 py-24">
        <div class="grid md:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-4xl font-bold mb-6">Professional Dental Services</h2>
            <p class="text-lg text-slate-600 leading-relaxed mb-6">
              {{ b?.title || 'Khatri Dental Clinic' }} offers professional dental care services. 
              Our team is dedicated to providing high-quality treatments to help you maintain a healthy and confident smile.
            </p>
          </div>
          <div class="bg-slate-100 rounded-2xl h-80 flex items-center justify-center overflow-hidden">
            <UIcon name="i-lucide-stethoscope" class="size-24 text-slate-300" />
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="bg-slate-50 py-24">
        <div class="container mx-auto px-4">
          <h2 class="text-4xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="r in reviews" :key="r.review_id" class="bg-white p-6 rounded-xl border border-slate-100 shadow-sm">
              <div class="flex items-center gap-2 mb-4">
                <UIcon name="i-lucide-star" class="text-amber-400 size-5" />
                <span class="font-bold">{{ r.Rating }}</span>
              </div>
              <p class="text-slate-700 italic mb-4">"{{ r.text_original || r.Description }}"</p>
              <div class="text-sm font-semibold text-slate-900">- {{ r.Name }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="container mx-auto px-4 py-24">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-4xl font-bold mb-6">Get in Touch</h2>
            <p class="text-slate-600 mb-8">We are here to help. Contact us for appointments or enquiries.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                <span>{{ address }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <a :href="`tel:${b?.phone}`">{{ b?.phone }}</a>
              </div>
            </div>
          </div>
          
          <form class="space-y-4 bg-white p-8 rounded-2xl border border-slate-200 shadow-sm" action="javascript:void(0)">
            <input type="text" name="website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input type="text" required class="w-full p-3 rounded-lg border border-slate-300" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input type="email" required class="w-full p-3 rounded-lg border border-slate-300" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea required class="w-full p-3 rounded-lg border border-slate-300 h-32"></textarea>
            </div>
            <button type="submit" class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-3 rounded-lg">
              Send Email
            </button>
            <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-12 text-center">
      <div class="container mx-auto px-4">
        <div class="font-bold text-white text-lg mb-4">{{ b?.title }}</div>
        <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>
    
    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-slate-200 flex p-4 gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand) justify-center">Call</UButton>
      <UButton href="#contact" class="flex-1 bg-slate-800 justify-center">Book</UButton>
    </div>
  </div>
</template>
</template>
