<script setup>
import Navbar from '@/components/navbar.vue'
import Hero from '@/components/hero.vue'
import Footer from '@/components/footer.vue'
import Maps from '@/components/maps.vue'
</script>

<template>
  <main>
    <Navbar />
    <Hero
      heading="Let's reach out!"
      subtitle="Contact us via our social media to connect." />
    <Maps />
    <Footer />
  </main>
</template>