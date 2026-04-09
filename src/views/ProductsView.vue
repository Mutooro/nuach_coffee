<script setup>
import { ref } from 'vue'
import { 
  ArrowRight, 
  Mountain, 
  Droplets, 
  Leaf, 
  Award, 
  Package,
  Gift,
  MapPin,
  Thermometer,
  Bean,
  ShieldCheck,
  Coffee
} from 'lucide-vue-next'

const activeProduct = ref(null)

const products = [
  {
    id: 'arabica',
    name: 'Arabica Bugisu AA',
    subtitle: 'Single Origin',
    region: 'Mt. Elgon, Kapchorwa, Uganda',
    altitude: '1,800m+',
    soil: 'Volcanic soil',
    fromPrice: '15,000',
    image: 'https://images.unsplash.com/photo-1559056199-641a0ac8b55e?auto=format&fit=crop&q=80',
    description: "Uganda's flagship specialty Arabica, grown on the slopes of Mt. Elgon in Kapchorwa at altitudes above 1,800 metres. The volcanic soil and bimodal rainfall produce a coffee with bright acidity, caramel sweetness, and a complex fruit character that is among the most distinctive in East Africa. Roasted to medium profile in Nakawa, cupped every batch.",
    packs: [
      { size: '250g', price: '15,000' },
      { size: '500g', price: '25,000' },
      { size: '1kg', price: '50,000' }
    ],
    roastLevel: 'Medium — expressed as filter, pour-over, or espresso',
    flavours: ['Caramel', 'Stone Fruit', 'Citrus Brightness', 'Clean Finish'],
    traceability: 'Full lot documentation from farm to roast date included on label',
    certification: 'Cupped and graded by CQI Certified Q Robusta Grader',
    minOrder: 'Single pack (retail) | 5kg per delivery (B2B weekly supply)',
    accent: 'var(--atlantis)'
  },
  {
    id: 'robusta',
    name: 'Robusta SC1700',
    subtitle: 'Single Origin',
    region: 'Greater Masaka, Uganda',
    altitude: 'Screen 17+',
    soil: 'Lake Victoria basin',
    fromPrice: '22,000',
    image: 'https://images.unsplash.com/photo-1611854779393-1b2da9d400fe?auto=format&fit=crop&q=80',
    description: "Uganda's premium-grade large-screen Robusta from the Greater Masaka region, grown in the fertile soils of the Lake Victoria basin. SC1700 denotes Screen 17 and above — the largest, most densely developed beans that produce exceptional body, persistent crema, and the deep chocolate and earthy-sweet notes that make Fine Robusta irreplaceable in premium espresso.",
    packs: [
      { size: '500g', price: '22,000' },
      { size: '1kg', price: '40,000' }
    ],
    roastLevel: 'Medium — designed for espresso, moka pot, and French press',
    flavours: ['Dark Chocolate', 'Roasted Nuts', 'Full Body', 'Lingering Sweetness'],
    caffeine: 'Approximately 2.7% — approximately double Arabica content',
    traceability: 'Full lot documentation from region to roast date',
    certification: 'Cupped and graded by CQI Certified Q Robusta Grader',
    accent: '#8B6914'
  },
  {
    id: 'blend',
    name: 'NUACH House Blend',
    subtitle: 'Arabica Bugisu AA + Robusta SC1700',
    region: 'Developed in Nakawa',
    altitude: 'Multi-origin',
    soil: 'All-day drinker',
    fromPrice: '23,000',
    image: 'https://images.unsplash.com/photo-1514432324607-a09d9b4aefda?auto=format&fit=crop&q=80',
    description: "A carefully developed blend combining the brightness and sweetness of Mt. Elgon Arabica with the body and crema power of Masaka Robusta. The House Blend is designed for offices, hotels, and cafes that want a consistent, approachable, premium cup that suits all palates — from specialty enthusiasts to everyday coffee drinkers.",
    packs: [
      { size: '500g', price: '23,000' },
      { size: '1kg', price: '44,000' }
    ],
    roastLevel: 'Medium — versatile for all brewing methods',
    flavours: ['Balanced Sweetness', 'Smooth Body', 'Chocolate Base', 'Clean Finish'],
    blendRatio: 'Approximately 70% Arabica / 30% Robusta — adjusted seasonally',
    bestFor: 'Office supply, hotel buffet, cafe all-day service, gift sets',
    accent: 'var(--irish-coffee)'
  }
]

const giftSets = [
  {
    name: 'Starter Gift Set',
    price: '38,000',
    contents: '250g Arabica AA + 250g Robusta SC1700 + origin cards',
    icon: Gift
  },
  {
    name: 'Premium Gift Set',
    price: '65,000',
    contents: '500g Arabica AA + 500g House Blend + branded tote bag',
    icon: Package
  },
  {
    name: 'Corporate Gift Set',
    price: '90,000',
    contents: '1kg Arabica AA + 500g Robusta + brewing guide + custom message',
    icon: Award
  }
]

const toggleProduct = (id) => {
  activeProduct.value = activeProduct.value === id ? null : id
}
</script>

<template>
  <div class="products-page">
    <!-- HERO -->
    <section class="hero" style="min-height: 60vh;">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1447933601403-0c6688de566e?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-badge">Our Coffee</span>
        <h1>Roasted with <em>Purpose</em>.</h1>
        <p>Two exceptional Ugandan origins — Arabica Bugisu AA from the slopes of Mt. Elgon and Robusta SC1700 from the Greater Masaka region. Every product roasted fresh, cupped, and approved before packing.</p>
      </div>
    </section>

    <!-- PRODUCT PROMISE BAR -->
    <div class="promise-bar">
      <div class="promise-item">
        <ShieldCheck :size="20" />
        <span>CQI Q-Grader Approved</span>
      </div>
      <div class="promise-item">
        <MapPin :size="20" />
        <span>100% Ugandan Origin</span>
      </div>
      <div class="promise-item">
        <Leaf :size="20" />
        <span>Roasted Fresh in Nakawa</span>
      </div>
      <div class="promise-item">
        <Award :size="20" />
        <span>Full Lot Traceability</span>
      </div>
    </div>

    <!-- CORE PRODUCTS -->
    <section class="section products-section">
      <div class="container">
        <div class="section-head" style="text-align: center; margin-bottom: 60px;">
          <span class="section-label">Core Range</span>
          <h2 class="section-title">Single Origins & <em>House Blend</em></h2>
          <p class="section-subtitle">Every product is roasted fresh at the Nakawa facility, cupped and approved by a CQI Certified Q Robusta Grader before packing, and delivered with full lot traceability documentation.</p>
        </div>

        <div class="product-showcase" v-for="(product, index) in products" :key="product.id">
          <div class="product-card-large" :class="{ 'reversed': index % 2 !== 0 }">
            <div class="product-image-col">
              <div class="product-image-wrapper">
                <img :src="product.image" :alt="product.name" />
                <div class="product-price-badge">
                  <span class="price-from">From UGX</span>
                  <span class="price-amount">{{ product.fromPrice }}</span>
                </div>
              </div>
            </div>

            <div class="product-info-col">
              <span class="product-origin-tag">
                <MapPin :size="14" />
                {{ product.region }}
              </span>
              <h3 class="product-name">{{ product.name }}</h3>
              <p class="product-subtitle-text">{{ product.subtitle }}</p>
              <p class="product-description">{{ product.description }}</p>

              <!-- Flavour Tags -->
              <div class="flavour-tags">
                <span v-for="f in product.flavours" :key="f" class="flavour-tag">{{ f }}</span>
              </div>

              <!-- Specs Grid -->
              <div class="specs-grid">
                <div class="spec-item">
                  <Thermometer :size="16" />
                  <div>
                    <strong>Roast Level</strong>
                    <span>{{ product.roastLevel }}</span>
                  </div>
                </div>
                <div class="spec-item">
                  <ShieldCheck :size="16" />
                  <div>
                    <strong>Certification</strong>
                    <span>{{ product.certification }}</span>
                  </div>
                </div>
                <div v-if="product.caffeine" class="spec-item">
                  <Coffee :size="16" />
                  <div>
                    <strong>Caffeine</strong>
                    <span>{{ product.caffeine }}</span>
                  </div>
                </div>
                <div v-if="product.blendRatio" class="spec-item">
                  <Droplets :size="16" />
                  <div>
                    <strong>Blend Ratio</strong>
                    <span>{{ product.blendRatio }}</span>
                  </div>
                </div>
              </div>

              <!-- Pack Sizes -->
              <div class="pack-sizes">
                <h4>Pack Sizes & Pricing (UGX)</h4>
                <div class="pack-options">
                  <div v-for="pack in product.packs" :key="pack.size" class="pack-chip">
                    <span class="pack-weight">{{ pack.size }}</span>
                    <span class="pack-price">{{ pack.price }}</span>
                  </div>
                </div>
              </div>

              <router-link to="/order" class="btn-primary product-cta">
                Order Now <ArrowRight :size="18" />
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- GIFT SETS -->
    <section class="section gift-section" style="background: var(--irish-coffee); color: #fff;">
      <div class="container">
        <div class="section-head" style="text-align: center; margin-bottom: 60px;">
          <span class="section-label" style="color: var(--atlantis);">Curated Collections</span>
          <h2 class="section-title" style="color: #fff;">Gift Sets & <em>Presentation Packs</em></h2>
          <p style="color: rgba(255,255,255,0.7); max-width: 700px; margin: 0 auto;">Curated for corporate gifting, events, and premium retail. Custom branding available for orders of 20 sets or more. Lead time: 5 working days.</p>
        </div>

        <div class="gift-grid">
          <div v-for="gift in giftSets" :key="gift.name" class="gift-card">
            <div class="gift-icon">
              <component :is="gift.icon" :size="36" />
            </div>
            <h3 class="gift-name">{{ gift.name }}</h3>
            <p class="gift-contents">{{ gift.contents }}</p>
            <div class="gift-price">
              <span class="gift-price-label">UGX</span>
              <span class="gift-price-amount">{{ gift.price }}</span>
            </div>
            <router-link to="/order" class="btn-gift-order">Order This Set</router-link>
          </div>
        </div>
      </div>
    </section>

    <!-- B2B CTA -->
    <div class="cta-banner">
      <h2>Need <em>bulk supply</em> for your office, hotel, or cafe?</h2>
      <p style="color: rgba(255,255,255,0.7); margin-bottom: 30px; font-size: 1.1rem;">Volume discounts: 10% on orders above 10kg/week | 15% on orders above 20kg/week</p>
      <div class="cta-actions">
        <router-link to="/order" class="btn-primary">Place a Bulk Order</router-link>
        <router-link to="/services" class="btn-outline">View B2B Services</router-link>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
}

.section-subtitle {
  max-width: 750px;
  margin: 0 auto;
  color: var(--muted);
  font-size: 1.05rem;
  line-height: 1.7;
}

/* Promise Bar */
.promise-bar {
  background: var(--off-white);
  padding: 24px 80px;
  display: flex;
  justify-content: center;
  gap: 50px;
  flex-wrap: wrap;
  border-bottom: 1px solid rgba(137, 198, 48, 0.15);
}

.promise-item {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--irish-coffee);
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.promise-item svg {
  color: var(--atlantis);
}

/* Product Showcase */
.product-showcase {
  margin-bottom: 100px;
}

.product-showcase:last-child {
  margin-bottom: 0;
}

.product-card-large {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 80px;
  align-items: center;
}

.product-card-large.reversed {
  direction: rtl;
}

.product-card-large.reversed > * {
  direction: ltr;
}

.product-image-wrapper {
  position: relative;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.12);
}

.product-image-wrapper img {
  width: 100%;
  height: 500px;
  object-fit: cover;
  display: block;
  transition: transform 0.6s ease;
}

.product-image-wrapper:hover img {
  transform: scale(1.03);
}

.product-price-badge {
  position: absolute;
  bottom: 20px;
  right: 20px;
  background: var(--irish-coffee);
  color: #fff;
  padding: 12px 20px;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  align-items: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.price-from {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  opacity: 0.8;
}

.price-amount {
  font-family: var(--heading-font);
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--atlantis);
}

.product-origin-tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: var(--atlantis);
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 12px;
}

.product-name {
  font-family: var(--heading-font);
  font-size: 2.2rem;
  color: var(--irish-coffee);
  margin-bottom: 6px;
  line-height: 1.2;
}

.product-subtitle-text {
  font-size: 0.95rem;
  color: var(--muted);
  margin-bottom: 20px;
  font-style: italic;
}

.product-description {
  font-size: 0.95rem;
  line-height: 1.7;
  color: var(--muted);
  margin-bottom: 24px;
}

/* Flavour Tags */
.flavour-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 28px;
}

.flavour-tag {
  background: rgba(137, 198, 48, 0.1);
  color: var(--irish-coffee);
  padding: 6px 16px;
  border-radius: 30px;
  font-size: 0.8rem;
  font-weight: 600;
  border: 1px solid rgba(137, 198, 48, 0.25);
}

/* Specs Grid */
.specs-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 28px;
}

.spec-item {
  display: flex;
  gap: 10px;
  align-items: flex-start;
}

.spec-item svg {
  color: var(--atlantis);
  margin-top: 2px;
  flex-shrink: 0;
}

.spec-item strong {
  display: block;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--irish-coffee);
  margin-bottom: 2px;
}

.spec-item span {
  font-size: 0.82rem;
  color: var(--muted);
  line-height: 1.4;
}

/* Pack Sizes */
.pack-sizes {
  margin-bottom: 30px;
}

.pack-sizes h4 {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--irish-coffee);
  margin-bottom: 12px;
  font-weight: 700;
}

.pack-options {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.pack-chip {
  background: var(--off-white);
  border: 2px solid rgba(137, 198, 48, 0.2);
  border-radius: 8px;
  padding: 12px 20px;
  text-align: center;
  transition: all 0.3s var(--ease);
  min-width: 100px;
}

.pack-chip:hover {
  border-color: var(--atlantis);
  box-shadow: 0 4px 15px rgba(137, 198, 48, 0.15);
}

.pack-weight {
  display: block;
  font-weight: 700;
  font-size: 0.95rem;
  color: var(--irish-coffee);
  margin-bottom: 4px;
}

.pack-price {
  display: block;
  font-size: 0.85rem;
  color: var(--atlantis);
  font-weight: 600;
}

.product-cta {
  width: fit-content;
}

/* Gift Section */
.gift-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.gift-card {
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  padding: 40px 30px;
  text-align: center;
  transition: all 0.4s var(--ease);
}

.gift-card:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-6px);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.2);
}

.gift-icon {
  color: var(--atlantis);
  margin-bottom: 20px;
}

.gift-name {
  font-family: var(--heading-font);
  font-size: 1.3rem;
  margin-bottom: 15px;
  color: #fff;
}

.gift-contents {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.65);
  line-height: 1.6;
  margin-bottom: 25px;
}

.gift-price {
  margin-bottom: 25px;
}

.gift-price-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  opacity: 0.65;
  display: block;
}

.gift-price-amount {
  font-family: var(--heading-font);
  font-size: 2rem;
  font-weight: 700;
  color: var(--atlantis);
}

.btn-gift-order {
  display: inline-flex;
  align-items: center;
  padding: 10px 28px;
  background: rgba(137, 198, 48, 0.15);
  border: 1px solid rgba(137, 198, 48, 0.3);
  color: var(--atlantis);
  border-radius: 4px;
  font-weight: 600;
  font-size: 0.85rem;
  text-decoration: none;
  transition: all 0.3s;
}

.btn-gift-order:hover {
  background: var(--atlantis);
  color: var(--irish-coffee);
}

/* Responsive */
@media (max-width: 1024px) {
  .product-card-large {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .product-card-large.reversed {
    direction: ltr;
  }
  .gift-grid {
    grid-template-columns: 1fr 1fr;
  }
  .promise-bar {
    padding: 24px 40px;
    gap: 30px;
  }
}

@media (max-width: 768px) {
  .container { padding: 0 20px; }
  .promise-bar {
    padding: 24px 20px;
    gap: 16px;
    flex-direction: column;
    align-items: flex-start;
  }
  .product-image-wrapper img {
    height: 300px;
  }
  .product-name {
    font-size: 1.75rem;
    margin-bottom: 8px;
  }
  .product-card-large {
    gap: 24px;
    margin-bottom: 40px;
  }
  .specs-grid {
    grid-template-columns: 1fr;
    gap: 12px;
  }
  .gift-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  .section {
    padding: 50px 0;
  }
  .product-showcase {
    margin-bottom: 60px;
    padding-bottom: 40px;
    border-bottom: 1px solid rgba(0,0,0,0.05);
  }
  .product-showcase:last-child {
    border-bottom: none;
    margin-bottom: 0;
  }
}
</style>
