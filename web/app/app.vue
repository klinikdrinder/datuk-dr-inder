<script setup lang="ts">
// Every page gets a canonical address and a share image; pages that set their own override these.
const route = useRoute()
const site = useRuntimeConfig().public.siteUrl.replace(/\/$/, '')
useHead({ link: [{ rel: 'canonical', href: () => site + (route.path === '/' ? '/' : route.path.replace(/\/$/, '')) + (Number(route.query.page) > 1 ? `?page=${Number(route.query.page)}` : '') }] })
useSeoMeta({ ogSiteName: 'Datuk Dr Inder', ogImage: `${site}/images/datuk-dr-inder-hero.webp`, twitterCard: 'summary_large_image' })
</script>

<template>
  <NuxtLayout>
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </NuxtLayout>
</template>
