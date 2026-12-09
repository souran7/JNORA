<script setup lang="ts">
/** JNORA logo mark + wordmark. `dark` = on a dark background. */
withDefaults(defineProps<{ size?: 'sm' | 'md' | 'lg'; dark?: boolean; tagline?: boolean }>(), { size: 'md' })
</script>

<template>
  <span class="inline-flex items-center gap-2.5">
    <img src="/logo-mark.png" alt="" aria-hidden="true"
      class="shrink-0 object-contain"
      :class="size === 'sm' ? 'w-8 h-8' : size === 'lg' ? 'w-11 h-11' : 'w-9 h-9'" />
    <span class="leading-none">
      <span class="inline-block">
        <span class="block font-black tracking-tight"
          :class="[size === 'sm' ? 'text-lg' : size === 'lg' ? 'text-2xl' : 'text-xl', dark ? 'text-white' : 'text-slate-950 dark:text-white']">
          JNO<span :class="dark ? 'text-brand-400' : 'text-[#4829db] dark:text-brand-400'">RA</span>
        </span>
        <svg viewBox="0 0 120 12" fill="none" aria-hidden="true"
          class="block w-full -mt-0.5"
          :class="size === 'sm' ? 'h-1.5' : size === 'lg' ? 'h-2.5' : 'h-2'">
          <path d="M4 10 C38 2 78 0.5 113 4.5 C116 4.8 117 7.5 114.5 9 C112.5 10.2 109.5 9.2 106.5 8.5 C76 3.5 38 4.8 4 10 Z"
            :fill="dark ? '#818cf8' : '#6344f5'" />
        </svg>
      </span>
      <span v-if="tagline" class="block text-xs uppercase tracking-[0.18em] mt-1"
        :class="dark ? 'text-slate-400' : 'text-slate-500'">Technology Ltd.</span>
    </span>
  </span>
</template>
