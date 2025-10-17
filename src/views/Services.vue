<template>
  <div class="services-page">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-content">
        <p class="eyebrow">OUR SERVICES</p>
        <h1 class="hero-title">CNC Machining Solutions</h1>
        <p class="hero-lead">
          State-of-the-art CNC machines for precision manufacturing and industrial applications
        </p>
      </div>
    </section>

    <!-- Machines Grid -->
    <section class="machines-section">
      <div class="container">
        <div class="grid">
          <article
            v-for="machine in machines"
            :key="machine.id"
            class="card"
            @click="openModal(machine)"
          >
            <div class="card-image">
              <img :src="machine.image" :alt="machine.title" />
            </div>
            <div class="card-content">
              <h3 class="card-title">{{ machine.title }}</h3>
              <p class="card-description">{{ machine.shortDescription }}</p>
              <span class="card-link">Learn More →</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Modal -->
    <Transition name="modal">
      <div v-if="selectedMachine" class="modal-overlay" @click="closeModal">
        <div class="modal-content" @click.stop>
          <button class="modal-close" @click="closeModal" aria-label="Close">
            <span class="close-bar" />
            <span class="close-bar" />
          </button>

          <div class="modal-grid">
            <div class="modal-image">
              <img :src="selectedMachine.image" :alt="selectedMachine.title" />
            </div>
            <div class="modal-info">
              <p class="modal-eyebrow">MACHINE DETAILS</p>
              <h2 class="modal-title">{{ selectedMachine.title }}</h2>
              <p class="modal-description">{{ selectedMachine.fullDescription }}</p>
              
              <div class="specs">
                <h4>Specifications</h4>
                <ul>
                  <li v-for="(spec, index) in selectedMachine.specs" :key="index">
                    {{ spec }}
                  </li>
                </ul>
              </div>

              <button class="modal-cta" @click="closeModal">
                <span class="dash" aria-hidden="true"></span>
                <span>Request Quote</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const selectedMachine = ref(null)

const machines = [
  {
    id: 1,
    title: '5-Axis CNC Machining Center',
    shortDescription: 'High-precision 5-axis machining for complex geometries',
    fullDescription: 'Our advanced 5-axis CNC machining centers deliver unparalleled precision and flexibility for the most demanding applications. Perfect for aerospace, medical, and automotive components.',
    image: 'https://images.unsplash.com/photo-1565193566173-7a0ee3dbe261?w=800&auto=format&fit=crop',
    specs: [
      'Working area: 1000 x 600 x 500 mm',
      'Spindle speed: up to 20,000 RPM',
      'Tool magazine: 40 positions',
      'Positioning accuracy: ±0.003 mm'
    ]
  },
  {
    id: 2,
    title: 'CNC Turning Center',
    shortDescription: 'Precision turning for cylindrical and rotational parts',
    fullDescription: 'State-of-the-art CNC turning centers designed for high-volume production with exceptional surface finish and dimensional accuracy.',
    image: 'https://images.unsplash.com/photo-1581092160562-40aa08e78837?w=800&auto=format&fit=crop',
    specs: [
      'Max turning diameter: 500 mm',
      'Max turning length: 1000 mm',
      'Spindle power: 30 kW',
      'Live tooling: 12 positions'
    ]
  },
  {
    id: 3,
    title: 'CNC Milling Machine',
    shortDescription: 'Versatile milling solutions for all materials',
    fullDescription: 'High-performance CNC milling machines capable of handling a wide range of materials from aluminum to hardened steel with exceptional precision.',
    image: 'https://images.unsplash.com/photo-1581092918056-0c4c3acd3789?w=800&auto=format&fit=crop',
    specs: [
      'Table size: 1200 x 600 mm',
      'X/Y/Z travel: 1000/600/600 mm',
      'Spindle speed: 12,000 RPM',
      'Rapid traverse: 30 m/min'
    ]
  },
  {
    id: 4,
    title: 'CNC Laser Cutting',
    shortDescription: 'High-speed laser cutting for sheet metal',
    fullDescription: 'Advanced fiber laser cutting systems for fast, precise cutting of various metals. Ideal for sheet metal fabrication and custom parts production.',
    image: 'https://images.unsplash.com/photo-1581092795360-fd1ca04f0952?w=800&auto=format&fit=crop',
    specs: [
      'Laser power: 6 kW',
      'Cutting area: 3000 x 1500 mm',
      'Max sheet thickness: 25 mm',
      'Cutting speed: up to 40 m/min'
    ]
  },
  {
    id: 5,
    title: 'CNC Wire EDM',
    shortDescription: 'Precision wire electrical discharge machining',
    fullDescription: 'Ultra-precise wire EDM for creating intricate shapes and tight tolerances in hardened materials. Perfect for tool and die making.',
    image: 'https://images.unsplash.com/photo-1581092160607-ee22621dd758?w=800&auto=format&fit=crop',
    specs: [
      'Max workpiece: 700 x 500 x 400 mm',
      'Wire diameter: 0.02-0.30 mm',
      'Accuracy: ±0.002 mm',
      'Surface finish: Ra 0.1 μm'
    ]
  },
  {
    id: 6,
    title: 'CNC Grinding Machine',
    shortDescription: 'Surface and cylindrical grinding solutions',
    fullDescription: 'High-precision CNC grinding machines for achieving superior surface finishes and tight tolerances on hardened components.',
    image: 'https://images.unsplash.com/photo-1581092162384-8987c1d64718?w=800&auto=format&fit=crop',
    specs: [
      'Grinding wheel diameter: 400 mm',
      'Table size: 800 x 400 mm',
      'Grinding accuracy: 0.001 mm',
      'Surface roughness: Ra 0.05 μm'
    ]
  }
]

const openModal = (machine) => {
  selectedMachine.value = machine
}

const closeModal = () => {
  selectedMachine.value = null
}

// Lock body scroll when modal is open
watch(selectedMachine, (machine) => {
  document.documentElement.style.overflow = machine ? 'hidden' : ''
})
</script>

<style scoped>
.services-page {
  min-height: 100vh;
  background: #ffffff;
  padding-top: 68px; /* Header height */
}

/* Hero Section */
.hero {
  background: linear-gradient(135deg, rgba(9, 22, 34, 0.95) 0%, rgba(30, 41, 59, 0.9) 100%);
  padding: clamp(60px, 10vw, 120px) 20px clamp(50px, 8vw, 100px);
  color: #fff;
  text-align: center;
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.eyebrow {
  margin: 0 0 16px;
  font-size: 12px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  font-weight: 800;
  opacity: 0.9;
}

.hero-title {
  margin: 0 0 20px;
  font-weight: 900;
  letter-spacing: -0.02em;
  line-height: 1.1;
  font-size: clamp(36px, 6vw, 64px);
}

.hero-lead {
  margin: 0;
  font-size: clamp(16px, 2vw, 20px);
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.85);
}

/* Machines Section */
.machines-section {
  padding: clamp(50px, 8vw, 110px) 20px;
  background: #f7f7f7;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 28px;
}

/* Card */
.card {
  background: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
  cursor: pointer;
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 44px rgba(0, 0, 0, 0.14);
}

.card-image {
  width: 100%;
  height: 240px;
  overflow: hidden;
  background: #e5e7eb;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.card:hover .card-image img {
  transform: scale(1.05);
}

.card-content {
  padding: 24px;
}

.card-title {
  margin: 0 0 12px;
  font-size: 22px;
  font-weight: 800;
  color: #0f1419;
  letter-spacing: -0.01em;
  line-height: 1.2;
}

.card-description {
  margin: 0 0 16px;
  color: #5f6b76;
  font-size: 15px;
  line-height: 1.6;
}

.card-link {
  display: inline-block;
  font-weight: 700;
  color: rgba(15, 20, 25, 0.68);
  font-size: 14px;
  transition: all 0.22s ease;
}

.card:hover .card-link {
  color: #0f1419;
  transform: translateX(4px);
}

/* Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(9, 22, 34, 0.85);
  backdrop-filter: blur(8px);
  z-index: 10000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  overflow-y: auto;
}

.modal-content {
  background: #ffffff;
  border-radius: 12px;
  max-width: 1000px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 25px 80px rgba(0, 0, 0, 0.4);
}

.modal-close {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 40px;
  height: 40px;
  background: rgba(15, 20, 25, 0.08);
  border: none;
  border-radius: 50%;
  cursor: pointer;
  z-index: 10;
  transition: all 0.2s ease;
}

.modal-close:hover {
  background: rgba(15, 20, 25, 0.14);
  transform: rotate(90deg);
}

.close-bar {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 18px;
  height: 2px;
  background: #1b2730;
  transform-origin: center;
}

.close-bar:first-child {
  transform: translate(-50%, -50%) rotate(45deg);
}

.close-bar:last-child {
  transform: translate(-50%, -50%) rotate(-45deg);
}

.modal-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
}

.modal-image {
  background: #e5e7eb;
  min-height: 400px;
}

.modal-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.modal-info {
  padding: clamp(32px, 5vw, 48px);
  display: flex;
  flex-direction: column;
}

.modal-eyebrow {
  margin: 0 0 12px;
  font-size: 11px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  font-weight: 800;
  color: #0f1419;
}

.modal-title {
  margin: 0 0 20px;
  font-size: clamp(24px, 3vw, 32px);
  font-weight: 800;
  letter-spacing: -0.01em;
  line-height: 1.15;
  color: #0f1419;
}

.modal-description {
  margin: 0 0 28px;
  color: #5f6b76;
  font-size: 16px;
  line-height: 1.7;
}

.specs {
  margin-bottom: 32px;
  padding: 20px;
  background: #f7f7f7;
  border-radius: 6px;
}

.specs h4 {
  margin: 0 0 12px;
  font-size: 14px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: #0f1419;
}

.specs ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.specs li {
  padding: 8px 0;
  color: #5f6b76;
  font-size: 14px;
  line-height: 1.5;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.specs li:last-child {
  border-bottom: none;
}

.modal-cta {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  background: transparent;
  border: none;
  padding: 0;
  color: rgba(15, 20, 25, 0.68);
  font-weight: 700;
  font-size: 15px;
  cursor: pointer;
  transition: color 0.2s ease;
  margin-top: auto;
}

.modal-cta:hover {
  color: #0f1419;
}

.dash {
  display: inline-block;
  width: 34px;
  height: 2px;
  background: rgba(15, 20, 25, 0.18);
  transform: translateY(-1px);
}

/* Modal Transitions */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-active .modal-content,
.modal-leave-active .modal-content {
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-content,
.modal-leave-to .modal-content {
  transform: scale(0.9);
  opacity: 0;
}

/* Responsive */
@media (max-width: 768px) {
  .services-page {
    padding-top: 68px;
  }

  .grid {
    grid-template-columns: 1fr;
  }

  .modal-grid {
    grid-template-columns: 1fr;
  }

  .modal-image {
    min-height: 280px;
  }

  .modal-info {
    padding: 28px 24px;
  }
}
</style>
