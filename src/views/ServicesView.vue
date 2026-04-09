<script setup>
import { ref } from 'vue'
import { 
  Building2, Hotel, Layers, BookOpen,
  Coffee, Leaf, Award, Users, Globe, FlaskConical,
  CheckCircle, ArrowRight, Clock, Truck, FileText,
  Music, ChevronDown
} from 'lucide-vue-next'

const activeSupply = ref(null)
const activeTraining = ref(null)

const b2bServices = [
  {
    id: 'office',
    icon: Building2,
    title: 'Weekly Office Coffee Supply',
    tag: 'From UGX 40,000/kg',
    summary: 'Freshly roasted coffee delivered to your office every week. No minimum contract.',
    description: "A standing weekly supply of freshly roasted NUACH Coffee delivered to Kampala offices. Each delivery arrives with the roast date printed on the label, ensuring staff and visitors are always drinking coffee roasted within the past 7 days — not months-old stock from a warehouse.",
    bullets: [
      'Products: Arabica AA, Robusta SC1700, House Blend, or mixed',
      'Minimum weekly order: 5kg (approximately 80–100 cups)',
      'UGX 50,000/kg Arabica | UGX 40,000/kg Robusta | UGX 44,000/kg Blend',
      '10% discount on orders above 10kg/week | 15% above 20kg/week',
      'Same-day or next-day delivery across Kampala',
      'Invoice on delivery — MTN Business, Airtel Business, bank transfer',
      'No minimum contract — cancel or pause anytime with 7 days notice'
    ]
  },
  {
    id: 'hotel',
    icon: Hotel,
    title: 'Hotel & Restaurant Premium Supply',
    tag: 'From UGX 50,000/kg',
    summary: 'Traceable specialty coffee for guest-facing service. Custom hotel label available.',
    description: "A premium supply programme designed for 3-star and above hotels, boutique lodges, and quality restaurants. Includes full traceability documentation, cupping reports for each lot, and optional custom-branded packaging carrying the hotel's name alongside the NUACH Coffee origin story.",
    bullets: [
      'Products: Arabica AA, Robusta SC1700, House Blend, or custom hotel blend',
      'Custom hotel label at no extra cost for orders above 10kg/week',
      'Monthly supply reports: cupping scores, origin details, roast dates',
      'Complimentary barista orientation session once per year',
      'Minimum: 10kg/week for custom label programme',
      '2-week trial supply at standard pricing, no long-term commitment required'
    ]
  },
  {
    id: 'whitelabel',
    icon: Layers,
    title: 'White Label / Co-Roasting Service',
    tag: 'From UGX 35,000/kg + green bean',
    summary: 'Your brand on our coffee — roasted and packed to your specification in Nakawa.',
    description: "NUACH Coffee offers a white-label roasting and packaging service for cafes, hotels, and retail brands that want to sell Uganda specialty coffee under their own brand name. The client provides the brand identity; NUACH Coffee provides the sourcing, Q-grader quality assurance, roasting, and packing.",
    bullets: [
      'Available origins: Arabica Bugisu AA and Robusta SC1700',
      'Roast profile developed to client specification with sample cupping',
      'Minimum batch: 10kg per roasting run',
      'Client supplies branded packaging or uses NUACH neutral packs with sticker',
      'UGX 35,000/kg roasting + packing fee (green bean cost separate)',
      'Lead time: 5 working days from confirmed order to delivery',
      'Full confidentiality — client brand identity is not shared'
    ]
  },
  {
    id: 'ngo',
    icon: Globe,
    title: 'NGO & Institutional Supply',
    tag: 'Pricing on application',
    summary: 'Ethical sourcing, full documentation, competitive pricing for the development sector.',
    description: "A supply programme tailored for NGOs, UN agencies, government institutions, and development organisations that require documented ethical sourcing, invoice compliance with institutional procurement procedures, and regular supply reporting.",
    bullets: [
      'Full range at institutional pricing (negotiated by volume and contract length)',
      'All procurement compliance documents available — company reg, TIN, CQI cert',
      'Monthly written supply report with cupping scores and lot documentation',
      'Standard 30-day invoicing | 45-day available for institutional procurement cycles',
      'Existing supply agreements available as references upon request',
      'Minimum order: 10kg per delivery for institutional supply programme'
    ]
  }
]

const trainingServices = [
  {
    id: 'cupping',
    icon: FlaskConical,
    title: 'Coffee Cupping & Sensory Training',
    price: 'UGX 150,000/group',
    audience: 'Hotel F&B teams, cafe staff, corporate teams, coffee enthusiasts',
    format: '2-hour group session, up to 12 participants',
    summary: 'Learn to taste the difference. A structured cupping session using the SCA cupping protocol.',
    bullets: [
      'SCA cupping protocol, flavour wheel, quality scoring, origin storytelling',
      'Full cupping flight of 4–6 coffees',
      'Tasting notes guide + NUACH Coffee certificate of participation',
      'UGX 20,000 per person for open monthly sessions at Nakawa facility',
      'Private sessions by appointment',
      'Location: NUACH Nakawa facility or client premises'
    ]
  },
  {
    id: 'barista',
    icon: Coffee,
    title: 'Barista Origin Storytelling Workshop',
    price: 'UGX 120,000/session',
    audience: 'Hotel F&B teams, cafe baristas, restaurant waitstaff',
    format: '90-minute session, up to 15 participants',
    summary: 'Teach your team to tell the coffee story confidently and accurately.',
    bullets: [
      'Origin geography: Mt. Elgon and Greater Masaka',
      'Processing methods for each product',
      'Correct brewing parameters for each roast',
      'Guest conversation scripts for answering origin questions',
      'Printed brewing guide + origin story reference card per participant',
      'Complimentary once per year for active weekly supply clients'
    ]
  },
  {
    id: 'farmer',
    icon: Leaf,
    title: 'Fine Robusta Farmer Training Programme',
    price: 'UGX 2,500,000–4,000,000/cohort',
    audience: 'Smallholder farmers, cooperatives, agricultural extension officers',
    format: '3-day intensive or 5-week modular, up to 30 farmers',
    summary: 'Aligned with MAAIF national curriculum. Transforming farm-level quality at scale.',
    bullets: [
      '5 modules: agronomy, post-harvest processing, drying & milling, sensory evaluation, market skills',
      'Natural, honey, washed, and anaerobic processing protocols covered',
      'Location: Farm or cooperative premises + Nakawa cupping sessions',
      'UGX 2,500,000 per cohort (3-day intensive)',
      'UGX 4,000,000 per cohort (5-week modular)',
      'NUACH Coffee certificate of completion — CQI credential endorsed',
      'Available for NGO, donor, and government programme procurement'
    ]
  },
  {
    id: 'corporate',
    icon: Users,
    title: 'Corporate Coffee Experience',
    price: 'UGX 50,000/person',
    audience: 'Corporate teams, NGO teams, HR events, university groups',
    format: '3-hour guided experience, 8–30 participants',
    summary: 'Immersive team-building through specialty coffee — roasting demo, cupping, brewing challenge.',
    bullets: [
      'Uganda coffee origin story + roasting demonstration',
      'Cupping session + barista brewing challenge competition',
      'Minimum 10 participants | special rates for groups above 20',
      'Welcome pack per participant',
      'Certificate + take-home 250g NUACH Coffee',
      'NUACH Nakawa facility (preferred) or client premises',
      'Ideal for: corporate team days, staff appreciation, NGO retreats'
    ]
  }
]

const toggleSupply = (id) => {
  activeSupply.value = activeSupply.value === id ? null : id
}

const toggleTraining = (id) => {
  activeTraining.value = activeTraining.value === id ? null : id
}
</script>

<template>
  <div class="services-page">
    <!-- HERO -->
    <section class="hero" style="min-height: 60vh;">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1498804103079-a6351b050096?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-badge">Services</span>
        <h1>Built for <em>Businesses</em>.</h1>
        <p>From weekly office supply to white-label co-roasting, hotel programmes, institutional procurement, and structured training — every service is built around consistent quality and full traceability.</p>
      </div>
    </section>

    <!-- B2B SUPPLY SECTION -->
    <section class="section" style="background: var(--light);">
      <div class="container">
        <div class="section-head" style="text-align: center; max-width: 700px; margin: 0 auto 60px;">
          <span class="section-label">B2B Supply</span>
          <h2 class="section-title">Supply Programmes for <em>Every Business</em></h2>
          <p class="section-sub">Four structured supply tiers — designed for offices, hotels, white-label brands, and institutional buyers. All include full lot traceability and invoice documentation.</p>
        </div>

        <div class="service-accordions">
          <div 
            v-for="svc in b2bServices" 
            :key="svc.id" 
            class="service-accordion"
            :class="{ 'is-open': activeSupply === svc.id }"
          >
            <button class="accordion-trigger" @click="toggleSupply(svc.id)">
              <div class="accordion-trigger-left">
                <div class="accordion-icon-wrap">
                  <component :is="svc.icon" :size="24" />
                </div>
                <div>
                  <h3 class="accordion-title">{{ svc.title }}</h3>
                  <p class="accordion-summary">{{ svc.summary }}</p>
                </div>
              </div>
              <div class="accordion-trigger-right">
                <span class="accordion-price">{{ svc.tag }}</span>
                <ChevronDown :size="20" class="accordion-chevron" />
              </div>
            </button>

            <transition name="accordion">
              <div v-if="activeSupply === svc.id" class="accordion-body">
                <p class="accordion-desc">{{ svc.description }}</p>
                <ul class="service-bullets">
                  <li v-for="b in svc.bullets" :key="b">
                    <CheckCircle :size="16" />
                    <span>{{ b }}</span>
                  </li>
                </ul>
                <router-link to="/order" class="btn-primary accordion-cta">
                  Enquire About This Service <ArrowRight :size="16" />
                </router-link>
              </div>
            </transition>
          </div>
        </div>
      </div>
    </section>

    <!-- TRAINING SECTION -->
    <section class="section" style="background: var(--off-white);">
      <div class="container">
        <div class="section-head" style="text-align: center; max-width: 700px; margin: 0 auto 60px;">
          <span class="section-label">Training & Education</span>
          <h2 class="section-title">Learn the <em>Craft</em>.</h2>
          <p class="section-sub">Four training programmes facilitating coffee education across the value chain — from farm to cup. Led by CQI Certified Q Robusta Grader expertise.</p>
        </div>

        <div class="training-grid">
          <div 
            v-for="training in trainingServices" 
            :key="training.id"
            class="training-card"
            :class="{ 'is-open': activeTraining === training.id }"
          >
            <div class="training-card-top">
              <div class="training-icon">
                <component :is="training.icon" :size="32" />
              </div>
              <div class="training-card-header">
                <h3 class="training-title">{{ training.title }}</h3>
                <span class="training-price">{{ training.price }}</span>
              </div>
            </div>

            <div class="training-meta">
              <span class="meta-chip"><Users :size="12" /> {{ training.audience }}</span>
              <span class="meta-chip"><Clock :size="12" /> {{ training.format }}</span>
            </div>

            <p class="training-summary">{{ training.summary }}</p>

            <button class="training-toggle" @click="toggleTraining(training.id)">
              {{ activeTraining === training.id ? 'Show Less' : 'Show Full Details' }}
              <ChevronDown :size="16" :class="{ 'rotated': activeTraining === training.id }" />
            </button>

            <transition name="accordion">
              <div v-if="activeTraining === training.id" class="training-details">
                <ul class="service-bullets">
                  <li v-for="b in training.bullets" :key="b">
                    <CheckCircle :size="14" />
                    <span>{{ b }}</span>
                  </li>
                </ul>
                <router-link to="/order" class="btn-primary training-cta">
                  Book This Programme <ArrowRight :size="16" />
                </router-link>
              </div>
            </transition>
          </div>
        </div>
      </div>
    </section>

    <!-- ADDITIONAL SERVICES -->
    <section class="section" style="background: var(--irish-coffee); color: #fff;">
      <div class="container">
        <div class="section-head" style="text-align: center; margin-bottom: 50px;">
          <span class="section-label" style="color: var(--atlantis);">Additional Services</span>
          <h2 class="section-title" style="color: #fff;">Available on <em>Request</em></h2>
        </div>
        <div class="additional-grid">
          <div class="additional-item">
            <Coffee :size="24" class="additional-icon" />
            <p>Coffee equipment consultation and sourcing advice for cafes and offices setting up a coffee station</p>
          </div>
          <div class="additional-item">
            <Award :size="24" class="additional-icon" />
            <p>Sample cupping and quality assessment for green bean traders wanting independent Q-grader evaluation</p>
          </div>
          <div class="additional-item">
            <FlaskConical :size="24" class="additional-icon" />
            <p>Roast profile development for brands seeking a custom Uganda-origin roast for retail or export</p>
          </div>
          <div class="additional-item">
            <BookOpen :size="24" class="additional-icon" />
            <p>Consulting for agricultural development programmes on Fine Robusta quality protocols and farmer training design</p>
          </div>
        </div>
        <div style="text-align: center; margin-top: 50px;">
          <router-link to="/contact" class="btn-primary">Get in Touch</router-link>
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

.section-sub {
  color: var(--muted);
  line-height: 1.7;
}

/* Service Accordions */
.service-accordions {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.service-accordion {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  border: 1.5px solid transparent;
  transition: border-color 0.3s, box-shadow 0.3s;
}

.service-accordion.is-open {
  border-color: rgba(137, 198, 48, 0.4);
  box-shadow: 0 8px 40px rgba(137, 198, 48, 0.08);
}

.accordion-trigger {
  width: 100%;
  background: none;
  border: none;
  padding: 28px 32px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  gap: 20px;
  text-align: left;
  font-family: var(--body-font);
}

.accordion-trigger-left {
  display: flex;
  align-items: center;
  gap: 20px;
  flex: 1;
}

.accordion-icon-wrap {
  width: 52px;
  height: 52px;
  background: rgba(137, 198, 48, 0.1);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--atlantis);
  flex-shrink: 0;
}

.accordion-title {
  font-family: var(--heading-font);
  font-size: 1.15rem;
  color: var(--irish-coffee);
  margin-bottom: 4px;
}

.accordion-summary {
  font-size: 0.87rem;
  color: var(--muted);
  line-height: 1.4;
}

.accordion-trigger-right {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-shrink: 0;
}

.accordion-price {
  font-weight: 700;
  font-size: 0.85rem;
  color: var(--atlantis);
  white-space: nowrap;
}

.accordion-chevron {
  color: var(--muted);
  transition: transform 0.35s var(--ease);
  flex-shrink: 0;
}

.is-open .accordion-chevron {
  transform: rotate(180deg);
}

.accordion-body {
  padding: 0 32px 32px 32px;
  border-top: 1px solid rgba(0, 0, 0, 0.06);
  padding-top: 24px;
}

.accordion-desc {
  font-size: 0.92rem;
  color: var(--muted);
  line-height: 1.7;
  margin-bottom: 20px;
}

.accordion-cta {
  margin-top: 24px;
  width: fit-content;
}

/* Service Bullets */
.service-bullets {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.service-bullets li {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 0.88rem;
  color: var(--dark);
  line-height: 1.5;
}

.service-bullets li svg {
  color: var(--atlantis);
  flex-shrink: 0;
  margin-top: 2px;
}

/* Training Grid */
.training-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}

.training-card {
  background: #fff;
  border-radius: 12px;
  padding: 32px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  border: 1.5px solid transparent;
  transition: border-color 0.3s;
}

.training-card.is-open {
  border-color: rgba(137, 198, 48, 0.4);
}

.training-card-top {
  display: flex;
  gap: 16px;
  align-items: flex-start;
  margin-bottom: 16px;
}

.training-icon {
  color: var(--atlantis);
  flex-shrink: 0;
}

.training-title {
  font-family: var(--heading-font);
  font-size: 1.1rem;
  color: var(--irish-coffee);
  margin-bottom: 6px;
}

.training-price {
  font-size: 0.82rem;
  font-weight: 700;
  color: var(--atlantis);
}

.training-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 14px;
}

.meta-chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  background: var(--off-white);
  padding: 4px 12px;
  border-radius: 30px;
  font-size: 0.75rem;
  color: var(--muted);
  font-weight: 600;
}

.training-summary {
  font-size: 0.88rem;
  color: var(--muted);
  line-height: 1.6;
  margin-bottom: 16px;
}

.training-toggle {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: none;
  border: none;
  color: var(--atlantis);
  font-weight: 700;
  font-size: 0.82rem;
  cursor: pointer;
  font-family: var(--body-font);
  padding: 0;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.training-toggle svg {
  transition: transform 0.3s;
}

.training-toggle svg.rotated {
  transform: rotate(180deg);
}

.training-details {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid rgba(0, 0, 0, 0.06);
}

.training-cta {
  margin-top: 20px;
  width: 100%;
  justify-content: center;
}

/* Additional Services */
.additional-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.additional-item {
  display: flex;
  gap: 16px;
  align-items: flex-start;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 24px;
}

.additional-icon {
  color: var(--atlantis);
  flex-shrink: 0;
  margin-top: 2px;
}

.additional-item p {
  font-size: 0.88rem;
  color: rgba(255, 255, 255, 0.75);
  line-height: 1.6;
}

/* Accordion Transition */
.accordion-enter-active,
.accordion-leave-active {
  transition: opacity 0.3s ease, max-height 0.4s ease;
  max-height: 1000px;
  overflow: hidden;
}

.accordion-enter-from,
.accordion-leave-to {
  opacity: 0;
  max-height: 0;
}

/* Responsive */
@media (max-width: 1024px) {
  .training-grid { grid-template-columns: 1fr; }
  .additional-grid { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .container { padding: 0 20px; }
  .section { padding: 60px 0; }
  .accordion-trigger {
    flex-direction: column;
    align-items: flex-start;
    padding: 20px;
  }
  .accordion-trigger-right {
    width: 100%;
    justify-content: space-between;
  }
  .accordion-body { padding: 16px 20px 24px; }
  .accordion-trigger-left { gap: 14px; }
}
</style>
