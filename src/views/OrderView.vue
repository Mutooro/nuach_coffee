<script setup>
import { ref } from 'vue'
import { 
  Phone, 
  Mail, 
  MapPin, 
  MessageCircle,
  CheckCircle,
  ArrowRight,
  Package,
  Coffee,
  Leaf,
  Users
} from 'lucide-vue-next'

const form = ref({
  name: '',
  company: '',
  email: '',
  phone: '',
  products: [],
  quantity: '',
  frequency: '',
  message: ''
})

const submitted = ref(false)

const productOptions = [
  'Arabica Bugisu AA',
  'Robusta SC1700',
  'NUACH House Blend',
  'Gift Sets',
  'Weekly Office Supply',
  'Hotel & Restaurant Supply',
  'White Label / Co-Roasting',
  'Training Services'
]

const frequencyOptions = [
  'One-off order',
  'Weekly supply',
  'Bi-weekly supply',
  'Monthly supply',
  'Other'
]

const handleSubmit = () => {
  submitted.value = true
}

const pricing = [
  { label: 'Arabica Bugisu AA', price: 'From UGX 15,000 (250g) | UGX 50,000/kg (B2B)' },
  { label: 'Robusta SC1700', price: 'From UGX 22,000 (500g) | UGX 40,000/kg (B2B)' },
  { label: 'House Blend', price: 'From UGX 23,000 (500g) | UGX 44,000/kg (B2B)' },
  { label: 'Volume B2B (10kg+/wk)', price: '10% discount on all products' },
  { label: 'Volume B2B (20kg+/wk)', price: '15% discount on all products' },
]

const whatsappNumber = '256759824245'
const whatsappMessage = encodeURIComponent('Hello NUACH Coffee, I would like to place an order / enquire about your products.')
</script>

<template>
  <div class="order-page">
    <!-- HERO -->
    <section class="hero" style="min-height: 55vh;">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1559056199-641a0ac8b55e?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-badge">Order &amp; Enquire</span>
        <h1>Place an <em>Order</em>.</h1>
        <p>Whether you need a single pack, a weekly office supply, or a full B2B supply agreement — fill in the form below and we'll respond within 24 hours.</p>
      </div>
    </section>

    <!-- MAIN CONTENT -->
    <section class="section order-section" style="background: var(--light);">
      <div class="container">
        <div class="order-layout">

          <!-- LEFT: FORM -->
          <div class="form-col">
            <div v-if="!submitted" class="order-form-wrapper">
              <h2 class="form-heading">Your Order Enquiry</h2>
              <p class="form-subtext">We respond within 24 hours. For urgent orders, reach us on WhatsApp.</p>

              <form @submit.prevent="handleSubmit" class="order-form">
                <div class="form-row">
                  <div class="form-group">
                    <label for="order-name">Full Name *</label>
                    <input id="order-name" type="text" v-model="form.name" class="form-input" placeholder="Jane Nakato" required />
                  </div>
                  <div class="form-group">
                    <label for="order-company">Company / Organisation</label>
                    <input id="order-company" type="text" v-model="form.company" class="form-input" placeholder="Optional" />
                  </div>
                </div>

                <div class="form-row">
                  <div class="form-group">
                    <label for="order-email">Email Address *</label>
                    <input id="order-email" type="email" v-model="form.email" class="form-input" placeholder="jane@company.com" required />
                  </div>
                  <div class="form-group">
                    <label for="order-phone">Phone Number</label>
                    <input id="order-phone" type="tel" v-model="form.phone" class="form-input" placeholder="+256 7XX XXX XXX" />
                  </div>
                </div>

                <div class="form-group">
                  <label>Products of Interest *</label>
                  <div class="product-checkboxes">
                    <label v-for="option in productOptions" :key="option" class="checkbox-label">
                      <input type="checkbox" :value="option" v-model="form.products" />
                      <span class="checkbox-custom"></span>
                      {{ option }}
                    </label>
                  </div>
                </div>

                <div class="form-row">
                  <div class="form-group">
                    <label for="order-qty">Quantity (kg / packs / sets)</label>
                    <input id="order-qty" type="text" v-model="form.quantity" class="form-input" placeholder="e.g. 10kg or 6 packs" />
                  </div>
                  <div class="form-group">
                    <label for="order-freq">Delivery Frequency</label>
                    <select id="order-freq" v-model="form.frequency" class="form-input form-select">
                      <option value="" disabled>Select frequency</option>
                      <option v-for="f in frequencyOptions" :key="f" :value="f">{{ f }}</option>
                    </select>
                  </div>
                </div>

                <div class="form-group">
                  <label for="order-msg">Additional Details</label>
                  <textarea id="order-msg" v-model="form.message" rows="4" class="form-textarea" placeholder="Delivery address, special requirements, custom labelling, training enquiries..."></textarea>
                </div>

                <button type="submit" class="btn-primary form-submit-btn">
                  Send Enquiry <ArrowRight :size="18" />
                </button>
              </form>
            </div>

            <!-- Success State -->
            <div v-else class="submitted-state">
              <CheckCircle :size="60" class="success-icon" />
              <h2>Enquiry Received!</h2>
              <p>Thank you for reaching out. A member of the NUACH Coffee team will respond within 24 hours.</p>
              <p style="margin-top: 10px;">For urgent orders, contact us directly:</p>
              <div class="success-contacts">
                <a :href="`https://wa.me/${whatsappNumber}?text=${whatsappMessage}`" target="_blank" class="btn-primary" style="width: fit-content;" id="order-whatsapp-success">
                  <MessageCircle :size="18" /> Chat on WhatsApp
                </a>
              </div>
              <button @click="submitted = false" class="reset-btn">Submit Another Enquiry</button>
            </div>
          </div>

          <!-- RIGHT: INFO SIDEBAR -->
          <div class="info-col">
            <!-- Contact Details -->
            <div class="info-card">
              <h3 class="info-card-title">Contact Us Directly</h3>
              
              <div class="contact-item-order">
                <div class="contact-icon-wrap">
                  <Phone :size="18" />
                </div>
                <div>
                  <span class="contact-item-label">Call / WhatsApp</span>
                  <a href="tel:+256759824245" class="contact-item-value">0759 824 245</a>
                  <a href="tel:+256789307703" class="contact-item-value">0789 307 703</a>
                </div>
              </div>

              <div class="contact-item-order">
                <div class="contact-icon-wrap">
                  <MessageCircle :size="18" />
                </div>
                <div>
                  <span class="contact-item-label">WhatsApp Quick Order</span>
                  <a :href="`https://wa.me/${whatsappNumber}?text=${whatsappMessage}`" target="_blank" class="whatsapp-btn" id="order-whatsapp-sidebar">
                    Message Us on WhatsApp
                  </a>
                </div>
              </div>

              <div class="contact-item-order">
                <div class="contact-icon-wrap">
                  <Mail :size="18" />
                </div>
                <div>
                  <span class="contact-item-label">Email</span>
                  <a href="mailto:nuachagroenterprise@gmail.com" class="contact-item-value">nuachagroenterprise@gmail.com</a>
                </div>
              </div>

              <div class="contact-item-order">
                <div class="contact-icon-wrap">
                  <MapPin :size="18" />
                </div>
                <div>
                  <span class="contact-item-label">Roastery & Pickup</span>
                  <span class="contact-item-value">Nakawa, Kampala, Uganda</span>
                </div>
              </div>
            </div>

            <!-- Pricing Reference -->
            <div class="info-card pricing-card">
              <h3 class="info-card-title">Quick Pricing Reference</h3>
              <div class="pricing-list">
                <div v-for="item in pricing" :key="item.label" class="pricing-row">
                  <span class="pricing-label">{{ item.label }}</span>
                  <span class="pricing-value">{{ item.price }}</span>
                </div>
              </div>
              <p class="pricing-note">* All B2B prices are per kg. Volume discounts apply automatically to qualifying orders.</p>
            </div>

            <!-- What to Expect -->
            <div class="info-card expect-card">
              <h3 class="info-card-title">What Happens Next</h3>
              <div class="expect-steps">
                <div class="expect-step">
                  <span class="step-num">1</span>
                  <p>We receive your enquiry and review your requirements</p>
                </div>
                <div class="expect-step">
                  <span class="step-num">2</span>
                  <p>We respond within 24 hours with a quote or confirmation</p>
                </div>
                <div class="expect-step">
                  <span class="step-num">3</span>
                  <p>We roast fresh to your order and deliver across Kampala</p>
                </div>
                <div class="expect-step">
                  <span class="step-num">4</span>
                  <p>Your coffee arrives with lot documentation and roast date</p>
                </div>
              </div>
            </div>
          </div>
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

.order-layout {
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: 60px;
  align-items: start;
}

/* Form Styles */
.order-form-wrapper {
  background: #fff;
  padding: 50px;
  border-radius: 12px;
  box-shadow: 0 10px 50px rgba(0, 0, 0, 0.06);
}

.form-heading {
  font-family: var(--heading-font);
  font-size: 1.8rem;
  color: var(--irish-coffee);
  margin-bottom: 8px;
}

.form-subtext {
  color: var(--muted);
  font-size: 0.9rem;
  margin-bottom: 30px;
}

.order-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group label {
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--irish-coffee);
}

.form-input, .form-textarea, .form-select {
  padding: 12px 16px;
  border: 1.5px solid rgba(0, 0, 0, 0.1);
  border-radius: 6px;
  font-family: var(--body-font);
  font-size: 0.9rem;
  color: var(--dark);
  background: #fff;
  transition: border-color 0.3s;
  appearance: auto;
}

.form-input:focus, .form-textarea:focus, .form-select:focus {
  outline: none;
  border-color: var(--atlantis);
  box-shadow: 0 0 0 3px rgba(137, 198, 48, 0.08);
}

.form-textarea { resize: vertical; }

/* Product Checkboxes */
.product-checkboxes {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-top: 4px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.88rem;
  cursor: pointer;
  color: var(--dark);
  padding: 8px 12px;
  border-radius: 6px;
  border: 1.5px solid rgba(0,0,0,0.08);
  transition: all 0.2s;
}

.checkbox-label:has(input:checked) {
  border-color: var(--atlantis);
  background: rgba(137, 198, 48, 0.05);
}

.checkbox-label input[type="checkbox"] {
  accent-color: var(--atlantis);
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.form-submit-btn {
  width: 100%;
  justify-content: center;
  border: none;
  cursor: pointer;
  font-size: 1rem;
  padding: 16px;
}

/* Submitted State */
.submitted-state {
  background: #fff;
  padding: 60px 50px;
  border-radius: 12px;
  box-shadow: 0 10px 50px rgba(0, 0, 0, 0.06);
  text-align: center;
}

.success-icon {
  color: var(--atlantis);
  margin-bottom: 20px;
}

.submitted-state h2 {
  font-family: var(--heading-font);
  font-size: 2rem;
  color: var(--irish-coffee);
  margin-bottom: 15px;
}

.submitted-state p {
  color: var(--muted);
  line-height: 1.6;
}

.success-contacts {
  display: flex;
  justify-content: center;
  margin: 25px 0;
}

.reset-btn {
  background: none;
  border: none;
  color: var(--muted);
  font-size: 0.85rem;
  cursor: pointer;
  text-decoration: underline;
  font-family: var(--body-font);
}

/* Info Sidebar */
.info-col {
  display: flex;
  flex-direction: column;
  gap: 24px;
  position: sticky;
  top: 100px;
}

.info-card {
  background: #fff;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.info-card-title {
  font-family: var(--heading-font);
  font-size: 1.1rem;
  color: var(--irish-coffee);
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 2px solid rgba(137, 198, 48, 0.2);
}

.contact-item-order {
  display: flex;
  gap: 14px;
  margin-bottom: 20px;
  align-items: flex-start;
}

.contact-icon-wrap {
  width: 36px;
  height: 36px;
  background: rgba(137, 198, 48, 0.1);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--atlantis);
  flex-shrink: 0;
}

.contact-item-label {
  display: block;
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--muted);
  margin-bottom: 4px;
  font-weight: 700;
}

.contact-item-value {
  display: block;
  font-weight: 600;
  font-size: 0.9rem;
  color: var(--irish-coffee);
  text-decoration: none;
  line-height: 1.6;
  transition: color 0.2s;
}

.contact-item-value:hover {
  color: var(--atlantis);
}

.whatsapp-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: #25D366;
  color: #fff;
  padding: 8px 16px;
  border-radius: 6px;
  font-size: 0.82rem;
  font-weight: 700;
  text-decoration: none;
  transition: all 0.3s;
  margin-top: 4px;
}

.whatsapp-btn:hover {
  background: #128C7E;
  transform: translateY(-1px);
}

/* Pricing Card */
.pricing-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 14px;
}

.pricing-row {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(0,0,0,0.05);
}

.pricing-row:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.pricing-label {
  font-size: 0.82rem;
  font-weight: 700;
  color: var(--irish-coffee);
}

.pricing-value {
  font-size: 0.82rem;
  color: var(--muted);
}

.pricing-note {
  font-size: 0.75rem;
  color: var(--muted);
  font-style: italic;
}

/* Expect Steps */
.expect-steps {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.expect-step {
  display: flex;
  gap: 14px;
  align-items: flex-start;
}

.step-num {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: var(--atlantis);
  color: var(--irish-coffee);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 800;
  font-size: 0.8rem;
  flex-shrink: 0;
}

.expect-step p {
  font-size: 0.88rem;
  color: var(--muted);
  line-height: 1.5;
  padding-top: 4px;
}

/* Responsive */
@media (max-width: 1024px) {
  .order-layout {
    grid-template-columns: 1fr;
  }
  .info-col {
    position: static;
  }
}

@media (max-width: 768px) {
  .container { padding: 0 20px; }
  .order-form-wrapper { padding: 30px 20px; }
  .form-row { grid-template-columns: 1fr; }
  .product-checkboxes { grid-template-columns: 1fr; }
  .section { padding: 60px 0; }
}
</style>
