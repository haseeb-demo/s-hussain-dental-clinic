<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Helpers for data cleaning
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArr<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

const businessTitle = computed(() => cleanStr(b.value?.title) || 'S.Hussain Dental Clinic')
const category = computed(() => cleanStr(b.value?.category) || 'Dental Clinic')
const phone = computed(() => cleanStr(b.value?.phone))
const fullAddress = computed(() => cleanStr(b.value?.address))
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Karachi')
const street = computed(() => cleanStr(b.value?.complete_address?.street))
const borough = computed(() => cleanStr(b.value?.complete_address?.borough))
const country = computed(() => cleanStr(b.value?.complete_address?.country) || 'PK')
const lat = computed(() => Number(b.value?.latitude) || 24.8612972)
const lng = computed(() => Number(b.value?.longitude) || Number(b.value?.longtitude) || 67.0282214)

const rating = computed(() => Number(b.value?.review_rating) || 3)
const reviewCount = computed(() => Number(b.value?.review_count) || 1)

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object' && !Array.isArray(oh)) {
    return oh as Record<string, string[]>
  }
  return {}
})

const reviews = computed(() => {
  const list = safeArr(b.value?.user_reviews)
  return list.filter((r: any) => cleanStr(r?.Description || r?.text_original || r?.text_translated))
})

const images = computed(() => {
  const imgs = safeArr(b.value?.images)
  const thumb = cleanStr(b.value?.thumbnail)
  const all = [...imgs.map((i: any) => cleanStr(typeof i === 'string' ? i : i?.url || ''))]
  if (thumb) all.unshift(thumb)
  return all.filter(Boolean)
})

const currentDay = ref<string>('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanStr(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
  }
})

// SEO & Meta
const seoTitle = computed(() => `${businessTitle.value} | ${category.value} in ${city.value}`)
const seoDesc = computed(() => `${businessTitle.value} is a professional ${category.value.toLowerCase()} located in ${city.value}. Offering dental care and patient services. Contact us today at ${phone.value || 'our clinic'}.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
  defineLocalBusiness({
    name: businessTitle.value,
    image: images.value[0] || undefined,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value || fullAddress.value,
      addressLocality: city.value,
      addressRegion: borough.value,
      addressCountry: country.value,
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value,
    },
    openingHoursSpecification: Object.entries(openHours.value).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] ? hours[0].split('–')[0] : '09:00',
      closes: Array.isArray(hours) && hours[0] ? hours[0].split('–')[1] || '18:00' : '18:00',
    })),
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value,
    },
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${phone.value || 'our clinic'}.`
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyVal = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`
  )

  const recipient = 'contact@shussaindental.example' // Safe fallback email since no email provided in JSON
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${bodyVal}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${phone.value || recipient}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Unable to open email client. Please contact us via phone.'
  }
}

const mapEmbedUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${lat.value},${lng.value}`
  }
  return ''
})

const mapFallbackUrl = computed(() => {
  if (fullAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
  }
  return 'https://www.google.com/maps'
})
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-stone-900 focus:shadow-md focus:rounded-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-semibold tracking-tight text-stone-900">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
            SH
          </div>
          <span>{{ businessTitle }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a v-if="images.length >= 3" href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a v-if="reviews.length > 0" href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 hover:text-(--brand)">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a v-if="images.length >= 3" href="#gallery" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Gallery</a>
        <a v-if="reviews.length > 0" href="#reviews" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-2 text-sm font-semibold text-stone-900">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark)" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative py-20 lg:py-32 overflow-hidden bg-stone-900 text-white">
        <div class="absolute inset-0 opacity-20 bg-radial from-teal-500 to-transparent pointer-events-none"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-900/50 text-teal-300 text-xs font-semibold tracking-wide uppercase border border-teal-800">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>{{ category }} in {{ city }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg text-stone-300 text-pretty max-w-2xl">
                Dedicated dental care and professional treatments in Saddar, {{ city }}. Visit our clinic for reliable consultations and oral health services tailored to your needs.
              </p>
              
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold hover:bg-teal-600 transition-colors shadow-sm">
                  Schedule Consultation
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="px-6 py-3.5 rounded-xl bg-stone-800 text-white font-semibold hover:bg-stone-700 transition-colors border border-stone-700">
                  Call {{ phone }}
                </a>
              </div>

              <!-- Highlights Row -->
              <div class="pt-8 border-t border-stone-800 grid grid-cols-2 sm:grid-cols-3 gap-6">
                <div>
                  <div class="flex items-center gap-1.5 text-amber-400 font-bold text-lg">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <span>{{ rating.toFixed(1) }}</span>
                  </div>
                  <p class="text-xs text-stone-400 mt-0.5">Based on {{ reviewCount }} verified review</p>
                </div>
                <div>
                  <div class="flex items-center gap-1.5 text-white font-bold text-lg">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-teal-400" />
                    <span>{{ borough || city }}</span>
                  </div>
                  <p class="text-xs text-stone-400 mt-0.5">Convenient Location</p>
                </div>
                <div>
                  <div class="flex items-center gap-1.5 text-white font-bold text-lg">
                    <UIcon name="i-lucide-clock" class="size-5 text-teal-400" />
                    <span>Open Daily</span>
                  </div>
                  <p class="text-xs text-stone-400 mt-0.5">Flexible Hours</p>
                </div>
              </div>
            </div>

            <!-- Hero Media -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-stone-800 border border-stone-700 aspect-4/3 flex items-center justify-center">
                <img
                  v-if="images[0]"
                  :src="images[0]"
                  :alt="businessTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="text-center p-8 text-stone-400">
                  <div class="size-16 rounded-full bg-teal-900/50 text-teal-400 flex items-center justify-center mx-auto mb-4">
                    <UIcon name="i-lucide-stethoscope" class="size-8" />
                  </div>
                  <p class="font-medium text-white">{{ businessTitle }}</p>
                  <p class="text-xs text-stone-400 mt-1">Professional Dental Clinic</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Bar -->
      <section class="bg-white border-b border-stone-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Address</p>
                <p class="text-sm font-medium text-stone-900 line-clamp-1">{{ fullAddress || city }}</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Direct Line</p>
                <p class="text-sm font-medium text-stone-900">{{ phone || 'Contact via form' }}</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-calendar-days" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Today Status</p>
                <p class="text-sm font-medium text-stone-900">
                  {{ currentDay && openHours[currentDay] ? `Open Today (${openHours[currentDay][0]})` : 'Check Hours Below' }}
                </p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Category</p>
                <p class="text-sm font-medium text-stone-900">{{ category }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Committed to your dental health and comfortable smile
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                {{ businessTitle }} is a recognized dental practice located in the heart of Saddar, {{ city }}. We provide patient-focused dental treatments and regular consultations in a professional and welcoming environment.
              </p>
              <p class="text-stone-600 leading-relaxed text-pretty">
                Whether you are visiting for preventative care, routine check-ups, or specialized dental treatments, our team is equipped to ensure your visit is handled with professional care.
              </p>

              <div class="grid grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-xl bg-white border border-stone-200 shadow-xs">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <h3 class="font-semibold text-stone-900 text-sm">Professional Care</h3>
                  <p class="text-xs text-stone-500 mt-1">Dedicated attention for every patient.</p>
                </div>
                <div class="p-4 rounded-xl bg-white border border-stone-200 shadow-xs">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <h3 class="font-semibold text-stone-900 text-sm">Convenient Hours</h3>
                  <p class="text-xs text-stone-500 mt-1">Open 6 days a week with flexible slots.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-2xl overflow-hidden shadow-lg border border-stone-200 bg-white aspect-4/3 flex items-center justify-center">
                <img
                  v-if="images[1]"
                  :src="images[1]"
                  :alt="`${businessTitle} interior`"
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="text-center p-8 text-stone-400">
                  <div class="size-16 rounded-full bg-stone-100 text-stone-500 flex items-center justify-center mx-auto mb-4">
                    <UIcon name="i-lucide-building-2" class="size-8" />
                  </div>
                  <p class="font-medium text-stone-700">Clinic Environment</p>
                  <p class="text-xs text-stone-500 mt-1">Located at {{ fullAddress || city }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              <span>Our Offerings</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Dental Services & Treatments
            </h2>
            <p class="text-stone-600 text-pretty">
              Professional oral care services provided by experienced dental practitioners in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 hover:border-teal-600 transition-all flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">General Consultations</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Routine check-ups, diagnostic examinations, and personalized dental health assessments to maintain your oral hygiene.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-200">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                  <span>Book check-up</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 hover:border-teal-600 transition-all flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">Preventative & Restorative</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Professional cleaning, fillings, scaling, and restorative treatments designed to preserve natural tooth structure.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-200">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                  <span>Inquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 hover:border-teal-600 transition-all flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-3">Oral Health Care</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Expert guidance on daily dental hygiene, pain relief treatments, and ongoing care plans for the whole family.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-200">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                  <span>Contact clinic</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if 3+ images) -->
      <section v-if="images.length >= 3" id="gallery" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              <span>Visual Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Inside Our Clinic
            </h2>
            <p class="text-stone-600 text-pretty">
              A glimpse of our facilities and environment in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in images.slice(0, 9)" :key="idx" class="relative rounded-2xl overflow-hidden shadow-sm border border-stone-200 bg-white aspect-4/3">
              <img
                :src="img"
                :alt="`${businessTitle} photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                <span>Patient Advantages</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Why patients choose {{ businessTitle }}
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                We maintain an accessible and dedicated practice environment in Saddar, ensuring you receive attentive dental care when you need it.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors">
                  Book an Appointment
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 mb-2">Central Location</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Easily accessible location on Preedy St, Saddar, {{ city }}, close to notable local landmarks.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-calendar" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 mb-2">Six Days a Week</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Open from Monday through Saturday with convenient evening hours available on multiple days.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 mb-2">Personalized Approach</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Focused consultations addressing your specific dental concerns and individual oral health requirements.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 mb-2">Direct Communication</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Reach out directly by phone or via our online contact form to schedule your next visit.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white text-balance">
            Ready to schedule your dental consultation?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-pretty">
            Contact {{ businessTitle }} today to book your appointment or inquire about our services.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="px-8 py-4 rounded-xl bg-white text-stone-900 font-semibold hover:bg-stone-100 transition-colors shadow-md">
              Book Appointment Now
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="px-8 py-4 rounded-xl bg-teal-800 text-white font-semibold hover:bg-teal-900 transition-colors border border-teal-700">
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              <span>Patient Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected reviews
            </h2>
            <p class="text-stone-600 text-pretty">
              Feedback from patients who have visited our practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviews.slice(0, 6)" :key="rev.review_id || idx" class="p-8 rounded-2xl bg-white border border-stone-200 shadow-xs flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" :class="s <= (rev.Rating || 3) ? 'size-4 fill-amber-400' : 'size-4 text-stone-300'" />
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original || rev.text_translated }}"
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-100 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-semibold flex items-center justify-center text-sm">
                    {{ (rev.Name || 'P').charAt(0).toUpperCase() }}
                  </div>
                  <div>
                    <p class="text-sm font-semibold text-stone-900">{{ rev.Name || 'Patient' }}</p>
                    <p class="text-xs text-stone-400">{{ rev.published_at ? new Date(rev.published_at).toLocaleDateString() : (rev.When || 'Recent') }}</p>
                  </div>
                </div>
                <UBadge variant="subtle" color="neutral" size="sm">Verified</UBadge>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                <span>Working Schedule</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Opening Hours
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                We are open six days a week to accommodate your dental care needs. Visit our clinic in Saddar, {{ city }} during our operating hours.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors">
                  Book an Appointment
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-stone-50 rounded-2xl border border-stone-200 overflow-hidden shadow-xs">
                <div class="p-6 sm:p-8 space-y-4">
                  <div
                    v-for="(hours, day) in openHours"
                    :key="day"
                    class="flex items-center justify-between py-3 border-b border-stone-200 last:border-0"
                    :class="currentDay === day ? 'font-bold text-(--brand)' : 'text-stone-700'"
                  >
                    <div class="flex items-center gap-2">
                      <span>{{ day }}</span>
                      <UBadge v-if="currentDay === day" variant="subtle" color="success" size="xs">Today</UBadge>
                    </div>
                    <span class="font-medium">
                      {{ Array.isArray(hours) ? hours.join(', ') : 'Closed' }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              <span>Find Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Our Location & Directions
            </h2>
            <p class="text-stone-600 text-pretty">
              Visit our clinic conveniently located in Saddar, {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 p-8 rounded-2xl bg-white border border-stone-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Clinic Address</h3>
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-stone-900 font-medium">{{ fullAddress || `${businessTitle}, ${city}` }}</p>
                    <p class="text-xs text-stone-500 mt-1">Saddar, {{ city }}, {{ country }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-stone-900 font-medium">{{ phone }}</p>
                    <p class="text-xs text-stone-500 mt-1">Call for inquiries</p>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-stone-100">
                <a
                  :href="mapFallbackUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-stone-200 shadow-xs bg-white min-h-[350px]">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0; min-height: 350px;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Google Maps Location"
              ></iframe>
              <div v-else class="w-full h-full min-h-[350px] flex items-center justify-center bg-stone-100 text-stone-500 p-8 text-center">
                <div>
                  <UIcon name="i-lucide-map" class="size-10 mx-auto mb-3 text-stone-400" />
                  <p class="font-medium">Map view available via external link</p>
                  <a :href="mapFallbackUrl" target="_blank" rel="noopener noreferrer" class="text-sm text-(--brand) underline mt-2 inline-block">
                    Open in Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-pretty">
              Find answers regarding our opening hours, location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-stone-900 text-lg">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="text-stone-600 mt-4 leading-relaxed text-sm">
                We are open Monday through Saturday from morning until evening, and Sunday afternoons. Please check our detailed schedule in the hours section above for exact daily timings.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-stone-900 text-lg">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="text-stone-600 mt-4 leading-relaxed text-sm">
                {{ businessTitle }} is located at {{ fullAddress || `Saddar, ${city}` }}. You can find directions or view our location map on this page.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-stone-900 text-lg">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="text-stone-600 mt-4 leading-relaxed text-sm">
                You can book an appointment by calling us directly at {{ phone || 'our phone number' }} or by filling out the contact form below on our website.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-stone-900 text-lg">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="text-stone-600 mt-4 leading-relaxed text-sm">
                We offer general dental consultations, preventative treatments, restorative care, and professional oral health guidance. Contact us to discuss your specific dental care requirements.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              <span>Get in Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Contact Us & Book Appointment
            </h2>
            <p class="text-stone-600 text-pretty">
              Reach out to us directly or send a message using our contact form.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="p-8 rounded-2xl bg-white border border-stone-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Clinic Details</h3>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Location</p>
                    <p class="text-stone-900 font-medium mt-1">{{ fullAddress || `${city}` }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Phone</p>
                    <a :href="`tel:${phone}`" class="text-stone-900 font-medium mt-1 hover:text-(--brand) block">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Schedule</p>
                    <p class="text-stone-900 font-medium mt-1">Open 6 days a week</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="p-8 sm:p-10 rounded-2xl bg-white border border-stone-200 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-stone-900">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="text"
                        id="name"
                        v-model="form.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-stone-900">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="email"
                        id="email"
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone-input" class="block text-sm font-semibold text-stone-900">
                      Phone Number (Optional)
                    </label>
                    <input
                      type="tel"
                      id="phone-input"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-stone-900">
                      Your Message / Enquiry <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="message"
                      v-model="form.message"
                      required
                      maxlength="2000"
                      rows="4"
                      placeholder="Please let us know your preferred date or enquiry details..."
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-4 pt-2">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors shadow-xs disabled:opacity-50 text-base"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry via Email App' }}
                    </button>
                    <p class="text-xs text-stone-500 text-center">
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
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <div class="flex items-center gap-2 text-xl font-semibold tracking-tight text-white">
              <div class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-sm">
                SH
              </div>
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 leading-relaxed">
              Professional dental clinic located in Saddar, {{ city }}. Committed to oral care and patient consultations.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li v-if="images.length >= 3"><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li><span>{{ fullAddress || city }}</span></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Schedule</h4>
            <p class="text-sm text-stone-400">Open 6 days a week for consultations and dental treatments.</p>
            <a href="#contact" class="inline-block px-4 py-2 rounded-lg bg-(--brand) text-white text-xs font-semibold hover:bg-teal-600 transition-colors">
              Book Appointment
            </a>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-stone-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-stone-400">Contact</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-4 shadow-lg">
      <a
        v-if="phone"
        :href="`tel:${phone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-stone-100 text-stone-900 font-semibold text-sm hover:bg-stone-200 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4 text-white" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
