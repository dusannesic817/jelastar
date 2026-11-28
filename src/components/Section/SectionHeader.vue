<script setup>
defineProps({
  eyebrow: {
    type: String,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  highlightedTitle: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <div class="grid gap-8 lg:grid-cols-[1.1fr_0.9fr] lg:items-end">
    <div>
      <div class="mb-6 flex items-center gap-3">
  <span class="h-px w-8 bg-yellow"></span>

  <span
    class="text-[10px] font-medium uppercase tracking-[0.28em] text-green-second"
  >
    {{ eyebrow }}
  </span>
</div>

      <h2
        class="mt-5 max-w-2xl text-4xl font-semibold uppercase leading-[1.05] tracking-[-0.04em] text-dark sm:text-5xl"
      >
        {{ title }}

        <span class="block text-green-second">
          {{ highlightedTitle }}
        </span>
      </h2>
    </div>

    <div class="max-w-md lg:ml-auto">
      <p class="text-base leading-7 text-dark/60 sm:text-lg">
        {{ description }}
      </p>
    </div>
  </div>
</template>