<script setup lang="ts">
const services = [
  { icon: 'i-lucide-home', title: 'Interior Design' },
  { icon: 'i-lucide-paint-bucket', title: 'Paint Works' },
  { icon: 'i-lucide-layers', title: 'Gypsum' },
  { icon: 'i-lucide-zap', title: 'Electrical' },
  { icon: 'i-lucide-droplets', title: 'Plumbing' },
  { icon: 'i-lucide-grid-3x3', title: 'Tiles' },
  { icon: 'i-lucide-trees', title: 'Woodwork' },
  { icon: 'i-lucide-square', title: 'Glass' },
]

const projects = [
  'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=400&q=80',
  'https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=400&q=80',
  'https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=400&q=80',
  'https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?w=400&q=80',
]

const whatsappLink = 'https://wa.me/971502177130?text=Hi, I need a quote for interior design'
const phoneNumber = '+971502177130'
</script>

<template>
  <div class="min-h-screen bg-white">
    <!-- Sticky Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white border-b border-gray-100">
      <div class="px-4 h-14 flex items-center justify-between max-w-lg mx-auto">
        <div class="flex items-center gap-2">
          <img src="/Logo.png" alt="MAD Skills" class="h-9 w-auto" />
          <span class="font-bold text-base">MAD Skills</span>
        </div>
        <a
          :href="whatsappLink"
          target="_blank"
          class="flex items-center gap-1.5 px-3 py-2 bg-[#25D366] text-white text-sm font-medium rounded-lg active:scale-95 transition-transform"
        >
          <UIcon name="i-simple-icons-whatsapp" class="w-4 h-4" />
          <span>Quote</span>
        </a>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="pt-14 bg-white">
      <div class="px-4 py-8 max-w-lg mx-auto text-center">
        <!-- Badge -->
        <span class="inline-block px-3 py-1.5 text-xs font-semibold bg-red-50 text-[#ED1C24] rounded-full mb-4 fade-in">
          Dubai Interior Experts
        </span>

        <!-- Headline -->
        <h1 class="text-2xl font-bold text-gray-900 leading-tight mb-3 fade-in delay-1">
          Transform Your Space
          <span class="block gradient-text">With MAD Skills</span>
        </h1>

        <!-- Subtext -->
        <p class="text-gray-500 text-sm mb-6 fade-in delay-2">
          Complete interior & fit-out in Dubai
        </p>

        <!-- Primary CTA -->
        <a
          :href="whatsappLink"
          target="_blank"
          class="flex items-center justify-center gap-2 w-full py-4 bg-[#25D366] text-white text-base font-semibold rounded-xl mb-3 active:scale-[0.98] transition-transform fade-in delay-3"
        >
          <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5" />
          Get Free Quote on WhatsApp
        </a>

        <!-- Secondary CTA -->
        <a
          :href="`tel:${phoneNumber}`"
          class="flex items-center justify-center gap-2 w-full py-4 bg-gray-100 text-gray-700 text-base font-semibold rounded-xl active:bg-gray-200 transition-colors fade-in delay-3"
        >
          <UIcon name="i-lucide-phone" class="w-5 h-5" />
          Call +971 50 217 7130
        </a>

        <!-- Trust badges -->
        <div class="flex items-center justify-center gap-4 mt-6 text-xs text-gray-500">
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
            <span>500+ Done</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section class="py-8 bg-gray-50">
      <div class="px-4 max-w-lg mx-auto">
        <h2 class="text-lg font-bold text-center text-gray-900 mb-5">Our Services</h2>
        <div class="grid grid-cols-4 gap-2">
          <div
            v-for="service in services"
            :key="service.title"
            class="bg-white rounded-xl p-3 text-center tap-highlight"
          >
            <div class="w-10 h-10 mx-auto mb-2 rounded-lg bg-red-50 flex items-center justify-center">
              <UIcon :name="service.icon" class="w-5 h-5 text-[#ED1C24]" />
            </div>
            <p class="text-xs font-medium text-gray-700 leading-tight">{{ service.title }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section class="py-8 bg-white">
      <div class="px-4 max-w-lg mx-auto">
        <h2 class="text-lg font-bold text-center text-gray-900 mb-1">Our Work</h2>
        <p class="text-xs text-gray-500 text-center mb-5">Recent projects in Dubai</p>

        <div class="grid grid-cols-2 gap-2">
          <div
            v-for="(img, i) in projects"
            :key="i"
            class="aspect-square rounded-xl overflow-hidden"
          >
            <img
              :src="img"
              :alt="`Project ${i + 1}`"
              class="w-full h-full object-cover"
              loading="lazy"
            />
          </div>
        </div>

        <a
          href="https://instagram.com/skills.decor"
          target="_blank"
          class="flex items-center justify-center gap-2 w-full py-3 mt-4 border border-gray-200 text-gray-700 text-sm font-medium rounded-xl active:bg-gray-50 transition-colors"
        >
          <UIcon name="i-simple-icons-instagram" class="w-4 h-4" />
          More on Instagram
        </a>
      </div>
    </section>

    <!-- Why Us -->
    <section class="py-8 bg-gray-50">
      <div class="px-4 max-w-lg mx-auto">
        <h2 class="text-lg font-bold text-center text-gray-900 mb-5">Why MAD Skills?</h2>
        <div class="space-y-3">
          <div class="flex items-center gap-4 bg-white rounded-xl p-4">
            <div class="w-12 h-12 shrink-0 rounded-full bg-red-50 flex items-center justify-center">
              <UIcon name="i-lucide-award" class="w-6 h-6 text-[#ED1C24]" />
            </div>
            <div>
              <h3 class="font-semibold text-gray-900 text-sm">Quality Work</h3>
              <p class="text-xs text-gray-500">Premium materials & craftsmanship</p>
            </div>
          </div>
          <div class="flex items-center gap-4 bg-white rounded-xl p-4">
            <div class="w-12 h-12 shrink-0 rounded-full bg-red-50 flex items-center justify-center">
              <UIcon name="i-lucide-clock" class="w-6 h-6 text-[#ED1C24]" />
            </div>
            <div>
              <h3 class="font-semibold text-gray-900 text-sm">On-Time Delivery</h3>
              <p class="text-xs text-gray-500">We respect your schedule</p>
            </div>
          </div>
          <div class="flex items-center gap-4 bg-white rounded-xl p-4">
            <div class="w-12 h-12 shrink-0 rounded-full bg-red-50 flex items-center justify-center">
              <UIcon name="i-lucide-wallet" class="w-6 h-6 text-[#ED1C24]" />
            </div>
            <div>
              <h3 class="font-semibold text-gray-900 text-sm">Fair Pricing</h3>
              <p class="text-xs text-gray-500">No hidden costs</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Banner -->
    <section class="py-8 bg-[#ED1C24]">
      <div class="px-4 max-w-lg mx-auto text-center">
        <h2 class="text-xl font-bold text-white mb-2">Ready to Start?</h2>
        <p class="text-red-100 text-sm mb-5">Get your free consultation now</p>
        <a
          :href="whatsappLink"
          target="_blank"
          class="flex items-center justify-center gap-2 w-full py-4 bg-white text-[#ED1C24] text-base font-semibold rounded-xl mb-3 active:scale-[0.98] transition-transform"
        >
          <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5" />
          WhatsApp Us Now
        </a>
        <a
          :href="`tel:${phoneNumber}`"
          class="flex items-center justify-center gap-2 w-full py-4 bg-transparent border-2 border-white text-white text-base font-semibold rounded-xl active:bg-white/10 transition-colors"
        >
          <UIcon name="i-lucide-phone" class="w-5 h-5" />
          Call Us
        </a>
      </div>
    </section>

    <!-- Contact -->
    <section class="py-8 bg-white">
      <div class="px-4 max-w-lg mx-auto">
        <div class="space-y-2">
          <a
            :href="`tel:${phoneNumber}`"
            class="flex items-center gap-3 p-4 rounded-xl bg-gray-50 active:bg-gray-100 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5 text-[#ED1C24]" />
            <span class="font-medium text-sm">+971 50 217 7130</span>
          </a>
          <a
            href="mailto:info@madskills.ae"
            class="flex items-center gap-3 p-4 rounded-xl bg-gray-50 active:bg-gray-100 transition-colors"
          >
            <UIcon name="i-lucide-mail" class="w-5 h-5 text-[#ED1C24]" />
            <span class="font-medium text-sm">info@madskills.ae</span>
          </a>
          <a
            href="https://maps.google.com/?q=Barsha+Heights+Dubai"
            target="_blank"
            class="flex items-center gap-3 p-4 rounded-xl bg-gray-50 active:bg-gray-100 transition-colors"
          >
            <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-[#ED1C24]" />
            <span class="font-medium text-sm">Barsha Heights, Dubai</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="py-6 bg-gray-900 safe-bottom">
      <div class="px-4 max-w-lg mx-auto text-center">
        <div class="flex items-center justify-center gap-2 mb-3">
          <img src="/Logo.png" alt="MAD Skills" class="h-7 w-auto" />
          <span class="font-bold text-white text-sm">MAD Skills</span>
        </div>
        <p class="text-gray-500 text-xs mb-4">Interior Design LLC - Dubai</p>
        <div class="flex justify-center gap-6 mb-4">
          <a
            href="https://www.facebook.com/people/MAD-Skills-Interior-Design-LLC/61561138264876/"
            target="_blank"
            class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-800 active:bg-gray-700"
          >
            <UIcon name="i-simple-icons-facebook" class="w-5 h-5 text-gray-400" />
          </a>
          <a
            href="https://instagram.com/skills.decor"
            target="_blank"
            class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-800 active:bg-gray-700"
          >
            <UIcon name="i-simple-icons-instagram" class="w-5 h-5 text-gray-400" />
          </a>
          <a
            :href="whatsappLink"
            target="_blank"
            class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-800 active:bg-gray-700"
          >
            <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5 text-gray-400" />
          </a>
        </div>
        <p class="text-gray-600 text-xs">&copy; {{ new Date().getFullYear() }} MAD Skills</p>
      </div>
    </footer>

    <!-- Floating WhatsApp -->
    <a
      :href="whatsappLink"
      target="_blank"
      class="whatsapp-btn fixed bottom-5 right-4 z-50 w-14 h-14 rounded-full bg-[#25D366] flex items-center justify-center shadow-lg active:scale-95 transition-transform"
      aria-label="WhatsApp"
    >
      <UIcon name="i-simple-icons-whatsapp" class="w-7 h-7 text-white" />
    </a>
  </div>
</template>
