<template>
  <div class="contact-page">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-content">
        <p class="eyebrow">KONTAKT</p>
        <h1 class="hero-title">Stupite u kontakt s nama</h1>
        <p class="hero-lead">
          Rado ćemo odgovoriti na sva vaša pitanja i pomoći vam pronaći najbolje rješenje za vaše potrebe
        </p>
      </div>
    </section>

    <!-- Contact Content -->
    <section class="contact-section">
      <div class="container">
        <div class="contact-grid">
          <!-- Contact Form -->
          <div class="form-container">
            <h2 class="form-title">Pošaljite nam poruku</h2>
            <form @submit.prevent="handleSubmit" class="contact-form">
              <div class="form-group">
                <label for="name">Ime i prezime *</label>
                <input
                  type="text"
                  id="name"
                  v-model="form.name"
                  required
                  placeholder="Vaše ime i prezime"
                />
              </div>

              <div class="form-group">
                <label for="email">Email adresa *</label>
                <input
                  type="email"
                  id="email"
                  v-model="form.email"
                  required
                  placeholder="vasa.email@primjer.hr"
                />
              </div>

              <div class="form-group">
                <label for="phone">Telefon</label>
                <input
                  type="tel"
                  id="phone"
                  v-model="form.phone"
                  placeholder="+385 91 234 5678"
                />
              </div>

              <div class="form-group">
                <label for="company">Tvrtka</label>
                <input
                  type="text"
                  id="company"
                  v-model="form.company"
                  placeholder="Naziv tvrtke"
                />
              </div>

              <div class="form-group">
                <label for="subject">Predmet *</label>
                <select id="subject" v-model="form.subject" required>
                  <option value="">Odaberite predmet</option>
                  <option value="cnc">CNC Strojevi</option>
                  <option value="laser">Laserski Sustavi</option>
                  <option value="service">Servis i Održavanje</option>
                  <option value="parts">Rezervni Dijelovi</option>
                  <option value="training">Edukacija i Obuka</option>
                  <option value="other">Ostalo</option>
                </select>
              </div>

              <div class="form-group">
                <label for="message">Poruka *</label>
                <textarea
                  id="message"
                  v-model="form.message"
                  required
                  rows="6"
                  placeholder="Opišite nam vaše potrebe ili postavite pitanje..."
                ></textarea>
              </div>

              <button type="submit" class="submit-btn" :disabled="isSubmitting">
                <span v-if="!isSubmitting">Pošalji poruku →</span>
                <span v-else>Šalje se...</span>
              </button>

              <p v-if="submitMessage" class="submit-message" :class="{ success: submitSuccess }">
                {{ submitMessage }}
              </p>
            </form>
          </div>

          <!-- Contact Info -->
          <div class="info-container">
            <div class="info-card">
              <div class="info-icon">📍</div>
              <h3>Adresa</h3>
              <p>Veda Industry d.o.o.<br>Zagreb, Hrvatska</p>
            </div>

            <div class="info-card">
              <div class="info-icon">📞</div>
              <h3>Telefon</h3>
              <p>
                <a href="tel:+38512030700">+385 1 2030 700</a><br>
                <a href="tel:+38512030715">+385 1 2030 715</a>
              </p>
            </div>

            <div class="info-card">
              <div class="info-icon">✉️</div>
              <h3>Email</h3>
              <p>
                <a href="mailto:info@veda.hr">info@veda.hr</a>
              </p>
            </div>

            <div class="info-card">
              <div class="info-icon">🕒</div>
              <h3>Radno vrijeme</h3>
              <p>
                Ponedjeljak - Petak<br>
                08:00 - 17:00<br><br>
                <span style="opacity: 0.7;">Subota i Nedjelja: Zatvoreno</span>
              </p>
            </div>

            <div class="info-card highlight">
              <h3>Regionalna pokrivenost</h3>
              <p class="countries">
                🇭🇷 Hrvatska • 🇸🇮 Slovenija • 🇷🇸 Srbija<br>
                🇧🇦 BiH • 🇲🇪 Crna Gora • 🇲🇰 Makedonija<br>
                🇭🇺 Mađarska
              </p>
            </div>
          </div>
        </div>

        <!-- Quick Contact -->
        <div class="quick-contact">
          <h2>Brzi kontakt</h2>
          <p>Za hitne upite i tehničku podršku</p>
          <div class="quick-buttons">
            <a href="tel:+38512030700" class="quick-btn">
              <span class="btn-icon">📞</span>
              <span>Nazovite nas</span>
            </a>
            <a href="mailto:info@veda.hr" class="quick-btn">
              <span class="btn-icon">✉️</span>
              <span>Pošaljite Email</span>
            </a>
            <a href="https://wa.me/385912345678" target="_blank" class="quick-btn">
              <span class="btn-icon">💬</span>
              <span>WhatsApp</span>
            </a>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  phone: '',
  company: '',
  subject: '',
  message: ''
})

const isSubmitting = ref(false)
const submitMessage = ref('')
const submitSuccess = ref(false)

const handleSubmit = async () => {
  isSubmitting.value = true
  submitMessage.value = ''
  
  // Simulate form submission (replace with actual API call)
  setTimeout(() => {
    submitSuccess.value = true
    submitMessage.value = 'Hvala! Vaša poruka je uspješno poslana. Odgovorit ćemo vam u najkraćem roku.'
    isSubmitting.value = false
    
    // Reset form
    form.value = {
      name: '',
      email: '',
      phone: '',
      company: '',
      subject: '',
      message: ''
    }
    
    // Clear success message after 5 seconds
    setTimeout(() => {
      submitMessage.value = ''
    }, 5000)
  }, 1500)
}
</script>

<style scoped>
.contact-page {
  min-height: 100vh;
  background: #ffffff;
  padding-top: 68px;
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

/* Contact Section */
.contact-section {
  padding: clamp(50px, 8vw, 110px) 20px;
  background: #f7f7f7;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: clamp(32px, 5vw, 60px);
  margin-bottom: clamp(50px, 8vw, 80px);
}

/* Form Container */
.form-container {
  background: #ffffff;
  padding: clamp(32px, 5vw, 48px);
  border-radius: 12px;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
}

.form-title {
  margin: 0 0 28px;
  font-size: clamp(24px, 3vw, 32px);
  font-weight: 800;
  color: #0f1419;
  letter-spacing: -0.01em;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-size: 14px;
  font-weight: 700;
  color: #0f1419;
  letter-spacing: 0.02em;
}

.form-group input,
.form-group select,
.form-group textarea {
  padding: 14px 16px;
  border: 2px solid rgba(15, 20, 25, 0.12);
  border-radius: 8px;
  font-size: 15px;
  font-family: inherit;
  color: #0f1419;
  background: #ffffff;
  transition: all 0.2s ease;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: rgba(9, 22, 34, 0.4);
  box-shadow: 0 0 0 3px rgba(9, 22, 34, 0.05);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.submit-btn {
  padding: 16px 32px;
  background: linear-gradient(135deg, rgba(9, 22, 34, 0.95) 0%, rgba(30, 41, 59, 0.9) 100%);
  color: #ffffff;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 8px 20px rgba(9, 22, 34, 0.2);
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 12px 28px rgba(9, 22, 34, 0.3);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.submit-message {
  margin: 12px 0 0;
  padding: 14px 18px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  background: #fee;
  color: #c33;
  border-left: 3px solid #c33;
}

.submit-message.success {
  background: #efe;
  color: #3a3;
  border-left-color: #3a3;
}

/* Info Container */
.info-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.info-card {
  background: #ffffff;
  padding: 28px 24px;
  border-radius: 8px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
}

.info-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.1);
}

.info-card.highlight {
  background: linear-gradient(135deg, rgba(9, 22, 34, 0.04) 0%, rgba(30, 41, 59, 0.06) 100%);
  border: 2px solid rgba(9, 22, 34, 0.1);
}

.info-icon {
  font-size: 32px;
  margin-bottom: 12px;
}

.info-card h3 {
  margin: 0 0 12px;
  font-size: 18px;
  font-weight: 800;
  color: #0f1419;
}

.info-card p {
  margin: 0;
  font-size: 15px;
  line-height: 1.7;
  color: #5f6b76;
}

.info-card a {
  color: #0f1419;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.2s ease;
}

.info-card a:hover {
  color: rgba(9, 22, 34, 0.7);
}

.countries {
  font-size: 14px;
  line-height: 1.8;
}

/* Quick Contact */
.quick-contact {
  background: #ffffff;
  padding: clamp(40px, 6vw, 60px);
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
}

.quick-contact h2 {
  margin: 0 0 12px;
  font-size: clamp(26px, 4vw, 36px);
  font-weight: 800;
  color: #0f1419;
}

.quick-contact p {
  margin: 0 0 32px;
  font-size: 16px;
  color: #5f6b76;
}

.quick-buttons {
  display: flex;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
}

.quick-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 14px 24px;
  background: #f7f7f7;
  border: 2px solid rgba(9, 22, 34, 0.1);
  border-radius: 8px;
  color: #0f1419;
  text-decoration: none;
  font-weight: 700;
  font-size: 15px;
  transition: all 0.3s ease;
}

.quick-btn:hover {
  background: #ffffff;
  border-color: rgba(9, 22, 34, 0.3);
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
}

.btn-icon {
  font-size: 20px;
}

/* Responsive */
@media (max-width: 900px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 560px) {
  .form-container {
    padding: 28px 20px;
  }

  .quick-buttons {
    flex-direction: column;
  }

  .quick-btn {
    width: 100%;
    justify-content: center;
  }
}
</style>
