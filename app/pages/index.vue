<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

/**
 * Business Data Source & Helpers
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || ({
  title: 'Akram Sheikh Law Associates',
  category: 'Attorney',
  address: '17, Lawrence Rd, Mozang, Jinnah Town, Lahore, 54000, Pakistan',
  phone: '+92 42 36361313',
  review_rating: 4.6,
  review_count: 15,
  latitude: 31.5554393,
  longitude: 74.3244409,
  complete_address: {
    city: 'Lahore',
    country: 'PK',
    street: '17, Lawrence Rd, Mozang'
  },
  user_reviews: []
}))

const cleanString = (val: any) => typeof val === 'string' ? val.trim() : ''
const businessName = computed(() => cleanString(b.value?.title) || 'Akram Sheikh Law Associates')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const phone = computed(() => cleanString(b.value?.phone))

/**
 * SEO & Metadata
 */
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Expert Legal Counsel in ${city.value}`,
  description: `Professional legal services at Akram Sheikh Law Associates in ${city.value}. Trusted attorneys specializing in comprehensive legal consultancy and advocacy.`,
  ogTitle: `${businessName.value} | Attorney in ${city.value}`,
  ogDescription: `Dedicated legal representation and consultancy services in Lahore. High-rated advocacy and professional legal support.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

/**
 * UI State
 */
const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  window.addEventListener('keydown', handleEsc)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleEsc)
})

const handleEsc = (e: KeyboardEvent) => {
  if (e.key === 'Escape') isMenuOpen.value = false
}

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Practice Areas', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

/**
 * Contact Form Logic
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = ref<Record<string, string>>({})

const validateForm = () => {
  errors.value = {}
  if (!form.value.name.trim()) errors.value.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.value.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.value.message = 'Message is required'
  return Object.keys(errors.value).length === 0
}

const submitForm = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Inquiry from ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@akramsheikh.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

/**
 * Reviews & Maps
 */
const reviews = computed(() => {
  const list = [...(b.value?.user_reviews || []), ...(b.value?.user_reviews_extended || [])]
  const seen = new Set()
  return list.filter(r => {
    if (!r.review_id || seen.has(r.review_id) || !r.Description) return false
    seen.add(r.review_id)
    return true
  }).slice(0, 6)
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_REAL_KEY&q=${lat},${lng}`
  }
  return ''
})

const directionsUrl = computed(() => {
  const addr = encodeURIComponent(b.value?.address || '')
  return `https://www.google.com/maps/dir/?api=1&destination=${addr}`
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" 
       style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-xl rounded-lg border">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center h-20">
        <div class="flex items-center">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
            Call Consultant
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 rounded-lg hover:bg-slate-50 transition-colors"
                :aria-expanded="isMenuOpen" aria-label="Toggle navigation menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 pt-2 pb-6 space-y-2 shadow-xl">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             @click="isMenuOpen = false"
             class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-xl">
            {{ link.label }}
          </a>
          <div class="pt-4 px-4">
            <UButton block :to="`tel:${phone}`" size="lg" class="bg-(--brand) text-white rounded-xl">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 max-w-2xl">
            <UBadge color="neutral" variant="soft" class="mb-6 rounded-full px-4 py-1.5 text-xs font-semibold uppercase tracking-wider">
              {{ b?.category || 'Law Firm' }}
            </UBadge>
            <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tight text-slate-900 mb-8 text-balance leading-tight">
              Strategic Advocacy & <span class="text-blue-700">Legal Excellence</span>
            </h1>
            <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
              Based in the heart of {{ city }}, Akram Sheikh Law Associates provides distinguished legal representation and consultancy. Our commitment to justice and professional integrity ensures the highest quality of service for every client.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl px-8 shadow-lg shadow-blue-900/10">
                Contact an Attorney
              </UButton>
              <UButton to="#services" variant="ghost" size="xl" class="text-slate-700 hover:bg-slate-200/50 rounded-xl px-8">
                View Practice Areas
              </UButton>
            </div>
            
            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex items-center text-yellow-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
              </div>
              <p class="text-sm text-slate-500">
                <span class="font-bold text-slate-900">{{ b.review_rating }} / 5</span> rating from {{ b.review_count }} verified reviews
              </p>
            </div>
          </div>
          
          <div class="relative group">
            <div class="absolute -inset-4 bg-linear-to-tr from-blue-100 to-slate-200 rounded-3xl blur-2xl opacity-50 transition-opacity group-hover:opacity-70"></div>
            <img :src="b?.thumbnail || 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=800'" 
                 alt="Legal Consultancy Office" 
                 class="relative rounded-3xl shadow-2xl w-full aspect-4/3 object-cover border-8 border-white"
                 fetchpriority="high" loading="eager" decoding="async"
                 referrerpolicy="no-referrer">
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="(stat, i) in [
              { label: 'Rating', val: b.review_rating + ' Stars', icon: 'i-lucide-star' },
              { label: 'Experience', val: 'Distinguished', icon: 'i-lucide-award' },
              { label: 'Location', val: city, icon: 'i-lucide-map-pin' },
              { label: 'Consultancy', icon: 'i-lucide-users', val: 'Professional' }
            ]" :key="i" class="flex flex-col items-center md:items-start p-4">
              <UIcon :name="stat.icon" class="size-6 mb-3 text-blue-600" />
              <span class="text-sm font-medium text-slate-500 mb-1">{{ stat.label }}</span>
              <span class="text-lg font-bold text-slate-900">{{ stat.val }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas -->
      <section id="services" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl mb-6">Expertise Across All Legal Domains</h2>
            <p class="text-lg text-slate-600">Our firm combines deep legal knowledge with practical experience to deliver exceptional outcomes in complex litigation and consultancy.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(item, i) in [
              { title: 'Corporate Law', desc: 'Comprehensive legal frameworks for businesses, from incorporation to regulatory compliance.', icon: 'i-lucide-briefcase' },
              { title: 'Civil Litigation', desc: 'Expert representation in civil disputes, ensuring your rights are protected throughout the legal process.', icon: 'i-lucide-scale' },
              { title: 'Consultancy', desc: 'Strategic advice tailored to navigate the complexities of local and international law.', icon: 'i-lucide-message-square' },
              { title: 'Advocacy', desc: 'Aggressive and professional representation in high-stakes courtroom environments.', icon: 'i-lucide-gavel' },
              { title: 'Real Estate', desc: 'Managing property transactions and resolving real estate conflicts with precision.', icon: 'i-lucide-home' },
              { title: 'Family Law', desc: 'Compassionate guidance for personal legal matters requiring sensitivity and expertise.', icon: 'i-lucide-heart' }
            ]" :key="i" class="p-8 rounded-2xl border border-slate-100 bg-slate-50 hover:bg-white hover:shadow-xl transition-all duration-300 group">
              <div class="size-12 rounded-xl bg-blue-100 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="item.icon" class="size-6 text-blue-700" />
              </div>
              <h3 class="text-xl font-bold mb-4 text-slate-900">{{ item.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ item.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Trust -->
      <section class="py-24 bg-(--brand) text-white overflow-hidden relative">
        <div class="absolute inset-0 opacity-10 pointer-events-none">
          <div class="absolute top-0 left-0 w-full h-full bg-[radial-gradient(circle_at_center,_var(--tw-gradient-stops))] from-white/20 to-transparent"></div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:flex gap-20 items-center">
            <div class="lg:w-1/2 mb-12 lg:mb-0">
              <h2 class="text-4xl font-bold mb-8 leading-tight">Committed to Securing Your <br><span class="text-blue-400">Legal Interests</span></h2>
              <p class="text-blue-100 text-lg mb-10">Our clients choose Akram Sheikh Law Associates for our unwavering dedication, prestigious reputation, and proven track record in Lahore's legal landscape.</p>
              
              <ul class="space-y-6">
                <li v-for="(point, i) in [
                  'Highly rated by satisfied clients',
                  'Strategic location in Lahore center',
                  'Expert consultancy and advocacy',
                  'Focus on long-term client success'
                ]" :key="i" class="flex items-center gap-4">
                  <div class="size-6 rounded-full bg-blue-500/20 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4 text-blue-400" />
                  </div>
                  <span class="text-lg font-medium">{{ point }}</span>
                </li>
              </ul>
            </div>
            <div class="lg:w-1/2">
              <div class="bg-white/10 backdrop-blur-md p-8 rounded-3xl border border-white/10">
                <h3 class="text-2xl font-bold mb-6">In Their Words</h3>
                <div v-if="reviews.length" class="space-y-6">
                  <div class="italic text-lg text-blue-50">"{{ reviews[0].Description }}"</div>
                  <div class="flex items-center gap-3">
                    <UAvatar :src="reviews[0].ProfilePicture" :alt="reviews[0].Name" class="rounded-full" />
                    <div>
                      <div class="font-bold">{{ reviews[0].Name }}</div>
                      <div class="text-sm text-blue-300">Verified Client</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold mb-4">What Our Clients Say</h2>
              <p class="text-slate-600">Hear from individuals and organizations who have trusted Akram Sheikh Law Associates with their most critical legal matters.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-2xl">
              <div class="text-3xl font-black text-slate-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-yellow-400 mb-1">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
                </div>
                <div class="text-xs font-bold text-slate-500 uppercase tracking-widest">{{ b.review_count }} Reviews</div>
              </div>
            </div>
          </div>

          <div v-if="reviews.length" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" class="p-6 rounded-2xl border border-slate-100 bg-white shadow-sm hover:shadow-md transition-shadow">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="rounded-full" />
                <div>
                  <div class="font-bold text-sm">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-3">
                <UIcon name="i-lucide-star" v-for="i in Math.floor(review.Rating)" :key="i" class="size-3 fill-current" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-4">{{ review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Map -->
      <section id="contact" class="py-24 scroll-mt-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Form Side -->
            <div>
              <div class="mb-10">
                <h2 class="text-3xl font-bold mb-4">Request a Consultation</h2>
                <p class="text-slate-600">Please provide your details below. Our team will review your enquiry and connect you with the appropriate legal expert.</p>
              </div>

              <form @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <input type="text" v-model="form.website" class="hidden" aria-hidden="true" tabindex="-1">
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-2">Full Name</label>
                    <input type="text" v-model="form.name" required maxlength="100"
                           class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-blue-500 outline-hidden transition-all"
                           :class="{'border-red-500': errors.name}" placeholder="John Doe">
                    <p v-if="errors.name" class="mt-1 text-xs text-red-500">{{ errors.name }}</p>
                  </div>
                  <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-2">Email Address</label>
                    <input type="email" v-model="form.email" required maxlength="254"
                           class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-blue-500 outline-hidden transition-all"
                           :class="{'border-red-500': errors.email}" placeholder="john@example.com">
                    <p v-if="errors.email" class="mt-1 text-xs text-red-500">{{ errors.email }}</p>
                  </div>
                </div>

                <div>
                  <label class="block text-sm font-semibold text-slate-700 mb-2">Legal Matter Summary</label>
                  <textarea v-model="form.message" required rows="5" maxlength="2000"
                            class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-blue-500 outline-hidden transition-all"
                            :class="{'border-red-500': errors.message}" placeholder="Briefly describe your legal needs..."></textarea>
                  <p v-if="errors.message" class="mt-1 text-xs text-red-500">{{ errors.message }}</p>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-800 flex items-start gap-3" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" class="size-5 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold">Message Ready to Send</p>
                    <p class="text-sm">Your email application should have opened. Please send the draft to complete your enquiry.</p>
                  </div>
                </div>

                <UButton type="submit" block size="xl" class="bg-(--brand) text-white rounded-xl py-4 shadow-xl shadow-slate-900/10"
                         :disabled="formStatus === 'sending'" :loading="formStatus === 'sending'">
                  {{ formStatus === 'sending' ? 'Preparing...' : 'Open Email Draft' }}
                </UButton>
                <p class="text-center text-xs text-slate-500 italic">This form prepares an email draft in your local application.</p>
              </form>
            </div>

            <!-- Map Side -->
            <div>
              <div class="bg-white p-8 rounded-3xl shadow-xl shadow-slate-200/50 border border-slate-100">
                <h3 class="text-xl font-bold mb-8">Visit Our Offices</h3>
                <div class="space-y-6 mb-8">
                  <div class="flex gap-4">
                    <div class="size-10 rounded-xl bg-slate-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-slate-600" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Office Address</div>
                      <p class="text-slate-900 font-medium leading-relaxed">{{ b.address }}</p>
                    </div>
                  </div>
                  <div class="flex gap-4" v-if="phone">
                    <div class="size-10 rounded-xl bg-slate-100 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5 text-slate-600" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Direct Line</div>
                      <p class="text-slate-900 font-medium">{{ phone }}</p>
                    </div>
                  </div>
                </div>

                <!-- Map View -->
                <div class="rounded-2xl overflow-hidden aspect-video relative bg-slate-100 border">
                  <iframe v-if="mapUrl" :src="mapUrl" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
                  <div v-else class="absolute inset-0 flex flex-col items-center justify-center text-slate-400 p-8 text-center">
                    <UIcon name="i-lucide-map" class="size-12 mb-4 opacity-20" />
                    <p class="text-sm">Location visualization not available</p>
                  </div>
                </div>
                
                <div class="mt-6 flex gap-4">
                  <UButton :to="directionsUrl" target="_blank" block class="bg-slate-900 text-white rounded-xl py-3">
                    Get Directions
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-16">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion :items="[
              { label: 'How can I schedule a consultation?', content: 'You can schedule a consultation by filling out our contact form or calling us directly at ' + phone + '. We recommend calling for urgent legal matters.' },
              { label: 'Where are your offices located?', content: 'We are located at ' + b.address + '. This is in the central Mozang area of Lahore, easily accessible for local clients.' },
              { label: 'What legal matters do you handle?', content: 'Akram Sheikh Law Associates specializes in ' + (b.categories?.join(', ') || 'legal advocacy') + ', including corporate law, civil litigation, and strategic consultancy.' },
              { label: 'Is my consultation confidential?', content: 'Yes, all legal consultations and shared information are strictly confidential and protected by attorney-client privilege.' }
            ]" variant="ghost" size="xl" class="border-b border-slate-100" />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="text-2xl font-bold mb-6 tracking-tight">{{ businessName }}</div>
            <p class="text-slate-400 max-w-sm mb-8 leading-relaxed">
              A premier law firm in Lahore dedicated to providing high-level legal advocacy and expert consultancy services. We serve our clients with integrity, excellence, and a deep commitment to justice.
            </p>
            <div class="flex gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="sm" class="rounded-lg bg-white/10 hover:bg-white/20 border-0">
                <UIcon name="i-lucide-phone" />
              </UButton>
              <UButton :to="directionsUrl" target="_blank" size="sm" class="rounded-lg bg-white/10 hover:bg-white/20 border-0">
                <UIcon name="i-lucide-map-pin" />
              </UButton>
            </div>
          </div>
          
          <div>
            <div class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Quick Links</div>
            <ul class="space-y-4 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>
          
          <div>
            <div class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Legal Services</div>
            <ul class="space-y-4 text-sm text-slate-400">
              <li>Consultancy</li>
              <li>Advocacy</li>
              <li>Civil Litigation</li>
              <li>Corporate Law</li>
            </ul>
          </div>
        </div>
        
        <div class="pt-12 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6 text-sm text-slate-500">
          <div>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</div>
          <div class="flex gap-8">
            <span class="hover:text-slate-300">Privacy Policy</span>
            <span class="hover:text-slate-300">Disclaimer</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-50 pointer-events-none">
      <div class="bg-slate-900 text-white rounded-2xl shadow-2xl p-4 flex gap-4 pointer-events-auto items-center">
        <UButton :to="`tel:${phone}`" block class="bg-blue-600 hover:bg-blue-700 text-white rounded-xl py-4 grow flex gap-2 justify-center items-center font-bold">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Firm
        </UButton>
        <UButton :to="directionsUrl" target="_blank" class="bg-slate-800 text-white rounded-xl py-4 px-6 flex items-center justify-center shrink-0">
          <UIcon name="i-lucide-map-pin" class="size-5" />
        </UButton>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]"></div>
    </div>
  </div>
</template>

<style>
/* Specific Typography Treatments */
h1, h2, h3 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

/* Custom Scroll Margins */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}
</style>
