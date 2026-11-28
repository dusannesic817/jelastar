<script setup>
import {
  IconTrees,
  IconTruck,
  IconFlame,
  IconFileInvoice,
  IconBuildingFactory2,
} from "@tabler/icons-vue";
import SectionHeader from "./Section/SectionHeader.vue";

const activities = [
  {
    number: "01",
    title: "Otkup drveta i prerada",
    description:
      "Pored otkupa sekundarnih sirovina, pružamo usluge mlevenja drveta i rezanja građe, prilagođene potrebama naših klijenata.",
    icon: IconTrees,
  },
  {
    number: "02",
    title: "Carina",
    description:
      "Usluge carinjenja robe i priprema kompletne uvozne i izvozne dokumentacije. Posedujemo sopstvene bankarske garancije.",
    icon: IconFileInvoice,
  },
  {
    number: "03",
    title: "Transport i biomasa",
    description:
      "Nudimo transport sečke i piljevine specijalnim abrol vozilima, kao i transport drveta i rezane građe prema zahtevima klijenta.",
    icon: IconTruck,
  },
  {
    number: "04",
    title: "Energetska rešenja",
    description:
      "Oprema i tehnologije za efikasno korišćenje biomase i savremenu proizvodnju toplotne energije.",
    icon: IconFlame,
  },
];
</script>

<template>
  <section id="delatnosti" class="container">
    <!-- Header -->
    <SectionHeader
      eyebrow="Naše delatnosti"
      title="Od drveta"
      highlighted-title="do savremenih rešenja"
      description="Naše poslovanje obuhvata više povezanih delatnosti, od drvne industrije i biomase do logistike, carinskih usluga i energetskih rešenja."
    />

    <!-- Activities -->
    <div class="mt-20 grid border-y border-dark/15 md:grid-cols-4">
      <article
        v-for="(activity, index) in activities"
        :key="activity.number"
        class="group relative px-1 py-6 sm:px-6 sm:py-6 md:px-8 md:py-6 lg:px-6"
        :class="[
          index !== 0
            ? 'border-t border-dark/15 md:border-l md:border-t-0'
            : '',
        ]"
      >
        <!-- Number + Icon -->
        <div class="flex items-start justify-between">
          <span
            class="text-xs font-medium tracking-[0.2em]"
            :class="
              index === 3
                ? 'text-yellow'
                : 'text-green-second'
            "
          >
            {{ activity.number }}
          </span>

          <div
            class="flex h-11 w-11 items-center justify-center rounded-full border transition duration-300"
            :class="
              index === 3
                ? 'border-yellow/20 bg-yellow/10 text-yellow group-hover:border-yellow/40 group-hover:bg-yellow group-hover:text-white'
                : 'border-green-muted/20 bg-green-muted/10 text-green-muted group-hover:border-green/30 group-hover:bg-green group-hover:text-white'
            "
          >
            <component
              :is="activity.icon"
              :size="21"
              :stroke-width="1.4"
            />
          </div>
        </div>

        <!-- Content -->
        <div class="mt-5">
          <h3
            class="text-2xl font-medium tracking-[-0.025em] text-dark"
          >
            {{ activity.title }}
          </h3>

          <p
            class="mt-5 max-w-sm text-sm leading-6 text-dark/55 sm:text-base"
          >
            {{ activity.description }}
          </p>
        </div>

        <!-- Accent -->
        <div
          class="mt-5 h-px w-10 transition-all duration-500"
          :class="
            index === 3
              ? 'bg-yellow/30 group-hover:w-20 group-hover:bg-yellow'
              : 'bg-green/30 group-hover:w-20 group-hover:bg-green'
          "
        ></div>
      </article>
    </div>

    <!-- Pellet engineering -->
    <div
      class="mt-10 flex flex-col gap-6 pt-8 sm:flex-row sm:items-center sm:justify-between"
    >
      <div class="flex items-start gap-4">
        <!-- Icon -->
        <div
          class="mt-0.5 flex h-10 w-10 shrink-0 items-center justify-center border border-green-muted/20 bg-green-muted/10 text-green-second"
        >
          <IconBuildingFactory2
            :size="21"
            :stroke-width="1.4"
          />
        </div>

        <!-- Content -->
        <div class="max-w-2xl">
          <p
            class="text-[10px] font-medium uppercase tracking-[0.25em] text-green-second"
          >
            Inženjering proizvodnje peleta
          </p>

          <p
            class="mt-3 text-base leading-7 text-dark/65"
          >
            Planirate proizvodnju peleta? Pružamo podršku u kompletnom
            procesu — od projektovanja pogona i isporuke opreme do
            montaže i obuke zaposlenih.
          </p>
        </div>
      </div>

      <!-- Desktop label -->
      <span
        class="hidden shrink-0 text-xs font-medium uppercase tracking-[0.15em] text-green-second lg:block"
      >
        Kompletno rešenje
      </span>
    </div>
  </section>
</template>