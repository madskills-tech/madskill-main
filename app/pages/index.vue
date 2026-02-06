<script setup lang="ts">
const services = [
  { icon: 'i-lucide-home', title: 'Interior Design' },
  { icon: 'i-lucide-paint-bucket', title: 'Paint Works' },
  { icon: 'i-lucide-layers', title: 'Gypsum' },
  { icon: 'i-lucide-zap', title: 'Electrical' },
  { icon: 'i-lucide-droplets', title: 'Plumbing' },
  { icon: 'i-lucide-grid-3x3', title: 'Tiles' },
  { icon: 'i-lucide-trees', title: 'Woodwork' },
  { icon: 'i-lucide-square', title: 'Glass & Aluminum' },
]

const specializations = [
  { icon: 'i-lucide-bath', title: 'Moroccan Bath', image: 'https://images.unsplash.com/photo-1600566752355-35792bedcfea?w=600&q=80' },
  { icon: 'i-lucide-scissors', title: 'Salons', image: 'https://images.unsplash.com/photo-1560066984-138dadb4c035?w=600&q=80' },
  { icon: 'i-lucide-stethoscope', title: 'Medical Clinics', image: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?w=600&q=80' },
  { icon: 'i-lucide-utensils', title: 'Restaurants', image: 'https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=600&q=80' },
]

const projects = [
  'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=600&q=80',
  'https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=600&q=80',
  'https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=600&q=80',
  'https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?w=600&q=80',
  'https://images.unsplash.com/photo-1600210492493-0946911123ea?w=600&q=80',
  'https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?w=600&q=80',
]

const whatsappLink = 'https://wa.me/971502177130?text=Hi, I need a quote for interior design'
const phoneNumber = '+971502177130'

const scrollTo = (id: string) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="min-h-screen bg-white">
    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="px-4 sm:px-6 lg:px-8 h-14 md:h-16 flex items-center justify-between max-w-7xl mx-auto">
        <div class="flex items-center gap-2">
          <img src="/Logo.png" alt="MAD Skills" class="h-9 md:h-10 w-auto" />
          <span class="font-bold text-base md:text-lg">MAD Skills</span>
        </div>

        <!-- Desktop nav -->
        <nav class="hidden md:flex items-center gap-8">
          <button @click="scrollTo('services')" class="text-sm text-gray-600 hover:text-[#ED1C24] transition-colors">Services</button>
          <button @click="scrollTo('projects')" class="text-sm text-gray-600 hover:text-[#ED1C24] transition-colors">Projects</button>
          <button @click="scrollTo('about')" class="text-sm text-gray-600 hover:text-[#ED1C24] transition-colors">About</button>
          <button @click="scrollTo('contact')" class="text-sm text-gray-600 hover:text-[#ED1C24] transition-colors">Contact</button>
        </nav>

        <a
          :href="whatsappLink"
          target="_blank"
          class="flex items-center gap-1.5 px-3 py-2 md:px-4 md:py-2.5 bg-[#25D366] text-white text-sm font-medium rounded-lg active:scale-95 hover:bg-[#1fb855] transition-all"
        >
          <UIcon name="i-simple-icons-whatsapp" class="w-4 h-4" />
          <span>Get Quote</span>
        </a>
      </div>
    </header>

    <!-- Hero -->
    <section class="pt-14 md:pt-16 bg-white">
      <div class="px-4 sm:px-6 lg:px-8 py-8 md:py-16 lg:py-24 max-w-7xl mx-auto">
        <div class="max-w-3xl mx-auto text-center">
          <span class="inline-block px-3 py-1.5 text-xs font-semibold bg-red-50 text-[#ED1C24] rounded-full mb-4 fade-in">
            Dubai Interior Experts
          </span>

          <h1 class="text-2xl sm:text-3xl md:text-4xl lg:text-5xl font-bold text-gray-900 leading-tight mb-3 md:mb-5 fade-in delay-1">
            Transform Your Space
            <span class="block gradient-text">With MAD Skills</span>
          </h1>

          <p class="text-gray-500 text-sm md:text-base lg:text-lg mb-6 md:mb-8 fade-in delay-2">
            Complete interior & fit-out solutions in Dubai
          </p>

          <!-- CTAs -->
          <div class="flex flex-col sm:flex-row gap-3 justify-center max-w-md sm:max-w-none mx-auto fade-in delay-3">
            <a
              :href="whatsappLink"
              target="_blank"
              class="flex items-center justify-center gap-2 w-full sm:w-auto px-6 py-4 md:py-3.5 bg-[#25D366] text-white text-base md:text-sm font-semibold rounded-xl hover:bg-[#1fb855] active:scale-[0.98] transition-all"
            >
              <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5" />
              Get Free Quote on WhatsApp
            </a>
            <a
              :href="`tel:${phoneNumber}`"
              class="flex items-center justify-center gap-2 w-full sm:w-auto px-6 py-4 md:py-3.5 bg-gray-100 text-gray-700 text-base md:text-sm font-semibold rounded-xl hover:bg-gray-200 active:bg-gray-200 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              Call +971 50 217 7130
            </a>
          </div>

          <!-- Trust -->
          <div class="flex items-center justify-center gap-4 md:gap-6 mt-6 md:mt-8 text-xs md:text-sm text-gray-500">
            <div class="flex items-center gap-1">
              <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-[#ED1C24]" />
              <span>Free Quote</span>
            </div>
            <div class="flex items-center gap-1">
              <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-[#ED1C24]" />
              <span>10+ Years</span>
            </div>
            <div class="flex items-center gap-1">
              <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-[#ED1C24]" />
              <span>500+ Projects</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="py-8 md:py-16 bg-gray-50">
      <div class="px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <h2 class="text-lg md:text-2xl lg:text-3xl font-bold text-center text-gray-900 mb-5 md:mb-10">Our Services</h2>
        <div class="grid grid-cols-4 md:grid-cols-8 gap-2 md:gap-4">
          <div
            v-for="service in services"
            :key="service.title"
            class="bg-white rounded-xl p-3 md:p-5 text-center tap-highlight hover-lift"
          >
            <div class="w-10 h-10 md:w-14 md:h-14 mx-auto mb-2 md:mb-3 rounded-lg bg-red-50 flex items-center justify-center">
              <UIcon :name="service.icon" class="w-5 h-5 md:w-7 md:h-7 text-[#ED1C24]" />
            </div>
            <p class="text-xs md:text-sm font-medium text-gray-700 leading-tight">{{ service.title }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Specializations -->
    <section class="py-8 md:py-16 bg-white">
      <div class="px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <h2 class="text-lg md:text-2xl lg:text-3xl font-bold text-center text-gray-900 mb-1 md:mb-2">We Specialize In</h2>
        <p class="text-xs md:text-sm text-gray-500 text-center mb-5 md:mb-10">Expert teams for specialized spaces</p>

        <div class="grid grid-cols-2 lg:grid-cols-4 gap-2 md:gap-4">
          <div
            v-for="spec in specializations"
            :key="spec.title"
            class="group relative aspect-[4/3] md:aspect-[3/4] rounded-xl overflow-hidden img-zoom"
          >
            <img
              :src="spec.image"
              :alt="spec.title"
              class="absolute inset-0 w-full h-full object-cover"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-black/10 to-transparent" />
            <div class="absolute bottom-0 left-0 right-0 p-3 md:p-5">
              <div class="flex items-center gap-2">
                <div class="w-8 h-8 md:w-10 md:h-10 rounded-lg bg-[#ED1C24] flex items-center justify-center">
                  <UIcon :name="spec.icon" class="w-4 h-4 md:w-5 md:h-5 text-white" />
                </div>
                <h3 class="text-sm md:text-base font-bold text-white">{{ spec.title }}</h3>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="py-8 md:py-16 bg-gray-50">
      <div class="px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <h2 class="text-lg md:text-2xl lg:text-3xl font-bold text-center text-gray-900 mb-1 md:mb-2">Our Work</h2>
        <p class="text-xs md:text-sm text-gray-500 text-center mb-5 md:mb-10">Recent projects in Dubai</p>

        <div class="grid grid-cols-2 lg:grid-cols-3 gap-2 md:gap-4">
          <div
            v-for="(img, i) in projects"
            :key="i"
            class="aspect-square rounded-xl overflow-hidden img-zoom"
          >
            <img
              :src="img"
              :alt="`Project ${i + 1}`"
              class="w-full h-full object-cover"
              loading="lazy"
            />
          </div>
        </div>

        <div class="text-center mt-5 md:mt-8">
          <a
            href="https://instagram.com/skills.decor"
            target="_blank"
            class="inline-flex items-center justify-center gap-2 px-5 py-3 border border-gray-200 text-gray-700 text-sm font-medium rounded-xl hover:bg-gray-50 active:bg-gray-100 transition-colors"
          >
            <UIcon name="i-simple-icons-instagram" class="w-4 h-4" />
            More on Instagram
          </a>
        </div>
      </div>
    </section>

    <!-- About / Why Us -->
    <section id="about" class="py-8 md:py-16 bg-white">
      <div class="px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <h2 class="text-lg md:text-2xl lg:text-3xl font-bold text-center text-gray-900 mb-5 md:mb-10">Why MAD Skills?</h2>
        <div class="grid sm:grid-cols-3 gap-3 md:gap-6 max-w-4xl mx-auto">
          <div class="flex sm:flex-col items-center sm:text-center gap-4 bg-gray-50 sm:bg-white rounded-xl p-4 sm:p-6 sm:border sm:border-gray-100 sm:hover-lift">
            <div class="w-12 h-12 md:w-16 md:h-16 shrink-0 rounded-full bg-red-50 flex items-center justify-center">
              <UIcon name="i-lucide-award" class="w-6 h-6 md:w-7 md:h-7 text-[#ED1C24]" />
            </div>
            <div class="sm:mt-2">
              <h3 class="font-semibold text-gray-900 text-sm md:text-base">Quality Work</h3>
              <p class="text-xs md:text-sm text-gray-500">Premium materials & craftsmanship</p>
            </div>
          </div>
          <div class="flex sm:flex-col items-center sm:text-center gap-4 bg-gray-50 sm:bg-white rounded-xl p-4 sm:p-6 sm:border sm:border-gray-100 sm:hover-lift">
            <div class="w-12 h-12 md:w-16 md:h-16 shrink-0 rounded-full bg-red-50 flex items-center justify-center">
              <UIcon name="i-lucide-clock" class="w-6 h-6 md:w-7 md:h-7 text-[#ED1C24]" />
            </div>
            <div class="sm:mt-2">
              <h3 class="font-semibold text-gray-900 text-sm md:text-base">On-Time Delivery</h3>
              <p class="text-xs md:text-sm text-gray-500">We respect your schedule</p>
            </div>
          </div>
          <div class="flex sm:flex-col items-center sm:text-center gap-4 bg-gray-50 sm:bg-white rounded-xl p-4 sm:p-6 sm:border sm:border-gray-100 sm:hover-lift">
            <div class="w-12 h-12 md:w-16 md:h-16 shrink-0 rounded-full bg-red-50 flex items-center justify-center">
              <UIcon name="i-lucide-wallet" class="w-6 h-6 md:w-7 md:h-7 text-[#ED1C24]" />
            </div>
            <div class="sm:mt-2">
              <h3 class="font-semibold text-gray-900 text-sm md:text-base">Fair Pricing</h3>
              <p class="text-xs md:text-sm text-gray-500">No hidden costs</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="py-8 md:py-16 bg-[#ED1C24]">
      <div class="px-4 sm:px-6 lg:px-8 max-w-3xl mx-auto text-center">
        <h2 class="text-xl md:text-3xl lg:text-4xl font-bold text-white mb-2 md:mb-4">Ready to Start?</h2>
        <p class="text-red-100 text-sm md:text-base mb-5 md:mb-8">Get your free consultation now</p>
        <div class="flex flex-col sm:flex-row gap-3 justify-center max-w-md sm:max-w-none mx-auto">
          <a
            :href="whatsappLink"
            target="_blank"
            class="flex items-center justify-center gap-2 w-full sm:w-auto px-6 py-4 md:py-3.5 bg-white text-[#ED1C24] text-base md:text-sm font-semibold rounded-xl hover:bg-gray-100 active:scale-[0.98] transition-all"
          >
            <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5" />
            WhatsApp Us Now
          </a>
          <a
            :href="`tel:${phoneNumber}`"
            class="flex items-center justify-center gap-2 w-full sm:w-auto px-6 py-4 md:py-3.5 border-2 border-white text-white text-base md:text-sm font-semibold rounded-xl hover:bg-white/10 active:bg-white/10 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            Call Us
          </a>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="py-8 md:py-16 bg-white">
      <div class="px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <h2 class="text-lg md:text-2xl lg:text-3xl font-bold text-center text-gray-900 mb-5 md:mb-10">Contact Us</h2>
        <div class="grid sm:grid-cols-3 gap-2 md:gap-6 max-w-3xl mx-auto">
          <a
            :href="`tel:${phoneNumber}`"
            class="flex sm:flex-col items-center sm:justify-center gap-3 p-4 md:p-6 rounded-xl bg-gray-50 hover:bg-gray-100 active:bg-gray-100 transition-colors sm:text-center"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5 md:w-6 md:h-6 text-[#ED1C24]" />
            <span class="font-medium text-sm md:text-base">+971 50 217 7130</span>
          </a>
          <a
            href="mailto:info@madskills.ae"
            class="flex sm:flex-col items-center sm:justify-center gap-3 p-4 md:p-6 rounded-xl bg-gray-50 hover:bg-gray-100 active:bg-gray-100 transition-colors sm:text-center"
          >
            <UIcon name="i-lucide-mail" class="w-5 h-5 md:w-6 md:h-6 text-[#ED1C24]" />
            <span class="font-medium text-sm md:text-base">info@madskills.ae</span>
          </a>
          <a
            href="https://maps.google.com/?q=Barsha+Heights+Dubai"
            target="_blank"
            class="flex sm:flex-col items-center sm:justify-center gap-3 p-4 md:p-6 rounded-xl bg-gray-50 hover:bg-gray-100 active:bg-gray-100 transition-colors sm:text-center"
          >
            <UIcon name="i-lucide-map-pin" class="w-5 h-5 md:w-6 md:h-6 text-[#ED1C24]" />
            <span class="font-medium text-sm md:text-base">Barsha Heights, Dubai</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="py-8 md:py-12 bg-gray-900 safe-bottom">
      <div class="px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="md:flex md:items-center md:justify-between">
          <div class="flex items-center justify-center md:justify-start gap-2 mb-3 md:mb-0">
            <img src="/Logo.png" alt="MAD Skills" class="h-7 md:h-8 w-auto" />
            <div>
              <span class="font-bold text-white text-sm md:text-base">MAD Skills</span>
              <p class="text-gray-500 text-xs">Interior Design LLC - Dubai</p>
            </div>
          </div>
          <div class="flex justify-center gap-4 mb-4 md:mb-0">
            <a
              href="https://www.facebook.com/people/MAD-Skills-Interior-Design-LLC/61561138264876/"
              target="_blank"
              class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-800 hover:bg-gray-700 active:bg-gray-700 transition-colors"
            >
              <UIcon name="i-simple-icons-facebook" class="w-5 h-5 text-gray-400" />
            </a>
            <a
              href="https://instagram.com/skills.decor"
              target="_blank"
              class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-800 hover:bg-gray-700 active:bg-gray-700 transition-colors"
            >
              <UIcon name="i-simple-icons-instagram" class="w-5 h-5 text-gray-400" />
            </a>
            <a
              :href="whatsappLink"
              target="_blank"
              class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-800 hover:bg-gray-700 active:bg-gray-700 transition-colors"
            >
              <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5 text-gray-400" />
            </a>
          </div>
          <p class="text-gray-600 text-xs text-center md:text-right">&copy; {{ new Date().getFullYear() }} MAD Skills</p>
        </div>
      </div>
    </footer>

    <!-- Floating WhatsApp -->
    <a
      :href="whatsappLink"
      target="_blank"
      class="whatsapp-btn fixed bottom-5 right-4 z-50 w-14 h-14 rounded-full bg-[#25D366] flex items-center justify-center shadow-lg active:scale-95 hover:bg-[#1fb855] transition-all"
      aria-label="WhatsApp"
    >
      <UIcon name="i-simple-icons-whatsapp" class="w-7 h-7 text-white" />
    </a>
  </div>
</template>
