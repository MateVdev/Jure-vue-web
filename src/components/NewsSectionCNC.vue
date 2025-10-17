<template>
  <section class="news">
    <div class="container">
      <h2 class="heading">Latest News</h2>

      <!-- Announcement / banner -->
      <aside class="announce" v-if="announcement">
        <img class="announce-logo" :src="announcement.logo" alt="" />
        <p class="announce-text">
          <span class="dash" aria-hidden="true"></span>
          {{ announcement.text }}
          <a v-if="announcement.href" :href="announcement.href" class="learn">Learn more…</a>
        </p>
      </aside>

      <!-- Featured card -->
      <article class="featured" :style="bgStyle">
        <div class="overlay">
          <!-- Left: main -->
          <div class="main">
            <p class="kicker">News</p>
            <h3 class="title">
              {{ feature.title }}
            </h3>
            <RouterLink :to="feature.href || '#'" class="btn">
              Read Article <span class="arr" aria-hidden="true">→</span>
            </RouterLink>
          </div>

          <!-- Right: list -->
          <nav class="side" aria-label="More news">
            <ul>
              <li v-for="(item, i) in items" :key="i">
                <RouterLink :to="item.href || '#'" class="side-link">
                  {{ item.title }}
                </RouterLink>
              </li>
            </ul>
          </nav>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  feature: {
    type: Object,
    default: () => ({
      title:
        'New 5-Axis CNC Centers Arrive: Faster Setup, Higher Precision & Lower Power Consumption',
      href: '#',
      image:
        'https://images.unsplash.com/photo-1581090700227-1e37b190418e?q=80&w=1920&auto=format&fit=crop', // placeholder; zamijeni svojom
    }),
  },
  items: {
    type: Array,
    default: () => [
      {
        title:
          'Partnership signed with leading tool manufacturer for turnkey CNC lines',
        href: '#',
      },
      {
        title:
          'Retrofitting legacy machines: adding 4th axis and modern controllers',
        href: '#',
      },
      {
        title:
          'Energy-efficient hydraulics and spindle cooling for heavy-duty milling',
        href: '#',
      },
    ],
  },
  announcement: {
    type: Object,
    default: () => ({
      logo:
        'https://dummyimage.com/140x60/eeeeee/777.png&text=PARTNER+LOGO', // placeholder
      text:
        'We are now an official importer and service provider for premium CNC brands in the DACH & Adria region.',
      href: '#',
    }),
  },
})

const bgStyle = computed(() => ({
  backgroundImage: `linear-gradient( to bottom, rgba(10,20,28,.55), rgba(10,20,28,.35) 40%, rgba(10,20,28,.55) 100% ), url('${props.feature.image}')`,
}))
</script>

<style scoped>
.news {
  background: #f7f7f7;
  padding: clamp(50px, 8vw, 110px) 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.heading {
  margin: 0 0 clamp(28px, 4vw, 44px);
  font-size: clamp(28px, 4.4vw, 56px);
  font-weight: 800;
  letter-spacing: -0.01em;
  line-height: 1.12;
  color: #0f1419;
}

/* Announcement */
.announce {
  display: grid;
  grid-template-columns: 180px 1fr;
  align-items: center;
  gap: 24px;
  background: #ffffff;
  border-radius: 8px;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
  padding: 20px 28px;
  margin-bottom: 28px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.announce:hover {
  transform: translateY(-2px);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.12);
}

.announce-logo {
  width: 160px;
  height: auto;
  object-fit: contain;
}

.announce-text {
  margin: 0;
  color: #0f1419;
  font-weight: 600;
  font-size: 16px;
  line-height: 1.7;
}

.dash {
  display: inline-block;
  width: 34px;
  height: 2px;
  background: rgba(15, 20, 25, 0.18);
  margin: 0 12px 4px 0;
  transform: translateY(-2px);
}

.learn {
  font-weight: 700;
  color: rgba(15, 20, 25, 0.68);
  text-decoration: none;
  margin-left: 6px;
  transition: color 0.2s ease;
}

.learn:hover {
  color: #0f1419;
}

/* Featured */
.featured {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  background-size: cover;
  background-position: center;
  min-height: 580px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.14);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.featured:hover {
  transform: translateY(-4px);
  box-shadow: 0 24px 50px rgba(0, 0, 0, 0.18);
}

.overlay {
  position: absolute;
  inset: 0;
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 32px;
  padding: clamp(24px, 4vw, 40px);
  background: linear-gradient(
    to bottom,
    rgba(9, 22, 34, 0.75) 0%,
    rgba(9, 22, 34, 0.55) 35%,
    rgba(9, 22, 34, 0.4) 60%,
    rgba(9, 22, 34, 0.75) 100%
  );
}

.main {
  align-self: end;
  color: #fff;
  padding: clamp(16px, 3vw, 28px) clamp(16px, 3vw, 28px) clamp(20px, 4vw, 36px);
}

.kicker {
  margin: 0 0 10px;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  font-size: 12px;
  font-weight: 800;
  opacity: 0.9;
}

.title {
  margin: 0 0 24px;
  font-weight: 800;
  line-height: 1.12;
  letter-spacing: -0.01em;
  font-size: clamp(28px, 4.4vw, 48px);
  max-width: 26ch;
  text-shadow: 0 4px 16px rgba(0, 0, 0, 0.4);
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 12px 20px;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.16);
  color: #fff;
  font-weight: 700;
  text-decoration: none;
  backdrop-filter: blur(4px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  transition: all 0.25s ease;
  font-size: 15px;
}

.btn:hover {
  background: rgba(255, 255, 255, 0.26);
  border-color: rgba(255, 255, 255, 0.45);
  transform: translateX(4px);
}

.arr {
  font-weight: 700;
  font-size: 16px;
  transition: transform 0.25s ease;
}

.btn:hover .arr {
  transform: translateX(3px);
}

/* Right: list */
.side {
  align-self: start;
  padding: clamp(16px, 2.5vw, 24px) clamp(12px, 2vw, 18px);
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(6px);
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  transition: all 0.3s ease;
}

.side:hover {
  background: rgba(255, 255, 255, 0.12);
  border-color: rgba(255, 255, 255, 0.2);
}

.side ul {
  list-style: none;
  margin: 0;
  padding: 0;
}

.side li + li {
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

.side-link {
  display: block;
  padding: 16px 12px;
  color: #fff;
  text-decoration: none;
  font-weight: 700;
  font-size: 14px;
  line-height: 1.5;
  opacity: 0.92;
  transition: all 0.22s ease;
  position: relative;
  padding-left: 28px;
}

.side-link::before {
  content: '—';
  position: absolute;
  left: 10px;
  opacity: 0;
  transform: translateX(-6px);
  transition: all 0.22s ease;
  font-weight: 700;
}

.side-link:hover {
  opacity: 1;
  padding-left: 32px;
}

.side-link:hover::before {
  opacity: 1;
  transform: translateX(0);
}

/* Responsive */
@media (max-width: 980px) {
  .overlay {
    grid-template-columns: 1fr;
    gap: 16px;
  }
  
  .side {
    background: rgba(9, 22, 34, 0.8);
    backdrop-filter: blur(8px);
    margin-top: auto;
  }
  
  .title {
    max-width: none;
  }
  
  .featured {
    min-height: 660px;
  }
}

@media (max-width: 560px) {
  .announce {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 24px 20px;
  }
  
  .announce-logo {
    margin: 0 auto 12px;
  }
  
  .dash {
    display: block;
    margin: 0 auto 12px;
  }
  
  .news {
    padding: clamp(40px, 6vw, 70px) 16px;
  }
}
</style>
