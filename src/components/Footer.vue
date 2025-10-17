<template>
  <footer class="site-footer">
    <div class="wrap">
      <!-- VEDA + adresa -->
      <div class="col brand">
        <div class="logo">VEDA</div>
        <address class="address">
          Unska 2c, Zagreb<br />
          Croatia
        </address>
      </div>

      <!-- Kontakt (možeš promijeniti kroz props) -->
      <div class="col contact">
        <h4 class="eyebrow">CONTACT US</h4>
        <ul class="list">
          <li v-if="phone1">{{ phone1 }}</li>
          <li v-if="phone2">{{ phone2 }}</li>
          <li v-if="email">
            <a :href="`mailto:${email}`">{{ email }}</a>
          </li>
        </ul>
      </div>
    </div>

    <div class="bottom">
      <p>© {{ year }} VEDA. All rights reserved.</p>
    </div>
  </footer>
</template>

<script setup>
const props = defineProps({
  phone1: { type: String, default: '+385 1 2345 678' },
  phone2: { type: String, default: '' },
  email: { type: String, default: 'info@veda.hr' }
})

const year = new Date().getFullYear()
</script>

<style scoped>
.site-footer {
  background: #000;
  color: #fff;
  padding: 52px 16px 24px;
}

/* Gornji grid */
.wrap {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr; /* dva stupca: VEDA + Contact */
  gap: 48px;
  align-items: start;
}

/* Zajedničko za stupce */
.col {
  text-align: center; /* kao na slici – centrirano u koloni */
}

/* Logo (VEDA) u stilu headera */
.logo {
  font-weight: 800;
  font-size: clamp(28px, 3.2vw, 38px);
  letter-spacing: 0.12rem;
  text-transform: uppercase;
  line-height: 1;
  position: relative;
}
.logo::after {
  content: "";
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  bottom: -8px;
  width: 72px;
  height: 3px;
  background: #fff;
  opacity: 0.16;
}

/* Adresa */
.address {
  margin: 18px 0 0;
  color: #c8d0d6;
  font-style: normal;
  line-height: 1.7;
  font-size: 14px;
}

/* Kontakt */
.eyebrow {
  margin: 0 0 10px;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  font-size: 12px;
  font-weight: 800;
  color: #f2f4f7;
}
.list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.list li {
  color: #c8d0d6;
  font-size: 14px;
  line-height: 1.9;
}
.list a {
  color: #c8d0d6;
  text-decoration: none;
}
.list a:hover {
  color: #fff;
  text-decoration: underline;
}

/* Donja crta/copyright */
.bottom {
  max-width: 1200px;
  margin: 28px auto 0;
  padding-top: 16px;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  color: #8b949e;
  font-size: 12px;
  text-align: center;
}

/* Responsive */
@media (max-width: 820px) {
  .wrap {
    grid-template-columns: 1fr;
    gap: 36px;
  }
}
</style>
