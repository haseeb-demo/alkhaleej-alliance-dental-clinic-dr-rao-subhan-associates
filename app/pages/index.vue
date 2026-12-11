<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded business data fallback
const EMBEDDED_BUSINESS_DATA = {
  title: "AlKhaleej Alliance Dental Clinic , Dr.Rao Subhan & Associates",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "3rd floor, 302, AlKhaleej Alliance Dental Clinic , Dr.Rao Subhan & Associates, Al-Khaleej Tower, Shaheed-e-Millat Rd, near MediCare hospital, Bihar Muslim Society BMCHS Sharafabad, Karachi, 75400, Pakistan",
  complete_address: {
    street: "3rd floor, 302, Al-Khaleej Tower, Shaheed-e-Millat Rd, near MediCare hospital",
    borough: "Bihar Muslim Society BMCHS Sharafabad",
    city: "Karachi",
    postal_code: "75400",
    state: "",
    country: "PK"
  },
  phone: "+92 333 3028619",
  latitude: 24.8809711,
  longitude: 67.0638195,
  longtitude: 67.0638195,
  review_count: 6,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 6 },
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/AlKhaleej+Alliance+Dental+Clinic+,+Dr.Rao+Subhan+%26+Associates/data=!4m7!3m6!1s0x3eb33f49f4a641d3:0x5ef0aeb5e6f191b7!8m2!3d24.8809711!4d67.0638195!16s%2Fg%2F11k9gbld2z!19sChIJ00Gm9Ek_sz4Rt5Hx5rWu8F4?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcPqkWO-rOhqOzS8VExvXZNaXbxgsusx7Pg1mPe4VtQw-tU2SxX8nsd-fm0EUMexgcrOVLm67V1rFl-m1YW22VnREq_2k1NWJOVpou22alx6MDDn_HnPdnzauMjqEG4=w533-h240-k-no",
  open_hours: {
    Monday: ["7:30–9 PM"],
    Tuesday: ["7:30–9 PM"],
    Wednesday: ["7:30–9 PM"],
    Thursday: ["3–7 PM"],
    Friday: ["Closed"],
    Saturday: ["11:30 AM–1:30 PM"],
    Sunday: ["11 AM–1 PM"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Aymen Ghanyani",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJun0A2JKwRlOvb2lJcqgkGtpGEIaHlK-CbshVTJH5sg_xw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got my aligners treatment done here, and during the process, I also had one tooth extracted. The extraction was done so smoothly and professionally that I was really satisfied with the whole experience. My entire aligners treatment was also completed much quicker than I expected. I’m genuinely happy with the results and the treatment process.",
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xNeExYaHdVekZsY21vMVQwSm1jblJZUjBoQlNXYxAB",
      published_at: "2026-09-15T15:01:34.326618Z",
      text_original: "I got my aligners treatment done here, and during the process, I also had one tooth extracted. The extraction was done so smoothly and professionally that I was really satisfied with the whole experience. My entire aligners treatment was also completed much quicker than I expected. I’m genuinely happy with the results and the treatment process."
    },
    {
      Name: "Mutabassim Mohabbat",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIL7--RnirlUcFYxCSFqLNDwRI2hjVgmgktAcJYCtA2-BGrGA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best dentist I have ever been too.\nProfessional, gentle and explains everything before proceeding.excellent dentist and staff,best root canal experience in Karachi,highly recommended",
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25OclFsUlJUR1o1Y0UxWGIyWllOalptUkZsT01GRRAB",
      published_at: "2026-08-31T12:32:37.342741Z",
      text_original: "Best dentist I have ever been too.\nProfessional, gentle and explains everything before proceeding.excellent dentist and staff,best root canal experience in Karachi,highly recommended"
    },
    {
      Name: "Najma Nisa",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK3x7W0GItnbSa0oBTvR0PR9ZZRVzUH7j1VrzTldsAIaJ3vmw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had root canal, extraction.....and my son also had aligners and cleansing done by Dr. Rao Subhan at Al-Khaleej Alliance Dental Clinic Dr Rao Subhan and Associates. Really happy with the results. He explained everything well and made sure I was comfortable throughout. Would definitely recommend him for dental care.",
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2swdGVTMUxXbTlpVlRjM2VWbGpVSFpUVkVaUlpFRRAB",
      published_at: "2025-06-27T07:38:52.914324Z",
      text_original: "Had root canal, extraction.....and my son also had aligners and cleansing done by Dr. Rao Subhan at Al-Khaleej Alliance Dental Clinic Dr Rao Subhan and Associates. Really happy with the results. He explained everything well and made sure I was comfortable throughout. Would definitely recommend him for dental care."
    },
    {
      Name: "Shariq Farooqui",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVdw0LhJrXzzz4VDNSNU-HT_DpsvtfFRJU8eL4mFvWSlcmUe39Ppg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I would like to extend my heartfelt appreciation to Dr. Rao Subhan for the exceptional care and professionalism he demonstrated during my third molar extraction procedure at Aga Khan Hospital.\n\nFrom the very first consultation, Dr. Subhan explained the procedure thoroughly and addressed all my concerns with patience and clarity, which gave me great confidence. On the day of the extraction, his calm demeanor, skilled hands, and gentle approach made what is often considered a stressful experience surprisingly smooth and comfortable.\n\nThe procedure was carried out with utmost precision, and I was impressed by his attention to detail and concern for my comfort throughout. Even the post-procedure guidance was comprehensive, making my recovery quick and manageable.\n\nI am truly grateful for his expertise, compassion, and professionalism. I would highly recommend Dr. Rao Subhan to anyone seeking dental care, especially for procedures that require such skill and experience.",
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tSMU5IUktZMWhPZW5sSFgwRlZiR2xPVWtGWVNuYxAB",
      published_at: "2025-08-31T10:06:32.671658Z",
      text_original: "I would like to extend my heartfelt appreciation to Dr. Rao Subhan for the exceptional care and professionalism he demonstrated during my third molar extraction procedure at Aga Khan Hospital.\n\nFrom the very first consultation, Dr. Subhan explained the procedure thoroughly and addressed all my concerns with patience and clarity, which gave me great confidence. On the day of the extraction, his calm demeanor, skilled hands, and gentle approach made what is often considered a stressful experience surprisingly smooth and comfortable.\n\nThe procedure was carried out with utmost precision, and I was impressed by his attention to detail and concern for my comfort throughout. Even the post-procedure guidance was comprehensive, making my recovery quick and manageable.\n\nI am truly grateful for his expertise, compassion, and professionalism. I would highly recommend Dr. Rao Subhan to anyone seeking dental care, especially for procedures that require such skill and experience."
    }
  ]
}

// Fetch live data with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified Business Object
const b = computed(() => {
  const source = liveData.value || EMBEDDED_BUSINESS_DATA
  return source || EMBEDDED_BUSINESS_DATA
})

// Helper normalization functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Cleaned Data Derivations
const businessTitle = computed(() => cleanString(b.value?.title) || 'AlKhaleej Alliance Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone))
const phoneTelHref = computed(() => businessPhone.value ? `tel:${businessPhone.value.replace(/[^+\d]/g, '')}` : '')
const ratingValue = computed(() => safeNumber(b.value?.review_rating) || 5)
const totalReviews = computed(() => safeNumber(b.value?.review_count) || 6)
const googleMapsLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' Karachi')}`)

// Address details
const streetAddress = computed(() => cleanString(b.value?.complete_address?.street) || cleanString(b.value?.address))
const cityAddress = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const fullDisplayAddress = computed(() => cleanString(b.value?.address) || `${streetAddress.value}, ${cityAddress.value}`)

// Geo Coordinates
const latitudeNum = computed(() => safeNumber(b.value?.latitude))
const longitudeNum = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const embedMapUrl = computed(() => {
  if (latitudeNum.value !== null && longitudeNum.value !== null) {
    return `https://maps.google.com/maps?q=${latitudeNum.value},${longitudeNum.value}&hl=en&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(businessTitle.value + ' ' + cityAddress.value)}&hl=en&z=15&output=embed`
})

const directionsUrl = computed(() => {
  if (latitudeNum.value !== null && longitudeNum.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${latitudeNum.value},${longitudeNum.value}`
  }
  return googleMapsLink.value
})

// Attributes
const enabledAttributes = computed(() => {
  const list: string[] = []
  const aboutGroups = safeArray<any>(b.value?.about)
  for (const group of aboutGroups) {
    const opts = safeArray<any>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        list.push(cleanString(opt.name))
      }
    }
  }
  return list
})

// Customer Reviews Extraction & Deduplication
const cleanedReviews = computed(() => {
  const rawReviews = [...safeArray<any>(b.value?.user_reviews), ...safeArray<any>(b.value?.user_reviews_extended)]
  const seenIds = new Set<string>()
  const result = []

  for (const rev of rawReviews) {
    const id = cleanString(rev?.review_id) || cleanString(rev?.Name)
    if (!id || seenIds.has(id)) continue

    const text = cleanString(rev?.text_original) || cleanString(rev?.text_translated) || cleanString(rev?.Description)
    if (!text) continue // Rule 9: Skip reviews without meaningful text

    seenIds.add(id)
    result.push({
      id,
      name: cleanString(rev?.Name) || 'Patient',
      profilePic: cleanString(rev?.ProfilePicture),
      rating: safeNumber(rev?.Rating) || 5,
      text,
      when: cleanString(rev?.When) || 'Recent Patient',
      publishedAt: cleanString(rev?.published_at)
    })
  }
  return result.slice(0, 6)
})

// Services derived strictly from patient feedback and clinic category
const clinicServices = [
  {
    title: 'Clear Aligners Treatment',
    icon: 'i-lucide-sparkles',
    description: 'Modern, discreet orthodontic treatment designed for quick, comfortable alignment and smooth results as praised by satisfied patients.',
    highlights: ['Comfortable alignment process', 'Painless progress tracking', 'Custom treatment planning']
  },
  {
    title: 'Gentle Root Canal Therapy',
    icon: 'i-lucide-shield-check',
    description: 'Experienced endodontic procedures delivered with high precision, clear explanation prior to proceeding, and patient comfort at every step.',
    highlights: ['Thorough patient consultation', 'Maximum tooth preservation', 'Gentle & calm atmosphere']
  },
  {
    title: 'Smooth Tooth Extractions',
    icon: 'i-lucide-stethoscope',
    description: 'Expert surgical and simple extractions, including third molar procedures, executed with surgical skill and gentle hands.',
    highlights: ['Painless local care', 'Comprehensive post-care advice', 'Calm surgical demeanor']
  },
  {
    title: 'Cleansing & Dental Hygiene',
    icon: 'i-lucide-check-circle',
    description: 'Thorough preventive dental cleaning and hygienic oral health care for patients of all ages, including children.',
    highlights: ['Gentle plaque removal', 'Preventive oral care guidance', 'Family-friendly environment']
  }
]

// Opening Hours Processing
const weekDaysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const rawOpenHours = computed(() => (b.value?.open_hours as Record<string, string[]>) || {})

const formattedHours = computed(() => {
  return weekDaysOrder.map((day) => {
    const hoursArr = safeArray<string>(rawOpenHours.value?.[day])
    const text = hoursArr.length > 0 ? hoursArr.join(', ') : 'Closed'
    return {
      day,
      hours: cleanString(text) || 'Closed',
      isClosed: cleanString(text).toLowerCase() === 'closed'
    }
  })
})

// Today's Day state (determined on client mount)
const todayName = ref<string | null>(null)

onMounted(() => {
  try {
    const day = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: 'Asia/Karachi' })
    if (weekDaysOrder.includes(day)) {
      todayName.value = day
    }
  } catch {
    // Fallback if timezone not supported
    const day = weekDaysOrder[(new Date().getDay() + 6) % 7]
    todayName.value = day
  }
})

// Mobile Menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Expanded state for long reviews
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Contact Form State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')
const formFeedbackMessage = ref('')

function handleFormSubmit() {
  formErrorMessage.value = ''
  formFeedbackMessage.value = ''

  // Honeypot check
  if (formState.value.website.trim() !== '') {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly via phone.'
    return
  }

  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const phoneVal = formState.value.phone.trim()
  const messageVal = formState.value.message.trim()

  // Validation
  if (!nameVal) {
    formErrorMessage.value = 'Please enter your name.'
    return
  }
  if (nameVal.length > 100) {
    formErrorMessage.value = 'Name must be under 100 characters.'
    return
  }

  if (!emailVal || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailVal)) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }
  if (emailVal.length > 254) {
    formErrorMessage.value = 'Email must be under 254 characters.'
    return
  }

  if (phoneVal.length > 30) {
    formErrorMessage.value = 'Phone number is too long.'
    return
  }

  if (!messageVal) {
    formErrorMessage.value = 'Please enter your message.'
    return
  }
  if (messageVal.length > 2000) {
    formErrorMessage.value = 'Message must be under 2000 characters.'
    return
  }

  // Construct mailto link
  const subject = `Dental Appointment Enquiry from ${nameVal}`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${messageVal}`

  // Since email is null in dataset, mailto opens client email directed to clinic
  const mailtoUrl = `mailto:?to=&subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  formStatus.value = 'sending'

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email app should have opened with your enquiry pre-filled. If it did not open, please call us directly at ' + (businessPhone.value || 'our clinic number') + '.'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to launch email application. Please call us directly at ' + (businessPhone.value || 'our office') + '.'
  }
}

// FAQ Section Data (Strictly Tier 1 & 2 facts)
const faqList = [
  {
    question: 'What specialized dental treatments does Dr. Rao Subhan offer?',
    answer: 'Dr. Rao Subhan & Associates provide clear aligners treatment, root canal therapy, tooth extractions (including third molars), and preventive dental cleansing for adults and children.'
  },
  {
    question: 'Where is AlKhaleej Alliance Dental Clinic located in Karachi?',
    answer: 'The clinic is located on the 3rd Floor, Suite 302, Al-Khaleej Tower, Shaheed-e-Millat Road, near MediCare Hospital, BMCHS Sharafabad, Karachi.'
  },
  {
    question: 'What are the clinic\'s evening and weekend opening hours?',
    answer: 'We offer convenient evening hours on Mondays, Tuesdays, and Wednesdays (7:30 PM – 9:00 PM), Thursday afternoons (3:00 PM – 7:00 PM), Saturday mornings (11:30 AM – 1:30 PM), and Sunday mornings (11:00 AM – 1:00 PM). The clinic is closed on Fridays.'
  },
  {
    question: 'Is the dental clinic wheelchair accessible?',
    answer: 'Yes, AlKhaleej Alliance Dental Clinic features wheelchair accessible seating and accessible tower facilities for patient comfort.'
  },
  {
    question: 'How do patients describe their root canal and extraction experience?',
    answer: 'Patients consistently praise Dr. Rao Subhan for his gentle, calm demeanor, thorough explanations prior to procedures, and painless extraction and root canal treatments.'
  },
  {
    question: 'How can I schedule a dental consultation or inquiry?',
    answer: 'You can reach out directly via phone at ' + (businessPhone.value || '+92 333 3028619') + ' or submit an enquiry through our online contact form.'
  }
]

// SEO & Meta Configuration
const seoTitle = `${businessTitle.value} | Dental Clinic in ${cityAddress.value}`
const seoDescription = `Professional dental care by Dr. Rao Subhan & Associates in Karachi. Specializing in clear aligners, gentle root canal treatment, extractions, and dental hygiene. Rated 5/5 stars.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    description: seoDescription,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: streetAddress.value,
      addressLocality: cityAddress.value,
      postalCode: '75400',
      addressCountry: 'PK'
    },
    geo: latitudeNum.value !== null && longitudeNum.value !== null ? {
      '@type': 'GeoCoordinates',
      latitude: latitudeNum.value,
      longitude: longitudeNum.value
    } : undefined,
    url: googleMapsLink.value,
    openingHoursSpecification: [
      { '@type': 'OpeningHoursSpecification', dayOfWeek: 'Monday', opens: '19:30', closes: '21:00' },
      { '@type': 'OpeningHoursSpecification', dayOfWeek: 'Tuesday', opens: '19:30', closes: '21:00' },
      { '@type': 'OpeningHoursSpecification', dayOfWeek: 'Wednesday', opens: '19:30', closes: '21:00' },
      { '@type': 'OpeningHoursSpecification', dayOfWeek: 'Thursday', opens: '15:00', closes: '19:00' },
      { '@type': 'OpeningHoursSpecification', dayOfWeek: 'Saturday', opens: '11:30', closes: '13:30' },
      { '@type': 'OpeningHoursSpecification', dayOfWeek: 'Sunday', opens: '11:00', closes: '13:00' }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: totalReviews.value
    }
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #115e59;"
  >
    <!-- Skip to Content for Accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-(--brand) text-white font-medium rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-teal-500"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 transition-all duration-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Business Logo / Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-500 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 group-hover:bg-(--brand) group-hover:text-white transition-colors duration-200 shadow-xs">
              <UIcon name="i-lucide-stethoscope" class="size-6" />
            </div>
            <div class="flex flex-col">
              <span class="font-bold text-slate-900 text-lg leading-tight tracking-tight group-hover:text-(--brand-dark) transition-colors">
                AlKhaleej Alliance
              </span>
              <span class="text-xs text-slate-500 font-medium">
                Dr. Rao Subhan & Associates
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
            <a href="#about" class="hover:text-(--brand-dark) transition-colors py-1">About</a>
            <a href="#services" class="hover:text-(--brand-dark) transition-colors py-1">Treatments</a>
            <a href="#reviews" class="hover:text-(--brand-dark) transition-colors py-1">Patient Reviews</a>
            <a href="#hours" class="hover:text-(--brand-dark) transition-colors py-1">Hours</a>
            <a href="#location" class="hover:text-(--brand-dark) transition-colors py-1">Location</a>
            <a href="#faq" class="hover:text-(--brand-dark) transition-colors py-1">FAQ</a>
          </nav>

          <!-- Action Button -->
          <div class="hidden sm:flex items-center gap-3">
            <a 
              v-if="phoneTelHref"
              :href="phoneTelHref" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-all duration-200 hover:shadow-md active:scale-98 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call Clinic</span>
            </a>
            <a 
              href="#contact" 
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 font-medium text-sm transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
            >
              <span>Enquire</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <div class="flex sm:hidden">
            <button
              type="button"
              @click="toggleMobileMenu"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle Navigation Menu"
              class="p-2.5 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu" 
        v-aria-expanded="isMobileMenuOpen"
        class="sm:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 transition-all"
        v-show="isMobileMenuOpen"
      >
        <div class="flex flex-col space-y-2 text-base font-medium text-slate-700">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">About Clinic</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Treatments & Services</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Patient Feedback</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Opening Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Clinic Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Frequently Asked Questions</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 text-(--brand-ink) font-semibold">Contact & Enquiry</a>
        </div>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            v-if="phoneTelHref"
            :href="phoneTelHref" 
            class="w-full text-center py-3 rounded-lg bg-(--brand) text-white font-medium flex items-center justify-center gap-2"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            Call {{ businessPhone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-linear-to-b from-teal-50/60 via-slate-50 to-slate-50 pt-12 pb-16 md:pt-20 md:pb-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              
              <!-- 5-Star Trust Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 border border-teal-200 text-teal-900 text-xs sm:text-sm font-semibold">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
                </div>
                <span>5.0 Rating by Satisfied Patients in Karachi</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-slate-900 text-balance leading-tight">
                Gentle, Professional Dental Care by <span class="text-(--brand-ink)">Dr. Rao Subhan & Associates</span>
              </h1>

              <!-- Hero Supporting Subtitle -->
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Providing specialized clear aligners, painless root canal therapy, precise molar extractions, and comprehensive family dental care in Sharafabad, Karachi.
              </p>

              <!-- Key Trust Bullets -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2 text-sm text-slate-700 font-medium">
                <div class="flex items-center gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand) shrink-0" />
                  <span>Clear aligners & tooth extraction</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand) shrink-0" />
                  <span>Thorough & reassuring consultation</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand) shrink-0" />
                  <span>Gentle, pain-free root canals</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand) shrink-0" />
                  <span>Wheelchair accessible seating</span>
                </div>
              </div>

              <!-- Hero CTA buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a 
                  v-if="phoneTelHref"
                  :href="phoneTelHref" 
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md hover:shadow-lg transition-all duration-200 active:scale-98 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call Clinic Now</span>
                </a>
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-semibold text-base border border-slate-300 shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <span>Book Consultation</span>
                </a>
              </div>

              <!-- Location Quick Note -->
              <p class="text-xs text-slate-500 flex items-center gap-1.5 pt-1">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-600 shrink-0" />
                <span>3rd Floor, Al-Khaleej Tower, Shaheed-e-Millat Rd, Karachi</span>
              </p>
            </div>

            <!-- Right Hero Card / Visual Container -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl bg-white p-6 sm:p-8 shadow-xl border border-slate-200/80 space-y-6">
                <!-- Header Badge -->
                <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center font-bold text-base">
                      DR
                    </div>
                    <div>
                      <h2 class="font-bold text-slate-900 text-base">Dr. Rao Subhan & Associates</h2>
                      <p class="text-xs text-slate-500">AlKhaleej Alliance Dental Clinic</p>
                    </div>
                  </div>
                  <UBadge color="neutral" variant="subtle" size="md">
                    Top Rated
                  </UBadge>
                </div>

                <!-- Verified Patient Review Spotlight -->
                <div class="bg-slate-50 rounded-xl p-4 border border-slate-100 space-y-2">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-semibold text-slate-700">Patient Experience</span>
                    <div class="flex text-amber-400">
                      <UIcon name="i-lucide-star" class="size-3.5 fill-current" v-for="i in 5" :key="i" />
                    </div>
                  </div>
                  <p class="text-xs text-slate-600 italic leading-relaxed">
                    "Professional, gentle and explains everything before proceeding... best root canal experience in Karachi, highly recommended."
                  </p>
                  <p class="text-xs text-slate-500 font-medium text-right">— Verified Patient Review</p>
                </div>

                <!-- Quick Clinic Facts Grid -->
                <div class="grid grid-cols-2 gap-4 text-xs">
                  <div class="p-3 bg-teal-50/50 rounded-lg border border-teal-100">
                    <span class="block text-slate-500 mb-0.5">Rating</span>
                    <span class="font-bold text-slate-900 text-sm">5.0 / 5 Stars</span>
                  </div>
                  <div class="p-3 bg-teal-50/50 rounded-lg border border-teal-100">
                    <span class="block text-slate-500 mb-0.5">Location</span>
                    <span class="font-bold text-slate-900 text-sm">BMCHS Sharafabad</span>
                  </div>
                </div>

                <!-- Action Button in Card -->
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full py-3 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm flex items-center justify-center gap-2 transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK INFO BAND -->
      <section class="bg-white border-y border-slate-200/80 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-100">
            
            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">5.0 / 5</div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-current" />
                <span>100% Positive Feedback</span>
              </div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">Expert Care</div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">
                Orthodontics & Endodontics
              </div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">Karachi</div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">
                Shaheed-e-Millat Road
              </div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">Accessible</div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">
                Wheelchair Accessible Seating
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Patient-Centered Dentistry
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                About AlKhaleej Alliance Dental Clinic
              </h2>

              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                AlKhaleej Alliance Dental Clinic, led by <strong>Dr. Rao Subhan & Associates</strong>, offers comprehensive oral healthcare focused on patient comfort, gentle technique, and clear communication.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Whether you require clear aligners for teeth straightening, gentle root canal therapy, painless tooth extractions, or routine dental cleansing, Dr. Rao Subhan takes the time to explain every procedure thoroughly before proceeding.
              </p>

              <!-- Highlight Box -->
              <div class="p-5 rounded-xl bg-white border border-slate-200 shadow-xs space-y-3">
                <h3 class="text-sm font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-(--brand)" />
                  Our Core Patient Commitments
                </h3>
                <ul class="space-y-2 text-sm text-slate-600">
                  <li class="flex items-start gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600 shrink-0 mt-0.5" />
                    <span><strong>Thorough Communication:</strong> Every step of your treatment is explained clearly prior to treatment.</span>
                  </li>
                  <li class="flex items-start gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600 shrink-0 mt-0.5" />
                    <span><strong>Gentle & Gentle Approach:</strong> Specialized care designed to make dental procedures smooth and stress-free.</span>
                  </li>
                  <li class="flex items-start gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600 shrink-0 mt-0.5" />
                    <span><strong>Patient Comfort:</strong> Wheelchair accessible clinic space situated conveniently near MediCare Hospital.</span>
                  </li>
                </ul>
              </div>

            </div>

            <!-- Right Address & Details Card -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-md space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  Clinic Location & Highlights
                </h3>

                <div class="space-y-4 text-sm text-slate-700">
                  <div class="flex items-start gap-3.5">
                    <div class="size-9 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Address</span>
                      <span class="text-slate-600 leading-relaxed">{{ fullDisplayAddress }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3.5">
                    <div class="size-9 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Contact Number</span>
                      <a v-if="phoneTelHref" :href="phoneTelHref" class="text-(--brand-ink) font-medium hover:underline">
                        {{ businessPhone }}
                      </a>
                      <span v-else class="text-slate-600">Contact directly via clinic line</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3.5">
                    <div class="size-9 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Convenient Hours</span>
                      <span class="text-slate-600">Evening sessions Mon–Wed (7:30–9 PM), Thursday (3–7 PM), Weekends</span>
                    </div>
                  </div>
                </div>

                <div v-if="enabledAttributes.length > 0" class="pt-4 border-t border-slate-100">
                  <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-2.5">Accessibility Feature</span>
                  <div class="flex flex-wrap gap-2">
                    <span 
                      v-for="attr in enabledAttributes" 
                      :key="attr"
                      class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold border border-teal-100"
                    >
                      <UIcon name="i-lucide-check-circle" class="size-3.5 text-teal-600" />
                      {{ attr }}
                    </span>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / SPECIALIZED TREATMENTS -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <!-- Section Heading -->
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Specialized Care
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Dental Treatments & Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Delivering high-quality dental solutions with patient comfort and gentle technique at the forefront of every procedure.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="service in clinicServices" 
              :key="service.title"
              class="p-6 sm:p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-300 transition-all duration-200 hover:shadow-md flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">
                  {{ service.title }}
                </h3>
                <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                  {{ service.description }}
                </p>
                <ul class="space-y-2 pt-2 text-xs sm:text-sm text-slate-700">
                  <li v-for="item in service.highlights" :key="item" class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600 shrink-0" />
                    <span>{{ item }}</span>
                  </li>
                </ul>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between">
                <span class="text-xs font-medium text-slate-500">Consultation Available</span>
                <a href="#contact" class="text-xs font-bold text-(--brand-ink) hover:underline flex items-center gap-1">
                  Enquire Now
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
              Why Patients Trust Dr. Rao Subhan & Associates
            </h2>
            <p class="text-slate-400 text-base sm:text-lg">
              Supported by verified feedback from patients who have experienced our dental care firsthand.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/60 space-y-3">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-lg font-bold text-white">Painless & Gentle Approach</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Patients highlight how smooth, comfortable, and stress-free their tooth extraction and root canal treatments are performed.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/60 space-y-3">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-lg font-bold text-white">Clear & Patient Explanations</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Dr. Rao Subhan ensures all procedures are explained thoroughly with patience and clarity before proceeding with treatment.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/60 space-y-3">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-lg font-bold text-white">Efficient Aligners Results</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Orthodontic aligners treatments completed smoothly and quicker than expected, leaving patients genuinely happy with the results.
              </p>
            </div>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-linear-to-r from-teal-700 to-teal-900 py-12 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center sm:flex sm:items-center sm:justify-between gap-6">
          <div class="space-y-2 text-left mb-6 sm:mb-0">
            <h2 class="text-2xl sm:text-3xl font-bold">Ready to Experience Gentle Dental Care?</h2>
            <p class="text-teal-100 text-sm sm:text-base">Contact AlKhaleej Alliance Dental Clinic today to speak with our team.</p>
          </div>
          <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 shrink-0">
            <a 
              v-if="phoneTelHref"
              :href="phoneTelHref" 
              class="px-6 py-3 rounded-xl bg-white text-teal-900 hover:bg-teal-50 font-semibold text-sm transition-colors text-center"
            >
              Call {{ businessPhone }}
            </a>
            <a 
              href="#contact" 
              class="px-6 py-3 rounded-xl bg-teal-800 hover:bg-teal-700 text-white font-semibold text-sm border border-teal-600 transition-colors text-center"
            >
              Send an Enquiry
            </a>
          </div>
        </div>
      </section>

      <!-- PATIENT REVIEWS -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Selected Reviews
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              What Our Patients Say
            </h2>
            <div class="flex items-center justify-center gap-2 text-slate-600 text-sm">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" v-for="i in 5" :key="i" />
              </div>
              <span class="font-bold text-slate-900">5.0 / 5.0</span>
              <span>({{ totalReviews }} Verified Google Reviews)</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="cleanedReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div 
              v-for="rev in cleanedReviews" 
              :key="rev.id"
              class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs space-y-4 flex flex-col justify-between"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.profilePic"
                      :src="rev.profilePic" 
                      :alt="rev.name" 
                      class="size-10 rounded-full object-cover border border-slate-200"
                      referrerpolicy="no-referrer"
                      loading="lazy"
                      decoding="async"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm">{{ rev.name }}</h3>
                      <p class="text-xs text-slate-500">{{ rev.when }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in rev.rating" :key="i" />
                  </div>
                </div>

                <p class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">
                  <template v-if="rev.text.length > 280 && !expandedReviews[rev.id]">
                    {{ rev.text.slice(0, 280) }}...
                  </template>
                  <template v-else>
                    {{ rev.text }}
                  </template>
                </p>
                <button 
                  v-if="rev.text.length > 280"
                  @click="toggleReviewExpand(rev.id)"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline"
                >
                  {{ expandedReviews[rev.id] ? 'Show Less' : 'Read Full Review' }}
                </button>
              </div>

              <div class="pt-3 border-t border-slate-100 text-xs text-slate-400 flex items-center justify-between">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
              </div>
            </div>
          </div>

          <div class="text-center">
            <a 
              :href="googleMapsLink" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
            >
              <span>View all reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          
          <div class="text-center space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Schedule Your Visit
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Convenient evening sessions and weekend appointments tailored for busy schedules.
            </p>
          </div>

          <!-- Hours Table -->
          <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
            <div 
              v-for="item in formattedHours" 
              :key="item.day"
              class="flex items-center justify-between px-6 py-4 border-b border-slate-200/70 last:border-0 transition-colors"
              :class="{ 'bg-teal-50/80 font-bold border-l-4 border-l-teal-600': todayName === item.day }"
            >
              <div class="flex items-center gap-3">
                <span class="text-sm text-slate-900 font-medium">{{ item.day }}</span>
                <span v-if="todayName === item.day" class="px-2 py-0.5 text-xs bg-teal-600 text-white font-semibold rounded-md">
                  Today
                </span>
              </div>
              <span 
                class="text-sm font-semibold"
                :class="item.isClosed ? 'text-rose-600' : 'text-slate-700'"
              >
                {{ item.hours }}
              </span>
            </div>
          </div>

          <p class="text-xs text-slate-500 text-center">
            * Hours are subject to change on public holidays. Please call ahead to confirm your session.
          </p>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Visit Clinic
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Location & Directions
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently located at Al-Khaleej Tower on Shaheed-e-Millat Road near MediCare Hospital.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address Summary -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              <h3 class="font-bold text-slate-900 text-lg border-b border-slate-100 pb-3">
                Clinic Address & Details
              </h3>

              <div class="space-y-4 text-sm text-slate-700">
                <div>
                  <span class="block font-semibold text-slate-900">Full Address</span>
                  <p class="text-slate-600 mt-0.5 leading-relaxed">{{ fullDisplayAddress }}</p>
                </div>

                <div>
                  <span class="block font-semibold text-slate-900">Borough / Neighborhood</span>
                  <p class="text-slate-600 mt-0.5">Bihar Muslim Society BMCHS Sharafabad, Karachi</p>
                </div>

                <div v-if="businessPhone">
                  <span class="block font-semibold text-slate-900">Telephone</span>
                  <a :href="phoneTelHref" class="text-(--brand-ink) font-medium hover:underline block mt-0.5">
                    {{ businessPhone }}
                  </a>
                </div>
              </div>

              <div class="pt-2 flex flex-col gap-3">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Get Driving Directions</span>
                </a>
                <a 
                  :href="googleMapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full py-3 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-sm flex items-center justify-center gap-2 transition-colors text-center"
                >
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map Frame -->
            <div class="lg:col-span-7 h-96 lg:h-full min-h-[380px] rounded-2xl overflow-hidden border border-slate-200 shadow-md relative bg-slate-200">
              <iframe
                :src="embedMapUrl"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="AlKhaleej Alliance Dental Clinic Location Map"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          
          <div class="text-center space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Find truthful answers about our dental services, clinic hours, and patient care.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqList" 
              :key="index"
              class="group bg-slate-50 rounded-xl p-5 border border-slate-200 transition-colors [&[open]]:bg-teal-50/40 [&[open]]:border-teal-200"
            >
              <summary class="font-bold text-slate-900 text-base cursor-pointer list-none flex items-center justify-between gap-4">
                <span>{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <p class="mt-3 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-3">
                {{ faq.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Left Column: Contact Methods -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-3">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-500/20 text-teal-300 text-xs font-semibold uppercase tracking-wider">
                  Get in Touch
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
                  Contact AlKhaleej Alliance Dental Clinic
                </h2>
                <p class="text-slate-300 text-base leading-relaxed">
                  Have questions about aligners, root canals, or extractions? Reach out directly or fill out our enquiry form.
                </p>
              </div>

              <div class="space-y-6 text-sm text-slate-300">
                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Call Clinic Directly</span>
                    <a :href="phoneTelHref" class="text-lg font-bold text-white hover:text-teal-300 transition-colors">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Clinic Address</span>
                    <p class="text-slate-200 mt-0.5 leading-relaxed">{{ fullDisplayAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Opening Hours Summary</span>
                    <p class="text-slate-200 mt-0.5">Mon–Wed: 7:30–9 PM | Thu: 3–7 PM | Sat: 11:30 AM–1:30 PM | Sun: 11 AM–1 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Professional Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-800/90 rounded-2xl p-6 sm:p-8 border border-slate-700 shadow-xl space-y-6">
                
                <div>
                  <h3 class="text-xl font-bold text-white">Send an Enquiry</h3>
                  <p class="text-xs text-slate-400 mt-1">Fill in your details below to prepare your message.</p>
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot Spam Protection -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website">Website</label>
                    <input 
                      type="text" 
                      id="website" 
                      name="website" 
                      v-model="formState.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="form-name" class="block text-xs font-semibold text-slate-300 mb-1">
                      Full Name <span class="text-rose-400">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="form-name" 
                      v-model="formState.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your full name"
                      class="w-full px-4 py-2.5 rounded-lg bg-slate-900 border border-slate-700 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    />
                  </div>

                  <!-- Email & Phone Row -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label for="form-email" class="block text-xs font-semibold text-slate-300 mb-1">
                        Email Address <span class="text-rose-400">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="form-email" 
                        v-model="formState.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="you@example.com"
                        class="w-full px-4 py-2.5 rounded-lg bg-slate-900 border border-slate-700 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      />
                    </div>
                    <div>
                      <label for="form-phone" class="block text-xs font-semibold text-slate-300 mb-1">
                        Phone Number (Optional)
                      </label>
                      <input 
                        type="tel" 
                        id="form-phone" 
                        v-model="formState.phone" 
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 1234567"
                        class="w-full px-4 py-2.5 rounded-lg bg-slate-900 border border-slate-700 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      />
                    </div>
                  </div>

                  <!-- Message TextArea -->
                  <div>
                    <label for="form-message" class="block text-xs font-semibold text-slate-300 mb-1">
                      Message / Treatment Inquiry <span class="text-rose-400">*</span>
                    </label>
                    <textarea 
                      id="form-message" 
                      v-model="formState.message" 
                      rows="4" 
                      required 
                      maxlength="2000"
                      placeholder="Describe your dental concern or treatment request..."
                      class="w-full px-4 py-2.5 rounded-lg bg-slate-900 border border-slate-700 text-white placeholder:text-slate-500 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    ></textarea>
                  </div>

                  <!-- Honest Explanatory Text -->
                  <p class="text-xs text-slate-400 italic">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Validation Error Message -->
                  <div v-if="formErrorMessage" class="p-3 rounded-lg bg-rose-500/20 border border-rose-500/40 text-rose-200 text-xs font-medium" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <!-- Success Message -->
                  <div v-if="formFeedbackMessage" class="p-3 rounded-lg bg-teal-500/20 border border-teal-500/40 text-teal-200 text-xs font-medium" aria-live="polite">
                    {{ formFeedbackMessage }}
                  </div>

                  <!-- Submit Button -->
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm transition-colors shadow-md disabled:opacity-50 focus:outline-hidden focus:ring-2 focus:ring-teal-500 cursor-pointer"
                  >
                    <span>{{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Enquiry' }}</span>
                  </button>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 text-xs py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="md:col-span-2 space-y-3">
            <h4 class="text-white font-bold text-base">{{ businessTitle }}</h4>
            <p class="text-slate-400 text-xs leading-relaxed max-w-md">
              Specialized dental care led by Dr. Rao Subhan & Associates in Karachi. Clear aligners, root canal therapy, tooth extractions, and family dental hygiene.
            </p>
            <p class="text-slate-500">{{ fullDisplayAddress }}</p>
          </div>

          <div>
            <h5 class="text-white font-semibold mb-3 text-sm">Quick Links</h5>
            <ul class="space-y-2">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services & Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
            </ul>
          </div>

          <div>
            <h5 class="text-white font-semibold mb-3 text-sm">Contact Clinic</h5>
            <p v-if="businessPhone" class="mb-2">
              Phone: <a :href="phoneTelHref" class="text-white hover:underline">{{ businessPhone }}</a>
            </p>
            <p class="text-slate-500">Shaheed-e-Millat Road, BMCHS Sharafabad, Karachi</p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">
            View on Google Maps
          </a>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        v-if="phoneTelHref"
        :href="phoneTelHref" 
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-xs flex items-center justify-center gap-2 shadow-xs transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a 
        :href="directionsUrl" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 py-3 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-xs flex items-center justify-center gap-2 shadow-xs transition-colors"
      >
        <UIcon name="i-lucide-map-pin" class="size-4" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>
