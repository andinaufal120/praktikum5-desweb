<script setup>
import Navbar from '@/components/navbar.vue'
import Hero from '@/components/hero.vue'
import overview from '@/components/overview.vue'
import Footer from '@/components/footer.vue'
import Overview from '@/components/overview.vue'
</script>

<template>
  <main>
    <Navbar />
    <Hero
      heading="Welcome to IT Society"
      subtitle="Driven by Curiosity, Connected by Technology" />
    <Overview />
    <Footer />
  </main>
</template>
