<script setup lang="ts">
// Force light mode
const colorMode = useColorMode()
colorMode.preference = 'light'

useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  link: [
    { rel: 'icon', href: '/favicon.ico' },
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap' }
  ],
  htmlAttrs: {
    lang: 'en'
  }
})

const title = 'MAD Skills | Interior Design Dubai'
const description = 'Transform your space with MAD Skills Interior Design. Complete interior & fit-out solutions in Dubai. Get a free quote today!'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogImage: '/Logo.png',
  twitterCard: 'summary_large_image'
})
</script>

<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
