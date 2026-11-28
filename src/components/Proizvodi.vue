<script setup>
import { IconArrowRight } from "@tabler/icons-vue";
import SectionHeader from "./Section/SectionHeader.vue";
const products = [
  {
    number: "01",
    title: "Rezana građa",
    description:
      "Kvalitetna rezana građa za različite potrebe gradnje i prerade.",
    image: `${import.meta.env.BASE_URL}images/gradja.jpg`,
  },
  {
    number: "02",
    title: "Sečka",
    description:
      "Biomasa od različitih vrsta drveta namenjena za energetsko korišćenje.",
    image: `${import.meta.env.BASE_URL}images/secka.jpg`,
  },
  {
    number: "03",
    title: "Pelet",
    description:
      "Biogorivo proizvedeno od drvne sirovine za efikasno grejanje.",
    image: `${import.meta.env.BASE_URL}images/briket.jpg`,
  },
  {
    number: "04",
    title: "Briketi",
    description:
      "Kompaktno drvno gorivo namenjeno savremenom i efikasnom grejanju.",
    image: `${import.meta.env.BASE_URL}images/pelet.jpg`,
  },
  {
    number: "05",
    title: "Ogrevno drvo",
    description:
      "Pripremljeno ogrevno drvo za pouzdano i efikasno grejanje.",
    image: `${import.meta.env.BASE_URL}images/ogrevno-drvo.jpg`,
  },
  {
    number: "06",
    title: "Drvo za potpalu",
    description:
      "Suvo i pripremljeno drvo za brzo i jednostavno potpaljivanje.",
    image: `${import.meta.env.BASE_URL}images/potpala.jpg`,
  },
];
</script>

<template>
  <section id="proizvodi" class="container">
    <!-- Header -->
    <SectionHeader
      eyebrow="Naši proizvodi"
      title="Proizvodi koji"
      highlighted-title="nastaju iz našeg procesa"
      description="Od rezane građe do biomase, nudimo proizvode koji nastaju kroz savremenu preradu drveta i dugogodišnje iskustvo."
    />

    <!-- Products -->
    <div class="mt-20 grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-3">
      <article
        v-for="product in products"
        :key="product.number"
        class="group relative aspect-[6/4.5] cursor-pointer overflow-hidden bg-green-second"
      >
        <!-- Image -->
        <img
          :src="product.image"
          :alt="product.title"
          loading="lazy"
          decoding="async"
          class="absolute inset-0 h-full w-full object-cover transition duration-700 ease-out group-hover:scale-105"
        />

        <!-- Overlay -->
        <div
          class="absolute inset-0 bg-linear-to-t from-green-deep/95 via-green-deep/30 to-transparent"
        ></div>

        <!-- Content -->
        <div class="absolute inset-x-0 bottom-0 p-6 sm:p-7">
          <div class="flex items-end justify-between gap-5">
            <!-- Product info -->
            <div>
              <h3
                class="mt-2 text-2xl font-medium tracking-tight text-bone"
              >
                {{ product.title }}
              </h3>

              <p
                class="mt-2 max-w-xs text-sm leading-5 text-bone/60"
              >
                {{ product.description }}
              </p>
            </div>

            <!-- CTA -->
            <span
              class="mb-0.5 flex shrink-0 items-center gap-2 text-xs font-medium uppercase tracking-[0.12em] text-bone/70 transition duration-300 group-hover:text-bone"
            >
              Saznaj više

              <IconArrowRight
                :size="16"
                :stroke-width="1.5"
                class="transition duration-300 group-hover:translate-x-1"
              />
            </span>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>