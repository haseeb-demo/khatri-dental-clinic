<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

useSeoMeta({
  title: 'Khatri Dental Clinic | Doctor in Karachi',
  description: 'Welcome to Khatri Dental Clinic located in Mithadar, Karachi. Professional dental care services, ratings, opening hours, and contact details.',
  ogTitle: 'Khatri Dental Clinic | Doctor in Karachi',
  ogDescription: 'Welcome to Khatri Dental Clinic located in Mithadar, Karachi. Professional dental care services, ratings, opening hours, and contact details.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Khatri Dental Clinic | Doctor in Karachi',
  twitterDescription: 'Welcome to Khatri Dental Clinic located in Mithadar, Karachi. Professional dental care services, ratings, opening hours, and contact details.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebPage({
    name: 'Khatri Dental Clinic Homepage'
  }),
  defineWebSite({
    name: 'Khatri Dental Clinic'
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()] || ''
  }
})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Khatri Dental Clinic')
const bizCategory = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (cats.length > 0 && cats[0]) return cats[0]
  return cleanString(b.value?.category) || 'Dental Care'
})
const bizPhone = computed(() => cleanString(b.value?.phone))
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizBorough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mithadar')
const bizFullAddress = computed(() => cleanString(b.value?.address) || `${bizBorough.value}, ${bizCity.value}`)
const bizRating = computed(() => safeNumber(b.value?.review_rating) || 4.4)
const bizReviewCount = computed(() => safeNumber(b.value?.review_count) || 5)
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))

const hoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object' && !Array.isArray(oh)) {
    return oh as Record<string, string[]>
  }
  return {
    Monday: ['6–10 PM'],
    Tuesday: ['6–10 PM'],
    Wednesday: ['6–10 PM'],
    Thursday: ['6–10 PM'],
    Friday: ['6–10 PM'],
    Saturday: ['6–10 PM'],
    Sunday: ['Closed']
  }
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const allReviews = computed(() => {
  const reviews = safeArray<any>(b.value?.user_reviews)
  const ext = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...reviews, ...ext]
  const map = new Map()
  for (const r of combined) {
    const id = r?.review_id || r?.Name + r?.Published_at
    if (id && !map.has(id)) {
      map.set(id, r)
    }
  }
  return Array.from(map.values()).filter(r => {
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0
  })
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields correctly.'
    return
  }

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${bizPhone.value || 'our clinic'}.`

  const recipient = ''
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-teal-100 selection:text-teal-900">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-700">
      Skip to main content
    </a>

    <!-- Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-semibold tracking-tight text-zinc-900">
          <span class="size-8 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">K</span>
          <span>{{ bizTitle }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-teal-600 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-600 transition-colors">Location</a>
          <a href="#contact" class="hover:text-teal-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-teal-50 text-teal-700 hover:bg-teal-100 transition-colors text-sm font-medium">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-teal-600 text-white hover:bg-teal-700 transition-colors text-sm font-medium shadow-xs">
            <span>Enquire Now</span>
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Location</a>
        <a href="#contact" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-teal-50 text-teal-700 font-medium text-sm">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-teal-600 text-white font-medium text-sm" @click="mobileMenuOpen = false">
            <span>Enquire Now</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/50 to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-3.5" />
                <span>{{ bizCategory }} in {{ bizBorough }}, {{ bizCity }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ bizTitle }}
              </h1>
              <p class="text-lg text-zinc-600 max-w-2xl text-pretty leading-relaxed">
                Dedicated dental health care providing professional treatment and welcoming patient care in {{ bizBorough }}, {{ bizCity }}. Trusted by local patients for consistent quality.
              </p>
              
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-teal-600 text-white font-medium hover:bg-teal-700 transition-colors shadow-sm inline-flex items-center gap-2">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="px-6 py-3.5 rounded-xl bg-white border border-zinc-200 text-zinc-800 font-medium hover:bg-zinc-50 transition-colors inline-flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
                  <span>Call {{ bizPhone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200/80 flex items-center gap-6">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-sm text-zinc-600">
                  <strong class="font-semibold text-zinc-900">{{ bizRating }}</strong> rating based on <strong class="font-semibold text-zinc-900">{{ bizReviewCount }}</strong> patient reviews
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-zinc-100 border border-zinc-200">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle" 
                    class="w-full h-full object-cover" 
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-teal-50 text-teal-800">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 text-teal-600" />
                    <span class="text-lg font-semibold">{{ bizTitle }}</span>
                    <span class="text-sm text-zinc-500 mt-1">Professional Dental Clinic</span>
                  </div>
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-lg border border-zinc-100 hidden sm:flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-teal-50 text-teal-600 flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-zinc-500">Evening Hours</div>
                    <div class="text-sm font-semibold text-zinc-900">6:00 PM – 10:00 PM</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-100 bg-zinc-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="size-12 rounded-xl bg-teal-100/80 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-bold text-zinc-900">{{ bizRating }}/5</div>
                <div class="text-xs text-zinc-500 uppercase tracking-wider font-medium">Patient Score</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="size-12 rounded-xl bg-teal-100/80 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <div class="text-lg font-bold text-zinc-900 truncate max-w-[180px]">{{ bizBorough }}</div>
                <div class="text-xs text-zinc-500 uppercase tracking-wider font-medium">{{ bizCity }} Location</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="size-12 rounded-xl bg-teal-100/80 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <div class="text-lg font-bold text-zinc-900">Mon - Sat</div>
                <div class="text-xs text-zinc-500 uppercase tracking-wider font-medium">6:00 PM – 10:00 PM</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="size-12 rounded-xl bg-teal-100/80 text-teal-700 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <div>
                <div class="text-lg font-bold text-zinc-900">Doctor Care</div>
                <div class="text-xs text-zinc-500 uppercase tracking-wider font-medium">Specialized Practice</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-700 text-xs font-semibold tracking-wide uppercase">
                <span>About Our Clinic</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Located in the heart of {{ bizBorough }}, {{ bizCity }}, {{ bizTitle }} offers dependable health care services tailored to your dental needs. Our practice focuses on patient comfort, attentive care, and maintaining high clinical standards.
              </p>
              <p class="text-zinc-600 leading-relaxed">
                Patients consistently appreciate our friendly service and professional approach. Whether you require routine examinations or specific dental attention, our clinic is equipped to support your oral health.
              </p>
              <div class="pt-4 flex items-center gap-6">
                <div class="flex items-center gap-3">
                  <div class="size-8 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Experienced Care</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-8 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Evening Availability</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 border border-zinc-200 rounded-2xl p-8 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900 flex items-center gap-2">
                  <UIcon name="i-lucide-info" class="size-5 text-teal-600" />
                  <span>Clinic Quick Facts</span>
                </h3>
                <ul class="space-y-4 text-sm text-zinc-700">
                  <li class="flex items-start gap-3 pb-3 border-b border-zinc-200/60">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="font-semibold text-zinc-900 block">Address</strong>
                      <span>{{ bizFullAddress }}</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3 pb-3 border-b border-zinc-200/60">
                    <UIcon name="i-lucide-phone" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="font-semibold text-zinc-900 block">Phone Number</strong>
                      <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="text-teal-700 hover:underline">{{ bizPhone }}</a>
                      <span v-else>Not provided</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3 pb-3 border-b border-zinc-200/60">
                    <UIcon name="i-lucide-clock" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="font-semibold text-zinc-900 block">Operating Hours</strong>
                      <span>Monday – Saturday: 6:00 PM – 10:00 PM</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-star" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="font-semibold text-zinc-900 block">Patient Rating</strong>
                      <span>{{ bizRating }} / 5.0 ({{ bizReviewCount }} verified reviews)</span>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold tracking-wide uppercase">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Professional Dental & Health Services</h2>
            <p class="text-zinc-600">Focused care and health treatments delivered by qualified professionals in Karachi.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Consultations</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Comprehensive professional examination of oral health, diagnosing dental concerns, and recommending personalized treatment plans.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Oral Health Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Dedicated healthcare center services focused on preventive dental care, hygiene maintenance, and patient wellbeing.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Evening Appointments</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Convenient evening operating hours from 6:00 PM to 10:00 PM, Monday through Saturday, accommodating your busy schedule.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-700 text-xs font-semibold tracking-wide uppercase">Why Patients Choose Us</span>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Reliable local dental care you can trust</h2>
              <p class="text-zinc-600 leading-relaxed">
                Our patients frequently mention the friendly service, professional expertise, and convenient evening schedule. We strive to provide a comfortable environment for all dental needs.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 font-semibold text-teal-600 hover:text-teal-700">
                  <span>Get in touch with our team</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">1</div>
                <h3 class="text-lg font-bold text-zinc-900">Friendly Service</h3>
                <p class="text-sm text-zinc-600">Patients highlight our welcoming atmosphere and courteous staff interactions.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">2</div>
                <h3 class="text-lg font-bold text-zinc-900">Expert Doctor</h3>
                <p class="text-sm text-zinc-600">Reviewers consistently praise our doctor for professional and effective treatment.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">3</div>
                <h3 class="text-lg font-bold text-zinc-900">Convenient Hours</h3>
                <p class="text-sm text-zinc-600">Evening hours from 6 PM to 10 PM allow you to visit after work or studies.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">4</div>
                <h3 class="text-lg font-bold text-zinc-900">Accessible Location</h3>
                <p class="text-sm text-zinc-600">Centrally located in Mithadar, Karachi for easy access from surrounding areas.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="bg-teal-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready to prioritize your dental health?</h2>
          <p class="text-teal-100 max-w-xl mx-auto text-sm sm:text-base">
            Contact Khatri Dental Clinic today to schedule your consultation or ask any questions.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-4">
            <a href="#contact" class="px-6 py-3.5 rounded-xl bg-white text-teal-900 font-medium hover:bg-teal-50 transition-colors shadow-xs">
              Send an Enquiry
            </a>
            <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="px-6 py-3.5 rounded-xl bg-teal-800 text-white font-medium hover:bg-teal-700 transition-colors border border-teal-700">
              Call {{ bizPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold tracking-wide uppercase">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected reviews</h2>
            <p class="text-zinc-600">See what our patients say about their experience at {{ bizTitle }}.</p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in allReviews.slice(0, 6)" :key="review.review_id || index" class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-zinc-400">{{ review.When || 'Recent' }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.text_translated || review.Description || 'Verified patient review.' }}"
                </p>
              </div>

              <div class="pt-4 border-t border-zinc-100 flex items-center gap-3">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-semibold flex items-center justify-center text-sm shrink-0 overflow-hidden">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name || 'Patient'" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (review.Name || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <div class="text-sm font-semibold text-zinc-900">{{ review.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-zinc-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-zinc-500 py-8">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-12">
            <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-700 text-xs font-semibold tracking-wide uppercase">Schedule</span>
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
            <p class="text-zinc-600">We welcome patients during our evening operating hours.</p>
          </div>

          <div class="bg-zinc-50 rounded-2xl border border-zinc-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="day in daysOrder" 
                :key="day" 
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-teal-50/60 font-semibold text-teal-900': currentDay === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28 text-zinc-900">{{ day }}</span>
                  <span v-if="currentDay === day" class="px-2 py-0.5 text-xs rounded-full bg-teal-600 text-white">Today</span>
                </div>
                <div class="text-zinc-600 font-medium">
                  <span v-if="hoursMap[day] && hoursMap[day].length > 0">
                    {{ hoursMap[day].join(', ') }}
                  </span>
                  <span v-else class="text-zinc-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold tracking-wide uppercase">Location & Map</span>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Visit Our Clinic</h2>
              <p class="text-zinc-600 leading-relaxed">
                Conveniently situated in Mithadar, Karachi, our clinic is easy to find for your dental care needs.
              </p>
              
              <div class="space-y-4 pt-2 text-sm text-zinc-700">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <strong class="font-semibold text-zinc-900 block">Full Address</strong>
                    <span>{{ bizFullAddress }}</span>
                  </div>
                </div>

                <div v-if="bizPhone" class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <strong class="font-semibold text-zinc-900 block">Phone</strong>
                    <a :href="`tel:${bizPhone}`" class="text-teal-700 hover:underline">{{ bizPhone }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-2xl overflow-hidden border border-zinc-200 shadow-sm bg-zinc-200">
                <iframe
                  title="Khatri Dental Clinic Location Map"
                  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3620.1!2d66.9980539!3d24.8546698!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb315f8120e4ce3%3A0x3f14562306ef1f29!2sKhatri%20Dental%20Clinic!5e0!3m2!1sen!2s!4v1700000000000!5m2!1sen!2s"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-white border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-12">
            <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-700 text-xs font-semibold tracking-wide uppercase">FAQ</span>
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-zinc-600">Find answers to common questions about our dental clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-zinc-50 rounded-xl border border-zinc-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900">
                <span>What are your operating hours?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We are open Monday through Saturday from 6:00 PM to 10:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-xl border border-zinc-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Khatri Dental Clinic is located in Mithadar, Karachi, Pakistan (Address: {{ bizFullAddress }}).
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-xl border border-zinc-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900">
                <span>How can I contact the clinic?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can reach us by phone at {{ bizPhone || 'our listed contact number' }} or by using the contact form on this page.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-xl border border-zinc-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900">
                <span>What services do you offer?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We offer professional doctor consultations, dental examinations, and oral health care services.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold tracking-wide uppercase">Get in Touch</span>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Contact {{ bizTitle }}</h2>
              <p class="text-zinc-600 leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to us directly or send a message using the form.
              </p>

              <div class="space-y-4 pt-4 text-sm text-zinc-700">
                <div v-if="bizPhone" class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <strong class="font-semibold text-zinc-900 block">Phone</strong>
                    <a :href="`tel:${bizPhone}`" class="text-teal-700 hover:underline">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <strong class="font-semibold text-zinc-900 block">Location</strong>
                    <span>{{ bizFullAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <strong class="font-semibold text-zinc-900 block">Hours</strong>
                    <span>Mon - Sat: 6:00 PM – 10:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs">
                <form class="space-y-6" @submit.prevent="handleContactSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-medium text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-lg border border-zinc-200 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-medium text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-lg border border-zinc-200 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-medium text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-lg border border-zinc-200 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                      placeholder="+92 311 8159528"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-medium text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-lg border border-zinc-200 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                      placeholder="How can we help you with your dental care?"
                    ></textarea>
                  </div>

                  <div v-if="formMessage" class="p-4 rounded-lg text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700' : 'bg-teal-50 text-teal-800'" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      class="w-full py-3.5 px-6 rounded-xl bg-teal-600 text-white font-medium hover:bg-teal-700 transition-colors shadow-xs"
                    >
                      Send Message
                    </button>
                    <p class="text-xs text-zinc-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-zinc-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-xl font-semibold text-white">
              <span class="size-8 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold">K</span>
              <span>{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional dental health care services in {{ bizBorough }}, {{ bizCity }}. Dedicated to patient comfort and oral wellbeing.
            </p>
          </div>

          <div class="space-y-4">
            <div class="text-white font-semibold text-sm">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <div class="text-white font-semibold text-sm">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li><span>{{ bizFullAddress }}</span></li>
              <li><span>Mon - Sat: 6:00 PM – 10:00 PM</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0 flex items-center gap-4">
            <span>{{ bizCategory }}</span>
            <span>&bull;</span>
            <span>{{ bizCity }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-50 text-teal-700 font-medium text-sm border border-teal-200 shadow-xs">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-600 text-white font-medium text-sm shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
