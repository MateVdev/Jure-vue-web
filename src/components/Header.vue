<template>
  <header class="site-header" :class="{ 'is-scrolled': isScrolled }">
    <div class="inner">
      <!-- Logo -->
      <RouterLink to="/" class="brand" aria-label="VEDA">
        <span class="logo">VEDA</span>
      </RouterLink>

      <!-- Desktop nav -->
      <nav class="nav" aria-label="Primary">
        <ul>
          <li>
            <RouterLink :class="linkClass('/')" to="/">Home</RouterLink>
          </li>
          <li>
            <RouterLink :class="linkClass('/services')" to="/services">Services</RouterLink>
          </li>
          <li>
            <RouterLink :class="linkClass('/about')" to="/about">About</RouterLink>
          </li>
          <li>
            <RouterLink :class="linkClass('/contact')" to="/contact">Contact</RouterLink>
          </li>
        </ul>
      </nav>

      <!-- Hamburger -->
      <button
        class="menu-toggle"
        :aria-expanded="isOpen ? 'true' : 'false'"
        aria-controls="mobileMenu"
        @click="toggle"
      >
        <span class="sr-only">Toggle menu</span>
        <span class="bar" />
        <span class="bar" />
        <span class="bar" />
      </button>
    </div>
  </header>

  <!-- Mobile overlay - OUTSIDE header -->
  <Transition name="panel">
    <aside
      v-if="isOpen"
      id="mobileMenu"
      class="mobile-panel"
      role="dialog"
      aria-modal="true"
    >
      <div class="panel-top">
        <RouterLink to="/" class="brand light" @click="close">
          <span class="logo">VEDA</span>
        </RouterLink>

        <button class="close" @click="close" aria-label="Close menu">
          <span class="close-bar" />
          <span class="close-bar" />
        </button>
      </div>

      <nav class="mobile-nav" aria-label="Mobile">
        <ul>
          <li>
            <RouterLink :class="mobileLinkClass('/')" to="/" @click="close">
              Home
            </RouterLink>
          </li>
          <li>
            <RouterLink :class="mobileLinkClass('/services')" to="/services" @click="close">
              Services
            </RouterLink>
          </li>
          <li>
            <RouterLink :class="mobileLinkClass('/about')" to="/about" @click="close">
              About
            </RouterLink>
          </li>
          <li>
            <RouterLink :class="mobileLinkClass('/contact')" to="/contact" @click="close">
              Contact
            </RouterLink>
          </li>
        </ul>
      </nav>
    </aside>
  </Transition>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import { useRoute } from 'vue-router'

const isOpen = ref(false)
const isScrolled = ref(false)
const route = useRoute()

const toggle = () => { 
  isOpen.value = !isOpen.value
  console.log('Menu toggled:', isOpen.value)
}
const close = () => { 
  isOpen.value = false
  console.log('Menu closed')
}

const onEsc = (e) => { if (e.key === 'Escape') close() }
const onScroll = () => { isScrolled.value = window.scrollY > 8 }

// lock body scroll when menu open
watch(isOpen, (open) => {
  document.documentElement.style.overflow = open ? 'hidden' : ''
})

onMounted(() => {
  window.addEventListener('keydown', onEsc)
  window.addEventListener('scroll', onScroll, { passive: true })
  onScroll()
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onEsc)
  window.removeEventListener('scroll', onScroll)
})

// route-aware link classes (active underline like na slici)
const linkClass = (path) => ({
  link: true,
  active: route.path === path
})
const mobileLinkClass = (path) => ({
  'mobile-link': true,
  active: route.path === path
})
</script>

<style scoped>
/* ---------- Layout ---------- */
.site-header {
  position: fixed;
  inset: 0 0 auto 0;
  z-index: 1000;
  /* transparent dark gradient over hero, kao na slici */
  background: linear-gradient(to bottom, rgba(9, 22, 34, 0.9) 0%, rgba(9, 22, 34, 0.55) 60%, rgba(9, 22, 34, 0) 100%);
  backdrop-filter: saturate(120%) blur(2px);
  transition: background-color .25s ease, box-shadow .25s ease;
}
.site-header.is-scrolled {
  background: rgba(9, 22, 34, 0.9);
  box-shadow: 0 2px 18px rgba(0,0,0,.25);
}
.inner {
  max-width: 1200px;
  margin: 0 auto;
  height: 68px;
  display: flex;
  align-items: center;
  padding: 0 20px;
  gap: 24px;
}

/* ---------- Logo (VEDA) ---------- */
.brand {
  text-decoration: none;
}
.logo {
  color: #fff;
  font-weight: 800;
  letter-spacing: 0.12rem;         /* condense/tech feel */
  font-size: 30px;
  line-height: 1;
  text-transform: uppercase;
  display: inline-block;
  /* slight stylistic "slice": bottom cut + slant feel */
  position: relative;
  font-family: "Montserrat", "Barlow Condensed", "Oswald", system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
}
/* underline slice to echo KFK feel */
.logo::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: -6px;
  height: 3px;
  opacity: .15;
  background: #fff;
}

/* ---------- Desktop nav ---------- */
.nav {
  margin-left: auto;
  display: none;
}
.nav ul {
  display: flex;
  list-style: none;
  gap: 36px;
  padding: 0;
  margin: 0;
}
.link {
  position: relative;
  color: rgba(255,255,255,.9);
  text-decoration: none;
  text-transform: uppercase;
  font-size: 14px;
  letter-spacing: .11rem;
  font-weight: 700;
  padding: 6px 0;
}
.link::after {
  /* animated underline */
  content: "";
  position: absolute;
  left: 0;
  bottom: -4px;
  height: 3px;
  width: 0%;
  background: #e6f3ff;
  transition: width .22s ease;
}
.link:hover::after { width: 100%; }
.link.active::after { width: 100%; }

/* ---------- Hamburger ---------- */
.menu-toggle {
  margin-left: auto;
  width: 40px;
  height: 34px;
  display: grid;
  place-items: center;
  background: transparent;
  border: none;
  cursor: pointer;
  position: relative;
  z-index: 10001;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
}
.menu-toggle .bar {
  width: 24px;
  height: 2px;
  background: #fff;
  display: block;
  border-radius: 1px;
  position: relative;
}

/* ---------- Mobile panel ---------- */
.panel-enter-from, .panel-leave-to { transform: translateX(20px); opacity: 0; }
.panel-enter-active, .panel-leave-active { transition: all .22s ease; }

.mobile-panel {
  position: fixed;
  inset: 0;
  background: rgba(255,255,255,.98);
  color: #1b2730;
  display: flex;
  flex-direction: column;
  padding: 12px 18px 40px;
  z-index: 9999;
  overflow-y: auto;
}

.panel-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
  padding: 4px 2px;
  border-bottom: 1px solid rgba(0,0,0,.06);
}
.brand.light .logo { color: #1b2730; }
.brand.light .logo::after { background: #1b2730; opacity: .12; }

/* Close (X) */
.close {
  width: 36px;
  height: 36px;
  position: relative;
  border: none;
  background: transparent;
  cursor: pointer;
}
.close-bar {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 22px;
  height: 2px;
  background: #1b2730;
  transform-origin: center;
}
.close-bar:first-child { transform: translate(-50%, -50%) rotate(45deg); }
.close-bar:last-child  { transform: translate(-50%, -50%) rotate(-45deg); }

/* Mobile list */
.mobile-nav {
  padding: 22px 4px 10px;
  overflow-y: auto;
}
.mobile-nav ul {
  list-style: none;
  padding: 0;
  margin: 12px 0 0;
}
.mobile-nav li + li { margin-top: 16px; }

.mobile-link {
  display: inline-block;
  font-size: 28px;
  line-height: 1.3;
  font-weight: 700;
  letter-spacing: .02em;
  color: #1b2730;
  text-decoration: none;
  position: relative;
  padding-bottom: 4px;
}
.mobile-link::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -2px;
  width: 0%;
  height: 3px;
  background: #1b2730;
  opacity: .2;
  transition: width .22s ease;
}
.mobile-link:hover::after,
.mobile-link.active::after { width: 100%; }

/* ---------- Responsive ---------- */
@media (min-width: 960px) {
  .menu-toggle { display: none; }
  .nav { display: block; }
  .inner { height: 76px; }
  .logo { font-size: 34px; }
}

/* assistive text */
.sr-only {
  position: absolute !important;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden; clip: rect(0,0,0,0);
  border: 0;
}
</style>
