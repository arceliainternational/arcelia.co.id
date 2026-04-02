<script setup lang='ts'>
import { useHead } from '@vueuse/head'
import app from '~/constants'

useHead({
  title: app.name,
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1.0' },
    { name: 'author', content: app.author },
    { name: 'title', content: app.name },
    { name: 'description', content: app.description },
    { name: 'keywords', content: app.keywords },
    { name: 'theme-color', content: app.color.primary },
    { property: 'og:site_name', content: app.name },
    { property: 'og:url', content: app.url },
    { property: 'og:type', content: 'WebSite' },
    { property: 'og:title', content: app.name },
    { property: 'og:description', content: app.description },
    { property: 'og:image', content: app.url + app.images.ogl.path },
    { property: 'og:image:width', content: app.images.ogl.width },
    { property: 'og:image:height', content: app.images.ogl.height },
    { property: 'fb:app_id', content: app.fb.id },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:site', content: app.twitter.site },
    { name: 'twitter:creator', content: app.twitter.creator },
    { name: 'msapplication-TileColor', content: app.color.background },
  ],
  link: [
    { rel: 'canonical', href: app.url },
    { rel: 'apple-touch-icon', href: '/apple-touch-icon.png', sizes: '180x180' },
    { rel: 'icon', type: 'image/svg+xml', href: '/favicon.svg' },
    { rel: 'icon', type: 'image/png', sizes: '192x192', href: '/pwa-192x192.png' },
    { rel: 'icon', type: 'image/png', sizes: '32x32', href: '/favicon-32x32.png' },
    { rel: 'icon', type: 'image/png', sizes: '16x16', href: '/favicon-16x16.png' },
    { rel: 'mask-icon', href: '/safari-pinned-tab.svg', color: app.color.primary },
  ],
})

// console.log(app)
</script>

<template>
  <meta data-element='head' />
</template>
