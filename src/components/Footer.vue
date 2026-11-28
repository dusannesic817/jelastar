<script setup>
import {
  IconMail,
  IconPhone,
  IconMapPin,
  IconArrowUpRight,
  IconBrandInstagram,
  IconBrandFacebook,
  IconBrandLinkedin,
} from "@tabler/icons-vue";
</script>

<template>
  <footer id="kontakt" class="bg-green text-bone">
    <div class="container py-16 sm:py-20">
      <!-- Main footer -->
      <div
        class="grid gap-12 border-b border-white/15 pb-12 md:grid-cols-2 lg:grid-cols-4"
      >
        <!-- Brand -->
        <div class="lg:pr-8">
          <div class="flex items-center gap-3">
            <span class="h-px w-8 bg-yellow"></span>

            <p
              class="text-[10px] font-medium uppercase tracking-[0.28em] text-yellow"
            >
              STAR JELA DOO
            </p>
          </div>

          <p class="mt-5 text-lg font-medium leading-snug text-white">
            Iskustvo u drvetu.
            <span class="text-bone/60">
              Rešenja za budućnost.
            </span>
          </p>

          <p class="mt-4 max-w-sm text-sm leading-6 text-white/50">
            Više od tri decenije iskustva u preradi drveta,
            biomasi, transportu i energetskim rešenjima.
          </p>
        </div>

        <!-- Navigation -->
        <div>
          <h3
            class="text-[10px] font-medium uppercase tracking-[0.25em] text-yellow"
          >
            Navigacija
          </h3>

          <nav class="mt-6 flex flex-col gap-3">
            <a
              href="#pocetna"
              class="group flex w-fit items-center gap-2 text-sm text-white/60 transition duration-300 hover:text-white"
            >
              <span
                class="h-px w-0 bg-yellow transition-all duration-300 group-hover:w-3"
              ></span>

              Početna
            </a>

            <a
              href="#o-nama"
              class="group flex w-fit items-center gap-2 text-sm text-white/60 transition duration-300 hover:text-white"
            >
              <span
                class="h-px w-0 bg-yellow transition-all duration-300 group-hover:w-3"
              ></span>

              O nama
            </a>

            <a
              href="#delatnosti"
              class="group flex w-fit items-center gap-2 text-sm text-white/60 transition duration-300 hover:text-white"
            >
              <span
                class="h-px w-0 bg-yellow transition-all duration-300 group-hover:w-3"
              ></span>

              Delatnosti
            </a>

            <a
              href="#proizvodi"
              class="group flex w-fit items-center gap-2 text-sm text-white/60 transition duration-300 hover:text-white"
            >
              <span
                class="h-px w-0 bg-yellow transition-all duration-300 group-hover:w-3"
              ></span>

              Proizvodi
            </a>

            <a
              href="#galerija"
              class="group flex w-fit items-center gap-2 text-sm text-white/60 transition duration-300 hover:text-white"
            >
              <span
                class="h-px w-0 bg-yellow transition-all duration-300 group-hover:w-3"
              ></span>

              Galerija
            </a>
          </nav>
        </div>

        <!-- Contact -->
        <div>
          <h3
            class="text-[10px] font-medium uppercase tracking-[0.25em] text-yellow"
          >
            Kontakt
          </h3>

          <div class="mt-6 flex flex-col gap-4">
            <!-- Phone -->
            <a
              href="tel:+38133782777"
              class="group flex items-center gap-3 text-sm text-white/60 transition duration-300 hover:text-white"
            >
              <span
                class="flex h-8 w-8 shrink-0 items-center justify-center border border-white/15 text-bone/80 transition duration-300 group-hover:border-yellow/40 group-hover:bg-yellow group-hover:text-green"
              >
                <IconPhone :size="16" :stroke-width="1.4" />
              </span>

              +381 33 782 777
            </a>

            <!-- Email -->
            <a
              href="mailto:info@jelastar.rs"
              class="group flex items-center gap-3 text-sm text-white/60 transition duration-300 hover:text-white"
            >
              <span
                class="flex h-8 w-8 shrink-0 items-center justify-center border border-white/15 text-bone/80 transition duration-300 group-hover:border-yellow/40 group-hover:bg-yellow group-hover:text-green"
              >
                <IconMail :size="16" :stroke-width="1.4" />
              </span>

              info@jelastar.rs
            </a>
          </div>

          <!-- Social networks -->
          <div class="mt-7">
            <p
              class="text-[9px] font-medium uppercase tracking-[0.22em] text-white/35"
            >
              Pratite nas
            </p>

            <div class="mt-4 flex items-center gap-2">
              <!-- Instagram -->
              <a
                href="#"
                aria-label="Instagram"
                class="group flex h-9 w-9 items-center justify-center border border-white/15 text-bone/75 transition duration-300 hover:border-yellow/40 hover:bg-yellow hover:text-green"
              >
                <IconBrandInstagram
                  :size="17"
                  :stroke-width="1.4"
                />
              </a>

              <!-- Facebook -->
              <a
                href="#"
                aria-label="Facebook"
                class="group flex h-9 w-9 items-center justify-center border border-white/15 text-bone/75 transition duration-300 hover:border-yellow/40 hover:bg-yellow hover:text-green"
              >
                <IconBrandFacebook
                  :size="17"
                  :stroke-width="1.4"
                />
              </a>

              <!-- LinkedIn -->
              <a
                href="#"
                aria-label="LinkedIn"
                class="group flex h-9 w-9 items-center justify-center border border-white/15 text-bone/75 transition duration-300 hover:border-yellow/40 hover:bg-yellow hover:text-green"
              >
                <IconBrandLinkedin
                  :size="17"
                  :stroke-width="1.4"
                />
              </a>
            </div>
          </div>
        </div>

        <!-- Address -->
        <div>
          <h3
            class="text-[10px] font-medium uppercase tracking-[0.25em] text-yellow"
          >
            Adresa
          </h3>

          <div class="mt-6 flex items-start gap-3">
            <span
              class="flex h-8 w-8 shrink-0 items-center justify-center border border-white/15 text-bone/80"
            >
              <IconMapPin :size="16" :stroke-width="1.4" />
            </span>

            <p class="text-sm leading-6 text-white/60">
              Bjelopoljski put bb
              <br />
              31300 Prijepolje
              <br />
              Srbija
            </p>
          </div>

          <!-- Location -->
          <a
            href="#"
            class="group mt-5 inline-flex items-center gap-2 text-xs font-medium uppercase tracking-[0.12em] text-white/50 transition duration-300 hover:text-yellow"
          >
            Pogledajte lokaciju

            <IconArrowUpRight
              :size="14"
              :stroke-width="1.5"
              class="transition duration-300 group-hover:translate-x-0.5 group-hover:-translate-y-0.5"
            />
          </a>
        </div>
      </div>

      <!-- Bottom -->
      <div
        class="flex flex-col gap-4 pt-6 sm:flex-row sm:items-center sm:justify-between"
      >
        <p class="text-xs text-white/30">
          © {{ new Date().getFullYear() }} STAR JELA DOO. Sva prava zadržana.
        </p>

        <div class="flex items-center gap-6">
          <a
            href="#"
            class="text-xs text-white/30 transition duration-300 hover:text-yellow"
          >
            Politika privatnosti
          </a>

          <a
            href="#"
            class="text-xs text-white/30 transition duration-300 hover:text-yellow"
          >
            Uslovi korišćenja
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>