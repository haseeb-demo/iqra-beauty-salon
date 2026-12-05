<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * Iqra Beauty Salon - Landing Page
 * Optimized for Conversion and Professionalism
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Data Mapping
const b = computed(() => {
  const d = live.value || {}
  return {
    title: cleanString(d.title) || 'Iqra Beauty Salon',
    category: cleanString(d.category) || 'Beauty Salon',
    description: cleanString(d.description),
    address: cleanString(d.address),
    phone: cleanString(d.phone),
    rating: safeNumber(d.review_rating),
    reviewsCount: safeNumber(d.review_count),
    thumbnail: cleanString(d.thumbnail),
    latitude: safeNumber(d.latitude),
    longitude: safeNumber(d.longitude) || safeNumber(d.longtitude),
    openHours: d.open_hours || {},
    reviews: safeArray(d.user_reviews),
    completeAddress: d.complete_address || {},
    website: cleanString(d.web_site),
    link: cleanString(d.link)
  }
})

// Helper Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return (cleaned.toLowerCase() === 'n/a' || !cleaned) ? '' : cleaned
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// SEO & Meta
const siteTitle = `${b.value.title} | ${b.value.category} in ${b.value.completeAddress.city || 'Islamabad'}`
const siteDesc = b.value.description || `Expert ${b.value.category.toLowerCase()} services in ${b.value.address}. Highly rated with ${b.value.reviewsCount} reviews.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineWebPage(),
  defineWebSite({
    name: b.value.title
  }),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.completeAddress.street,
      addressLocality: b.value.completeAddress.city,
      addressCountry: b.value.completeAddress.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.rating || undefined,
    reviewCount: b.value.reviewsCount || undefined,
    priceRange: '$$'
  })
])

// State
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Navigation
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Contact Form Logic
const handleContact = () => {
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.value.name || !formData.value.email || !formData.value.message) {
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} - Iqra Beauty Salon Website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )
  
  const mailtoUrl = `mailto:iqrabeautysalon@example.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Directions Link
const directionsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

// Image Error Handler
const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-pink-100 selection:text-pink-900" 
       style="--brand: #ec4899; --brand-dark: #db2777; --brand-soft: #fdf2f8; --brand-ink: #9d174d;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-pretty text-(--brand-ink)">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.name }}
          </a>
          <a :href="`tel:${b.phone}`" class="rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) active:scale-95">
            Call Now
          </a>
        </nav>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" class="rounded-lg p-2 text-slate-600 md:hidden" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-2" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <nav class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="text-lg font-medium text-slate-900">
              {{ link.name }}
            </a>
            <div class="grid grid-cols-2 gap-4 pt-2">
              <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 rounded-lg bg-(--brand) py-3 font-semibold text-white">
                <UIcon name="i-lucide-phone" /> Call
              </a>
              <a :href="directionsUrl" target="_blank" class="flex items-center justify-center gap-2 rounded-lg bg-slate-100 py-3 font-semibold text-slate-900">
                <UIcon name="i-lucide-map-pin" /> Map
              </a>
            </div>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-linear-to-b from-(--brand-soft) to-white pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="flex flex-col items-start gap-6 motion-safe:animate-in motion-safe:fade-in motion-safe:slide-in-from-left-8 motion-safe:duration-700">
              <div v-if="b.rating" class="inline-flex items-center gap-1.5 rounded-full bg-white px-3 py-1 text-sm font-semibold text-pink-700 shadow-xs ring-1 ring-pink-100">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <span>{{ b.rating }} Rating from {{ b.reviewsCount }} Clients</span>
              </div>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl">
                Elevate Your Natural Beauty at <span class="text-(--brand-ink)">{{ b.title }}</span>
              </h1>
              <p class="max-w-lg text-pretty text-lg text-slate-600 sm:text-xl">
                Experience premium salon services in Ghauri Town, Islamabad. From painless waxing to expert hair highlights, we bring out the best in you.
              </p>
              <div class="flex flex-wrap gap-4">
                <a :href="`tel:${b.phone}`" class="inline-flex h-12 items-center justify-center rounded-xl bg-(--brand) px-8 text-base font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:shadow-pink-200 active:scale-95">
                  Call to Book
                </a>
                <a href="#services" class="inline-flex h-12 items-center justify-center rounded-xl border-2 border-slate-200 bg-white px-8 text-base font-bold text-slate-700 transition-all hover:bg-slate-50 active:scale-95">
                  Explore Services
                </a>
              </div>
            </div>
            
            <div class="relative flex justify-center motion-safe:animate-in motion-safe:fade-in motion-safe:zoom-in-95 motion-safe:duration-1000">
              <div class="absolute -top-12 -right-12 size-64 rounded-full bg-pink-100/50 blur-3xl"></div>
              <div class="relative z-10 overflow-hidden rounded-2xl bg-slate-100 shadow-2xl ring-8 ring-white">
                <img 
                  v-if="b.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b.title" 
                  fetchpriority="high" 
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="h-[500px] w-full object-cover lg:w-[450px]"
                  @error="handleImageError"
                />
                <div v-else class="flex h-[500px] w-[450px] flex-col items-center justify-center gap-4 bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-sparkles" class="size-16 opacity-20" />
                  <p class="font-medium">Welcome to Iqra Salon</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="mx-auto max-w-7xl px-4 sm:px-6 -mt-12">
        <div class="grid grid-cols-2 gap-4 md:grid-cols-4">
          <div v-for="(item, i) in [
            { icon: 'i-lucide-award', label: 'Top Rated', val: b.rating ? `${b.rating}/5.0` : 'Excellent' },
            { icon: 'i-lucide-users', label: 'Happy Clients', val: b.reviewsCount ? `${b.reviewsCount}+` : 'Hundreds' },
            { icon: 'i-lucide-map-pin', label: 'Location', val: b.completeAddress.city || 'Islamabad' },
            { icon: 'i-lucide-clock', label: 'Today', val: b.openHours[today || 'Monday']?.[0] || '10:30 AM – 9 PM' }
          ]" :key="i" class="flex flex-col items-center justify-center rounded-2xl bg-white p-6 shadow-md ring-1 ring-slate-100 transition-transform hover:-translate-y-1">
            <UIcon :name="item.icon" class="mb-2 size-6 text-(--brand)" />
            <span class="text-xs font-bold uppercase tracking-wider text-slate-400">{{ item.label }}</span>
            <span class="text-center font-bold text-slate-900">{{ item.val }}</span>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="aspect-square overflow-hidden rounded-2xl bg-slate-100 shadow-sm">
                   <div class="flex h-full w-full items-center justify-center bg-pink-50 p-8 text-pink-300">
                     <UIcon name="i-lucide-scissors" class="size-full opacity-30" />
                   </div>
                </div>
                <div class="translate-y-8 aspect-square overflow-hidden rounded-2xl bg-slate-100 shadow-sm">
                   <div class="flex h-full w-full items-center justify-center bg-pink-100 p-8 text-pink-400">
                     <UIcon name="i-lucide-smile" class="size-full opacity-30" />
                   </div>
                </div>
              </div>
            </div>
            <div class="order-1 flex flex-col gap-6 lg:order-2">
              <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">About Our Salon</h2>
              <p class="text-lg text-slate-600">
                At {{ b.title }}, we believe beauty is about feeling comfortable in your own skin. Located in Ghauri Town, our dedicated team of professionals like <span class="font-semibold text-pink-700">Mishi</span> and <span class="font-semibold text-pink-700">Zunera</span> provide a wide range of premium treatments tailored to your unique needs.
              </p>
              <ul class="grid gap-4">
                <li v-for="attr in ['Experienced Professional Staff', 'Hygienic & Safe Environment', 'Painless Waxing Techniques', 'Modern Hair & Facial Treatments']" :key="attr" class="flex items-center gap-3 font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-500" />
                  {{ attr }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="mb-16 text-center">
            <h2 class="mb-4 text-3xl font-extrabold text-slate-900 sm:text-4xl">Our Signature Services</h2>
            <p class="mx-auto max-w-2xl text-lg text-slate-600">Experience expert care across our range of beauty treatments.</p>
          </div>
          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="(service, idx) in [
              { title: 'Haircare & Styling', desc: 'Expert haircuts, highlights, and styling by Zunera. Get a fresh look that suits you perfectly.', icon: 'i-lucide-scissors' },
              { title: 'Professional Waxing', desc: 'Experience painless and hygienic waxing services from our specialist Mishi. Highly recommended by regular clients.', icon: 'i-lucide-sparkle' },
              { title: 'Facials & Skincare', desc: 'Relaxing and refreshing facials that leave your skin glowing and rejuvenated.', icon: 'i-lucide-leaf' },
              { title: 'Bridal & Party Makeup', desc: 'Stunning makeup looks for your special occasions, tailored to your personality and style.', icon: 'i-lucide-heart' },
              { title: 'Manicure & Pedicure', desc: 'Pamper your hands and feet with our relaxing spa treatments and professional nail care.', icon: 'i-lucide-fingerprint' },
              { title: 'Massage Therapy', desc: 'Unwind with our therapeutic massages designed to relieve stress and tension.', icon: 'i-lucide-moon' }
            ]" :key="idx" class="flex flex-col gap-4 rounded-2xl bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="text-slate-600">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24 overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="mb-16 flex flex-col items-center justify-between gap-6 md:flex-row md:items-end">
            <div>
              <h2 class="mb-4 text-3xl font-extrabold text-slate-900 sm:text-4xl">Client Experiences</h2>
              <p class="text-lg text-slate-600">Join over 700+ satisfied clients who trust us with their beauty needs.</p>
            </div>
            <div class="flex flex-col items-center gap-2 rounded-2xl bg-(--brand-soft) p-4 ring-1 ring-(--brand)/10 md:items-end">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-pink-500 text-pink-500" />
              </div>
              <span class="text-lg font-bold text-(--brand-ink)">{{ b.rating }} Average Rating</span>
            </div>
          </div>
          
          <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="flex flex-col gap-4 rounded-2xl border border-slate-100 bg-white p-6 shadow-xs">
              <div class="flex items-center gap-3">
                <img :src="review.ProfilePicture" :alt="review.Name" class="size-10 rounded-full border border-slate-100" @error="handleImageError">
                <div>
                  <div class="text-sm font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3 fill-pink-500 text-pink-500" />
                  </div>
                </div>
              </div>
              <p class="line-clamp-4 text-sm leading-relaxed text-slate-600 italic">"{{ review.text_original || review.Description }}"</p>
              <div class="mt-auto text-xs font-medium text-slate-400">{{ review.When }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Form -->
      <section id="contact" class="scroll-mt-24 bg-white py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-16 lg:grid-cols-2">
            <div class="flex flex-col gap-8">
              <div>
                <h2 class="mb-4 text-3xl font-extrabold text-slate-900 sm:text-4xl">Get in Touch</h2>
                <p class="text-lg text-slate-600">Have questions about our services or want to book an appointment? We're here to help.</p>
              </div>

              <div class="grid gap-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600">{{ b.phone }}</p>
                    <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-pink-600 hover:underline">Call now</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600">{{ b.address }}</p>
                    <a :href="directionsUrl" target="_blank" class="text-sm font-semibold text-pink-600 hover:underline">Get directions</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="grow">
                    <h4 class="font-bold text-slate-900">Business Hours</h4>
                    <div class="mt-2 grid grid-cols-1 gap-1 text-sm text-slate-600">
                      <div v-for="(hours, day) in b.openHours" :key="day" class="flex justify-between" :class="{ 'font-bold text-pink-700': day === today }">
                        <span>{{ day }}</span>
                        <span>{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="rounded-3xl bg-slate-50 p-8 shadow-sm ring-1 ring-slate-100">
              <h3 class="mb-2 text-2xl font-bold text-slate-900">Send an Enquiry</h3>
              <p class="mb-8 text-slate-600">This form opens your email app with your message ready to send.</p>
              
              <div v-if="formStatus === 'success'" class="rounded-xl bg-emerald-50 p-6 text-center text-emerald-800 ring-1 ring-emerald-200" aria-live="polite">
                <UIcon name="i-lucide-check-circle" class="mx-auto mb-4 size-12 text-emerald-500" />
                <h4 class="font-bold">Email Prepared!</h4>
                <p class="mt-1 text-sm">Your email app should have opened. If not, contact us directly at iqrabeautysalon@example.com.</p>
                <UButton @click="formStatus = 'idle'" class="mt-4" color="white">Send Another</UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="grid gap-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="formData.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid gap-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Your Name *</label>
                  <input id="name" v-model="formData.name" type="text" required maxlength="100" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)" placeholder="Jane Doe">
                </div>

                <div class="grid gap-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                  <input id="email" v-model="formData.email" type="email" required maxlength="254" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)" placeholder="jane@example.com">
                </div>

                <div class="grid gap-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input id="phone" v-model="formData.phone" type="tel" maxlength="30" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)" placeholder="+92 ...">
                </div>

                <div class="grid gap-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="formData.message" required maxlength="2000" rows="4" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand)" placeholder="How can we help you?"></textarea>
                </div>

                <button type="submit" :disabled="formStatus === 'sending'" class="mt-4 flex h-14 w-full items-center justify-center gap-2 rounded-xl bg-(--brand) text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) disabled:opacity-50">
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin" />
                  <span>{{ formStatus === 'sending' ? 'Preparing...' : 'Send Message' }}</span>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map -->
      <section id="location" class="h-[500px] w-full bg-slate-100">
        <iframe 
          v-if="b.latitude && b.longitude"
          class="h-full w-full grayscale contrast-125"
          frameborder="0" 
          scrolling="no" 
          marginheight="0" 
          marginwidth="0" 
          loading="lazy"
          :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
          aria-label="Map location of Iqra Beauty Salon"
        ></iframe>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-20 pb-12 text-white">
      <div class="mx-auto max-w-7xl px-4 sm:px-6">
        <div class="grid gap-12 border-b border-white/10 pb-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="flex flex-col gap-6">
            <span class="text-2xl font-bold tracking-tight">{{ b.title }}</span>
            <p class="text-slate-400">Professional beauty services and care in the heart of Islamabad. Trust our experts for your next transformation.</p>
          </div>
          
          <div>
            <h5 class="mb-6 font-bold">Quick Links</h5>
            <ul class="flex flex-col gap-4 text-slate-400">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="mb-6 font-bold">Contact</h5>
            <ul class="flex flex-col gap-4 text-slate-400">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="shrink-0 text-pink-500" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="shrink-0 text-pink-500" />
                <span>{{ b.phone }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="mb-6 font-bold">Directions</h5>
            <p class="mb-4 text-slate-400">Find us easily with Google Maps.</p>
            <a :href="directionsUrl" target="_blank" class="inline-flex items-center gap-2 rounded-lg bg-white/10 px-6 py-3 font-bold text-white transition-colors hover:bg-white/20">
              <UIcon name="i-lucide-navigation" /> Open Maps
            </a>
          </div>
        </div>
        
        <div class="flex flex-col items-center justify-between gap-6 pt-12 md:flex-row">
          <p class="text-sm text-slate-500">© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div v-if="b.link" class="flex gap-4">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-500 hover:text-white">
              <UIcon name="i-lucide-external-link" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-50 border-t border-slate-100 bg-white/95 p-4 backdrop-blur-md pb-[env(safe-area-inset-bottom)] md:hidden">
      <div class="grid grid-cols-2 gap-4">
        <a :href="`tel:${b.phone}`" class="flex h-12 items-center justify-center gap-2 rounded-xl bg-(--brand) font-bold text-white shadow-lg">
          <UIcon name="i-lucide-phone" /> Call Us
        </a>
        <a :href="directionsUrl" target="_blank" class="flex h-12 items-center justify-center gap-2 rounded-xl border-2 border-slate-200 font-bold text-slate-700">
          <UIcon name="i-lucide-map-pin" /> Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #ec4899;
  --brand-dark: #db2777;
  --brand-soft: #fdf2f8;
  --brand-ink: #9d174d;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.animate-fade-in {
  animation: fadeIn 0.5s ease-out forwards;
}
</style>
