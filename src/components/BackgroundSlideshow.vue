<template>
  <section
    class="slideshow"
    role="img"
    :aria-label="`Background image ${currentIndex + 1} of ${images.length}`"
  >
    <!-- Slides -->
    <div
      v-for="(img, i) in images"
      :key="img"
      class="slide"
      :class="{ active: i === currentIndex }"
      :style="bgStyle(img)"
    />

    <!-- Optional dark overlay (helps header/text) -->
    <div class="shade" v-if="darkOverlay" />

    <!-- Place any overlay content here (title, buttons, etc.) -->
    <div class="content">
      <slot />
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'

const props = defineProps({
  images: {
    type: Array,
    required: true, // array of URLs
  },
  interval: {
    type: Number,
    default: 10000, // 10s between slides
  },
  transitionMs: {
    type: Number,
    default: 1200, // fade duration
  },
  darkOverlay: {
    type: Boolean,
    default: true,
  },
  startIndex: {
    type: Number,
    default: 0,
  },
})

const currentIndex = ref(props.startIndex)
let timerId = null

const next = () => {
  if (!props.images.length) return
  currentIndex.value = (currentIndex.value + 1) % props.images.length
}

const startTimer = () => {
  clearInterval(timerId)
  if (props.images.length > 1) {
    timerId = setInterval(next, props.interval)
  }
}
const stopTimer = () => clearInterval(timerId)

const bgStyle = (url) => ({
  backgroundImage: `url('${url}')`,
  transitionDuration: props.transitionMs + 'ms',
})

onMounted(() => {
  // Preload
  props.images.forEach((src) => {
    const i = new Image()
    i.src = src
  })
  startTimer()

  // Pause when tab not visible
  const onVis = () => (document.hidden ? stopTimer() : startTimer())
  document.addEventListener('visibilitychange', onVis)

  // Clean up
  onBeforeUnmount(() => {
    stopTimer()
    document.removeEventListener('visibilitychange', onVis)
  })
})

watch(() => [props.images, props.interval], startTimer, { deep: true })
</script>

<style scoped>
.slideshow {
  position: relative;
  width: 100%;
  height: 100vh;               /* Full viewport height hero */
  overflow: hidden;
}

.slide {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center center;
  background-repeat: no-repeat;
  opacity: 0;
  transform: scale(1.02);       /* subtle depth */
  transition-property: opacity, transform;
  will-change: opacity, transform;
}

/* Active slide crossfade + light Ken Burns feel */
.slide.active {
  opacity: 1;
  transform: scale(1);
}

/* Subtle top-to-bottom darkening similar to your screenshots */
.shade {
  pointer-events: none;
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(9, 22, 34, 0.6) 0%,
    rgba(9, 22, 34, 0.35) 35%,
    rgba(9, 22, 34, 0.15) 65%,
    rgba(9, 22, 34, 0.0) 100%
  );
}

/* Slot content (center-left like in the example) */
.content {
  position: absolute;
  inset: 0;
  display: grid;
  align-content: center;
  padding-left: clamp(20px, 8vw, 120px);
  padding-right: clamp(12px, 4vw, 60px);
  color: #fff;
}
</style>
