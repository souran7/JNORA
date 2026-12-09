<script setup lang="ts">
import { ChevronLeft, ChevronRight, ArrowRight } from 'lucide-vue-next'

const { content } = useSiteContent()
const carousel = computed(() => content.value?.carousel)

const safeLink = (v?: string | null): string | undefined => {
  if (!v) return undefined
  const s = v.trim()
  if ((s.startsWith('/') && !s.startsWith('//')) || /^https:\/\//i.test(s)) return s
  return undefined
}

const slides = computed(() => {
  if (!carousel.value?.enabled) return []
  return (carousel.value.slides || [])
    .map(s => ({ ...s, image_url: safeUrl(s.image_url) || '', link_url: safeLink(s.link_url) }))
    .filter(s => !!s.image_url)
})

const active = ref(0)
const paused = ref(false)
let timer: ReturnType<typeof setInterval> | undefined
let touchStartX = 0

const next = () => {
  if (slides.value.length <= 1) return
  active.value = (active.value + 1) % slides.value.length
}
const prev = () => {
  if (slides.value.length <= 1) return
  active.value = (active.value - 1 + slides.value.length) % slides.value.length
}

const stopTimer = () => {
  if (timer) { clearInterval(timer); timer = undefined }
}
const startTimer = () => {
  stopTimer()
  if (!import.meta.client) return
  if (!carousel.value?.autoplay || slides.value.length <= 1) return
  const ms = Math.max(2, Math.min(30, carousel.value.interval_seconds || 5)) * 1000
  timer = setInterval(() => {
    if (!paused.value) next()
  }, ms)
}

watch([slides, () => carousel.value?.autoplay, () => carousel.value?.interval_seconds], () => {
  if (active.value >= slides.value.length) active.value = 0
  startTimer()
})

const onTouchStart = (e: TouchEvent) => { touchStartX = e.touches[0]?.clientX ?? 0 }
const onTouchEnd = (e: TouchEvent) => {
  const dx = (e.changedTouches[0]?.clientX ?? 0) - touchStartX
  if (Math.abs(dx) > 40) (dx < 0 ? next() : prev())
}

const hasOverlay = (s: any) => !!(s.title || s.subtitle || (s.link_label && s.link_url))
const isExternal = (url?: string) => !!url && /^https?:\/\//i.test(url)

onMounted(startTimer)
onBeforeUnmount(stopTimer)
</script>

<template>
  <section v-if="slides.length" class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 pt-6 sm:pt-8" aria-label="Featured highlights">
    <div
      class="relative overflow-hidden rounded-2xl sm:rounded-3xl border border-slate-200 dark:border-slate-800 bg-slate-900 shadow-card group"
      @mouseenter="paused = true"
      @mouseleave="paused = false"
      @focusin="paused = true"
      @focusout="paused = false"
      @touchstart.passive="onTouchStart"
      @touchend.passive="onTouchEnd"
    >
      <!-- auto-scrolling track -->
      <div
        class="flex transition-transform duration-700 ease-out"
        :style="{ transform: `translateX(-${active * 100}%)` }"
      >
        <div
          v-for="(s, i) in slides"
          :key="i"
          class="w-full shrink-0 flex flex-col"
        >
          <div class="relative w-full h-[220px] sm:h-[320px] md:h-[400px] lg:h-[480px] xl:h-[520px] bg-slate-100 dark:bg-slate-950 overflow-hidden">
            <!-- subtle ambient fill so wider/narrower banners never leave harsh letterbox bars or crop content -->
            <img :src="s.image_url" alt="" aria-hidden="true"
              class="absolute inset-0 w-full h-full object-cover scale-110 blur-2xl opacity-85 pointer-events-none select-none" />
            <img :src="s.image_url" :alt="s.title || `Banner slide ${i + 1}`"
              class="relative z-[1] w-full h-full object-contain" />

            <!-- clickable image link whenever a destination URL is set -->
            <a
              v-if="s.link_url && isExternal(s.link_url)"
              :href="s.link_url"
              target="_blank"
              rel="noopener noreferrer"
              class="absolute inset-0 z-10"
              :aria-label="s.title || s.link_label || `Open banner ${i + 1}`"
            />
            <NuxtLink
              v-else-if="s.link_url"
              :to="s.link_url"
              class="absolute inset-0 z-10"
              :aria-label="s.title || s.link_label || `Open banner ${i + 1}`"
            />
          </div>

          <!-- optional text + CTA footer bar below image so it never overlaps banner artwork -->
          <div
            v-if="hasOverlay(s)"
            class="bg-slate-900 border-t border-slate-800 px-5 py-4 sm:px-8 sm:py-5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 sm:gap-6"
          >
            <div class="min-w-0 text-white">
              <h2 v-if="s.title" class="text-lg sm:text-2xl font-extrabold tracking-tight leading-snug">{{ s.title }}</h2>
              <p v-if="s.subtitle" class="mt-1 text-sm sm:text-base text-slate-300 leading-relaxed">{{ s.subtitle }}</p>
            </div>
            <div v-if="s.link_url && s.link_label" class="shrink-0">
              <a
                v-if="isExternal(s.link_url)"
                :href="s.link_url"
                target="_blank"
                rel="noopener noreferrer"
                class="btn bg-brand-500 hover:bg-brand-400 text-white inline-flex text-sm font-bold"
              >
                {{ s.link_label }} <ArrowRight class="w-4 h-4" />
              </a>
              <NuxtLink
                v-else
                :to="s.link_url"
                class="btn bg-brand-500 hover:bg-brand-400 text-white inline-flex text-sm font-bold"
              >
                {{ s.link_label }} <ArrowRight class="w-4 h-4" />
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>

      <!-- prev / next arrows -->
      <template v-if="slides.length > 1">
        <button
          type="button"
          class="absolute left-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-slate-950/60 hover:bg-slate-950/85 text-white flex items-center justify-center backdrop-blur-sm opacity-90 sm:opacity-0 sm:group-hover:opacity-100 focus:opacity-100 transition"
          aria-label="Previous slide"
          @click="prev"
        >
          <ChevronLeft class="w-5 h-5" />
        </button>
        <button
          type="button"
          class="absolute right-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-slate-950/60 hover:bg-slate-950/85 text-white flex items-center justify-center backdrop-blur-sm opacity-90 sm:opacity-0 sm:group-hover:opacity-100 focus:opacity-100 transition"
          aria-label="Next slide"
          @click="next"
        >
          <ChevronRight class="w-5 h-5" />
        </button>
      </template>
    </div>

    <!-- dots placed cleanly below the banner so they never overlap image or CTA -->
    <div v-if="slides.length > 1" class="mt-3.5 flex items-center justify-center gap-2">
      <button
        v-for="(_, i) in slides"
        :key="i"
        type="button"
        class="h-2 rounded-full transition-all"
        :class="i === active ? 'w-7 bg-brand-600 dark:bg-brand-400' : 'w-2 bg-slate-300 dark:bg-slate-700 hover:bg-slate-400 dark:hover:bg-slate-600'"
        :aria-label="`Go to slide ${i + 1}`"
        :aria-current="i === active ? 'true' : undefined"
        @click="active = i"
      />
    </div>
  </section>
</template>
