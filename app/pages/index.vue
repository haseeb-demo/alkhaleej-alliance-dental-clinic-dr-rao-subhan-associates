

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

useSeoMeta({
  title: 'AlKhaleej Alliance Dental Clinic | Dental clinic in Karachi',
  description: 'Expert dental care in Karachi led by Dr. Rao Subhan & Associates. Specializing in aligners, root canals, and extractions with professional, gentle care.',
  ogTitle: 'AlKhaleej Alliance Dental Clinic | Dental clinic in Karachi',
  ogDescription: 'Expert dental care in Karachi led by Dr. Rao Subhan & Associates. Specializing in aligners, root canals, and extractions with professional, gentle care.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'AlKhaleej Alliance Dental Clinic | Dental clinic in Karachi',
  twitterDescription: 'Expert dental care in Karachi led by Dr. Rao Subhan & Associates.'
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
    name: b.value?.title || 'AlKhaleej Alliance Dental Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      streetAddress: b.value?.complete_address?.street || undefined,
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '75400',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 24.8809711,
      longitude: b.value?.longitude || 67.0638195
    },
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 6
    }
  })
])

const mobileMenuOpen = ref(false)

const currentDayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDayName.value = days[new Date().getDay()]
})

const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (formState.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received.'
    return
  }

  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const phone = formState.value.phone.trim()
  const message = formState.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  const clinicEmail = b.value?.emails?.[0] || 'info@alkhaleejdental.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${clinicEmail}.`

  window.location.href = `mailto:${clinicEmail}?subject=${subject}&body=${body}`
}

const servicesList = [
  {
    title: 'Aligners & Orthodontics',
    desc: 'Modern clear aligner treatments for precise, comfortable teeth straightening and gorgeous smiles.'
  },
  {
    title: 'Root Canal Therapy',
    desc: 'Advanced endodontic care designed to relieve pain and preserve your natural teeth gently and efficiently.'
  },
  {
    title: 'Tooth Extractions',
    desc: 'Professional, painless extractions including wisdom teeth management with attentive post-procedure recovery support.'
  },
  {
    title: 'Professional Cleansing',
    desc: 'Comprehensive dental hygiene cleanings to maintain optimal gum health and keep your smile bright.'
  }
]

const highlights = computed(() => [
  { label: 'Google Rating', value: `${b.value?.review_rating || 5}.0 ★` },
  { label: 'Patient Reviews', value: `${b.value?.review_count || 6}+ verified` },
  { label: 'Specialization', value: 'Dental Clinic' },
  { label: 'Location', value: b.value?.complete_address?.borough || 'Karachi' }
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg sm:text-xl tracking-tight text-zinc-900 max-w-[280px] sm:max-w-md truncate">
          {{ b?.title || 'AlKhaleej Alliance Dental Clinic' }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`">
            <UButton icon="i-lucide-phone" color="neutral" variant="outline" size="md">
              {{ b.phone }}
            </UButton>
          </a>
          <a href="#contact">
            <UButton icon="i-lucide-calendar" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
              Book Appointment
            </UButton>
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-zinc-700 font-medium" @click="mobileMenuOpen = false">Location</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full">
            <UButton icon="i-lucide-phone" color="neutral" variant="outline" block>
              {{ b.phone }}
            </UButton>
          </a>
          <a href="#contact" class="w-full" @click="mobileMenuOpen = false">
            <UButton icon="i-lucide-calendar" block class="bg-(--brand) hover:bg-(--brand-dark) text-white">
              Book Appointment
            </UButton>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-gradient-to-b from-cyan-50/50 to-white py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Expert Dental Care in Karachi
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'AlKhaleej Alliance Dental Clinic' }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl">
                Led by Dr. Rao Subhan & Associates. Providing professional, gentle, and modern dental treatments including aligners, root canals, and extractions.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact">
                  <UButton size="xl" icon="i-lucide-calendar-check" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4">
                    Book an Appointment
                  </UButton>
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`">
                  <UButton size="xl" color="neutral" variant="outline" icon="i-lucide-phone" class="font-semibold px-6 py-4">
                    Call {{ b.phone }}
                  </UButton>
                </a>
              </div>

              <div class="flex items-center gap-6 pt-4 text-sm text-zinc-500 border-t border-zinc-200">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-bold text-zinc-900">5.0 / 5.0</span>
                </div>
                <span>•</span>
                <span>{{ b?.review_count || 6 }} Google Reviews</span>
                <span>•</span>
                <span class="truncate">{{ b?.complete_address?.borough || 'Sharafabad, Karachi' }}</span>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-zinc-100 aspect-4/3 border border-zinc-200">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="AlKhaleej Alliance Dental Clinic interior and equipment" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="$event.target.style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-zinc-50">
                  <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-4" />
                  <p class="font-semibold text-zinc-800 text-lg">Professional Dental Services</p>
                  <p class="text-sm text-zinc-500 mt-1">Dr. Rao Subhan & Associates</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-zinc-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div v-for="(item, index) in highlights" :key="index" class="space-y-1">
              <p class="text-xs font-semibold tracking-wider text-zinc-500 uppercase">{{ item.label }}</p>
              <p class="text-lg sm:text-xl font-bold text-zinc-900 truncate">{{ item.value }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to Gentle, Professional Dental Excellence
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed">
                Located at Al-Khaleej Tower on Shaheed-e-Millat Road in Karachi, AlKhaleej Alliance Dental Clinic is led by Dr. Rao Subhan & Associates. We provide a calm, welcoming environment with meticulous attention to detail and patient comfort.
              </p>
              <p class="text-zinc-600 leading-relaxed">
                From specialized aligners treatment and root canal therapies to complex extractions and routine dental cleanings, our patients consistently highlight our gentle approach and thorough explanations before every procedure.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) shrink-0 mt-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Transparent Care</h3>
                    <p class="text-sm text-zinc-500">Every step and procedure explained clearly.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand) shrink-0 mt-1">
                    <UIcon name="i-lucide-accessibility" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Accessible Seating</h3>
                    <p class="text-sm text-zinc-500">Wheelchair accessible seating available.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 border border-zinc-200 rounded-2xl p-8 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Practice Details</h3>
                <div class="space-y-4 text-sm text-zinc-600">
                  <div class="flex items-start gap-3 pb-3 border-b border-zinc-200">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block font-medium">Address</strong>
                      <span>{{ b?.address || '3rd floor, 302, Al-Khaleej Tower, Shaheed-e-Millat Rd, Karachi' }}</span>
                    </div>
                  </div>
                  <div class="flex items-start gap-3 pb-3 border-b border-zinc-200">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block font-medium">Phone Number</strong>
                      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-(--brand) hover:underline font-medium">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-stethoscope" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block font-medium">Primary Category</strong>
                      <span>Dental Clinic (Dr. Rao Subhan & Associates)</span>
                    </div>
                  </div>
                </div>
                <div class="pt-2">
                  <a href="#contact" class="block w-full">
                    <UButton block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                      Get in Touch
                    </UButton>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Specialized Dental Treatments
            </h2>
            <p class="text-zinc-600 text-lg">
              Provided with advanced techniques, gentle care, and professional expertise.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(service, idx) in servicesList" :key="idx" class="bg-white rounded-xl p-6 border border-zinc-200 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="w-12 h-12 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg">
                  0{{ idx + 1 }}
                </div>
                <h3 class="text-xl font-bold text-zinc-900">{{ service.title }}</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">{{ service.desc }}</p>
              </div>
              <div class="pt-4 border-t border-zinc-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  Book consultation <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready for a healthier, more confident smile?
          </h2>
          <p class="text-cyan-100 text-lg max-w-2xl mx-auto text-pretty">
            Schedule your consultation with Dr. Rao Subhan & Associates in Sharafabad, Karachi today.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact">
              <UButton size="xl" class="bg-white text-zinc-900 hover:bg-zinc-100 font-semibold px-8 py-4">
                Book an Appointment
              </UButton>
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`">
              <UButton size="xl" color="neutral" variant="outline" class="border-white text-white hover:bg-white/10 font-semibold px-6 py-4">
                Call {{ b.phone }}
              </UButton>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews from Our Patients
            </h2>
            <p class="text-zinc-600 text-lg">
              Read authentic experiences shared by patients who visited our Karachi clinic.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in (b?.user_reviews || [])" 
              :key="review.review_id || index"
              class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'" 
                      size="md" 
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <p class="font-semibold text-zinc-900 text-sm">{{ review.Name || 'Verified Patient' }}</p>
                      <p class="text-xs text-zinc-500">{{ review.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>

                <p v-if="review.text_original || review.Description" class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description }}"
                </p>
                <p v-else class="text-zinc-400 text-sm italic">
                  (5-star rating provided)
                </p>
              </div>

              <div class="pt-4 border-t border-zinc-200 flex items-center justify-between text-xs text-zinc-500">
                <span>Google Review</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline">
                  View original ↗
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-zinc-600 text-lg">
              Plan your visit to AlKhaleej Alliance Dental Clinic.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="(hoursList, dayName) in (b?.open_hours || {})" 
                :key="dayName"
                class="flex items-center justify-between px-6 py-4 transition-colors"
                :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': currentDayName === dayName }"
              >
                <span class="text-zinc-900 flex items-center gap-2">
                  {{ dayName }}
                  <span v-if="currentDayName === dayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                </span>
                <span class="text-zinc-600 text-right">
                  <template v-if="Array.isArray(hoursList)">
                    <span v-for="(hSlot, idx) in hoursList" :key="idx" class="block">
                      {{ hSlot }}
                    </span>
                  </template>
                  <template v-else>
                    {{ hoursList }}
                  </template>
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Clinic Location & Directions
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed">
                Conveniently located at Al-Khaleej Tower on Shaheed-e-Millat Road, near MediCare hospital in Sharafabad, Karachi.
              </p>

              <div class="space-y-4 text-sm text-zinc-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900 block font-medium">Full Address</strong>
                    <span>{{ b?.address || '3rd floor, 302, Al-Khaleej Tower, Shaheed-e-Millat Rd, Karachi, 75400, Pakistan' }}</span>
                  </div>
                </div>
                <div v-if="b?.plus_code" class="flex items-start gap-3">
                  <UIcon name="i-lucide-compass" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900 block font-medium">Plus Code</strong>
                    <span>{{ b.plus_code }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                >
                  <UButton icon="i-lucide-map" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Open in Google Maps
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-zinc-200 bg-zinc-100 aspect-16/9">
                <iframe
                  title="AlKhaleej Alliance Dental Clinic Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3619.3392419263!2d67.0612446!3d24.8809711!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb33f49f4a641d3%3A0x5ef0aeb5e6f191b7!2sAlKhaleej%20Alliance%20Dental%20Clinic%20%2C%20Dr.Rao%20Subhan%20%26%20Associates!5e0!3m2!1sen!2s!4v1700000000000!5m2!1sen!2s"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 text-lg">
              Everything you need to know about visiting our Karachi dental clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                What dental services does the clinic offer?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-zinc-600 leading-relaxed">
                We offer specialized aligners treatment, root canal therapy, tooth extractions, and professional dental cleanings led by Dr. Rao Subhan & Associates.
              </p>
            </details>

            <details class="group bg-white rounded-xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                Where is the clinic located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-zinc-600 leading-relaxed">
                We are located on the 3rd floor, room 302, Al-Khaleej Tower, Shaheed-e-Millat Road, near MediCare hospital in Sharafabad, Karachi (Postal Code: 75400).
              </p>
            </details>

            <details class="group bg-white rounded-xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                How can I book an appointment?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-zinc-600 leading-relaxed">
                You can call us directly at +92 333 3028619 or use the contact form on this page to send an enquiry.
              </p>
            </details>

            <details class="group bg-white rounded-xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                Is wheelchair accessibility available?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-500" />
              </summary>
              <p class="mt-4 text-zinc-600 leading-relaxed">
                Yes, wheelchair accessible seating is available at our clinic.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Contact Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Get in Touch with Our Team
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed">
                Have questions or need to book an appointment? Reach out to us via phone or complete the enquiry form.
              </p>

              <div class="space-y-4 text-sm text-zinc-600 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <strong class="text-zinc-900 block font-medium">Phone</strong>
                    <a :href="`tel:${b.phone}`" class="text-(--brand) hover:underline font-medium">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <strong class="text-zinc-900 block font-medium">Location</strong>
                    <span>{{ b?.complete_address?.borough || 'Sharafabad, Karachi' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 border border-zinc-200 rounded-2xl p-6 sm:p-8">
                <h3 class="text-xl font-bold text-zinc-900 mb-6">Send an Enquiry</h3>

                <form @submit.prevent="handleContactSubmit" class="space-y-4">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formState.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div class="space-y-1">
                      <label for="name" class="block text-sm font-medium text-zinc-700">Full Name *</label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formState.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-zinc-900 bg-white text-sm"
                        placeholder="Your full name"
                      />
                    </div>

                    <div class="space-y-1">
                      <label for="email" class="block text-sm font-medium text-zinc-700">Email Address *</label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formState.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-zinc-900 bg-white text-sm"
                        placeholder="your@email.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-1">
                    <label for="phone" class="block text-sm font-medium text-zinc-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formState.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-zinc-900 bg-white text-sm"
                      placeholder="+92 ..."
                    />
                  </div>

                  <div class="space-y-1">
                    <label for="message" class="block text-sm font-medium text-zinc-700">Message *</label>
                    <textarea 
                      id="message" 
                      v-model="formState.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-2.5 rounded-lg border border-zinc-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-zinc-900 bg-white text-sm"
                      placeholder="How can we help you with your dental care?"
                    ></textarea>
                  </div>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-lg text-sm" :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'">
                    {{ formMessage }}
                  </div>

                  <div class="pt-2">
                    <UButton type="submit" size="lg" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3">
                      Send Enquiry
                    </UButton>
                    <p class="text-xs text-zinc-500 text-center mt-3">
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
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-zinc-800">
          <div class="space-y-4">
            <h3 class="font-bold text-white text-lg">{{ b?.title || 'AlKhaleej Alliance Dental Clinic' }}</h3>
            <p class="text-sm leading-relaxed">
              Expert dental care led by Dr. Rao Subhan & Associates in Karachi. Providing aligners, root canals, extractions, and gentle professional treatments.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm uppercase tracking-wider">Contact & Location</h4>
            <div class="space-y-2 text-sm">
              <p>{{ b?.complete_address?.street || 'Al-Khaleej Tower, Shaheed-e-Millat Rd, Karachi' }}</p>
              <p v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>© {{ new Date().getFullYear() }} AlKhaleej Alliance Dental Clinic, Dr. Rao Subhan & Associates. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-zinc-400">Back to top ↑</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1">
        <UButton icon="i-lucide-phone" color="neutral" variant="outline" block size="md">
          Call Now
        </UButton>
      </a>
      <a href="#contact" class="flex-1">
        <UButton icon="i-lucide-calendar" block size="md" class="bg-(--brand) text-white hover:bg-(--brand-dark)">
          Book Visit
        </UButton>
      </a>
    </div>
  </div>
</template>
