<script setup>
import { ref } from "vue";
import { IconArrowRight, IconMenu2, IconX, IconPhone } from "@tabler/icons-vue";

const isOpen = ref(false);

const closeMenu = () => {
  isOpen.value = false;
};
</script>

<template>
  <header class="absolute inset-x-0 top-0 z-50">
    <!-- Navbar -->
    <nav class="mx-auto flex h-24 max-w-7xl items-center justify-between px-6 ">
      <!-- Logo -->
      <RouterLink
        to="/"
        class="relative z-[80] flex items-center"
        @click="closeMenu"
      >
       <!-- <img
          src="/images/logo.png"
          alt="Star Jela DOO"
          class="h-20 w-auto sm:h-26"
        /> -->
        <p class="text-white text-lg">[Logo firme]</p>
      </RouterLink>

      <!-- Desktop navigation -->
      <div
        class="absolute left-1/2 hidden -translate-x-1/2 items-center gap-9 lg:flex"
      >
        <a
          href="#pocetna"
          class="group relative py-2 text-md text-white/75 transition duration-300 hover:text-white"
        >
          Početna

          <span
            class="absolute bottom-0 left-0 h-px w-0 bg-green transition-all duration-300 group-hover:w-full"
          ></span>
        </a>

        <a
          href="#o-nama"
          class="group relative py-2 text-md text-white/75 transition duration-300 hover:text-white"
        >
          O nama

          <span
            class="absolute bottom-0 left-0 h-px w-0 bg-green transition-all duration-300 group-hover:w-full"
          ></span>
        </a>

        <a
          href="#proizvodi"
          class="group relative py-2 text-md text-white/75 transition duration-300 hover:text-white"
        >
          Proizvodi

          <span
            class="absolute bottom-0 left-0 h-px w-0 bg-green transition-all duration-300 group-hover:w-full"
          ></span>
        </a>

        <a
          href="#galerija"
          class="group relative py-2 text-md text-white/75 transition duration-300 hover:text-white"
        >
          Galerija

          <span
            class="absolute bottom-0 left-0 h-px w-0 bg-green transition-all duration-300 group-hover:w-full"
          ></span>
        </a>
      </div>

      <!-- Desktop contact -->
      <a
        href="#kontakt"
        class="group relative z-[80] hidden items-center gap-2 rounded-full border border-green/40 bg-green/90 px-6 py-3 text-sm font-medium text-white backdrop-blur-md transition duration-300 hover:border-green hover:bg-green lg:flex"
      >
        Kontakt

        <IconPhone
          :size="17"
          :stroke-width="1.5"
          class="transition duration-300 group-hover:translate-x-0.5"
        />
      </a>

      <!-- Mobile menu button -->
      <button
        type="button"
        :aria-label="isOpen ? 'Zatvori meni' : 'Otvori meni'"
        :aria-expanded="isOpen"
        class="relative z-[80] flex h-11 w-11 items-center justify-center rounded-full border border-white/20 bg-white/10 text-white backdrop-blur-md transition duration-300 hover:border-yellow/40 hover:bg-white/15 lg:hidden"
        @click="isOpen = !isOpen"
      >
        <IconX v-if="isOpen" :size="22" :stroke-width="1.6" />

        <IconMenu2 v-else :size="22" :stroke-width="1.6" />
      </button>
    </nav>

    <!-- Mobile overlay -->
    <Transition
      enter-active-class="transition-opacity duration-300 ease-out"
      enter-from-class="opacity-0"
      enter-to-class="opacity-100"
      leave-active-class="transition-opacity duration-200 ease-in"
      leave-from-class="opacity-100"
      leave-to-class="opacity-0"
    >
      <div
        v-if="isOpen"
        class="fixed inset-0 z-[60] bg-green-deep/60 backdrop-blur-[2px] lg:hidden"
        @click="closeMenu"
      ></div>
    </Transition>

    <!-- Mobile sidebar -->
    <Transition
      enter-active-class="transition-transform duration-300 ease-out"
      enter-from-class="translate-x-full"
      enter-to-class="translate-x-0"
      leave-active-class="transition-transform duration-250 ease-in"
      leave-from-class="translate-x-0"
      leave-to-class="translate-x-full"
    >
      <aside
        v-if="isOpen"
        class="fixed right-0 top-0 z-[70] flex h-full w-[82%] max-w-[340px] flex-col overflow-hidden bg-green-deep px-6 pb-7 pt-28 shadow-2xl lg:hidden"
      >
        <!-- Decorative glow -->
        <div
          class="pointer-events-none absolute -right-24 -top-20 h-64 w-64 rounded-full bg-green opacity-20 blur-2xl"
        ></div>

        <!-- Navigation -->
        <div class="relative flex flex-col">
          <p
            class="mb-3 text-[9px] font-medium uppercase tracking-[0.25em] text-white/30"
          >
            Navigacija
          </p>

          <!-- Početna -->
          <a
            href="#pocetna"
            class="group flex items-center justify-between border-b border-white/10 py-4 text-xl font-medium tracking-tight text-bone transition duration-300 hover:text-white"
            @click="closeMenu"
          >
            <span>Početna</span>

            <IconArrowRight
              :size="18"
              :stroke-width="1.4"
              class="text-white/25 transition duration-300 group-hover:translate-x-1 group-hover:text-yellow"
            />
          </a>

          <!-- O nama -->
          <a
            href="#o-nama"
            class="group flex items-center justify-between border-b border-white/10 py-4 text-xl font-medium tracking-tight text-bone transition duration-300 hover:text-white"
            @click="closeMenu"
          >
            <span>O nama</span>

            <IconArrowRight
              :size="18"
              :stroke-width="1.4"
              class="text-white/25 transition duration-300 group-hover:translate-x-1 group-hover:text-yellow"
            />
          </a>

          <!-- Proizvodi -->
          <a
            href="#proizvodi"
            class="group flex items-center justify-between border-b border-white/10 py-4 text-xl font-medium tracking-tight text-bone transition duration-300 hover:text-white"
            @click="closeMenu"
          >
            <span>Proizvodi</span>

            <IconArrowRight
              :size="18"
              :stroke-width="1.4"
              class="text-white/25 transition duration-300 group-hover:translate-x-1 group-hover:text-yellow"
            />
          </a>

          <!-- Galerija -->
          <a
            href="#galerija"
            class="group flex items-center justify-between border-b border-white/10 py-4 text-xl font-medium tracking-tight text-bone transition duration-300 hover:text-white"
            @click="closeMenu"
          >
            <span>Galerija</span>

            <IconArrowRight
              :size="18"
              :stroke-width="1.4"
              class="text-white/25 transition duration-300 group-hover:translate-x-1 group-hover:text-yellow"
            />
          </a>
        </div>

        <!-- Bottom -->
        <div class="relative mt-auto">
          <!-- Contact -->
          <a
            href="#kontakt"
            class="group flex items-center justify-between rounded-full bg-green px-5 py-3 text-white transition duration-300 hover:bg-green/90"
            @click="closeMenu"
          >
            <span class="text-base font-medium"> Kontaktirajte nas </span>

            <span
              class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-white/15"
            >
              <IconPhone :size="17" :stroke-width="1.6" />
            </span>
          </a>

          <!-- Footer info -->
          <div class="mt-5 flex items-center justify-between">
            <p class="text-[9px] uppercase tracking-[0.2em] text-white/25">
              STAR JELA DOO
            </p>

            <p class="text-[9px] uppercase tracking-[0.2em] text-white/25">
              Prijepolje
            </p>
          </div>
        </div>
      </aside>
    </Transition>
  </header>
</template>
