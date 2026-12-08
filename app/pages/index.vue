<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

// Metadata and SEO
const businessName = computed(() => b.value?.title || 'Dental Clinic')
const category = computed(() => b.value?.category || 'Dental Care')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const description = computed(() => `Visit ${businessName.value} in ${city.value} for professional dental services. Highly rated clinic offering hygienic and expert dental care.`)

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: description.value,
  ogTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  twitterDescription: description.value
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
    name: businessName.value,
    address: b.value?.address || '',
    telephone: b.value?.phone || '',
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    }
  })
])

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

// UI State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

function handleContactSubmit() {
  const { name, email, message } = contactForm.value
  if (!name || !email || !message) return

  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@cliftondentalcare.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</a>
        
        <div class="hidden md:flex gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand)">{{ link.name }}</a>
        </div>

        <UButton v-if="b?.phone" :to="`tel:${b.phone}`" color="blue" variant="solid" class="hidden md:flex">Call Now</UButton>
        
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="mobileMenuOpen" class="md:hidden border-t bg-white px-4 py-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="mobileMenuOpen = false" class="text-lg font-medium">{{ link.name }}</a>
      </div>
    </header>

    <main id="main">
      <section id="hero" class="py-20 sm:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h1 class="text-5xl sm:text-6xl font-extrabold text-slate-900 tracking-tight mb-6">Expert Dental Care in Clifton</h1>
          <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">Providing high-quality, hygienic, and professional dental treatments for you and your family.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton size="xl" to="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Book an Appointment</UButton>
            <UButton v-if="b?.phone" size="xl" variant="outline" :to="`tel:${b.phone}`">Call +92 336 3335387</UButton>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About Our Clinic</h2>
        <p class="text-lg text-slate-700 leading-relaxed mb-6">Clifton Dental Care is dedicated to providing top-tier dental health services in the heart of Clifton, Karachi. Our clinic is equipped with modern instruments, maintained with the highest standards of hygiene, and staffed by experienced and educated dental professionals.</p>
      </section>

      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in (b?.user_reviews || []).slice(0, 6)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
                <div>
                  <div class="font-semibold">{{ review.Name }}</div>
                  <div class="text-sm text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-slate-600 line-clamp-4">{{ review.Description || review.text_original }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
              <div>
                <h4 class="font-bold">Address</h4>
                <p class="text-slate-600">{{ b?.address || '11, Block 1 Clifton, Karachi' }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
              <div>
                <h4 class="font-bold">Phone</h4>
                <p class="text-slate-600">{{ b?.phone || '+92 336 3335387' }}</p>
              </div>
            </div>
          </div>

          <form @submit.prevent="handleContactSubmit" class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required rows="4" class="w-full p-3 border rounded-md"></textarea>
            </div>
            <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" size="lg" class="w-full">Send Message</UButton>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="text-lg font-bold mb-2">{{ businessName }}</p>
        <p class="text-slate-400 text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div v-if="b?.phone" class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b.phone}`" size="lg" class="flex-1 justify-center bg-(--brand)">Call Now</UButton>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
