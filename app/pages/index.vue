<script setup lang="ts">
const business = {
  title: "Iqra Beauty Salon",
  category: "Beauty salon",
  address: "Ghauri Town Phase 5-A, Phase 5 Ghauri Town, Islamabad, Pakistan",
  phone: "+92 315 5162151",
  review_rating: 4.8,
  review_count: 737,
  open_hours: {
    Friday: ["10:30 AM–9 PM"],
    Monday: ["10:30 AM–9 PM"],
    Saturday: ["10:30 AM–9 PM"],
    Sunday: ["10:30 AM–9 PM"],
    Thursday: ["10:30 AM–9 PM"],
    Tuesday: ["10:30 AM–9 PM"],
    Wednesday: ["10:30 AM–9 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfttKkW765rIWve23kdBr-UNg5p4aqDfo7UWKaQrojGbtQdKlGXstu6Z_UGYWZtYtAl5ljpXj5dLfoBSDV8QpCmNIgNWJRGVnE6WeXmycu-IVZipkNoNjrbeho_nL9a4Fe1w3RrOJqG7ysV=w408-h725-k-no",
  description: "A premier beauty salon in Ghauri Town, Islamabad, dedicated to providing professional, hygienic, and relaxing beauty services including waxing, haircuts, facials, and more.",
  reviews: [
    {
      Name: "Silza Khalil",
      Rating: 4,
      Description: "I had a wonderful experience with Mishi! I took waxing services from her and I must say she is extremely skilled. It was completely painless, which I never experienced before. She is very polite, hygienic and professional. Highly recommended! Will definitely visit again.",
    },
    {
      Name: "Madiha Khizar",
      Rating: 5,
      Description: "I always come to Iqra Salon whenever I’m in Pakistan it’s always my first stop! Her waxing skills are absolutely amazing, and she is so quick, professional, and gentle.",
    },
    {
      Name: "Shazmah Nawaz",
      Rating: 5,
      Description: "Had such a lovely experience at Iqra Parlor! I got my haircut and highlights done by Zunera and she was so sweet and professional. I also got a facial and it was so relaxing and refreshing.",
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category}`,
  description: business.description,
  ogTitle: business.title,
  ogDescription: business.description,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const isOpen = ref(false)
const navigation = [
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Location', href: '#location' },
]
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
        <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div class="text-2xl font-bold text-pink-600">{{ business.title }}</div>
          <div class="hidden md:flex items-center gap-8">
            <a v-for="item in navigation" :key="item.name" :href="item.href" class="text-gray-600 hover:text-pink-600 transition">{{ item.name }}</a>
            <a href="tel:+923155162151" class="bg-pink-600 text-white px-5 py-2 rounded-full font-medium hover:bg-pink-700 transition">Call Now</a>
          </div>
          <UButton icon="i-lucide-menu" class="md:hidden" @click="isOpen = !isOpen" />
        </nav>
      </header>

      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-6 py-20 md:py-32 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <span class="text-pink-600 font-semibold tracking-wide uppercase text-sm">Professional Beauty Services</span>
          <h1 class="text-5xl md:text-6xl font-extrabold mt-4 mb-6 leading-tight">{{ business.title }}</h1>
          <p class="text-xl text-gray-600 mb-8">{{ business.description }}</p>
          <div class="flex flex-wrap gap-4">
            <a href="tel:+923155162151" class="bg-pink-600 text-white px-8 py-4 rounded-full font-semibold hover:bg-pink-700 transition">Call to Book</a>
            <a href="#location" class="border border-gray-300 px-8 py-4 rounded-full font-semibold hover:bg-gray-50 transition">Get Directions</a>
          </div>
        </div>
        <div class="relative">
          <img :src="business.thumbnail" alt="Iqra Beauty Salon" class="rounded-3xl shadow-2xl w-full aspect-[4/5] object-cover" />
          <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl">
            <div class="flex items-center gap-2 mb-1">
              <UIcon name="i-lucide-star" class="text-yellow-400" />
              <span class="font-bold text-lg">{{ business.review_rating }}</span>
            </div>
            <p class="text-sm text-gray-500">{{ business.review_count }}+ verified reviews</p>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="bg-gray-50 py-24">
        <div class="max-w-7xl mx-auto px-6">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="order-2 md:order-1">
              <h2 class="text-4xl font-bold mb-6">Experience Professional Care</h2>
              <p class="text-gray-600 text-lg mb-6">At Iqra Beauty Salon, we specialize in making you look and feel your best. From precision haircuts and highlights to relaxing facials and professional waxing, our experienced team provides high-quality services in a clean, professional environment.</p>
              <ul class="space-y-4">
                <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-pink-600" /> Professional & Expert Staff</li>
                <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-pink-600" /> Hygienic Environment</li>
                <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-pink-600" /> Personalized Beauty Treatments</li>
              </ul>
            </div>
            <div class="order-1 md:order-2">
              <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&q=80&w=800" alt="Salon Interior" class="rounded-3xl shadow-lg" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 max-w-7xl mx-auto px-6">
        <h2 class="text-4xl font-bold text-center mb-16">What Our Clients Say</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.Name" class="bg-white border border-gray-100 p-8 rounded-3xl shadow-sm">
            <div class="flex gap-1 mb-4">
              <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="text-yellow-400" />
            </div>
            <p class="text-gray-600 italic mb-6">"{{ review.Description }}"</p>
            <p class="font-semibold text-gray-900">— {{ review.Name }}</p>
          </div>
        </div>
      </section>

      <!-- Footer & Location -->
      <footer id="location" class="bg-gray-900 text-gray-300 py-20">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-3 gap-12">
          <div>
            <h3 class="text-white text-lg font-bold mb-4">{{ business.title }}</h3>
            <p class="mb-4">{{ business.address }}</p>
            <a :href="'tel:' + business.phone" class="hover:text-pink-400 block">{{ business.phone }}</a>
          </div>
          <div id="hours">
            <h3 class="text-white text-lg font-bold mb-4">Opening Hours</h3>
            <ul class="space-y-1">
              <li v-for="(hours, day) in business.open_hours" :key="day" class="flex justify-between">
                <span>{{ day }}</span>
                <span>{{ hours[0] }}</span>
              </li>
            </ul>
          </div>
          <div>
            <h3 class="text-white text-lg font-bold mb-4">Visit Us</h3>
            <a href="https://www.google.com/maps/place/Iqra+Beauty+Salon" target="_blank" class="inline-block bg-pink-600 text-white px-6 py-3 rounded-full font-semibold hover:bg-pink-700 transition">Get Directions</a>
          </div>
        </div>
        <div class="max-w-7xl mx-auto px-6 mt-16 pt-8 border-t border-gray-800 text-sm text-center">
          &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
        </div>
      </footer>
    </div>
  </UApp>
</template>
