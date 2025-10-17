<template>
  <div>
    <BackgroundSlideshow :images="slides" :interval="10000" :transitionMs="1200">
      <h1 style="font-size:clamp(28px, 6vw, 72px); font-weight:800; margin:0 0 16px;">
        Park Avenue Zagreb
      </h1>
      <RouterLink to="/projects" style="font-weight:700; text-decoration:underline;">
        View Project
      </RouterLink>
    </BackgroundSlideshow>

    <AboutTeaser />

    <NewsSectionCNC :feature="feature" />
  </div>
</template>

<script setup>
import BackgroundSlideshow from '../components/BackgroundSlideshow.vue'
import AboutTeaser from '../components/AboutTeaser.vue'
import NewsSectionCNC from '../components/NewsSectionCNC.vue'

/* Slike – sve radimo u <script>, ne u template */
const slides = [
  new URL('../assets/hero1.jpg', import.meta.url).href,
  new URL('../assets/hero2.jpg', import.meta.url).href,
  new URL('../assets/hero3.jpg', import.meta.url).href
]

const feature = {
  title: 'Installation of next-gen 5-axis gantry centers now available in Adria region',
  href: '/news/gantry-5axis',
  image: new URL('../assets/cnc-hero.jpg', import.meta.url).href
}
</script>

<style scoped>

</style>
