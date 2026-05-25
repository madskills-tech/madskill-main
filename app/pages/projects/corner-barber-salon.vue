<script setup lang="ts">
import allProjects from '~/data/projects.json'

const whatsappLink = 'https://wa.me/971545477877?text=Hi, I need a quote for interior design'

const project = allProjects.find(p => p.slug === 'corner-barber-salon')!
const relatedProjects = allProjects.filter(p => p.slug !== 'corner-barber-salon')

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

    <!-- Hero Video -->
    <section class="relative pt-20 md:pt-20 h-[60vh] md:h-[75vh] overflow-hidden">
      <video class="absolute inset-0 w-full h-full object-cover" autoplay muted loop playsinline :src="project.video" />
      <div class="absolute inset-0 bg-gradient-to-t from-zinc-900 via-zinc-900/40 to-transparent" />
      <div class="absolute bottom-0 left-0 right-0 px-4 sm:px-6 lg:px-12 pb-12 md:pb-16 max-w-[1400px] mx-auto">
        <span class="inline-flex items-center gap-2 px-3 py-1.5 text-xs font-bold bg-amber-500/20 border border-amber-500/40 text-amber-400 rounded-full mb-4 backdrop-blur-sm uppercase tracking-widest">
          <UIcon :name="project.categoryIcon" class="w-3.5 h-3.5" />
          {{ project.category }}
        </span>
        <h1 class="text-4xl sm:text-5xl md:text-6xl font-bold text-white leading-tight tracking-tight mb-4">
          {{ project.name.split(' ').slice(0, -1).join(' ') }}<br />
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-amber-400 to-amber-600">{{ project.name.split(' ').slice(-1)[0] }}</span>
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
            <div class="rounded-2xl overflow-hidden border border-zinc-800">
              <video class="w-full aspect-video object-cover" controls :src="project.video" />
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

    <!-- Related Projects -->
    <section class="py-16 md:py-20 bg-zinc-950 border-t border-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="flex items-center justify-between mb-10">
          <h2 class="text-xl md:text-2xl font-bold text-zinc-100">More Projects</h2>
          <NuxtLink to="/#projects" class="text-sm text-amber-400 hover:text-amber-300 transition-colors flex items-center gap-1 font-medium">
            View All <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
          </NuxtLink>
        </div>
        <div class="grid sm:grid-cols-2 gap-6">
          <NuxtLink v-for="rel in relatedProjects" :key="rel.slug" :to="`/projects/${rel.slug}`"
            class="group relative aspect-video rounded-2xl overflow-hidden border border-zinc-800 hover:border-amber-500/40 transition-colors">
            <video v-if="rel.video" class="absolute inset-0 w-full h-full object-cover opacity-60 group-hover:opacity-90 transition-opacity duration-500 scale-100 group-hover:scale-105 duration-700" autoplay muted loop playsinline :src="rel.video" />
            <img v-else :src="rel.heroImage" :alt="rel.name" class="absolute inset-0 w-full h-full object-contain bg-zinc-900 opacity-80 group-hover:opacity-100 transition-opacity duration-500" />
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
  </div>
</template>
