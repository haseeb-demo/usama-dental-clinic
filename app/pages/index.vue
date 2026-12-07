<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value ? rawData.value : {
  title: 'Usama Dental Clinic',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'Azeem Plaza, Garden West Azeem Plaza Garden, Karachi, 74600, Pakistan',
  phone: '+92 346 2661127',
  latitude: 24.8741661,
  longitude: 67.0149386,
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Garden West Azeem Plaza Garden',
    street: 'Azeem Plaza',
    city: 'Karachi',
    postal_code: '74600',
    country: 'PK'
  },
  open_hours: {
    Friday: ['2–5 PM', '8–10 PM'],
    Monday: ['2–5 PM', '8–10 PM'],
    Saturday: ['2–5 PM', '8–10 PM'],
    Sunday: ['8–10 PM'],
    Thursday: ['2–5 PM', '8–10 PM'],
    Tuesday: ['2–5 PM', '8–10 PM'],
    Wednesday: ['2–5 PM', '8–10 PM']
  },
  emails: []
}))

const businessTitle = computed(() => b.value?.title || 'Usama Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessPhone = computed(() => b.value?.phone || '')
const businessAddress = computed(() => b.value?.address || '')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional dental care services at ${businessTitle.value} located in ${businessCity}. Get in touch for appointments and consultations.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional dental care services at ${businessTitle.value} located in ${businessCity}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value}`,
  twitterDescription: `Professional dental care services at ${businessTitle.value} located in ${businessCity}.`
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
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    '@type': 'Dentist',
    image: '',
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || businessAddress.value,
      addressLocality: businessCity,
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8741661,
      longitude: b.value?.longitude || 67.0149386
    }
  })
])

const mobileMenuOpen = ref(false)

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const currentDayName = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function submitContactForm() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  if (message.length === 0 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipient = (b.value?.emails && b.value.emails[0]) ? b.value.emails[0] : 'contact@usamadental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Could not open email application automatically. Please reach out directly.'
  }
}

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = encodeURIComponent(businessAddress.value)
  if (addr) {
    return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  const addr = encodeURIComponent(businessAddress.value)
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${addr}`
  }
  return ''
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans antialiased [--brand:#0284c7] [--brand-dark:#0369a1] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1]" style="scroll-behavior: smooth;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-semibold tracking-tight text-zinc-900 flex items-center gap-2">
          <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
          <span>{{ businessTitle }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-zinc-900 bg-zinc-100 hover:bg-zinc-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile navigation menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="closeMobileMenu">Services</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="closeMobileMenu">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="closeMobileMenu">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="closeMobileMenu">FAQ</a>
        <a href="#contact" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="closeMobileMenu">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 text-sm font-medium text-zinc-900 bg-zinc-100 px-4 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium text-white bg-(--brand)" @click="closeMobileMenu">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs">
                <UIcon name="i-lucide-award" class="size-3.5" />
                <span>Professional {{ businessCategory }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl">
                Dedicated professional dental care services delivered in {{ businessCity }}. Prioritizing your oral health and comfortable treatments in a welcoming environment.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  Book an Appointment
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-medium text-zinc-900 bg-white hover:bg-zinc-50 border border-zinc-200 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>Call Us Now</span>
                </a>
              </div>
              <div v-if="businessAddress" class="flex items-center gap-2 pt-4 text-sm text-zinc-500">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-(--brand)" />
                <span>{{ businessAddress }}</span>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl bg-white p-8 shadow-xl border border-zinc-100 space-y-6">
                <div class="flex items-center justify-between pb-6 border-b border-zinc-100">
                  <div class="flex items-center gap-3">
                    <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-zinc-900">Practice Status</h3>
                      <p class="text-xs text-zinc-500">Local Timezone: {{ b?.timezone || 'Asia/Karachi' }}</p>
                    </div>
                  </div>
                  <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-medium">
                    <span class="size-2 rounded-full bg-emerald-500"></span>
                    Open Daily
                  </span>
                </div>

                <div class="space-y-3">
                  <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Today's Schedule ({{ currentDayName || 'Today' }})</div>
                  <div class="flex items-center justify-between py-2 border-b border-zinc-50 text-sm">
                    <span class="text-zinc-600">Afternoon Session</span>
                    <span class="font-medium text-zinc-900">2:00 PM – 5:00 PM</span>
                  </div>
                  <div class="flex items-center justify-between py-2 text-sm">
                    <span class="text-zinc-600">Evening Session</span>
                    <span class="font-medium text-zinc-900">8:00 PM – 10:00 PM</span>
                  </div>
                </div>

                <a href="#hours" class="block w-full text-center py-3 rounded-xl bg-zinc-50 hover:bg-zinc-100 text-sm font-medium text-zinc-700 transition-colors">
                  View Full Weekly Schedule
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-2xl font-bold text-zinc-900">Professional</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider">Dental Care</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl font-bold text-zinc-900">Daily</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider">Open 7 Days</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl font-bold text-zinc-900">{{ businessCity }}</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider">Location</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl font-bold text-zinc-900">Expert</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider">Consultation</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">About Us</div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Welcome to {{ businessTitle }}, your dedicated {{ businessCategory }} situated in {{ businessAddress ? businessAddress : businessCity }}. We provide professional dental care services tailored to maintain your oral hygiene and treat various dental concerns with utmost precision and care.
              </p>
              <p class="text-zinc-600 leading-relaxed">
                Our clinic operates conveniently throughout the week with afternoon and evening sessions to accommodate your schedule. Whether you need a routine check-up or specialized care, our practice is equipped to support your dental needs.
              </p>
              <div class="pt-4 flex items-center gap-6">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <span class="text-sm font-medium text-zinc-900">Experienced Care</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-calendar" class="size-5" />
                  </div>
                  <span class="text-sm font-medium text-zinc-900">Flexible Timing</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 rounded-3xl p-8 border border-zinc-100 space-y-6">
                <h3 class="text-xl font-semibold text-zinc-900">Quick Practice Overview</h3>
                <div class="space-y-4">
                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-white border border-zinc-100">
                    <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <h4 class="font-medium text-zinc-900">Specialized Dental Services</h4>
                      <p class="text-sm text-zinc-500 mt-1">Comprehensive treatments and consultations for all age groups.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-white border border-zinc-100">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <h4 class="font-medium text-zinc-900">Convenient Location</h4>
                      <p class="text-sm text-zinc-500 mt-1">{{ businessAddress }}</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-white border border-zinc-100">
                    <UIcon name="i-lucide-phone-call" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <h4 class="font-medium text-zinc-900">Direct Contact</h4>
                      <p class="text-sm text-zinc-500 mt-1">{{ businessPhone || 'Available via phone and inquiry form' }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Our Offerings</div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Comprehensive Dental Services</h2>
            <p class="text-zinc-600">Professional dental treatments designed to preserve your smile and ensure oral health.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-3xl p-8 border border-zinc-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Routine Check-ups & Diagnostics</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Regular dental examinations to monitor oral health, detect early signs of decay or gum issues, and maintain preventative hygiene.
              </p>
            </div>

            <div class="bg-white rounded-3xl p-8 border border-zinc-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Restorative Dental Treatments</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional restorative care to repair damaged teeth, alleviate discomfort, and restore full functionality to your bite.
              </p>
            </div>

            <div class="bg-white rounded-3xl p-8 border border-zinc-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Oral Hygiene & Consultation</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Expert advice on daily dental hygiene maintenance, preventative habits, and personalized treatment planning.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready to prioritize your dental health?</h2>
          <p class="text-white/90 max-w-xl mx-auto text-base sm:text-lg">
            Schedule an appointment at {{ businessTitle }} today or reach out directly for inquiries.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="px-8 py-3.5 rounded-xl font-medium text-(--brand) bg-white hover:bg-zinc-100 transition-colors shadow-sm">
              Book Appointment
            </a>
            <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="px-8 py-3.5 rounded-xl font-medium text-white bg-(--brand-dark) hover:bg-black/20 border border-white/20 transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-6">
              <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Schedule</div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
              <p class="text-zinc-600 leading-relaxed">
                We are open 7 days a week to ensure you can receive timely dental care. Please note our afternoon and evening sessions.
              </p>
              <div class="p-6 rounded-3xl bg-(--brand-soft) border border-zinc-100 space-y-3">
                <div class="flex items-center gap-3 text-zinc-900 font-medium">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  <span>Afternoon: 2:00 PM – 5:00 PM</span>
                </div>
                <div class="flex items-center gap-3 text-zinc-900 font-medium">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  <span>Evening: 8:00 PM – 10:00 PM</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 rounded-3xl p-8 border border-zinc-200/60 shadow-xs">
                <div class="space-y-4">
                  <div v-for="(slots, day) in (b?.open_hours || {})" :key="day" class="flex flex-col sm:flex-row sm:items-center justify-between py-3 border-b border-zinc-200/60 last:border-0">
                    <span class="font-semibold text-zinc-900 flex items-center gap-2">
                      <span class="size-2 rounded-full" :class="currentDayName === day ? 'bg-(--brand)' : 'bg-zinc-300'"></span>
                      {{ day }}
                    </span>
                    <div class="flex flex-wrap gap-2 mt-1 sm:mt-0">
                      <span v-for="slot in slots" :key="slot" class="px-3 py-1 rounded-lg bg-white text-zinc-700 text-sm font-medium border border-zinc-200 shadow-xs">
                        {{ slot }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Find Us</div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Our Location</h2>
            <p class="text-zinc-600">{{ businessAddress }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white rounded-3xl p-8 border border-zinc-200/60 shadow-xs space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600 mt-1">{{ businessAddress }}</p>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-(--brand) hover:underline mt-1 block">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="pt-4">
                  <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center w-full py-3.5 rounded-xl font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm gap-2">
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-zinc-200 shadow-xs h-[400px] bg-zinc-100">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="flex items-center justify-center h-full text-zinc-400">
                  Map location available via external directions.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">FAQ</div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-zinc-600">Quick answers regarding our timings, location, and services.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-colors">
              <summary class="font-semibold text-zinc-900 cursor-pointer flex justify-between items-center select-none">
                What are your opening hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We are open 7 days a week. Daily sessions are held in the afternoon from 2:00 PM to 5:00 PM and in the evening from 8:00 PM to 10:00 PM (Sundays feature evening sessions only).
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-colors">
              <summary class="font-semibold text-zinc-900 cursor-pointer flex justify-between items-center select-none">
                Where is Usama Dental Clinic located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Our clinic is located at {{ businessAddress }}.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-colors">
              <summary class="font-semibold text-zinc-900 cursor-pointer flex justify-between items-center select-none">
                How can I book an appointment?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can book an appointment by calling us directly at {{ businessPhone || 'our listed contact number' }} or by filling out the contact form below.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-colors">
              <summary class="font-semibold text-zinc-900 cursor-pointer flex justify-between items-center select-none">
                What services do you offer?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We offer professional dental care services including routine check-ups, diagnostics, restorative treatments, and preventative oral hygiene guidance.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Get in Touch</div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Contact Our Practice</h2>
              <p class="text-zinc-600 leading-relaxed">
                Have questions or need to schedule an appointment? Reach out to us using the contact details or send a direct message through our form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="businessPhone" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-zinc-200/60 shadow-xs">
                  <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 font-medium">Phone</div>
                    <a :href="`tel:${businessPhone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-zinc-200/60 shadow-xs">
                  <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 font-medium">Location</div>
                    <div class="text-sm font-semibold text-zinc-900">{{ businessAddress }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 sm:p-10 border border-zinc-200/60 shadow-xs">
                <h3 class="text-xl font-semibold text-zinc-900 mb-6">Send Us a Message</h3>

                <form @submit.prevent="submitContactForm" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input id="website-input" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-medium text-zinc-700">Name <span class="text-red-500">*</span></label>
                      <input 
                        id="name"
                        v-model="contactForm.name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                        placeholder="Your full name"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-medium text-zinc-700">Email <span class="text-red-500">*</span></label>
                      <input 
                        id="email"
                        v-model="contactForm.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                        placeholder="your.email@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-medium text-zinc-700">Phone (Optional)</label>
                    <input 
                      id="phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                      placeholder="Your phone number"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-medium text-zinc-700">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm resize-y"
                      placeholder="How can we help you with your dental care?"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm">
                    Your email app should have opened with your message. If it did not, please contact us directly at <a v-if="b?.emails?.[0]" :href="`mailto:${b.emails[0]}`" class="underline font-semibold">{{ b.emails[0] }}</a><span v-else>phone</span>.
                  </div>

                  <div>
                    <button 
                      type="submit"
                      class="w-full py-4 px-6 rounded-xl font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm disabled:opacity-50"
                      :disabled="formStatus === 'sending'"
                    >
                      Send Message
                    </button>
                    <p class="text-xs text-zinc-400 text-center mt-3">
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
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="text-lg font-semibold text-white flex items-center gap-2">
              <UIcon name="i-lucide-stethoscope" class="size-5 text-(--brand)" />
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-md leading-relaxed">
              Professional dental care services committed to your oral health and comfortable treatments in {{ businessCity }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="businessPhone"><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li class="text-zinc-400">{{ businessAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="border-t border-zinc-800 pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0">Professional {{ businessCategory }}</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-xs border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl text-sm font-medium text-zinc-900 bg-zinc-100 hover:bg-zinc-200 transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>
  </div>
</template>
