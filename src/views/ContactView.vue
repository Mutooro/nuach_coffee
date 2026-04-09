<script setup>
import { 
  MapPin, 
  Mail, 
  User,
  Phone,
  MessageCircle
} from 'lucide-vue-next'

const contact = [
  { label: 'Address', value: 'Nakawa, Kampala, Uganda', icon: MapPin },
  { label: 'Email', value: 'nuachagroenterprise@gmail.com', icon: Mail },
  { label: 'Phone', value: '0759 824 245 / 0789 307 703', icon: Phone },
  { label: 'Founder', value: 'Nakayiwa Joanita', icon: User }
]

const whatsappNumber = '256759824245'
const whatsappMessage = encodeURIComponent('Hello NUACH Coffee, I would like to enquire about your products and services.')
</script>

<template>
  <div class="contact-page">
    <section class="hero" style="min-height: 60vh;">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1447933631397-8472d1cd2a3b?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-badge">Get in Touch</span>
        <h1>Connect with <em>Purpose</em>.</h1>
        <p>Whether you're looking for B2B supply, farmer education, or retail coffee, we're here to share the story.</p>
      </div>
    </section>

    <section class="section contact-section" style="background: var(--light); ">
      <div class="container contact-container">
        <div class="contact-info">
          <span class="section-label">Connect</span>
          <h2 class="section-title">Reach out to <em>NUACH</em></h2>
          <p class="contact-intro">If you're in doubt about any procedure or looking for our products, we typically respond within 24 hours.</p>
          
          <div class="contact-list">
            <div v-for="c in contact" :key="c.label" class="contact-item">
              <component :is="c.icon" class="contact-icon" :size="24" />
              <div>
                <h4 class="contact-label">{{ c.label }}</h4>
                <p class="contact-value">{{ c.value }}</p>
              </div>
            </div>
          </div>

          <a 
            :href="`https://wa.me/${whatsappNumber}?text=${whatsappMessage}`"
            target="_blank"
            class="whatsapp-contact-btn"
          >
            <MessageCircle :size="20" />
            Chat on WhatsApp
          </a>
        </div>

        <div class="contact-form-wrapper">
          <form @submit.prevent>
             <div class="form-row">
                <div class="form-group">
                  <label>Name</label>
                  <input type="text" class="form-input">
                </div>
                <div class="form-group">
                  <label>Email</label>
                  <input type="email" class="form-input">
                </div>
             </div>
             <div class="form-group mb-30">
                <label>Message</label>
                <textarea rows="5" class="form-textarea"></textarea>
             </div>
             <button class="btn-primary form-submit">Send Message</button>
          </form>
        </div>
      </div>
    </section>
  </div>
</template>
<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
}

.contact-container {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 100px;
  align-items: start;
}

.contact-intro {
  margin-bottom: 40px;
  color: var(--muted);
  line-height: 1.8;
}

.contact-list {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.contact-item {
  display: flex;
  gap: 20px;
  align-items: center;
}

.contact-icon {
  font-size: 1.5rem;
  color: var(--atlantis);
  width: 30px;
}

.contact-label {
  font-size: 0.9rem;
  color: var(--irish-coffee);
  opacity: 0.7;
  text-transform: uppercase;
}

.contact-value {
  font-weight: 600;
}

.contact-form-wrapper {
  padding: 60px;
  background: var(--off-white);
  border-radius: 8px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  font-size: 0.8rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.form-input, .form-textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: #fff;
  font-family: inherit;
}

.mb-30 {
  margin-bottom: 30px;
}

.form-submit {
  width: 100%;
  justify-content: center;
  border: none;
  cursor: pointer;
}

@media (max-width: 1024px) {
  .contact-container {
    gap: 50px;
  }
  .contact-form-wrapper {
    padding: 40px;
  }
}

.whatsapp-contact-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: #25D366;
  color: #fff;
  padding: 12px 24px;
  border-radius: 6px;
  font-weight: 700;
  font-size: 0.9rem;
  text-decoration: none;
  margin-top: 30px;
  transition: all 0.3s;
}

.whatsapp-contact-btn:hover {
  background: #128C7E;
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .whatsapp-contact-btn {
    width: 100%;
    justify-content: center;
    margin-top: 20px;
  }
  .container { padding: 0 20px; }
  .contact-container {
    grid-template-columns: 1fr;
    gap: 60px;
  }
  .form-row {
    grid-template-columns: 1fr;
  }
  .contact-section {
    padding: 60px 0 !important;
  }
}
</style>
