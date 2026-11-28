<script setup>
import {
  IconArrowDown,
  IconArrowUpRight,
  IconLeaf,
  IconTrees,
} from "@tabler/icons-vue";
</script>

<template>
  <section
    id="pocetna"
    class="relative min-h-screen overflow-hidden bg-green-deep"
  >
    <!-- Background -->
    <div class="absolute inset-0">
      <img
        src="/images/hero2.png"
        alt="Šuma"
        fetchpriority="high"
        class="h-full w-full object-cover object-[80%_center] md:object-center"
      />
    </div>

    <!-- Overlays -->
<!-- Cinematic overlays -->
<div class="absolute inset-0 bg-black/20"></div>

<div
  class="absolute inset-0 bg-linear-to-r from-black/85 via-black/45 to-transparent"
></div>

<div
  class="absolute inset-0 bg-linear-to-t from-black/75 via-black/15 to-transparent"
></div>
    <!-- Hero content -->
    <div
      class="relative z-10 mx-auto flex min-h-screen max-w-7xl items-center px-6 pb-16 pt-28"
    >
      <div class="w-full max-w-3xl">
        <!-- Small label -->
        <div class="mb-7 flex items-center gap-4">
          <span class="h-px w-12 bg-yellow"></span>

          <span
            class="text-xs font-medium uppercase tracking-[0.32em] text-bone/75"
          >
            STAR JELA DOO
          </span>
        </div>

        <!-- Heading -->
        <h1
          class="max-w-3xl uppercase text-5xl font-medium leading-[0.94] tracking-[-0.045em] text-bone sm:text-6xl md:text-7xl "
        >
          Iskustvo koje
          <span class="block text-white/50"> raste iz prirode. </span>
        </h1>

        <!-- Description -->
        <p class="mt-8 max-w-xl text-base leading-7 text-white/65 sm:text-lg">
          Više od tri decenije posvećeni smo otkupu, preradi i transportu
          drveta, uz razvoj savremenih rešenja u oblasti biomase.
        </p>

        <!-- CTA -->
        <div class="mt-9 flex flex-col gap-3 sm:flex-row">
          <a
            href="#proizvodi"
            class="group inline-flex items-center justify-center gap-3 rounded-full bg-green px-8 py-3 text-sm font-medium text-white transition duration-300 hover:bg-green/90"
          >
            Pogledajte proizvode

            <span
              class="flex h-6 w-6 items-center justify-center rounded-full bg-white/15 text-white transition duration-300 group-hover:translate-x-0.5"
            >
              <IconArrowUpRight :size="14" :stroke-width="1.8" />
            </span>
          </a>

          <a
            href="#o-nama"
            class="inline-flex items-center justify-center rounded-full border border-white/20 bg-white/5 px-8 py-3 text-sm font-medium text-white backdrop-blur-sm transition duration-300 hover:border-white/30 hover:bg-white/10"
          >
            Naša priča
          </a>
        </div>

        <!-- Hero information -->
        <div
          class="mt-14 flex max-w-3xl flex-col border-y border-white/15 py-5 sm:flex-row sm:items-stretch"
        >
          <!-- 1992 -->
          <div class="flex items-center gap-4 py-4 sm:flex-1 sm:py-0 sm:pr-8">
            <IconTrees
              :size="22"
              :stroke-width="1.4"
              class="shrink-0 text-green"
            />

            <div>
              <p class="text-lg font-medium leading-none text-white">1992.</p>

              <p class="mt-1.5 text-xs text-white/45">Godina osnivanja</p>
            </div>
          </div>

          <!-- Separator -->
          <div class="hidden w-px bg-white/15 sm:block"></div>

          <!-- Biomasa -->
          <div class="flex items-center gap-4 py-4 sm:flex-1 sm:px-8 sm:py-0">
            <IconLeaf
              :size="22"
              :stroke-width="1.4"
              class="shrink-0 text-yellow"
            />

            <div>
              <p class="text-lg font-medium leading-none text-white">Biomasa</p>

              <p class="mt-1.5 text-xs text-white/45">Savremena prerada</p>
            </div>
          </div>

          <!-- Separator -->
          <div class="hidden w-px bg-white/15 sm:block"></div>

          <!-- Tržište -->
          <div class="py-4 sm:flex-1 sm:py-0 sm:pl-8">
            <p
              class="text-[9px] font-medium uppercase tracking-[0.22em] text-white/35"
            >
              Tržište
            </p>

            <p class="mt-2 text-sm text-white/75">Srbija · Crna Gora · BiH</p>

            <p class="mt-0.5 text-sm text-white/75">Albanija · Kosovo</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <a
      href="#proizvodi"
      class="absolute bottom-8 right-6 z-10 hidden items-center gap-3 text-[10px] uppercase tracking-[0.25em] text-white/40 transition hover:text-yellow lg:flex"
    >
      <span>Otkrijte više</span>

      <span
        class="flex h-9 w-9 items-center justify-center rounded-full border border-white/15 transition duration-300 hover:border-yellow/40"
      >
        <IconArrowDown :size="15" :stroke-width="1.4" />
      </span>
    </a>
  </section>
</template>
