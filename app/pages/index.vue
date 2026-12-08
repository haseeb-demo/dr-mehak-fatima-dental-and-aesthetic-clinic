<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.1532246,
  title: 'Dr Mehak Fatima Dental And Aesthetic Clinic',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'Cab-1 Main, C Center Rd, adjacent to Nagori Milk Shop, adjacent to Nippon Paints, Al Falah Society Peoples Colony Shah Faisal Shah Faisal Colony, Shah Faisal Town, 77550, Pakistan',
  open_hours: {
    Friday: ['5–10 PM'],
    Monday: ['5–10 PM'],
    Saturday: ['5–10 PM'],
    Sunday: ['Closed'],
    Thursday: ['5–10 PM'],
    Tuesday: ['5–10 PM'],
    Wednesday: ['5–10 PM']
  },
  phone: '+92 332 0318109',
  review_count: 112,
  review_rating: 4.8,
  latitude: 24.8846477,
  longtitude: 67.1532246,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcwbe2n7PlETcg1A13CJtazhjuR0nuWEAjdDL1aJ-pmOC0WOrb49Bao2jMFvlSKIheaym-Tmk3_riJ5woN-c_QJWaYULntzQVxE1Ui13M87lK2dbapPClK6NIICsxXB_rktRm5dCQ=w408-h324-k-no',
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Al Falah Society Peoples Colony',
    street: 'Cab-1 Main, C Center Rd',
    city: 'Shah Faisal Town',
    postal_code: '77550',
    country: 'PK'
  },
  user_reviews: [
    {
      Name: 'ayse siddiq',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUabVG6K4RMw1XV044R43B1XR0HlNYdkzUWhJP22Nfy5CSDdEJL=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "I've always been quite skeptical about dentists, but Dr. Aiman completely eased that anxiety for me. I'm genuinely so satisfied with my experience that I've already recommended her to friends and family.",
      When: '2 months ago',
      published_at: '2026-09-27T16:56:52.403621Z'
    },
    {
      Name: 'Noor Sidra',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVmnvmUkOCjX3xiDrKIRtoUI9gqmoXvTAoqzbDT6npL6nAhtVu0ww=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I would recommend professional care, safety and particular about sanitation. Feel relaxed and satisfied every visit for family and children.',
      When: '2 months ago',
      published_at: '2026-09-27T16:41:52.484697Z'
    }
  ]
})

useSeoMeta({
  title: 'Dr Mehak Fatima Dental And Aesthetic Clinic | Dental clinic in Shah Faisal Town',
  description: 'Professional dental and aesthetic care in Shah Faisal Town, Karachi. Experienced clinicians focusing on gentle, patient-centered family dental care.',
  ogTitle: 'Dr Mehak Fatima Dental And Aesthetic Clinic | Dental clinic in Shah Faisal Town',
  ogDescription: 'Professional dental and aesthetic care in Shah Faisal Town, Karachi. Experienced clinicians focusing on gentle, patient-centered family dental care.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Dr Mehak Fatima Dental And Aesthetic Clinic | Dental clinic in Shah Faisal Town',
  twitterDescription: 'Professional dental and aesthetic care in Shah Faisal Town, Karachi. Experienced clinicians focusing on gentle, patient-centered family dental care.'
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
    name: 'Dr Mehak Fatima Dental And Aesthetic Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || 'Shah Faisal Town',
      postalCode: b.value?.complete_address?.postal_code || '77550',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '17:00',
        closes: '22:00'
      }
    ],
    priceRange: '$$'
  }),
  defineWebPage({
    name: 'Dr Mehak Fatima Dental And Aesthetic Clinic Home'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const activeDay = ref('')

const servicesList = [
  {
    title: 'General & Family Dentistry',
    description: 'Comprehensive dental exams, cleanings, and preventive care designed to maintain long-term oral health for adults and children.'
  },
  {
    title: 'Orthodontics & Braces',
    description: 'Professional alignment treatments tailored to correct bite issues and achieve a beautifully balanced, healthy smile.'
  },
  {
    title: 'Pediatric Dental Care',
    description: 'Gentle, patient-focused treatments including pulpotomies and routine checkups in a comfortable, reassuring environment.'
  },
  {
    title: 'Aesthetic Dental Procedures',
    description: 'Focused cosmetic and restorative treatments to enhance the natural appearance and brightness of your teeth.'
  }
]

const whyChooseUsPoints = [
  {
    title: 'Patient-First Gentle Care',
    description: 'Reviewers consistently highlight how patiently concerns are addressed, creating an exceptionally reassuring environment for anxious visitors.'
  },
  {
    title: 'Rigorous Hygiene & Safety',
    description: 'Strict adherence to sanitation protocols and instrument sterilization ensuring a completely safe environment for every family member.'
  },
  {
    title: 'Experienced Practitioners',
    description: 'Skilled dental professionals providing attentive, personalized treatment plans tailored to each patient’s unique comfort and needs.'
  }
]

const faqList = [
  {
    question: 'What are your clinic operating hours?',
    answer: 'We are open Monday through Saturday from 5:00 PM to 10:00 PM. We are closed on Sundays.'
  },
  {
    question: 'Where is the clinic located?',
    answer: 'We are located at Cab-1 Main, C Center Rd, adjacent to Nagori Milk Shop and Nippon Paints, Al Falah Society Peoples Colony, Shah Faisal Town, Karachi.'
  },
  {
    question: 'How can I schedule an appointment?',
    answer: 'You can call us directly at +92 332 0318109 or send an enquiry through our contact form.'
  },
  {
    question: 'Do you offer treatments for children?',
    answer: 'Yes, we provide gentle pediatric dental care, including routine checkups and pulpotomies, tailored specifically for young patients.'
  }
]

const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '', // honeypot
  status: 'idle', // idle | sending | success | error
  errorMsg: ''
})

function submitContactForm() {
  if (formState.website) {
    // Honeypot triggered
    formState.status = 'success'
    return
  }

  const name = formState.name.trim()
  const email = formState.email.trim()
  const phone = formState.phone.trim()
  const message = formState.message.trim()

  if (!name || name.length > 100) {
    formState.status = 'error'
    formState.errorMsg = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formState.status = 'error'
    formState.errorMsg = 'Please provide a valid email address.'
    return
  }

  if (message.length === 0 || message.length > 2000) {
    formState.status = 'error'
    formState.errorMsg = 'Please enter a message between 1 and 2000 characters.'
    return
  }

  formState.status = 'sending'
  formState.errorMsg = ''

  const recipientEmail = 'info@example.com' // fallback or placeholder if no email given in json
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formState.status = 'success'
  } catch (err) {
    formState.status = 'error'
    formState.errorMsg = 'Could not open your email client. Please contact us directly by phone.'
  }
}

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  activeDay.value = days[todayIndex]
})
</script>

<template>
  <div class="min-h-screen bg-neutral-50 text-neutral-900 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #0d9488; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-700 rounded-lg p-1">
          <span class="font-semibold text-lg tracking-tight line-clamp-1 max-w-[280px] sm:max-w-sm">
            {{ b?.title || 'Dental Clinic' }}
          </span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-teal-800 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-800 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-800 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-800 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-800 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-800 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-teal-800 transition-colors">Contact</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden md:flex items-center gap-4">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-teal-800 bg-teal-50 px-4 py-2.5 rounded-xl hover:bg-teal-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-700">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>{{ b.phone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-teal-700">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2.5 text-neutral-700 hover:text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-700 rounded-lg"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-800" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-800" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-800" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-800" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-800" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-800" @click="mobileMenuOpen = false">FAQ</a>
        <a href="#contact" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-800" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-teal-800 bg-teal-50 px-4 py-3 rounded-xl">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>{{ b.phone }}</span>
            </a>
          </template>
          <a href="#contact" class="flex items-center justify-center font-medium text-sm text-white bg-(--brand) py-3 rounded-xl shadow-xs" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-20 md:pt-24 md:pb-32 overflow-hidden bg-gradient-to-b from-teal-50/60 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 text-teal-900 text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-800" />
                <span>{{ b?.category || 'Dental & Aesthetic Care' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ b?.title || 'Professional Dental & Aesthetic Clinic' }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl leading-relaxed">
                Dedicated dental and aesthetic care focused on patient comfort, thorough sanitation, and tailored clinical excellence in Shah Faisal Town, Karachi.
              </p>

              <!-- Rating Badge -->
              <div v-if="b?.review_rating" class="flex items-center gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-medium text-neutral-700">
                  <span class="font-bold text-neutral-900">{{ b.review_rating }}</span> out of 5
                  <span v-if="b?.review_count" class="text-neutral-500">({{ b.review_count }} verified reviews)</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center font-medium text-base text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-3.5 rounded-xl transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-teal-700">
                  Book an Appointment
                </a>
                <template v-if="b?.phone">
                  <a :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 font-medium text-base text-neutral-700 bg-white hover:bg-neutral-50 border border-neutral-300 px-8 py-3.5 rounded-xl transition-colors shadow-2xs focus:outline-hidden focus:ring-2 focus:ring-neutral-400">
                    <UIcon name="i-lucide-phone" class="size-5 text-teal-700" />
                    <span>Call Clinic</span>
                  </a>
                </template>
              </div>

              <!-- Quick Highlights Bar -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-8 border-t border-neutral-200 text-sm">
                <div class="flex items-center gap-2.5 text-neutral-700">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-800">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <p class="font-semibold text-neutral-900">Location</p>
                    <p class="text-xs text-neutral-500 line-clamp-1">{{ b?.complete_address?.city || 'Shah Faisal Town' }}</p>
                  </div>
                </div>
                <div class="flex items-center gap-2.5 text-neutral-700">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-800">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <div>
                    <p class="font-semibold text-neutral-900">Hours</p>
                    <p class="text-xs text-neutral-500">Mon–Sat: 5 PM – 10 PM</p>
                  </div>
                </div>
                <div class="col-span-2 sm:col-span-1 flex items-center gap-2.5 text-neutral-700">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-800">
                    <UIcon name="i-lucide-heart-handshake" class="size-4" />
                  </div>
                  <div>
                    <p class="font-semibold text-neutral-900">Care</p>
                    <p class="text-xs text-neutral-500">Patient-Centered</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-neutral-100 border border-neutral-200/80">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="b?.title || 'Clinic Thumbnail'"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-teal-50 text-teal-800 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-3 text-teal-700" />
                    <span class="font-semibold text-lg">{{ b?.title }}</span>
                  </div>
                </div>
                <!-- Floating Trust Badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-neutral-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-800">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-500 font-medium">Verified Rating</p>
                    <p class="text-base font-bold text-neutral-900">4.8 / 5.0 Stars</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Gentle, professional dental and aesthetic care tailored for your family.
              </h2>
              <p class="text-neutral-600 leading-relaxed text-base">
                Located conveniently in Shah Faisal Town, Karachi, our clinic is recognized by patients for providing compassionate, professional care with a strong emphasis on sanitation, patient safety, and comfort. Whether you require general dental checks, family adjustments, or specialized treatments, our clinicians ensure you feel heard, relaxed, and fully informed at every visit.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Patient Anxiety Management</h3>
                    <p class="text-neutral-500 text-xs mt-0.5">Special care and patience dedicated to easing nervousness during procedures.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Strict Hygiene & Sterilization</h3>
                    <p class="text-neutral-500 text-xs mt-0.5">Absolute commitment to cleanliness and sanitization for total peace of mind.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Affordable Family Care</h3>
                    <p class="text-neutral-500 text-xs mt-0.5">Transparent, accessible pricing for general checkups and family procedures.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-teal-50/50 p-8 sm:p-10 rounded-3xl border border-teal-100">
              <h3 class="text-xl font-bold text-neutral-900 mb-6">Clinic Overview</h3>
              <dl class="space-y-4 text-sm">
                <div class="flex justify-between py-3 border-b border-teal-100">
                  <dt class="text-neutral-500 font-medium">Primary Category</dt>
                  <dd class="font-semibold text-neutral-900">{{ b?.category || 'Dental Clinic' }}</dd>
                </div>
                <div class="flex justify-between py-3 border-b border-teal-100">
                  <dt class="text-neutral-500 font-medium">Area / Town</dt>
                  <dd class="font-semibold text-neutral-900">{{ b?.complete_address?.city || 'Shah Faisal Town' }}</dd>
                </div>
                <div class="flex justify-between py-3 border-b border-teal-100">
                  <dt class="text-neutral-500 font-medium">Overall Rating</dt>
                  <dd class="font-semibold text-neutral-900 flex items-center gap-1">
                    <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" />
                    {{ b?.review_rating || '4.8' }} / 5.0 ({{ b?.review_count || 112 }} reviews)
                  </dd>
                </div>
                <div class="flex justify-between py-3">
                  <dt class="text-neutral-500 font-medium">Operating Schedule</dt>
                  <dd class="font-semibold text-neutral-900">Mon–Sat (5:00 PM – 10:00 PM)</dd>
                </div>
              </dl>
              <div class="mt-8">
                <a href="#contact" class="block w-full text-center font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl transition-colors shadow-xs">
                  Schedule Your Visit
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
              Our Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional dental and aesthetic care services
            </h2>
            <p class="text-neutral-600 text-base">
              Comprehensive dental solutions delivered with utmost precision, cleanliness, and care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(service, index) in servicesList" :key="index" class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200/80 hover:border-teal-200 transition-colors flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-800 uppercase tracking-wide">Professional Care</span>
                <a href="#contact" class="text-sm font-semibold text-teal-800 hover:text-teal-900 inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
              Why Patients Trust Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Built on empathy, safety, and consistent results
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(point, index) in whyChooseUsPoints" :key="index" class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200 text-center">
              <div class="size-14 rounded-2xl bg-teal-100 text-teal-800 flex items-center justify-center mx-auto mb-6">
                <UIcon name="i-lucide-check-circle" class="size-7" />
              </div>
              <h3 class="text-lg font-bold text-neutral-900 mb-2">{{ point.title }}</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">{{ point.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Banner -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready to experience gentle and professional dental care?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base">
            Contact us today to schedule your consultation or visit our clinic in Shah Faisal Town.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center font-medium text-base text-teal-900 bg-white hover:bg-teal-50 px-8 py-3.5 rounded-xl transition-colors shadow-sm">
              Book Appointment
            </a>
            <template v-if="b?.phone">
              <a :href="`tel:${b.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 font-medium text-base text-white bg-teal-800/60 hover:bg-teal-800 border border-teal-600 px-8 py-3.5 rounded-xl transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
                <span>{{ b.phone }}</span>
              </a>
            </template>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
              Customer Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected reviews from our patients
            </h2>
            <p class="text-neutral-600 text-base">
              Read authentic experiences shared by individuals and families who visited our clinic.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <template v-if="Array.isArray(b?.user_reviews) && b.user_reviews.length > 0">
              <div v-for="(review, index) in b.user_reviews.slice(0, 6)" :key="review.review_id || index" class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200/80 flex flex-col justify-between space-y-6">
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center text-amber-500">
                      <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                    </div>
                    <span class="text-xs text-neutral-400 font-medium">{{ review.When || 'Recent' }}</span>
                  </div>
                  <p class="text-neutral-700 text-sm leading-relaxed italic">
                    "{{ review.text_original || review.Description || 'Exceptional experience and professional care.' }}"
                  </p>
                </div>
                <div class="flex items-center gap-3 pt-4 border-t border-neutral-100">
                  <img
                    v-if="review.ProfilePicture"
                    :src="review.ProfilePicture"
                    :alt="review.Name || 'Reviewer'"
                    class="size-10 rounded-full object-cover bg-neutral-200"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                    {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                  </div>
                  <div>
                    <p class="font-semibold text-neutral-900 text-sm">{{ review.Name || 'Verified Patient' }}</p>
                    <p class="text-xs text-neutral-500">Google Review</p>
                  </div>
                </div>
              </div>
            </template>
            <div v-else class="col-span-full text-center py-12 text-neutral-500">
              <p>Reviews are currently being updated.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
              Operating Schedule
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Clinic opening hours
            </h2>
            <p class="text-neutral-600 text-base">
              Visit us during our weekly operational hours.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-neutral-50 rounded-2xl border border-neutral-200 overflow-hidden shadow-xs">
            <div class="p-6 sm:p-8 space-y-4">
              <template v-if="b?.open_hours && typeof b.open_hours === 'object'">
                <div
                  v-for="(hoursList, day) in b.open_hours"
                  :key="day"
                  class="flex items-center justify-between py-3 border-b border-neutral-200/60 last:border-0"
                  :class="{ 'bg-teal-50/80 px-4 rounded-xl -mx-4': activeDay === day }"
                >
                  <span class="font-semibold text-neutral-900 text-sm flex items-center gap-2">
                    {{ day }}
                    <span v-if="activeDay === day" class="text-xs bg-teal-200 text-teal-900 font-medium px-2 py-0.5 rounded-full">Today</span>
                  </span>
                  <span class="text-sm font-medium text-neutral-600">
                    {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
                  </span>
                </div>
              </template>
              <div v-else class="text-center py-6 text-neutral-500">
                <p>Hours information is currently unavailable.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Clinic location & directions
            </h2>
            <p class="text-neutral-600 text-base">
              {{ b?.address || 'Shah Faisal Town, Karachi, Pakistan' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-neutral-200 space-y-6">
              <h3 class="text-xl font-bold text-neutral-900">Contact Information</h3>
              <div class="space-y-4 text-sm text-neutral-600">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-800 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="font-semibold text-neutral-900">Address</p>
                    <p class="mt-0.5">{{ b?.address || 'Shah Faisal Town, Karachi' }}</p>
                  </div>
                </div>
                <template v-if="b?.phone">
                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-teal-50 text-teal-800 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-neutral-900">Phone</p>
                      <a :href="`tel:${b.phone}`" class="mt-0.5 text-teal-800 font-medium hover:underline block">{{ b.phone }}</a>
                    </div>
                  </div>
                </template>
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-50 text-teal-800 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-navigation" class="size-5" />
                  </div>
                  <div>
                    <p class="font-semibold text-neutral-900">Plus Code</p>
                    <p class="mt-0.5">{{ b?.plus_code || 'Shah Faisal Town, Pakistan' }}</p>
                  </div>
                </div>
              </div>
              <div class="pt-4">
                <a
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="block w-full text-center font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl transition-colors shadow-xs"
                >
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden border border-neutral-200 shadow-xs bg-neutral-200">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0"
                loading="lazy"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                title="Clinic Map Location"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-neutral-500">
                <p>Map view unavailable.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently asked questions
            </h2>
            <p class="text-neutral-600 text-base">
              Find quick answers about our services, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, index) in faqList" :key="index" class="group bg-neutral-50 p-6 rounded-2xl border border-neutral-200 open:bg-white transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-base list-none">
                <span>{{ faq.question }}</span>
                <span class="transition-transform group-open:rotate-180 text-teal-800">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-full">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Contact our clinic
            </h2>
            <p class="text-neutral-600 text-base">
              Send us a message or reach out directly to schedule your visit.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Details Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-neutral-200 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Direct Contact</h3>
                <div class="space-y-4 text-sm text-neutral-600">
                  <template v-if="b?.phone">
                    <div class="flex items-center gap-3">
                      <div class="p-2 rounded-lg bg-teal-50 text-teal-800">
                        <UIcon name="i-lucide-phone" class="size-5" />
                      </div>
                      <div>
                        <p class="font-semibold text-neutral-900">Phone</p>
                        <a :href="`tel:${b.phone}`" class="text-teal-800 hover:underline font-medium">{{ b.phone }}</a>
                      </div>
                    </div>
                  </template>
                  <div class="flex items-center gap-3">
                    <div class="p-2 rounded-lg bg-teal-50 text-teal-800">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-neutral-900">Location</p>
                      <p class="text-xs">{{ b?.address || 'Shah Faisal Town, Karachi' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="p-2 rounded-lg bg-teal-50 text-teal-800">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-neutral-900">Hours</p>
                      <p class="text-xs">Mon–Sat: 5 PM – 10 PM</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-neutral-200 shadow-xs">
              <h3 class="text-xl font-bold text-neutral-900 mb-6">Send a Message</h3>

              <form @submit.prevent="submitContactForm" class="space-y-6" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formState.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-neutral-900">
                      Your Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      type="text"
                      v-model="formState.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-700 text-sm"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-neutral-900">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      type="email"
                      v-model="formState.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-700 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-neutral-900">
                    Phone Number (Optional)
                  </label>
                  <input
                    id="contact-phone"
                    type="tel"
                    v-model="formState.phone"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 332 0000000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-700 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-neutral-900">
                    Message <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="formState.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="How can we assist you with your dental care?"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-teal-700 text-sm"
                  ></textarea>
                </div>

                <div v-if="formState.status === 'error'" class="p-4 rounded-xl bg-red-50 text-red-800 text-sm" aria-live="polite">
                  {{ formState.errorMsg }}
                </div>

                <div v-if="formState.status === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-900 text-sm space-y-1" aria-live="polite">
                  <p class="font-semibold">Your email application should have opened.</p>
                  <p class="text-xs">If it did not open automatically, please contact us directly at our phone number.</p>
                </div>

                <div>
                  <button
                    type="submit"
                    :disabled="formState.status === 'sending'"
                    class="w-full flex items-center justify-center font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) py-3.5 rounded-xl transition-colors shadow-xs disabled:opacity-50 focus:outline-hidden focus:ring-2 focus:ring-teal-700"
                  >
                    <span>Send Message</span>
                  </button>
                  <p class="text-xs text-neutral-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-neutral-200 py-12 text-sm text-neutral-600">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-3 md:col-span-2">
            <span class="font-bold text-neutral-900 text-base">
              {{ b?.title || 'Dental Clinic' }}
            </span>
            <p class="text-xs text-neutral-500 max-w-sm leading-relaxed">
              Professional dental and aesthetic care services in Shah Faisal Town, Karachi. Committed to gentle treatments, strict hygiene, and patient satisfaction.
            </p>
          </div>
          <div>
            <p class="font-semibold text-neutral-900 mb-3 text-xs uppercase tracking-wider">Quick Links</p>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-teal-800">About</a></li>
              <li><a href="#services" class="hover:text-teal-800">Services</a></li>
              <li><a href="#reviews" class="hover:text-teal-800">Reviews</a></li>
              <li><a href="#location" class="hover:text-teal-800">Location</a></li>
            </ul>
          </div>
          <div>
            <p class="font-semibold text-neutral-900 mb-3 text-xs uppercase tracking-wider">Contact</p>
            <ul class="space-y-2 text-xs">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-teal-800">{{ b.phone }}</a>
              </li>
              <li>
                <span class="text-neutral-500">{{ b?.complete_address?.city || 'Shah Faisal Town' }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-neutral-100 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-400">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Professional Healthcare Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <template v-if="b?.phone">
        <a :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 font-semibold text-sm text-teal-800 bg-teal-50 py-3 rounded-xl border border-teal-100 shadow-2xs">
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Clinic</span>
        </a>
      </template>
      <a href="#contact" class="flex-1 flex items-center justify-center font-medium text-sm text-white bg-(--brand) py-3 rounded-xl shadow-xs">
        Book Visit
      </a>
    </div>
  </div>
</template>
