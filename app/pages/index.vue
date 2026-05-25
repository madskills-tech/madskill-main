<script setup lang="ts">
import featuredProjects from '~/data/projects.json'

const services = [
  { icon: 'i-lucide-home', title: 'Interior Design', desc: 'Full-service interior architecture & spatial planning' },
  { icon: 'i-lucide-paint-bucket', title: 'Paint Works', desc: 'Premium wall finishes and decorative painting' },
  { icon: 'i-lucide-layers', title: 'Gypsum', desc: 'Custom ceilings and architectural details' },
  { icon: 'i-lucide-zap', title: 'Electrical', desc: 'Advanced lighting design and smart home' },
  { icon: 'i-lucide-droplets', title: 'Plumbing', desc: 'High-end sanitary installations' },
  { icon: 'i-lucide-grid-3x3', title: 'Tiles & Stone', desc: 'Luxury marble, ceramic, and natural stone' },
  { icon: 'i-lucide-trees', title: 'Woodwork', desc: 'Bespoke joinery, doors, and custom cabinetry' },
  { icon: 'i-lucide-square', title: 'Glass & Metal', desc: 'Architectural glass partitions and metalwork' },
]

const specializations = [
  { icon: 'i-lucide-bath', title: 'Moroccan Baths', image: 'https://images.unsplash.com/photo-1600566752355-35792bedcfea?w=800&q=80' },
  { icon: 'i-lucide-scissors', title: 'Luxury Salons', image: 'https://images.unsplash.com/photo-1560066984-138dadb4c035?w=800&q=80' },
  { icon: 'i-lucide-stethoscope', title: 'Medical Clinics', image: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?w=800&q=80' },
  { icon: 'i-lucide-utensils', title: 'Fine Dining', image: 'https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=800&q=80' },
]

const galleryImages = [
  'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=800&q=80',
  'https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=800&q=80',
  'https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=800&q=80',
  'https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?w=800&q=80',
  'https://images.unsplash.com/photo-1600210492493-0946911123ea?w=800&q=80',
  'https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?w=800&q=80',
]

const whatsappLink = 'https://wa.me/971545477877?text=Hi, I need a quote for interior design'
const phoneNumber = '+971545477877'

const scrollTo = (id: string) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="min-h-screen bg-zinc-900 text-zinc-100 font-sans selection:bg-amber-500/30">
    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-zinc-900/80 backdrop-blur-md border-b border-zinc-800/50 transition-all duration-300">
      <div class="px-4 sm:px-6 lg:px-12 h-16 md:h-20 flex items-center justify-between max-w-[1400px] mx-auto">
        <div class="flex items-center gap-3">
          <!-- You can adjust your logo styling here -->
          <img src="/Logo.png" alt="MAD Skills" class="h-10 md:h-12 w-auto brightness-200" />
          <span class="font-bold text-lg md:text-xl tracking-tight text-zinc-100">MAD Skills</span>
        </div>

        <!-- Desktop nav -->
        <nav class="hidden md:flex items-center gap-8">
          <button @click="scrollTo('services')" class="text-sm font-medium text-zinc-400 hover:text-amber-400 transition-colors tracking-wide">Services</button>
          <button @click="scrollTo('projects')" class="text-sm font-medium text-zinc-400 hover:text-amber-400 transition-colors tracking-wide">Projects</button>
          <button @click="scrollTo('about')" class="text-sm font-medium text-zinc-400 hover:text-amber-400 transition-colors tracking-wide">About</button>
          <button @click="scrollTo('contact')" class="text-sm font-medium text-zinc-400 hover:text-amber-400 transition-colors tracking-wide">Contact</button>
        </nav>

        <a
          :href="whatsappLink"
          target="_blank"
          class="flex items-center gap-2 px-5 py-2.5 md:px-6 md:py-3 bg-amber-500 text-zinc-950 text-sm font-bold rounded-full active:scale-95 hover:bg-amber-400 transition-all shadow-lg shadow-amber-500/20"
        >
          <UIcon name="i-simple-icons-whatsapp" class="w-4 h-4 md:w-5 md:h-5" />
          <span>Get Quote</span>
        </a>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative pt-24 md:pt-32 pb-16 md:pb-24 lg:pb-32 overflow-hidden">
      <!-- Glow effect -->
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-amber-500/10 blur-[120px] rounded-full pointer-events-none"></div>
      
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto relative z-10 text-center flex flex-col items-center">
        <span class="inline-flex items-center gap-2 px-4 py-2 text-xs md:text-sm font-medium bg-zinc-800/50 border border-zinc-700/50 text-amber-400 rounded-full mb-6 md:mb-8 backdrop-blur-sm shadow-xl shadow-black/20 fade-in">
          <span class="relative flex h-2 w-2">
            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-amber-400 opacity-75"></span>
            <span class="relative inline-flex rounded-full h-2 w-2 bg-amber-500"></span>
          </span>
          Premier Interior Experts in Dubai
        </span>

        <h1 class="max-w-4xl text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-bold text-zinc-100 leading-[1.1] mb-6 md:mb-8 fade-in delay-1 tracking-tight">
          Elevating Spaces.<br class="hidden sm:block" />
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-amber-400 to-amber-600">Defining Luxury.</span>
        </h1>

        <p class="max-w-2xl text-zinc-400 text-base md:text-lg lg:text-xl mb-10 md:mb-12 fade-in delay-2 font-light">
          Bespoke interior design and premium fit-out solutions tailored for refined tastes across the UAE.
        </p>

        <!-- CTAs -->
        <div class="flex flex-col sm:flex-row gap-4 justify-center w-full max-w-md sm:max-w-none fade-in delay-3">
          <a
            :href="whatsappLink"
            target="_blank"
            class="flex items-center justify-center gap-2 w-full sm:w-auto px-8 py-4 bg-amber-500 text-zinc-950 text-base font-bold rounded-full hover:bg-amber-400 hover:-translate-y-1 active:scale-[0.98] transition-all shadow-xl shadow-amber-500/20"
          >
            <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5" />
            Consult on WhatsApp
          </a>
          <a
            :href="`tel:${phoneNumber}`"
            class="flex items-center justify-center gap-2 w-full sm:w-auto px-8 py-4 bg-zinc-800/80 border border-zinc-700/50 text-zinc-100 text-base font-medium rounded-full hover:bg-zinc-800 hover:border-zinc-600 active:scale-[0.98] transition-all backdrop-blur-sm"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5 text-amber-500" />
            +971 54 547 7877
          </a>
        </div>

        <!-- Trust badges -->
        <div class="flex flex-wrap items-center justify-center gap-6 md:gap-10 mt-12 md:mt-16 text-sm text-zinc-400 pt-8 border-t border-zinc-800/50 w-full max-w-3xl fade-in delay-3">
          <div class="flex items-center gap-2">
            <div class="flex items-center justify-center w-8 h-8 rounded-full bg-zinc-800">
              <UIcon name="i-lucide-shield-check" class="w-4 h-4 text-amber-400" />
            </div>
            <span class="font-medium">Licensed Experts</span>
          </div>
          <div class="flex items-center gap-2">
            <div class="flex items-center justify-center w-8 h-8 rounded-full bg-zinc-800">
              <UIcon name="i-lucide-award" class="w-4 h-4 text-amber-400" />
            </div>
            <span class="font-medium">10+ Years</span>
          </div>
          <div class="flex items-center gap-2">
            <div class="flex items-center justify-center w-8 h-8 rounded-full bg-zinc-800">
              <UIcon name="i-lucide-briefcase" class="w-4 h-4 text-amber-400" />
            </div>
            <span class="font-medium">500+ Projects</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Video Projects -->
    <section class="py-16 md:py-24 bg-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-10 md:mb-14 gap-4">
          <div>
            <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase mb-3">Featured Projects</h2>
            <h3 class="text-2xl md:text-3xl lg:text-4xl font-bold text-zinc-100 tracking-tight">Signature Spaces We've Built</h3>
          </div>
          <p class="text-zinc-500 text-sm font-light max-w-xs">Click any project to explore the full story behind the space.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8">
          <NuxtLink
            v-for="project in featuredProjects"
            :key="project.slug"
            :to="`/projects/${project.slug}`"
            class="group relative flex flex-col rounded-2xl overflow-hidden border border-zinc-800 hover:border-amber-500/40 bg-zinc-950 transition-all duration-300 hover:-translate-y-1 shadow-xl shadow-black/20"
          >
            <div class="relative aspect-video overflow-hidden">
              <video
                v-if="project.video"
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105 opacity-80 group-hover:opacity-100"
                autoplay muted loop playsinline
                :src="project.video"
              />
              <img
                v-else
                :src="project.heroImage"
                :alt="project.name"
                class="w-full h-full object-contain bg-zinc-900 transition-transform duration-700 group-hover:scale-105 opacity-90 group-hover:opacity-100"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-zinc-950/80 via-transparent to-transparent" />
              <span class="absolute top-4 left-4 inline-flex items-center gap-1.5 px-3 py-1 text-xs font-bold bg-zinc-950/60 border border-zinc-700/60 text-amber-400 rounded-full backdrop-blur-sm uppercase tracking-widest">
                <UIcon :name="project.categoryIcon" class="w-3 h-3" />
                {{ project.category }}
              </span>
            </div>
            <div class="p-6 flex flex-col flex-1">
              <h4 class="text-xl font-bold text-zinc-100 mb-2 group-hover:text-amber-400 transition-colors">{{ project.name }}</h4>
              <p class="text-zinc-500 text-sm font-light leading-relaxed flex-1">{{ project.cardDescription }}</p>
              <div class="flex items-center gap-2 mt-5 text-amber-400 text-sm font-semibold">
                <span>View Project</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4 transition-transform duration-300 group-hover:translate-x-1" />
              </div>
            </div>
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="py-16 md:py-24 bg-zinc-950 relative border-y border-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="text-center mb-12 md:mb-16">
          <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase mb-3">Our Expertise</h2>
          <h3 class="text-3xl md:text-4xl lg:text-5xl font-bold text-zinc-100 tracking-tight">Comprehensive Solutions</h3>
        </div>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6">
          <div
            v-for="service in services"
            :key="service.title"
            class="group bg-zinc-900 border border-zinc-800/50 rounded-2xl p-6 md:p-8 hover:bg-zinc-800/80 hover:border-amber-500/30 transition-all duration-300 hover:-translate-y-1 shadow-lg shadow-black/20"
          >
            <div class="w-12 h-12 md:w-14 md:h-14 mb-5 md:mb-6 rounded-xl bg-zinc-800 flex items-center justify-center group-hover:bg-amber-500/10 transition-colors">
              <UIcon :name="service.icon" class="w-6 h-6 md:w-7 md:h-7 text-amber-500" />
            </div>
            <h4 class="text-lg md:text-xl font-semibold text-zinc-100 mb-2">{{ service.title }}</h4>
            <p class="text-sm text-zinc-400 leading-relaxed font-light">{{ service.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Specializations -->
    <section class="py-16 md:py-24 bg-zinc-900 relative">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 md:mb-16 gap-6">
          <div>
            <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase mb-3">Specialized Domains</h2>
            <h3 class="text-3xl md:text-4xl lg:text-5xl font-bold text-zinc-100 tracking-tight">Tailored Environment Design</h3>
          </div>
          <p class="text-zinc-400 max-w-md font-light text-sm md:text-base">
            We assemble expert teams dedicated to the unique aesthetic and functional requirements of specialized commercial and residential spaces.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6">
          <div
            v-for="spec in specializations"
            :key="spec.title"
            class="group relative aspect-[4/5] rounded-2xl overflow-hidden cursor-pointer"
          >
            <div class="absolute inset-0 bg-zinc-800 animate-pulse"></div>
            <img
              :src="spec.image"
              :alt="spec.title"
              class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-zinc-950/90 via-zinc-900/40 to-transparent transition-opacity duration-300"></div>
            
            <div class="absolute inset-0 p-6 md:p-8 flex flex-col justify-end">
              <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                <div class="w-10 h-10 md:w-12 md:h-12 rounded-full bg-amber-500/20 backdrop-blur-md border border-amber-500/30 flex items-center justify-center mb-4">
                  <UIcon :name="spec.icon" class="w-5 h-5 text-amber-400" />
                </div>
                <h4 class="text-xl md:text-2xl font-bold text-white mb-2">{{ spec.title }}</h4>
                <div class="w-8 h-1 bg-amber-500 rounded-full scale-0 origin-left group-hover:scale-100 transition-transform duration-300 delay-100"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects Gallery -->
    <section id="projects" class="py-16 md:py-24 bg-zinc-950 border-y border-zinc-900">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
         <div class="text-center mb-12 md:mb-16">
          <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase mb-3">Portfolio</h2>
          <h3 class="text-3xl md:text-4xl lg:text-5xl font-bold text-zinc-100 tracking-tight">Recent Masterpieces</h3>
        </div>

        <div class="grid grid-cols-2 lg:grid-cols-3 gap-3 md:gap-6">
          <div
            v-for="(img, i) in galleryImages"
            :key="i"
            class="group aspect-square rounded-2xl overflow-hidden relative"
          >
            <div class="absolute inset-0 bg-zinc-800 animate-pulse"></div>
            <img
              :src="img"
              :alt="`Project highlight ${i + 1}`"
              class="absolute inset-0 w-full h-full object-cover transition-all duration-700 group-hover:scale-105 opacity-80 group-hover:opacity-100"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-black/20 group-hover:bg-transparent transition-colors duration-300"></div>
          </div>
        </div>

        <div class="text-center mt-10 md:mt-16">
          <a
            href="https://www.instagram.com/madskillsdecor/"
            target="_blank"
            class="inline-flex items-center justify-center gap-3 px-8 py-4 bg-zinc-900 border border-zinc-800 text-zinc-300 text-sm font-bold rounded-full hover:bg-zinc-800 hover:text-amber-400 active:scale-95 transition-all shadow-xl shadow-black/20"
          >
            <UIcon name="i-simple-icons-instagram" class="w-5 h-5" />
            View Full Gallery on Instagram
          </a>
        </div>

      </div>
    </section>

    <!-- Why Choose Us -->
    <section id="about" class="py-16 md:py-24 bg-zinc-900">
        <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="grid lg:grid-cols-2 gap-12 lg:gap-20 items-center">
            <div>
              <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase mb-3">Our Standards</h2>
              <h3 class="text-3xl md:text-5xl font-bold text-zinc-100 tracking-tight mb-6">Why Partner With MAD Skills?</h3>
              <p class="text-zinc-400 font-light text-base md:text-lg mb-8 leading-relaxed">
                  We don't just build spaces; we craft experiences. Our dedication to superior materials, precise timelines, and transparent processes ensures that your vision is realized flawlessly.
              </p>
              
              <ul class="space-y-6">
                  <li class="flex items-start gap-4">
                      <div class="mt-1 w-10 h-10 rounded-full bg-zinc-800 flex items-center justify-center shrink-0">
                          <UIcon name="i-lucide-award" class="w-5 h-5 text-amber-400" />
                      </div>
                      <div>
                          <h4 class="text-lg font-bold text-zinc-100 mb-1">Uncompromising Quality</h4>
                          <p class="text-zinc-400 text-sm font-light">Sourcing only premium materials paired with artisanal craftsmanship.</p>
                      </div>
                  </li>
                  <li class="flex items-start gap-4">
                      <div class="mt-1 w-10 h-10 rounded-full bg-zinc-800 flex items-center justify-center shrink-0">
                          <UIcon name="i-lucide-clock" class="w-5 h-5 text-amber-400" />
                      </div>
                      <div>
                          <h4 class="text-lg font-bold text-zinc-100 mb-1">Punctual Execution</h4>
                          <p class="text-zinc-400 text-sm font-light">Rigorous project management guarantees on-time delivery.</p>
                      </div>
                  </li>
                  <li class="flex items-start gap-4">
                      <div class="mt-1 w-10 h-10 rounded-full bg-zinc-800 flex items-center justify-center shrink-0">
                          <UIcon name="i-lucide-shield" class="w-5 h-5 text-amber-400" />
                      </div>
                      <div>
                          <h4 class="text-lg font-bold text-zinc-100 mb-1">Transparent Pricing</h4>
                          <p class="text-zinc-400 text-sm font-light">Honest, detailed quotes with absolutely no hidden costs.</p>
                      </div>
                  </li>
              </ul>
            </div>
            
            <div class="relative">
                <div class="absolute inset-0 bg-amber-500/20 blur-[100px] rounded-full"></div>
                <div class="relative bg-zinc-800/50 p-2 md:p-4 rounded-3xl border border-zinc-700/50 backdrop-blur-sm">
                    <img src="https://images.unsplash.com/photo-1600210491369-e753d80a41f3?w=800&q=80" alt="Interior Design" class="rounded-2xl w-full h-[500px] object-cover" />
                </div>
            </div>
        </div>
        </div>
    </section>

    <!-- Consultation CTA -->
    <section class="py-20 md:py-32 bg-amber-500 relative overflow-hidden">
      <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1629909615184-74f495363b67?w=1600&q=80')] bg-cover bg-center opacity-10 mix-blend-overlay"></div>
      
      <div class="px-4 sm:px-6 lg:px-12 max-w-4xl mx-auto text-center relative z-10">
        <h2 class="text-3xl md:text-5xl lg:text-6xl font-bold text-zinc-950 mb-6 tracking-tight">Ready to Transform Your Space?</h2>
        <p class="text-zinc-900 font-medium text-lg md:text-xl mb-10 opacity-80">Book your complimentary design consultation with our experts today.</p>
        
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <a
            :href="whatsappLink"
            target="_blank"
            class="flex items-center justify-center gap-2 w-full sm:w-auto px-8 py-4 bg-zinc-950 text-white text-base font-bold rounded-full hover:bg-zinc-800 active:scale-[0.98] transition-all shadow-xl"
          >
            <UIcon name="i-simple-icons-whatsapp" class="w-5 h-5" />
            Connect via WhatsApp
          </a>
          <a
            :href="`tel:${phoneNumber}`"
            class="flex items-center justify-center gap-2 w-full sm:w-auto px-8 py-4 bg-transparent border-2 border-zinc-950 text-zinc-950 text-base font-bold rounded-full hover:bg-zinc-950/10 active:bg-zinc-950/20 transition-all"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            Call Directly
          </a>
        </div>
      </div>
    </section>

    <!-- Contact & Footer combined -->
    <footer id="contact" class="bg-zinc-950 pt-16 md:pt-24 pb-8 border-t border-zinc-900 safe-bottom">
      <div class="px-4 sm:px-6 lg:px-12 max-w-[1400px] mx-auto">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 lg:gap-8 mb-16">
            <!-- Brand -->
            <div class="col-span-1 lg:col-span-2">
                <div class="flex items-center gap-3 mb-6">
                    <img src="/Logo.png" alt="MAD Skills" class="h-10 md:h-12 w-auto brightness-200" />
                    <span class="font-bold text-xl text-zinc-100">MAD Skills</span>
                </div>
                <p class="text-zinc-400 font-light max-w-sm mb-8 leading-relaxed">
                    Elevating the standard of interior design and fit-out solutions in Dubai. Quality, precision, and architectural elegance.
                </p>
                <div class="flex items-center gap-4">
                    <a href="https://www.facebook.com/people/MAD-Skills-Interior-Design-LLC/61561138264876/" target="_blank" class="w-10 h-10 rounded-full bg-zinc-900 border border-zinc-800 flex items-center justify-center text-zinc-400 hover:text-amber-400 hover:border-amber-400/50 transition-all">
                        <UIcon name="i-simple-icons-facebook" class="w-4 h-4" />
                    </a>
                    <a href="https://www.instagram.com/madskillsdecor/" target="_blank" class="w-10 h-10 rounded-full bg-zinc-900 border border-zinc-800 flex items-center justify-center text-zinc-400 hover:text-amber-400 hover:border-amber-400/50 transition-all">
                        <UIcon name="i-simple-icons-instagram" class="w-4 h-4" />
                    </a>
                    <a :href="whatsappLink" target="_blank" class="w-10 h-10 rounded-full bg-zinc-900 border border-zinc-800 flex items-center justify-center text-zinc-400 hover:text-amber-400 hover:border-amber-400/50 transition-all">
                        <UIcon name="i-simple-icons-whatsapp" class="w-4 h-4" />
                    </a>
                </div>
            </div>

            <!-- Contacts Info -->
            <div>
                <h4 class="text-zinc-100 font-bold mb-6">Contact Details</h4>
                <ul class="space-y-4">
                    <li>
                        <a :href="`tel:${phoneNumber}`" class="group flex items-center gap-3 text-zinc-400 hover:text-amber-400 transition-colors">
                            <span class="w-8 h-8 rounded-full bg-zinc-900 flex items-center justify-center group-hover:bg-amber-500/10">
                                <UIcon name="i-lucide-phone" class="w-4 h-4 text-amber-500" />
                            </span>
                            <span class="font-light">+971 54 547 7877</span>
                        </a>
                    </li>
                    <li>
                        <a href="mailto:info@madskills.ae" class="group flex items-center gap-3 text-zinc-400 hover:text-amber-400 transition-colors">
                            <span class="w-8 h-8 rounded-full bg-zinc-900 flex items-center justify-center group-hover:bg-amber-500/10">
                                <UIcon name="i-lucide-mail" class="w-4 h-4 text-amber-500" />
                            </span>
                            <span class="font-light">info@madskills.ae</span>
                        </a>
                    </li>
                    <li>
                        <a href="https://maps.google.com/?q=Barsha+Heights+Dubai" target="_blank" class="group flex items-center gap-3 text-zinc-400 hover:text-amber-400 transition-colors">
                            <span class="w-8 h-8 rounded-full bg-zinc-900 flex items-center justify-center group-hover:bg-amber-500/10">
                                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-amber-500" />
                            </span>
                            <span class="font-light">Barsha Heights, Dubai</span>
                        </a>
                    </li>
                </ul>
            </div>

            <!-- Quick Links -->
            <div>
                <h4 class="text-zinc-100 font-bold mb-6">Explore</h4>
                <ul class="space-y-3">
                    <li><button @click="scrollTo('services')" class="text-zinc-400 font-light hover:text-amber-400 transition-colors">Our Services</button></li>
                    <li><button @click="scrollTo('projects')" class="text-zinc-400 font-light hover:text-amber-400 transition-colors">Recent Projects</button></li>
                    <li><button @click="scrollTo('about')" class="text-zinc-400 font-light hover:text-amber-400 transition-colors">Why Choose Us</button></li>
                </ul>
            </div>
        </div>

        <div class="pt-8 border-t border-zinc-900 text-center flex flex-col md:flex-row items-center justify-between gap-4">
            <p class="text-zinc-500 text-sm font-light">&copy; {{ new Date().getFullYear() }} MAD Skills Interior Design LLC. All rights reserved.</p>
            <p class="text-zinc-600 text-sm font-light">Excellence in every detail.</p>
        </div>
      </div>
    </footer>

    <!-- Floating WhatsApp -->
    <a
      :href="whatsappLink"
      target="_blank"
      class="whatsapp-btn fixed bottom-6 right-6 z-50 w-14 h-14 rounded-full bg-[#25D366] flex items-center justify-center shadow-lg shadow-[#25D366]/30 active:scale-95 hover:bg-[#1fb855] hover:-translate-y-1 transition-all duration-300"
      aria-label="WhatsApp"
    >
      <UIcon name="i-simple-icons-whatsapp" class="w-7 h-7 text-white" />
    </a>
  </div>
</template>
