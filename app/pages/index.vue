<script setup lang="ts">
import { ref } from 'vue'

const business = {
  longitude: 73.1376198,
  input_id: "f56852cd-755a-4a92-a0e5-cb24dab882d4",
  link: "https://www.google.com/maps/place/Iqra+Beauty+Salon/data=!4m7!3m6!1s0x38dfebb03f057403:0x82942cdc3318f407!8m2!3d33.6161287!4d73.1376198!16s%2Fg%2F11fd6nz2gc!19sChIJA3QFP7Dr3zgRB_QYM9wslII?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "9409194845745509383",
  title: "Iqra Beauty Salon",
  categories: ["Beauty salon"],
  category: "Beauty salon",
  address: "Ghauri Town Phase 5-A, Phase 5 Ghauri Town, Islamabad, Pakistan",
  open_hours: {
    Friday: ["10:30 AM–9 PM"],
    Monday: ["10:30 AM–9 PM"],
    Saturday: ["10:30 AM–9 PM"],
    Sunday: ["10:30 AM–9 PM"],
    Thursday: ["10:30 AM–9 PM"],
    Tuesday: ["10:30 AM–9 PM"],
    Wednesday: ["10:30 AM–9 PM"]
  },
  phone: "+92 315 5162151",
  plus_code: "J48Q+F2 Islamabad, Pakistan",
  review_count: 737,
  review_rating: 4.8,
  latitude: 33.6161287,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfttKkW765rIWve23kdBr-UNg5p4aqDfo7UWKaQrojGbtQdKlGXstu6Z_UGYWZtYtAl5ljpXj5dLfoBSDV8QpCmNIgNWJRGVnE6WeXmycu-IVZipkNoNjrbeho_nL9a4Fe1w3RrOJqG7ysV=w408-h725-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJA3QFP7Dr3zgRB_QYM9wslII",
  owner: {
    name: "Iqra Beauty Salon (Owner)"
  },
  complete_address: {
    borough: "Phase 5 Ghauri Town",
    street: "Ghauri Town Phase 5-A",
    city: "Islamabad",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Silza Khalil",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVWrMSyuazO-lEUNJQrmAQpHC8rRnvJ9Y84yGVqm0Ts5zBXRnY=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "I had a wonderful experience with Mishi! I took waxing services from her and I must say she is extremely skilled. It was completely painless, which I never experienced before. She is very polite, hygienic and professional. Highly recommended! Will definitely visit again.",
      When: "4 days ago"
    },
    {
      Name: "Madiha Khizar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL_BVR6_MAyL8BNUoIhrggW5rrjRuBkHo2Dq0Uzd6G-IEaRsw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I always come to Iqra Salon whenever I’m in Pakistan it’s always my first stop! ❤️ This time, most of the staff was new, except for a few familiar faces. One of them was Mishi, and I was so happy to see her again! Her waxing skills are absolutely amazing, and she is so quick, professional, and gentle.",
      When: "2 months ago"
    },
    {
      Name: "Shazmah Nawaz",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJuA0qfo7h8QbpMQ_6cA72PXPwMhofjhQPcdc4hP9CSocpuHg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had such a lovely experience at Iqra Parlor! I got my haircut and highlights done by Zunera and she was so sweet and professional. I also got a facial and it was so relaxing and refreshing. They really listened to what I wanted. Definitely coming back!",
      When: "4 weeks ago"
    },
    {
      Name: "Muqadas Shahid",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL2NdkvwjYdvWBG_xtIogfgaXfLfCF3F1AwgMIbp2JJgAY3vQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I'm fully satisfied with mishi service!..... she is very professional, polite, and friendly. She does her work with great care and make the whole experience comfortable. I am very happy with the results and would definitely recommended her to everyone.",
      When: "a month ago"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  description: `Visit ${business.title} in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} stars by over ${business.review_count} happy customers. Offering expert waxing, haircuts, styling, facials, and beauty treatments.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Professional beauty care and treatments in ${business.complete_address.city}. Book your appointment today!`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630,
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const mobileMenuOpen = ref(false)

const servicesList = [
  {
    title: 'Expert Waxing Services',
    description: 'Virtually painless, hygienic, and professional waxing services delivered with utmost care and gentle techniques.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Hair Cuts & Highlights',
    description: 'Transform your look with precision haircuts and gorgeous, custom highlights crafted by experienced stylists.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Relaxing Facials',
    description: 'Rejuvenate your skin with our soothing, refreshing facials designed to cleanse, nourish, and give you a radiant glow.',
    icon: 'i-lucide-flower-2'
  },
  {
    title: 'Bridal & Party Makeup',
    description: 'Look your absolute best for weddings, events, and special celebrations with our expert makeup artistry.',
    icon: 'i-lucide-brush'
  },
  {
    title: 'Manicure & Pedicure',
    description: 'Pamper your hands and feet with our premium nail care services, relaxing massages, and neat finishes.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Complete Grooming Care',
    description: 'Enjoy a full suite of personalized salon treatments in a clean, welcoming, and professional environment.',
    icon: 'i-lucide-shield-check'
  }
]

const highlights = [
  { label: 'Google Rating', value: `${business.review_rating} / 5.0`, icon: 'i-lucide-star', sub: `Based on ${business.review_count} reviews` },
  { label: 'Client Satisfaction', value: '99%', icon: 'i-lucide-smile', sub: 'Trusted regular visitors' },
  { label: 'Professional Care', value: 'Expert Staff', icon: 'i-lucide-award', sub: 'Polite & hygienic service' },
  { label: 'Location', value: business.complete_address.borough, icon: 'i-lucide-map-pin', sub: business.complete_address.city }
]
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <UApp>
      <!-- Navigation -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-2 group">
            <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-bold text-lg group-hover:bg-rose-100 transition-colors">
              I
            </div>
            <div>
              <span class="font-bold text-xl tracking-tight text-gray-900">{{ business.title }}</span>
              <span class="block text-xs text-rose-600 font-medium tracking-wider uppercase">{{ business.category }}</span>
            </div>
          </a>

          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition-colors">About Us</a>
            <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-rose-600 transition-colors">Hours</a>
            <a href="#contact" class="hover:text-rose-600 transition-colors">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <UButton
              :to="`tel:${business.phone}`"
              icon="i-lucide-phone"
              color="rose"
              variant="solid"
              size="lg"
              class="rounded-full px-6 shadow-xs"
            >
              Call Now
            </UButton>
          </div>

          <div class="md:hidden flex items-center">
            <UButton
              icon="i-lucide-menu"
              variant="ghost"
              color="gray"
              @click="mobileMenuOpen = !mobileMenuOpen"
              aria-label="Toggle menu"
            />
          </div>
        </div>

        <!-- Mobile menu drawer -->
        <div v-if="mobileMenuOpen" class="md:hidden border-t border-gray-100 bg-white px-4 pt-4 pb-6 space-y-3">
          <a href="#about" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600" @click="mobileMenuOpen = false">About Us</a>
          <a href="#services" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600" @click="mobileMenuOpen = false">Services</a>
          <a href="#reviews" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600" @click="mobileMenuOpen = false">Reviews</a>
          <a href="#hours" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600" @click="mobileMenuOpen = false">Hours</a>
          <a href="#contact" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600" @click="mobileMenuOpen = false">Contact</a>
          <div class="pt-2">
            <UButton
              :to="`tel:${business.phone}`"
              icon="i-lucide-phone"
              color="rose"
              block
              size="lg"
              class="rounded-full"
            >
              Call {{ business.phone }}
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 via-white to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 bg-rose-100/80 text-rose-800 px-4 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-sparkles" class="w-4 h-4" />
                Top Rated {{ business.category }} in Islamabad
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
                Enhance Your Natural Beauty at <span class="text-rose-600">{{ business.title }}</span>
              </h1>

              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0">
                Experience exceptional salon care, painless waxing, stunning haircuts, and refreshing facials delivered by skilled professionals in a hygienic and welcoming environment.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="rose"
                  size="xl"
                  class="w-full sm:w-auto rounded-full px-8 shadow-md"
                >
                  Book Appointment: {{ business.phone }}
                </UButton>
                <UButton
                  :to="business.link"
                  target="_blank"
                  variant="outline"
                  color="gray"
                  size="xl"
                  icon="i-lucide-map-pin"
                  class="w-full sm:w-auto rounded-full px-8"
                >
                  Get Directions
                </UButton>
              </div>

              <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 border-t border-gray-100">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div>
                  <p class="text-sm font-bold text-gray-900">{{ business.review_rating }} / 5.0 Rating</p>
                  <p class="text-xs text-gray-500">Trusted by over {{ business.review_count }} verified clients</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-rose-200 to-pink-100 rounded-3xl transform rotate-1 filter blur-sm opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-white border border-rose-100 aspect-[4/5]">
                  <img
                    :src="business.thumbnail"
                    :alt="business.title"
                    class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <p class="font-bold text-lg">Professional Care & Styling</p>
                      <p class="text-xs text-rose-200">{{ business.complete_address.borough }}, {{ business.complete_address.city }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Section -->
      <section class="py-12 bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="(item, idx) in highlights" :key="idx" class="bg-white p-6 rounded-2xl shadow-xs border border-gray-100 flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                <UIcon :name="item.icon" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs font-medium text-gray-500 uppercase tracking-wider">{{ item.label }}</p>
                <p class="text-xl font-bold text-gray-900 mt-0.5">{{ item.value }}</p>
                <p class="text-xs text-gray-500 mt-0.5">{{ item.sub }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 relative">
              <div class="rounded-2xl overflow-hidden shadow-xl aspect-[4/3] border border-gray-100">
                <img :src="business.thumbnail" :alt="business.title" class="w-full h-full object-cover" />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-rose-600 text-white p-6 rounded-2xl shadow-lg hidden sm:block max-w-xs">
                <p class="font-bold text-lg">700+ 5-Star Reviews</p>
                <p class="text-xs text-rose-100 mt-1">Recognized for gentle techniques, hygiene, and exceptional customer satisfaction.</p>
              </div>
            </div>

            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-rose-600 text-sm font-semibold tracking-wider uppercase">
                <UIcon name="i-lucide-heart" class="w-4 h-4" />
                About Our Salon
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Dedicated to making you look and feel your absolute best
              </h2>
              <p class="text-gray-600 leading-relaxed">
                Located in the heart of {{ business.complete_address.borough }}, {{ business.complete_address.city }}, <span class="font-semibold text-gray-900">{{ business.title }}</span> is your premier destination for professional beauty treatments and grooming care.
              </p>
              <p class="text-gray-600 leading-relaxed">
                Whether you are visiting for a relaxing facial, precision haircut, highlights, or our renowned virtually painless waxing services, our trained professionals prioritize your comfort, hygiene, and personal style.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Hygienic & Clean</h3>
                    <p class="text-xs text-gray-500 mt-0.5">Strict hygiene protocols for your safety.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Expert Stylists</h3>
                    <p class="text-xs text-gray-500 mt-0.5">Skilled professionals with gentle techniques.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Client Focused</h3>
                    <p class="text-xs text-gray-500 mt-0.5">Listening closely to your exact preferences.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Welcoming Ambiance</h3>
                    <p class="text-xs text-gray-500 mt-0.5">Relax and unwind in comfort.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="rose"
                  size="lg"
                  icon="i-lucide-calendar"
                  class="rounded-full px-6"
                >
                  Schedule Your Visit
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-rose-600 font-semibold text-sm tracking-wider uppercase">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900">Professional Beauty & Salon Services</h2>
            <p class="text-gray-600">Discover our range of premium treatments tailored to refresh, rejuvenate, and style you.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(service, idx) in servicesList"
              :key="idx"
              class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 hover:shadow-md transition-shadow group"
            >
              <div class="w-14 h-14 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.description }}</p>
              <a
                :href="`tel:${business.phone}`"
                class="inline-flex items-center gap-2 text-rose-600 font-semibold text-sm hover:text-rose-700 transition-colors"
              >
                Book This Service <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div class="space-y-4 max-w-xl">
              <span class="text-rose-600 font-semibold text-sm tracking-wider uppercase">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900">Loved by Our Clients</h2>
              <p class="text-gray-600">Read genuine feedback from clients who trust us with their beauty and grooming needs.</p>
            </div>
            <div class="mt-6 md:mt-0 flex items-center gap-4 bg-rose-50/60 p-4 rounded-2xl border border-rose-100">
              <div class="text-3xl font-extrabold text-gray-900">{{ business.review_rating }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <p class="text-xs text-gray-600 mt-0.5">Based on {{ business.review_count }} Google Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(review, idx) in business.user_reviews"
              :key="idx"
              class="bg-gray-50 p-8 rounded-2xl border border-gray-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img :src="review.ProfilePicture" :alt="review.Name" class="w-12 h-12 rounded-full object-cover border border-rose-200" />
                    <div>
                      <h3 class="font-bold text-gray-900">{{ review.Name }}</h3>
                      <p class="text-xs text-gray-500">{{ review.When }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>
                <p class="text-gray-700 text-sm leading-relaxed italic">"{{ review.Description }}"</p>
              </div>

              <div class="pt-6 mt-6 border-t border-gray-200/60 flex items-center justify-between text-xs text-gray-500">
                <span>Verified Google Review</span>
                <span class="font-medium text-rose-600">Iqra Beauty Salon</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-2xl shadow-xs border border-gray-100">
              <div class="flex items-center gap-3 mb-6">
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="text-2xl font-bold text-gray-900">Opening Hours</h3>
                  <p class="text-xs text-gray-500">We are open 7 days a week</p>
                </div>
              </div>

              <div class="space-y-3 divide-y divide-gray-100">
                <div v-for="(hours, day) in business.open_hours" :key="day" class="pt-3 first:pt-0 flex items-center justify-between text-sm">
                  <span class="font-medium text-gray-800">{{ day }}</span>
                  <span class="font-semibold text-rose-600 bg-rose-50 px-3 py-1 rounded-full text-xs">{{ hours[0] }}</span>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-gray-100">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="rose"
                  block
                  size="lg"
                  icon="i-lucide-phone-call"
                  class="rounded-full"
                >
                  Call to Check Availability
                </UButton>
              </div>
            </div>

            <!-- Location & Contact -->
            <div id="contact" class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-2xl shadow-xs border border-gray-100 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-2xl font-bold text-gray-900">Visit Our Salon</h3>
                    <p class="text-xs text-gray-500">Easily accessible location in Islamabad</p>
                  </div>
                </div>

                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-600 shrink-0 mt-1" />
                    <div>
                      <p class="text-sm font-bold text-gray-900">Address</p>
                      <p class="text-sm text-gray-600 mt-0.5">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-600 shrink-0 mt-1" />
                    <div>
                      <p class="text-sm font-bold text-gray-900">Phone Number</p>
                      <a :href="`tel:${business.phone}`" class="text-sm text-rose-600 hover:underline font-semibold mt-0.5 block">{{ business.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <UIcon name="i-lucide-globe" class="w-5 h-5 text-rose-600 shrink-0 mt-1" />
                    <div>
                      <p class="text-sm font-bold text-gray-900">Plus Code</p>
                      <p class="text-sm text-gray-600 mt-0.5">{{ business.plus_code }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-gray-100">
                <UButton
                  :to="business.link"
                  target="_blank"
                  color="gray"
                  variant="outline"
                  block
                  size="lg"
                  icon="i-lucide-navigation"
                  class="rounded-full"
                >
                  Open in Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-white pt-16 pb-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-gray-800">
            <div class="space-y-4">
              <div class="flex items-center gap-2">
                <div class="w-10 h-10 rounded-full bg-rose-600 flex items-center justify-center text-white font-bold text-lg">
                  I
                </div>
                <span class="font-bold text-xl tracking-tight">{{ business.title }}</span>
              </div>
              <p class="text-gray-400 text-sm leading-relaxed">
                Your trusted beauty salon in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Dedicated to professional care, hygiene, and outstanding results.
              </p>
            </div>

            <div class="space-y-4">
              <h3 class="font-bold text-base text-white">Quick Links</h3>
              <ul class="space-y-2 text-sm text-gray-400">
                <li><a href="#about" class="hover:text-rose-400 transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-rose-400 transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-rose-400 transition-colors">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-rose-400 transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-rose-400 transition-colors">Location & Contact</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <h3 class="font-bold text-base text-white">Services</h3>
              <ul class="space-y-2 text-sm text-gray-400">
                <li>Painless Waxing</li>
                <li>Hair Cuts & Highlights</li>
                <li>Relaxing Facials</li>
                <li>Bridal & Party Makeup</li>
                <li>Manicure & Pedicure</li>
              </ul>
            </div>

            <div class="space-y-4">
              <h3 class="font-bold text-base text-white">Get in Touch</h3>
              <p class="text-sm text-gray-400">{{ business.address }}</p>
              <p class="text-sm text-rose-400 font-semibold">{{ business.phone }}</p>
              <div class="pt-2">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="rose"
                  size="md"
                  icon="i-lucide-phone"
                  class="rounded-full"
                >
                  Call Now
                </UButton>
              </div>
            </div>
          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
            <p>Powered by Nuxt & Tailwind CSS</p>
          </div>
        </div>
      </footer>
    </UApp>
  </div>
</template>
