<template>
  <Header />
  <RouterView />
  <Footer
    phone1="+385 1 2030 700"
    phone2="+385 1 2030 715"
    email="info@veda.hr"
  />
</template>

<script setup>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
</script>

<style scoped>

</style>
