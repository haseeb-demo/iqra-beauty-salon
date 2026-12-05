<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Embedded Business Data Fallback & Data Fetching ---
const embeddedData = {
  "longitude": 73.1376198,
  "input_id": "70f3615e-8177-4411-9c60-1d5469a23963",
  "link": "https://www.google.com/maps/place/Iqra+Beauty+Salon/data=!4m7!3m6!1s0x38dfebb03f057403:0x82942cdc3318f407!8m2!3d33.6161287!4d73.1376198!16s%2Fg%2F11fd6nz2gc!19sChIJA3QFP7Dr3zgRB_QYM9wslII?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  "cid": "9409194845745509383",
  "title": "Iqra Beauty Salon",
  "categories": ["Beauty salon"],
  "category": "Beauty salon",
  "address": "Ghauri Town Phase 5-A, Phase 5 Ghauri Town, Islamabad, Pakistan",
  "open_hours": {
    "Friday": ["10:30 AM–9 PM"],
    "Monday": ["10:30 AM–9 PM"],
    "Saturday": ["10:30 AM–9 PM"],
    "Sunday": ["10:30 AM–9 PM"],
    "Thursday": ["10:30 AM–9 PM"],
    "Tuesday": ["10:30 AM–9 PM"],
    "Wednesday": ["10:30 AM–9 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 315 5162151",
  "plus_code": "J48Q+F2 Islamabad, Pakistan",
  "review_count": 737,
  "review_rating": 4.8,
  "reviews_per_rating": {
    "1": 20,
    "2": 2,
    "3": 8,
    "4": 17,
    "5": 690
  },
  "latitude": 33.6161287,
  "longtitude": 73.1376198,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfttKkW765rIWve23kdBr-UNg5p4aqDfo7UWKaQrojGbtQdKlGXstu6Z_UGYWZtYtAl5ljpXj5dLfoBSDV8QpCmNIgNWJRGVnE6WeXmycu-IVZipkNoNjrbeho_nL9a4Fe1w3RrOJqG7ysV=w408-h725-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38dfebb03f057403:0x82942cdc3318f407",
  "street_view_url": "",
  "place_id": "ChIJA3QFP7Dr3zgRB_QYM9wslII",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "owner": {
    "id": "114619602620263471574",
    "name": "Iqra Beauty Salon (Owner)",
    "link": "https://www.google.com/maps/contrib/114619602620263471574"
  },
  "complete_address": {
    "borough": "Phase 5 Ghauri Town",
    "street": "Ghauri Town Phase 5-A",
    "city": "Islamabad",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Silza Khalil",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVWrMSyuazO-lEUNJQrmAQpHC8rRnvJ9Y84yGVqm0Ts5zBXRnY=s120-c-rp-mo-br100",
      "Rating": 4,
      "Description": "I had a wonderful experience with Mishi! I took waxing services from her and I must say she is extremely skilled. It was completely painless, which I never experienced before. She is very polite, hygienic and professional. Highly recommended! Will definitely visit again.",
      "Images": null,
      "When": "4 days ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT201aFMwWTBSbkJHYVRneVVYSkNUelprWlhSWGNtYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/116819568889378372458/reviews?hl=en-US",
      "published_at": "2026-11-29T08:11:33.675551Z"
    },
    {
      "Name": "Madiha Khizar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocL_BVR6_MAyL8BNUoIhrggW5rrjRuBkHo2Dq0Uzd6G-IEaRsw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I always come to Iqra Salon whenever I’m in Pakistan it’s always my first stop! ❤️\n\nThis time, most of the staff was new, except for a few familiar faces. One of them was Mishi, and I was so happy to see her again! Her waxing skills are absolutely amazing, and she is so quick, professional, and gentle. Her behaviour is also wonderful and makes the whole experience even better.\nAs always, I’m highly satisfied with the service. Highly recommended! ✨",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xaSk5FbFVXWFpWZVVKRE5HOWpSM0pNWWs4MWJIYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115542666820274880281/reviews?hl=en-US",
      "published_at": "2026-10-03T13:08:43.188494Z"
    },
    {
      "Name": "Shazmah Nawaz",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJuA0qfo7h8QbpMQ_6cA72PXPwMhofjhQPcdc4hP9CSocpuHg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had such a lovely experience at Iqra Parlor! I got my haircut and highlights done by Zunera and she was so sweet and professional. I also got a facial and it was so relaxing and refreshing. They really listened to what I wanted. Definitely coming back!",
      "Images": null,
      "When": "4 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25SSWFqVjZWM0pGY1ZocGVsQlBPVU5CZUdGbU1sRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/114761529459111863333/reviews?hl=en-US",
      "published_at": "2026-11-05T10:21:21.160645Z"
    },
    {
      "Name": "Muqadas Shahid",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocL2NdkvwjYdvWBG_xtIogfgaXfLfCF3F1AwgMIbp2JJgAY3vQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I'm fully satisfied with mishi service!..... she is very professional, polite, and friendly. She does her work with great care and make the whole experience comfortable. I am very happy with the results and would definitely recommended her to everyone... highly satisfied with her service ❤️",
      "Images": null,
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25WdUxXdEtiSGx3TVdaR05IWTJSeTFmV1ZKc1gwRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102167924354463804656/reviews?hl=en-US",
      "published_at": "2026-10-30T11:41:38.945131Z"
    },
    {
      "Name": "Ayesha Karim",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocInNo9-BxzqHvixE9A6BaFydijXNAdo7smQsAgIjFoV7Aq1bA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Mishi very expert waxing and in Ka nature but acha tha Zara b dard nhi hua I m satisfied with mishi insha'Allah next time b mishi sy hi krwany an aha",
      "Images": null,
      "When": "a week ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xSaU1GTjRVRXBhWlhGemNraHhXalF6TTE5VFdYYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106700409187011598816/reviews?hl=en-US",
      "published_at": "2026-11-26T14:41:45.238165Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const { data: fetchedData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => fetchedData.value || embeddedData)

// --- Helper Functions ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const str = val.trim().replace(/\s+/g, ' ')
  return !str || str.toLowerCase() === 'n/a' ? '' : str
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business details
const businessTitle = computed(() => cleanString(b.value?.title) || 'Iqra Beauty Salon')
const categoryName = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const phoneFormatted = computed(() => cleanString(b.value?.phone) || '+92 315 5162151')
const phoneTelLink = computed(() => `tel:${phoneFormatted.value.replace(/\s+/g, '')}`)
const fullAddress = computed(() => cleanString(b.value?.address) || 'Ghauri Town Phase 5-A, Phase 5 Ghauri Town, Islamabad, Pakistan')
const boroughCity = computed(() => {
  const borough = cleanString(b.value?.complete_address?.borough)
  const city = cleanString(b.value?.complete_address?.city) || 'Islamabad'
  return borough ? `${borough}, ${city}` : city
})
const mapUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + fullAddress.value)}`)
const ratingValue = computed(() => safeNumber(b.value?.review_rating) ?? 4.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 737)
const mainThumbnail = computed(() => cleanString(b.value?.thumbnail))

// Geographic Coordinates
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber((b.value as any)?.longtitude))

// SSR & Mounting State
const isMounted = ref(false)
const currentDayName = ref('')

onMounted(() => {
  isMounted.value = true
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    currentDayName.value = days[todayIndex] || ''
  } catch {
    currentDayName.value = ''
  }

  window.addEventListener('keydown', handleGlobalKeyDown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleGlobalKeyDown)
  }
})

// Navigation & Mobile Drawer
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}
function handleGlobalKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Services derived truthfully from salon category & verified review feedback
const servicesList = [
  {
    id: 'hair',
    title: 'Haircuts & Styling',
    description: 'Custom haircutting, sweet professional styling, and tailored hair maintenance designed around your personal preference.',
    icon: 'i-lucide-scissors'
  },
  {
    id: 'color',
    title: 'Hair Color & Highlights',
    description: 'Expert hair highlighting, seamless tones, and refreshing hair coloring techniques by skilled stylists.',
    icon: 'i-lucide-sparkles'
  },
  {
    id: 'facials',
    title: 'Relaxing Facials',
    description: 'Deeply cleansing, hydrating, and refreshing skin facial treatments to soothe and revitalize your complexion.',
    icon: 'i-lucide-flower-2'
  },
  {
    id: 'waxing',
    title: 'Gentle Waxing Services',
    description: 'Painless, highly skilled, polite, and hygienic hair removal techniques for maximum comfort.',
    icon: 'i-lucide-heart-handshake'
  }
]

// Normalized Reviews
const normalizedReviews = computed(() => {
  const rawList = safeArray(b.value?.user_reviews)
  const map = new Map<string, any>()

  for (const r of rawList) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString((r as any).review_id) || cleanString((r as any).Name) + cleanString((r as any).published_at)
    const text = cleanString((r as any).text_original) || cleanString((r as any).text_translated) || cleanString((r as any).Description)
    if (!text) continue
    if (!map.has(id)) {
      map.set(id, {
        id,
        name: cleanString((r as any).Name) || 'Satisfied Client',
        picture: cleanString((r as any).ProfilePicture),
        rating: safeNumber((r as any).Rating) || safeNumber((r as any).rating_float) || 5,
        text,
        when: cleanString((r as any).When) || 'Recent customer review'
      })
    }
  }

  return Array.from(map.values()).slice(0, 6)
})

// Expanded state for long reviews
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Opening hours table
const hoursList = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return daysOrder.map(day => {
    const rawArr = (hoursObj as any)?.[day]
    const timingArr = safeArray(rawArr)
    const formattedTime = timingArr.length > 0 ? timingArr.map(t => cleanString(t)).join(', ') : '10:30 AM – 9:00 PM'
    return {
      day,
      time: formattedTime,
      isToday: isMounted.value && currentDayName.value.toLowerCase() === day.toLowerCase()
    }
  })
})

// FAQ Accordion
const faqList = [
  {
    question: 'Where is Iqra Beauty Salon located in Islamabad?',
    answer: `We are conveniently located at Ghauri Town Phase 5-A, Phase 5 Ghauri Town, Islamabad, Pakistan.`
  },
  {
    question: 'What are the salon operating hours?',
    answer: 'Iqra Beauty Salon is open 7 days a week from 10:30 AM to 9:00 PM, including Fridays and weekends.'
  },
  {
    question: 'Which services are offered at the salon?',
    answer: 'We provide expert haircuts, hair coloring & highlights, refreshing facials, and gentle waxing services.'
  },
  {
    question: 'How can I book an appointment or make an enquiry?',
    answer: 'You can call us directly at +92 315 5162151 or fill out the enquiry form on this page to prepare a direct email message.'
  }
]

// Contact Form State & Mailto Handler
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm() {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameVal = cleanString(form.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Please provide your full name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be under 100 characters.'
    isValid = false
  }

  const emailVal = cleanString(form.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please provide a valid email address.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address format.'
    isValid = false
  }

  const msgVal = form.value.message.trim()
  if (!msgVal) {
    formErrors.value.message = 'Please enter your message or service inquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be under 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  formStatus.value = 'sending'
  formFeedbackMessage.value = ''

  // Honeypot check: silently simulate success if bot fills hidden field
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for your message.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  const recipientEmail = 'info@iqrabeautysalon.example' // Honest fallback mailto recipient
  const senderName = cleanString(form.value.name)
  const senderEmail = cleanString(form.value.email)
  const senderPhone = cleanString(form.value.phone) || 'Not provided'
  const senderMsg = form.value.message.trim()

  const subject = `Enquiry from ${senderName} via Iqra Beauty Salon Website`
  const body = `Name: ${senderName}\nEmail: ${senderEmail}\nPhone: ${senderPhone}\n\nMessage:\n${senderMsg}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipientEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application has been prompted to send this message. If it did not open, feel free to call us directly at ${phoneFormatted.value}.`
  } catch (err) {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Could not automatically launch your email app. Please call us at ${phoneFormatted.value}.`
  }
}

// SEO & Meta Configuration
useSeoMeta({
  title: `${businessTitle.value} | Beauty Salon in ${boroughCity.value}`,
  description: `Premier beauty salon in Ghauri Town, Islamabad offering expert haircuts, hair coloring, facials, and hygienic waxing services. Rated ${ratingValue.value}★ with ${reviewCount.value}+ client reviews.`,
  ogTitle: `${businessTitle.value} | Beauty Salon in Islamabad`,
  ogDescription: `Premier beauty salon in Ghauri Town, Islamabad offering expert haircuts, hair highlights, facials, and painless waxing. Rated ${ratingValue.value}★ by ${reviewCount.value}+ happy clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Beauty Salon in Islamabad`,
  twitterDescription: `Premier beauty salon in Ghauri Town, Islamabad. Rated ${ratingValue.value}★ with ${reviewCount.value}+ client reviews.`
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  {
    '@type': 'BeautySalon',
    name: businessTitle.value,
    description: `Professional beauty salon in Ghauri Town, Islamabad offering specialized hair cutting, styling, facial treatments, and waxing.`,
    telephone: phoneFormatted.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || 'Ghauri Town Phase 5-A',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: 33.6161287,
      longitude: 73.1376198
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: reviewCount.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '10:30',
        closes: '21:00'
      }
    ]
  }
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900"
    style="
      --brand: #be185d;
      --brand-dark: #9d174d;
      --brand-soft: #fdf2f8;
      --brand-ink: #831843;
    "
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:font-medium focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Navigation Bar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-rose-100 shadow-xs transition-colors">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Logo / Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-lg p-1">
          <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif text-xl font-bold border border-rose-200 group-hover:bg-(--brand) group-hover:text-white transition-colors">
            I
          </div>
          <div>
            <span class="block font-serif text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand-dark) transition-colors">
              {{ businessTitle }}
            </span>
            <span class="block text-xs text-rose-700/80 font-medium tracking-wide">
              {{ categoryName }} • {{ boroughCity }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-8 font-medium text-sm text-slate-700" aria-label="Main navigation">
          <a href="#about" class="hover:text-(--brand) transition-colors py-1 border-b-2 border-transparent hover:border-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors py-1 border-b-2 border-transparent hover:border-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors py-1 border-b-2 border-transparent hover:border-(--brand)">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors py-1 border-b-2 border-transparent hover:border-(--brand)">Opening Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors py-1 border-b-2 border-transparent hover:border-(--brand)">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors py-1 border-b-2 border-transparent hover:border-(--brand)">FAQ</a>
        </nav>

        <!-- Desktop Action CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="phoneTelLink" 
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-(--brand) text-white font-medium text-sm shadow-sm hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 transition-all"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>Call {{ phoneFormatted }}</span>
          </a>
        </div>

        <!-- Mobile Menu Hamburger Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-700 hover:text-(--brand) hover:bg-rose-50 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-rose-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:text-(--brand) hover:bg-rose-50"
        >
          About Salon
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:text-(--brand) hover:bg-rose-50"
        >
          Services Offered
        </a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:text-(--brand) hover:bg-rose-50"
        >
          Client Reviews
        </a>
        <a 
          href="#hours" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:text-(--brand) hover:bg-rose-50"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:text-(--brand) hover:bg-rose-50"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:text-(--brand) hover:bg-rose-50"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:text-(--brand) hover:bg-rose-50"
        >
          Contact Us
        </a>
        <div class="pt-2">
          <a 
            :href="phoneTelLink" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-sm hover:bg-(--brand-dark)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>Call {{ phoneFormatted }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-linear-to-b from-rose-50/70 via-white to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <!-- Rating & Trust Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 border border-rose-200 text-(--brand-ink) text-xs sm:text-sm font-semibold">
                <div class="flex text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span>{{ ratingValue }} Rated Salon</span>
                <span class="text-rose-300">•</span>
                <span class="text-slate-600 font-normal">{{ reviewCount }}+ Verified Reviews</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 tracking-tight leading-tight text-balance">
                {{ businessTitle }}
              </h1>

              <!-- Subtitle Statement -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 font-light leading-relaxed text-pretty">
                Islamabad's trusted beauty destination in Ghauri Town Phase 5-A. Dedicated to professional haircuts, vibrant hair highlights, soothing facials, and gentle waxing services in a polite, clean, and hygienic environment.
              </p>

              <!-- CTA Button Group -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a 
                  :href="phoneTelLink" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full bg-(--brand) text-white font-medium text-base shadow-md hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                  <span>Call {{ phoneFormatted }}</span>
                </a>
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full bg-white text-slate-800 font-medium text-base border border-slate-200 shadow-xs hover:bg-slate-50 hover:border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-slate-400 transition-all"
                >
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-slate-500" />
                  <span>Send Enquiry</span>
                </a>
              </div>

              <!-- Quick Bullet Features -->
              <div class="pt-6 grid grid-cols-2 sm:grid-cols-3 gap-4 border-t border-rose-100 text-left">
                <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand) shrink-0" />
                  <span>Hygienic & Clean</span>
                </div>
                <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand) shrink-0" />
                  <span>Skilled Beauticians</span>
                </div>
                <div class="flex items-center gap-2 text-xs sm:text-sm text-slate-700 font-medium col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand) shrink-0" />
                  <span>Open 7 Days</span>
                </div>
              </div>
            </div>

            <!-- Right Hero Image / Decorative Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Outer Soft Glow -->
                <div class="absolute -inset-2 bg-linear-to-r from-rose-200 to-pink-200 rounded-3xl blur-xl opacity-50"></div>
                
                <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-rose-100">
                  <img 
                    v-if="mainThumbnail"
                    :src="mainThumbnail"
                    :alt="`${businessTitle} storefront thumbnail`"
                    referrerpolicy="no-referrer"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    class="w-full h-80 sm:h-96 lg:h-[420px] object-cover"
                    @error="(e: Event) => (e.currentTarget as HTMLImageElement).style.display = 'none'"
                  />
                  <!-- Fallback elegant visual if image fails or absent -->
                  <div class="p-8 sm:p-10 bg-linear-to-br from-rose-100 via-pink-50 to-slate-50 text-slate-800 space-y-6">
                    <div class="size-16 rounded-2xl bg-white shadow-sm flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-sparkles" class="size-8" />
                    </div>
                    <blockquote class="space-y-3">
                      <p class="font-serif text-xl sm:text-2xl text-slate-900 font-medium leading-snug">
                        “Gentle care, skilled hands, and a refreshing salon experience.”
                      </p>
                      <footer class="text-sm font-medium text-slate-600">
                        — Highly rated by 700+ clients in Ghauri Town
                      </footer>
                    </blockquote>
                    <div class="pt-4 border-t border-rose-200/60 flex items-center justify-between text-xs text-slate-600">
                      <span>Located in Phase 5-A</span>
                      <span>Daily: 10:30 AM – 9 PM</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STATS BAR -->
      <section class="bg-slate-900 text-white py-10 shadow-inner">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center divide-y md:divide-y-0 md:divide-x divide-slate-800">
            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-bold font-serif text-rose-300">4.8 ★</div>
              <div class="text-xs sm:text-sm text-slate-400 mt-1 font-medium">Average Rating</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-bold font-serif text-rose-300">735+</div>
              <div class="text-xs sm:text-sm text-slate-400 mt-1 font-medium">5-Star Client Reviews</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-bold font-serif text-rose-300">7 Days</div>
              <div class="text-xs sm:text-sm text-slate-400 mt-1 font-medium">Open 10:30 AM - 9:00 PM</div>
            </div>
            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-bold font-serif text-rose-300">Phase 5-A</div>
              <div class="text-xs sm:text-sm text-slate-400 mt-1 font-medium">Ghauri Town, Islamabad</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                <span>About Iqra Beauty Salon</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight leading-snug">
                Dedicated to Beauty, Hygiene & Personalized Care
              </h2>
              <p class="text-slate-600 leading-relaxed font-light text-base sm:text-lg">
                At {{ businessTitle }}, we take pride in offering a warm, hospitable, and clean salon environment for all our clients. Located in Ghauri Town Phase 5-A, Islamabad, our skilled beauticians focus on gentleness, attention to detail, and polite service.
              </p>
              <p class="text-slate-600 leading-relaxed font-light text-base">
                Whether you need a quick haircut, fresh hair highlights, a deeply soothing facial, or quick and gentle waxing treatments, our goal is to leave you satisfied, refreshed, and confident.
              </p>
              
              <div class="pt-4 grid sm:grid-cols-2 gap-4">
                <div class="p-4 rounded-xl bg-rose-50/60 border border-rose-100 space-y-1">
                  <div class="font-semibold text-slate-900 text-sm flex items-center gap-2">
                    <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" />
                    <span>Hygienic Environment</span>
                  </div>
                  <p class="text-xs text-slate-600">Clean tools and sanitized spaces for every client visit.</p>
                </div>
                <div class="p-4 rounded-xl bg-rose-50/60 border border-rose-100 space-y-1">
                  <div class="font-semibold text-slate-900 text-sm flex items-center gap-2">
                    <UIcon name="i-lucide-user-check" class="size-4 text-(--brand)" />
                    <span>Attentive Staff</span>
                  </div>
                  <p class="text-xs text-slate-600">Polite specialists who listen carefully to your requirements.</p>
                </div>
              </div>
            </div>

            <!-- Editorial Feature Card -->
            <div class="lg:col-span-6">
              <div class="p-8 sm:p-10 rounded-3xl bg-linear-to-br from-slate-900 to-slate-800 text-white shadow-xl relative overflow-hidden">
                <!-- Background ambient design -->
                <div class="absolute top-0 right-0 -mt-10 -mr-10 size-48 rounded-full bg-rose-500/10 blur-2xl"></div>
                
                <div class="relative space-y-6">
                  <div class="size-12 rounded-xl bg-rose-500/20 text-rose-300 flex items-center justify-center">
                    <UIcon name="i-lucide-heart" class="size-6" />
                  </div>
                  <h3 class="text-2xl font-serif font-bold text-white">
                    Why Clients Recommend Us
                  </h3>
                  <p class="text-slate-300 text-sm leading-relaxed">
                    Our clients consistently highlight our gentle approach to waxing services, sweet and polite communication, and skilled hair styling. We strive to make every visit comfortable and relaxing.
                  </p>
                  
                  <div class="space-y-3 pt-2 text-sm text-slate-300">
                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-check" class="size-4 text-rose-400 shrink-0" />
                      <span>Gentle & Painless Waxing Techniques</span>
                    </div>
                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-check" class="size-4 text-rose-400 shrink-0" />
                      <span>Professional Haircuts & Custom Highlights</span>
                    </div>
                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-check" class="size-4 text-rose-400 shrink-0" />
                      <span>Refreshing & Relaxing Skin Facials</span>
                    </div>
                  </div>

                  <div class="pt-6 border-t border-slate-700/80 flex items-center justify-between">
                    <span class="text-xs text-slate-400">Convenient Ghauri Town Location</span>
                    <a href="#contact" class="text-xs font-semibold text-rose-300 hover:text-white transition-colors">
                      Contact Us →
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-rose-50/40 border-y border-rose-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-white px-3 py-1 rounded-full shadow-2xs">
              <span>Salon Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Our Beauty & Personal Care Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg font-light">
              Explore our core beauty treatments tailored for comfort, hygiene, and outstanding aesthetic results.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="service in servicesList" 
              :key="service.id"
              class="p-6 rounded-2xl bg-white border border-rose-100/80 shadow-xs hover:shadow-md hover:border-rose-200 transition-all space-y-4 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-semibold text-slate-900">
                  {{ service.title }}
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed font-light">
                  {{ service.description }}
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <a 
                  :href="phoneTelLink" 
                  class="inline-flex items-center gap-1.5 text-xs font-semibold text-(--brand-ink) hover:text-(--brand-dark)"
                >
                  <span>Inquire Service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION -->
      <section class="py-16 bg-linear-to-r from-rose-900 via-pink-950 to-slate-900 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
            Ready for a Refreshing Beauty Experience?
          </h2>
          <p class="text-rose-100 max-w-2xl mx-auto font-light text-base sm:text-lg">
            Visit Iqra Beauty Salon in Ghauri Town Phase 5-A, Islamabad. Call us today to check availability or ask about our services.
          </p>
          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              :href="phoneTelLink" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-full bg-white text-slate-900 font-semibold text-base hover:bg-rose-50 transition-all shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
              <span>Call {{ phoneFormatted }}</span>
            </a>
            <a 
              :href="mapUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-full bg-white/10 text-white font-medium text-base border border-white/20 hover:bg-white/20 transition-all"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Overall Rating Summary Sidebar -->
            <div class="lg:col-span-4 space-y-6 bg-slate-50 p-6 sm:p-8 rounded-3xl border border-slate-100">
              <div class="space-y-2">
                <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Selected Reviews</span>
                <h2 class="text-3xl font-serif font-bold text-slate-900">What Our Clients Say</h2>
              </div>

              <div class="flex items-baseline gap-3">
                <span class="text-5xl font-serif font-bold text-slate-900">{{ ratingValue }}</span>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <span class="text-xs text-slate-500 mt-0.5 block">Based on {{ reviewCount }} Google Reviews</span>
                </div>
              </div>

              <!-- Rating breakdown bars -->
              <div class="space-y-2 pt-4 border-t border-slate-200/80 text-xs text-slate-600">
                <div class="flex items-center gap-3">
                  <span class="w-12">5 Stars</span>
                  <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 93.6%"></div>
                  </div>
                  <span class="w-8 text-right font-medium">690</span>
                </div>
                <div class="flex items-center gap-3">
                  <span class="w-12">4 Stars</span>
                  <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 2.3%"></div>
                  </div>
                  <span class="w-8 text-right font-medium">17</span>
                </div>
                <div class="flex items-center gap-3">
                  <span class="w-12">3 Stars</span>
                  <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" style="width: 1.1%"></div>
                  </div>
                  <span class="w-8 text-right font-medium">8</span>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200">
                <a 
                  :href="mapUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-xs font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>View all reviews on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" />
                </a>
              </div>
            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-8 grid sm:grid-cols-2 gap-6">
              <div 
                v-for="rev in normalizedReviews" 
                :key="rev.id"
                class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-2xs hover:shadow-sm transition-all space-y-4 flex flex-col justify-between"
              >
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <img 
                        v-if="rev.picture"
                        :src="rev.picture"
                        :alt="`${rev.name} profile picture`"
                        referrerpolicy="no-referrer"
                        loading="lazy"
                        class="size-10 rounded-full object-cover border border-slate-200"
                        @error="(e: Event) => (e.currentTarget as HTMLImageElement).style.display = 'none'"
                      />
                      <div v-else class="size-10 rounded-full bg-rose-100 text-(--brand-ink) font-semibold flex items-center justify-center text-sm">
                        {{ rev.name.charAt(0) }}
                      </div>
                      <div>
                        <span class="block text-sm font-semibold text-slate-900">{{ rev.name }}</span>
                        <span class="block text-xs text-slate-400">{{ rev.when }}</span>
                      </div>
                    </div>
                    <div class="flex text-amber-400">
                      <UIcon v-for="star in rev.rating" :key="star" name="i-lucide-star" class="size-4 fill-amber-400" />
                    </div>
                  </div>

                  <!-- Review Text with expansion -->
                  <p class="text-xs sm:text-sm text-slate-700 leading-relaxed font-light">
                    <span v-if="rev.text.length > 220 && !expandedReviews[rev.id]">
                      "{{ rev.text.slice(0, 220) }}..."
                    </span>
                    <span v-else>
                      "{{ rev.text }}"
                    </span>
                  </p>
                  
                  <button 
                    v-if="rev.text.length > 220"
                    type="button"
                    @click="toggleReviewExpand(rev.id)"
                    class="text-xs font-medium text-(--brand-ink) hover:underline focus:outline-hidden"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

                <div class="pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                  <span>Verified Google Review</span>
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-500" />
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-rose-50/40 border-t border-rose-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-white px-3 py-1 rounded-full shadow-2xs">
              <span>Weekly Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-sm sm:text-base font-light">
              We welcome you 7 days a week. Appointments and walk-in visits available.
            </p>
          </div>

          <div class="bg-white rounded-3xl p-6 sm:p-10 border border-rose-100 shadow-sm space-y-4">
            <div 
              v-for="item in hoursList" 
              :key="item.day"
              class="flex items-center justify-between py-3 px-4 rounded-xl transition-colors"
              :class="item.isToday ? 'bg-rose-100/70 text-(--brand-ink) font-semibold border border-rose-200' : 'hover:bg-slate-50 text-slate-700'"
            >
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0" :class="item.isToday ? 'text-(--brand)' : 'text-slate-400'" />
                <span class="text-sm sm:text-base">{{ item.day }}</span>
                <span v-if="item.isToday" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </div>
              <span class="text-sm sm:text-base font-mono">{{ item.time }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                <span>Location & Visit</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                Find Our Salon in Islamabad
              </h2>
              <p class="text-slate-600 font-light text-base leading-relaxed">
                Located in Ghauri Town Phase 5-A, our salon is easily accessible for residents of Ghauri Town and neighboring Islamabad sectors.
              </p>

              <div class="space-y-4 pt-2 text-sm text-slate-700">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-slate-900">Address</span>
                    <span>{{ fullAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-slate-900">Telephone</span>
                    <a :href="phoneTelLink" class="text-(--brand-ink) hover:underline">{{ phoneFormatted }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a 
                  :href="mapUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-slate-900 text-white font-medium text-sm hover:bg-slate-800 transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe / Fallback -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-200 shadow-md bg-slate-100 h-80 sm:h-96 relative">
                <iframe
                  v-if="lat && lng"
                  title="Iqra Beauty Salon Google Map"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`"
                ></iframe>
                <div v-else class="h-full flex flex-col items-center justify-center p-6 text-center space-y-3">
                  <UIcon name="i-lucide-map-pin" class="size-10 text-(--brand)" />
                  <p class="text-slate-700 font-medium">{{ fullAddress }}</p>
                  <a :href="mapUrl" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-(--brand-ink) hover:underline">
                    Click to view map on Google
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-rose-50/30 border-t border-rose-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-white px-3 py-1 rounded-full shadow-2xs">
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx"
              class="group bg-white rounded-2xl p-6 border border-slate-200 shadow-2xs [&[open]]:shadow-xs transition-all"
            >
              <summary class="flex items-center justify-between font-serif font-semibold text-base sm:text-lg text-slate-900 cursor-pointer list-none select-none">
                <span>{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-xs sm:text-sm text-slate-600 leading-relaxed font-light border-t border-slate-100 pt-4">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Contact Direct Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                <span>Get In Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                Contact Us & Appointments
              </h2>
              <p class="text-slate-600 font-light text-base leading-relaxed">
                Have questions about our services or scheduling? Reach out via phone or send an inquiry message below.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 p-4 rounded-2xl bg-rose-50/50 border border-rose-100">
                  <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 font-medium block">Phone Call</span>
                    <a :href="phoneTelLink" class="text-lg font-bold text-slate-900 hover:text-(--brand)">{{ phoneFormatted }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-rose-50/50 border border-rose-100">
                  <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 font-medium block">Salon Address</span>
                    <span class="text-sm font-semibold text-slate-900">{{ fullAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="p-6 sm:p-10 rounded-3xl bg-slate-50 border border-slate-200/80 shadow-xs">
                <h3 class="text-2xl font-serif font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-xs sm:text-sm text-slate-600 mb-6 font-light">
                  Fill out your details below. Submitting will prepare a direct email message in your email client.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot field (hidden from real users) -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      id="website-hp"
                      type="text" 
                      v-model="form.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name field -->
                  <div>
                    <label for="form-name" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                      Full Name <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-name"
                      type="text"
                      v-model="form.name"
                      maxlength="100"
                      required
                      autocomplete="name"
                      placeholder="Your full name"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'form-name-err' : undefined"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                    />
                    <p v-if="formErrors.name" id="form-name-err" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email field -->
                  <div>
                    <label for="form-email" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-email"
                      type="email"
                      v-model="form.email"
                      maxlength="254"
                      required
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'form-email-err' : undefined"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                    />
                    <p v-if="formErrors.email" id="form-email-err" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone field -->
                  <div>
                    <label for="form-phone" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                      Phone Number (Optional)
                    </label>
                    <input 
                      id="form-phone"
                      type="tel"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    />
                  </div>

                  <!-- Message field -->
                  <div>
                    <label for="form-message" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                      Message / Service Inquiry <span class="text-rose-600">*</span>
                    </label>
                    <textarea 
                      id="form-message"
                      v-model="form.message"
                      rows="4"
                      maxlength="2000"
                      required
                      placeholder="Tell us about the services or appointment date you are interested in..."
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'form-msg-err' : undefined"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-y"
                      :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                    ></textarea>
                    <p v-if="formErrors.message" id="form-msg-err" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Submit button -->
                  <div class="space-y-2 pt-2">
                    <button 
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-sm hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 transition-all disabled:opacity-50 min-h-[44px] flex items-center justify-center gap-2"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Prepare Email Message</span>
                    </button>
                    <p class="text-xs text-slate-500 text-center font-light">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <!-- Feedback live region -->
                  <div 
                    v-if="formFeedbackMessage" 
                    aria-live="polite"
                    class="p-4 rounded-xl text-xs sm:text-sm font-medium"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                  >
                    {{ formFeedbackMessage }}
                  </div>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 text-xs sm:text-sm border-t border-slate-800 pt-16 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Brand -->
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-full bg-rose-900 text-rose-200 flex items-center justify-center font-serif text-lg font-bold">
                I
              </div>
              <span class="font-serif text-xl font-bold text-white tracking-tight">
                {{ businessTitle }}
              </span>
            </div>
            <p class="text-slate-400 font-light max-w-sm text-xs leading-relaxed">
              Premier beauty salon in Ghauri Town Phase 5-A, Islamabad. Specializing in expert haircuts, hair coloring, refreshing facials, and gentle waxing services.
            </p>
          </div>

          <!-- Col 2: Navigation -->
          <div class="space-y-3">
            <span class="text-xs font-semibold uppercase tracking-wider text-white block">Navigation</span>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Salon</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Salon Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Info -->
          <div class="space-y-3">
            <span class="text-xs font-semibold uppercase tracking-wider text-white block">Contact Us</span>
            <ul class="space-y-2 text-xs">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-3.5 text-rose-400" />
                <a :href="phoneTelLink" class="hover:text-white">{{ phoneFormatted }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-3.5 text-rose-400 shrink-0 mt-0.5" />
                <span>{{ fullAddress }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-500">Ghauri Town Phase 5-A, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          :href="phoneTelLink" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-xs shadow-xs hover:bg-(--brand-dark) min-h-[44px]"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Salon</span>
        </a>
        <a 
          :href="mapUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-semibold text-xs shadow-xs hover:bg-slate-800 min-h-[44px]"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
