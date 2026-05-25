<script setup lang="ts">
import allProjects from '~/data/projects.json'

const whatsappLink = 'https://wa.me/971545477877?text=Hi, I need a quote for interior design'

const project = allProjects.find(p => p.slug === 'arabian-ranches-villa-renovation')!
const relatedProjects = allProjects.filter(p => p.slug !== 'arabian-ranches-villa-renovation')

// Lightbox state
const lightboxOpen = ref(false)
const lightboxIndex = ref(0)

const openLightbox = (index: number) => {
  lightboxIndex.value = index
  lightboxOpen.value = true
}

const closeLightbox = () => {
  lightboxOpen.value = false
}

const prevImage = () => {
  lightboxIndex.value = (lightboxIndex.value - 1 + project.images.length) % project.images.length
}

const nextImage = () => {
  lightboxIndex.value = (lightboxIndex.value + 1) % project.images.length
}

// Keyboard navigation for lightbox
onMounted(() => {
  window.addEventListener('keydown', handleKey)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKey)
})
const handleKey = (e: KeyboardEvent) => {
  if (!lightboxOpen.value) return
  if (e.key === 'ArrowRight') nextImage()
  if (e.key === 'ArrowLeft') prevImage()
  if (e.key === 'Escape') closeLightbox()
}

useHead({
  title: `${project.name} — MAD Skills`,
  meta: [
    { name: 'description', content: `${project.tagline} Interior design and fit-out by MAD Skills.` }
  ]
})
</script>

<template>
  <div class="min-h-screen bg-zinc-900 text-zinc-100 font-sans">
    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-zinc-900/80 backdrop-blur-md border-b border-zinc-800/50">
      <div class="px-4 sm:px-6 lg:px-12 h-16 md:h-20 flex items-center justify-between max-w-[1400px] mx-auto">
        <NuxtLink to="/" class="flex items-center gap-3 group">
          <UIcon name="i-lucide-arrow-left" class="w-5 h-5 text-zinc-400 group-hover:text-amber-400 transition-colors" />
          <img src="/Logo.png" alt="MAD Skills" class="h-10 md:h-12 w-auto brightness-200" />
          <span class="font-bold text-lg md:text-xl tracking-tight text-zinc-100">MAD Skills</span>
        </NuxtLink>
        <a :href="whatsappLink" target="_blank"
          class="flex items-center gap-2 px-5 py-2.5 bg-amber-500 text-zinc-950 text-sm font-bold rounded-full hover:bg-amber-400 transition-all shadow-lg shadow-amber-500/20">
          <UIcon name="i-simple-icons-whatsapp" class="w-4 h-4" />
          Get Quote
        </a>
      </div>
    </header>

    <!-- Hero Image -->
    <section class="relative pt-20 md:pt-20 h-[60vh] md:h-[75vh] overflow-hidden">
      <img
        :src="project.images[0]"
        :alt="project.name"
        class="absolute inset-0 w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-gradient-to-t from-zinc-900 via-zinc-900/40 to-transparent" />
      <div class="absolute bottom-0 left-0 right-0 px-4 sm:px-6 lg:px-12 pb-12 md:pb-16 max-w-[1400px] mx-auto">
        <span class="inline-flex items-center gap-2 px-3 py-1.5 text-xs font-bold bg-amber-500/20 border border-amber-500/40 text-amber-400 rounded-full mb-4 backdrop-blur-sm uppercase tracking-widest">
          <UIcon :name="project.categoryIcon" class="w-3.5 h-3.5" />
          {{ project.category }}
        </span>
        <h1 class="text-4xl sm:text-5xl md:text-6xl font-bold text-white leading-tight tracking-tight mb-4">
          Arabian Ranches<br />
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-amber-400 to-amber-600">Villa Renovation</span>
        </h1>
        <p class="text-zinc-300 text-base md:text-lg max-w-xl font-light">{{ project.tagline }}</p>
      </div>
    </section>

    <!-- Project Details -->
    <section class="py-16 md:py-24 bg-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="grid lg:grid-cols-3 gap-12 lg:gap-16">
          <!-- Description -->
          <div class="lg:col-span-2 space-y-8">
            <div>
              <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase mb-3">About the Project</h2>
              <h3 class="text-2xl md:text-3xl font-bold text-zinc-100 mb-5">{{ project.headline }}</h3>
              <p v-for="(para, i) in project.description" :key="i" class="text-zinc-400 leading-relaxed font-light text-base md:text-lg mb-4">{{ para }}</p>
            </div>

            <!-- Featured image strip -->
            <div class="columns-2 gap-3">
              <div
                v-for="(img, i) in project.images.slice(1, 5)"
                :key="i"
                class="group relative break-inside-avoid mb-3 rounded-xl overflow-hidden cursor-pointer border border-zinc-800 hover:border-amber-500/40 transition-colors"
                @click="openLightbox(i + 1)"
              >
                <img :src="img" :alt="`${project.name} — photo ${i + 2}`" class="w-full h-auto block transition-transform duration-500 group-hover:scale-105 opacity-80 group-hover:opacity-100" />
                <div class="absolute inset-0 bg-black/20 group-hover:bg-transparent transition-colors duration-300" />
                <div class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                  <div class="w-10 h-10 rounded-full bg-black/60 backdrop-blur-sm flex items-center justify-center">
                    <UIcon name="i-lucide-expand" class="w-5 h-5 text-white" />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Sidebar -->
          <div class="space-y-6">
            <div class="bg-zinc-800/50 border border-zinc-700/50 rounded-2xl p-6 md:p-8 space-y-6">
              <h3 class="text-lg font-bold text-zinc-100 pb-4 border-b border-zinc-700">Project Details</h3>
              <div class="space-y-4">
                <div>
                  <p class="text-xs text-amber-500 font-bold uppercase tracking-widest mb-1">Category</p>
                  <p class="text-zinc-300 font-medium">{{ project.projectType }}</p>
                </div>
                <div>
                  <p class="text-xs text-amber-500 font-bold uppercase tracking-widest mb-1">Location</p>
                  <p class="text-zinc-300 font-medium">Arabian Ranches, Dubai</p>
                </div>
                <div>
                  <p class="text-xs text-amber-500 font-bold uppercase tracking-widest mb-1">Scope</p>
                  <p class="text-zinc-300 font-medium">{{ project.scope }}</p>
                </div>
                <div>
                  <p class="text-xs text-amber-500 font-bold uppercase tracking-widest mb-1">Services</p>
                  <div class="flex flex-wrap gap-2 mt-2">
                    <span v-for="tag in project.services" :key="tag"
                      class="text-xs px-3 py-1 bg-zinc-700/60 border border-zinc-600/50 text-zinc-300 rounded-full">{{ tag }}</span>
                  </div>
                </div>
              </div>
            </div>
            <div class="bg-gradient-to-br from-amber-500/10 to-amber-600/5 border border-amber-500/20 rounded-2xl p-6 md:p-8">
              <h3 class="text-lg font-bold text-zinc-100 mb-2">Inspired by This Project?</h3>
              <p class="text-zinc-400 text-sm font-light mb-6 leading-relaxed">Let's bring your vision to life. Get a free consultation with our design team.</p>
              <a :href="whatsappLink" target="_blank"
                class="flex items-center justify-center gap-2 w-full px-6 py-3.5 bg-amber-500 text-zinc-950 text-sm font-bold rounded-full hover:bg-amber-400 transition-all shadow-lg shadow-amber-500/20">
                <UIcon name="i-simple-icons-whatsapp" class="w-4 h-4" />
                Get a Free Quote
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Full Photo Gallery -->
    <section class="py-16 md:py-20 bg-zinc-950 border-t border-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="flex items-center justify-between mb-10">
          <div>
            <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase mb-3">Photo Gallery</h2>
            <h3 class="text-2xl md:text-3xl font-bold text-zinc-100">Every Detail, Captured</h3>
          </div>
          <span class="text-zinc-500 text-sm font-light">{{ project.images.length }} photos</span>
        </div>

        <!-- Masonry columns — images at natural proportions, no cropping -->
        <div class="columns-2 md:columns-3 gap-3 md:gap-4">
          <div
            v-for="(img, i) in project.images"
            :key="i"
            class="group relative break-inside-avoid mb-3 md:mb-4 rounded-xl overflow-hidden cursor-pointer border border-zinc-800/50 hover:border-amber-500/40 transition-all duration-300"
            @click="openLightbox(i)"
          >
            <img
              :src="img"
              :alt="`${project.name} — photo ${i + 1}`"
              class="w-full h-auto block transition-transform duration-700 group-hover:scale-105 opacity-85 group-hover:opacity-100"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-black/15 group-hover:bg-transparent transition-colors duration-300" />
            <div class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity duration-300">
              <div class="w-12 h-12 rounded-full bg-black/60 backdrop-blur-sm border border-white/20 flex items-center justify-center">
                <UIcon name="i-lucide-expand" class="w-6 h-6 text-white" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Related Projects -->
    <section class="py-16 md:py-20 bg-zinc-900 border-t border-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="flex items-center justify-between mb-10">
          <h2 class="text-xl md:text-2xl font-bold text-zinc-100">More Projects</h2>
          <NuxtLink to="/#projects" class="text-sm text-amber-400 hover:text-amber-300 transition-colors flex items-center gap-1 font-medium">
            View All <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
          </NuxtLink>
        </div>
        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <NuxtLink v-for="rel in relatedProjects" :key="rel.slug" :to="`/projects/${rel.slug}`"
            class="group relative aspect-video rounded-2xl overflow-hidden border border-zinc-800 hover:border-amber-500/40 transition-colors">
            <video v-if="rel.video" class="absolute inset-0 w-full h-full object-cover opacity-60 group-hover:opacity-90 transition-opacity duration-500 scale-100 group-hover:scale-105 duration-700" autoplay muted loop playsinline :src="rel.video" />
            <img v-else :src="rel.heroImage" :alt="rel.name" class="absolute inset-0 w-full h-full object-cover opacity-60 group-hover:opacity-90 transition-opacity duration-500 group-hover:scale-105 transition-transform duration-700" />
            <div class="absolute inset-0 bg-gradient-to-t from-zinc-950/90 via-transparent to-transparent" />
            <div class="absolute bottom-0 left-0 p-5">
              <span class="text-xs text-amber-400 font-bold uppercase tracking-widest mb-1 block">{{ rel.category }}</span>
              <h4 class="text-lg font-bold text-white">{{ rel.name }}</h4>
            </div>
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-zinc-950 py-8 border-t border-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto text-center">
        <p class="text-zinc-500 text-sm font-light">© {{ new Date().getFullYear() }} MAD Skills Interior Design LLC. All rights reserved.</p>
      </div>
    </footer>

    <!-- Floating WhatsApp -->
    <a :href="whatsappLink" target="_blank"
      class="fixed bottom-6 right-6 z-50 w-14 h-14 rounded-full bg-[#25D366] flex items-center justify-center shadow-lg shadow-[#25D366]/30 hover:bg-[#1fb855] hover:-translate-y-1 transition-all duration-300">
      <UIcon name="i-simple-icons-whatsapp" class="w-7 h-7 text-white" />
    </a>

    <!-- Lightbox -->
    <Teleport to="body">
      <Transition name="fade">
        <div
          v-if="lightboxOpen"
          class="fixed inset-0 z-[100] bg-black/95 backdrop-blur-md flex items-center justify-center"
          @click.self="closeLightbox"
        >
          <!-- Close -->
          <button
            class="absolute top-4 right-4 w-10 h-10 rounded-full bg-zinc-800/80 flex items-center justify-center text-zinc-300 hover:text-white hover:bg-zinc-700 transition-all z-10"
            @click="closeLightbox"
          >
            <UIcon name="i-lucide-x" class="w-5 h-5" />
          </button>

          <!-- Counter -->
          <span class="absolute top-5 left-1/2 -translate-x-1/2 text-xs text-zinc-400 font-medium tracking-widest">
            {{ lightboxIndex + 1 }} / {{ project.images.length }}
          </span>

          <!-- Prev -->
          <button
            class="absolute left-4 top-1/2 -translate-y-1/2 w-12 h-12 rounded-full bg-zinc-800/80 flex items-center justify-center text-zinc-300 hover:text-white hover:bg-zinc-700 transition-all z-10"
            @click="prevImage"
          >
            <UIcon name="i-lucide-chevron-left" class="w-6 h-6" />
          </button>

          <!-- Image -->
          <div class="max-w-5xl max-h-[85vh] w-full mx-16 flex items-center justify-center">
            <img
              :src="project.images[lightboxIndex]"
              :alt="`${project.name} — photo ${lightboxIndex + 1}`"
              class="max-w-full max-h-[85vh] object-contain rounded-xl shadow-2xl"
            />
          </div>

          <!-- Next -->
          <button
            class="absolute right-4 top-1/2 -translate-y-1/2 w-12 h-12 rounded-full bg-zinc-800/80 flex items-center justify-center text-zinc-300 hover:text-white hover:bg-zinc-700 transition-all z-10"
            @click="nextImage"
          >
            <UIcon name="i-lucide-chevron-right" class="w-6 h-6" />
          </button>

          <!-- Thumbnail strip -->
          <div class="absolute bottom-4 left-0 right-0 flex justify-center gap-2 px-4 overflow-x-auto">
            <button
              v-for="(img, i) in project.images"
              :key="i"
              class="shrink-0 w-12 h-12 rounded-lg overflow-hidden border-2 transition-all duration-200"
              :class="i === lightboxIndex ? 'border-amber-400 opacity-100' : 'border-transparent opacity-50 hover:opacity-80'"
              @click="lightboxIndex = i"
            >
              <img :src="img" :alt="`thumb ${i}`" class="w-full h-full object-cover" />
            </button>
          </div>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
