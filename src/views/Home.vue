<script setup>
import Navbar from '../components/layout/Navbar.vue'
import Hero from '../components/sections/Hero.vue'
import About from '../components/sections/About.vue'
import Services from '../components/sections/Services.vue'
import Partners from '../components/sections/Partners.vue'
import Testimonials from '../components/sections/Testimonials.vue'
import Location from '../components/sections/Location.vue'
import Contact from '../components/sections/Contact.vue'
import Footer from '../components/layout/Footer.vue'
import FloatingWhatsapp from '../components/ui/FloatingWhatsapp.vue'
</script>

<template>
  <div class="min-h-screen">
    <Navbar />
    <Hero />
    <About />
    <Services />
    <Partners />
    <Testimonials />
    <Location />
    <Contact />
    <Footer />
    <FloatingWhatsapp />
  </div>
</template>