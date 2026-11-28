<script setup>
import Navbar from "../components/Navbar.vue";
import Hero from "../components/Hero.vue";
import Delatnosti from "../components/Delatnosti.vue";
import Proizvodi from "../components/Proizvodi.vue";
import SectionHeader from "../components/Section/SectionHeader.vue";
</script>

<template>
  <Navbar />

  <main>
    <Hero />
    <Delatnosti />
    <Proizvodi />

    <div class="container">
<SectionHeader
      eyebrow="HEIZOMAT / ENERGETSKA REŠENJA"
      title="Efikasna energija"
      highlighted-title="iz biomase"
      description="[Naziv firme] je već godinama generalni zastupnik firme Heizomat Nemačka koja proizvodi proizvode specijalne namene."
    />
    </div>
    
  </main>

</template>
