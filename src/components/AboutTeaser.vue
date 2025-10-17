<template>
  <section class="about" aria-labelledby="about-title">
    <div class="container">
      <!-- Lijevo: slika -->
      <figure class="media">
        <img :src="imageSrc" :alt="imageAlt" loading="lazy" />
      </figure>

      <!-- Desno: tekst -->
      <div class="copy">
        <p class="eyebrow">{{ eyebrow }}</p>
        <h2 id="about-title" class="title">
          {{ title }}
        </h2>

        <p class="lead">
          {{ lead }}
        </p>
        <p class="body">
          {{ body }}
        </p>

        <a class="cta" :href="ctaHref">
          <span class="dash" aria-hidden="true"></span>
          <span>{{ ctaText }}</span>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
const props = defineProps({
  imageSrc: {
    type: String,
    // Placeholder – slobodno zamijeni svojom slikom (lokalni asset ili URL)
    default: 'https://picsum.photos/id/1025/1200/900',
  },
  imageAlt: { type: String, default: 'Placeholder image' },
  eyebrow: { type: String, default: 'ABOUT US' },
  title: {
    type: String,
    default:
      'Over the years, VEDA has successfully completed numerous prestigious projects in Croatia and the world.',
  },
  lead: {
    type: String,
    default:
      'Thanks to its innovation, continuous improvement and quality it has become a leader in the field of aluminum and glass facade solutions in Europe.',
  },
  body: {
    type: String,
    default:
      'We provide innovative facade solutions for our clients in an ever-changing environment through our collaborative approach of innovative design, detail planning, quality assembly and final project completion.',
  },
  ctaText: { type: String, default: 'View our projects' },
  ctaHref: { type: String, default: '#' },
})
</script>

<style scoped>
/* Sekcija */
.about {
  background: #ffffff;
  padding: clamp(40px, 8vw, 110px) 16px;
}

/* Grid */
.container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  align-items: center;
  gap: clamp(20px, 5vw, 72px);
  grid-template-columns: minmax(300px, 560px) minmax(320px, 1fr);
  justify-content: center;
}

/* Slika lijevo */
.media {
  margin: 0;
  justify-self: end;
}
.media img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 8px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.14);
}

/* Tekst desno */
.copy {
  color: #0f1419;
}
.eyebrow {
  margin: 0 0 10px;
  font-size: 12px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  font-weight: 800;
  color: #121212;
}
.title {
  margin: 0 0 16px;
  font-weight: 800;
  letter-spacing: -0.01em;
  line-height: 1.12;
  font-size: clamp(28px, 4.4vw, 56px);
}
.lead,
.body {
  margin: 0 0 16px;
  color: #5f6b76; /* siva kao na primjeru */
  font-size: 16px;
  line-height: 1.7;
}

/* CTA "—  View our projects" */
.cta {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: rgba(15, 20, 25, 0.68);
  font-weight: 700;
}
.cta:hover {
  color: #0f1419;
}
.dash {
  width: 34px;
  height: 2px;
  background: rgba(15, 20, 25, 0.18);
  display: inline-block;
  transform: translateY(1px);
}

/* Responsive: stack */
@media (max-width: 900px) {
  .container {
    grid-template-columns: 1fr;
  }
  .media {
    justify-self: center;
  }
}
</style>
