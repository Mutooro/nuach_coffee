<template>
  <main>
    <!-- HERO -->
    <section class="hero" id="hero">
      <div class="hero-bg" :style="{ backgroundImage: `url(${slides[currentSlide]})` }"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <div class="hero-badge">Specialty Coffee · Kampala, Uganda</div>
        <h1>Home of <em>Greener</em><br>Ugandan Origin</h1>
        <p>NUACH Coffee Limited focuses on consistent roast profiles, traceable heritage, and direct relationships — proving that the world's finest coffee comes from Ugandan soil.</p>
        <div class="hero-actions">
          <router-link to="/products" class="btn-primary">
            Discover Our Coffee <ArrowRight :size="18" />
          </router-link>
          <router-link to="/services" class="btn-outline">
            Our Services
          </router-link>
        </div>
      </div>
    </section>

    <!-- STATS -->
    <div class="stats-bar" ref="statsRef">
      <div v-for="stat in stats" :key="stat.label" class="stat-item">
        <div class="stat-num">{{ stat.displayValue }}<span v-if="stat.suffix">{{ stat.suffix }}</span></div>
        <div class="stat-label">{{ stat.label }}</div>
      </div>
    </div>

    <!-- ABOUT / VISION SECTION -->
    <section class="about">
      <div class="about-images">
        <img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&q=80" alt="Nuach specialty coffee roasting" class="about-img-main">
        <img src="https://images.unsplash.com/photo-1541167760496-1628856ab752?auto=format&fit=crop&q=80" alt="Specialty Coffee" class="about-img-accent">
        <div class="about-badge-floating">
          <strong>100%</strong>
          <span>Ugandan</span>
        </div>
      </div>
      <div class="about-text-col">
        <span class="section-label">Our Mission</span>
        <h2 class="section-title">Redefining Specialty coffee <em>through science</em></h2>
        <p class="about-text">NUACH Coffee brings laboratory-grade rigour to every step — from pH monitoring and moisture measurement to roast curve documentation. We deliver premium, traceable coffee at scale.</p>
        <p class="about-text">The science is not a credential; it is the methodology that makes every quality claim verifiable and every premium price defensible.</p>
        
        <router-link to="/about" class="btn-primary" style="width: fit-content; margin-top: 20px;">
          Learn More About Us <ArrowRight :size="18" />
        </router-link>
      </div>
    </section>

    <!-- THE FOUR PILLARS -->
    <section class="services" style="background: var(--off-white);">
      <div class="services-header" style="max-width: 800px; margin: 0 auto 40px; text-align: center;">
        <span class="section-label">Foundation</span>
        <h2 class="section-title">The Four <em>Strategic Pillars</em></h2>
        <p>Innovation is discipline, not decoration. Our strategic pillars guide our global export-facing ambition.</p>
      </div>

      <div class="services-grid">
        <div v-for="pillar in pillars" :key="pillar.title" class="service-card-wrap">
          <div class="service-card-inner">
            <div class="card-front">
              <div class="service-icon">
                <component :is="pillar.icon" :size="40" />
              </div>
              <h3 style="font-family: var(--heading-font); color: var(--irish-coffee); font-size: 1.25rem;">{{ pillar.title }}</h3>
              <p style="font-size: 0.9rem; text-align: center;">{{ pillar.shortDesc }}</p>
            </div>
            <div class="card-back">
              <h4 style="margin-bottom: 10px;">{{ pillar.title }}</h4>
              <p style="font-size: 0.85rem; line-height: 1.6;">{{ pillar.fullDesc }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- KNOWLEDGE & TRACEABILITY HUB -->
    <section class="section traceability-hub">
      <div class="container">
        <div class="section-head" style="text-align: center; margin-bottom: 70px;">
          <span class="section-label">Traceability & Impact</span>
          <h2 class="section-title">Beyond the <em>Bag</em>.</h2>
          <p style="max-width: 700px; margin: 0 auto; color: var(--muted); padding-top: 10px; font-size: 1.1rem; line-height: 1.7;">Our website is a transparency platform. Trace your coffee back to the specific mountain, meet the farmer who grew it, and explore the deep science of Uganda Fine Robusta.</p>
        </div>

        <div class="hub-grid">
          <router-link to="/stories" class="hub-card-v2">
            <div class="card-img-bg" style="background-image: url('../img/test_1.JPG');"></div>
            <div class="card-overlay"></div>
            <div class="card-content">
              <div class="card-icon"><BookOpen :size="28" /></div>
              <h3>Origin Stories</h3>
              <p>Following the journey from Mt. Elgon to our Kampala roastery. A cinematic bi-weekly documentary series.</p>
              <span class="card-link">Read Stories <ArrowRight :size="16" /></span>
            </div>
          </router-link>

          <router-link to="/farmers" class="hub-card-v2">
            <div class="card-img-bg" style="background-image: url('../img/test_1.JPG');"></div>
            <div class="card-overlay"></div>
            <div class="card-content">
              <div class="card-icon"><User :size="28" /></div>
              <h3>Farmer Profiles</h3>
              <p>Meet the 50+ farming households behind our Arabica and Robusta harvests. Total transparency at every coordinate.</p>
              <span class="card-link">Meet Our Partners <ArrowRight :size="16" /></span>
            </div>
          </router-link>

          <router-link to="/education" class="hub-card-v2">
            <div class="card-img-bg" style="background-image: url('../img/test_1.JPG');"></div>
            <div class="card-overlay"></div>
            <div class="card-content">
              <div class="card-icon"><FlaskConical :size="28" /></div>
              <h3>Education Hub</h3>
              <p>Deep intelligence on Uganda’s indigenous coffee species. A free expert resource for the global community.</p>
              <span class="card-link">Start Learning <ArrowRight :size="16" /></span>
            </div>
          </router-link>
        </div>
      </div>
    </section>

    <!-- FAQ SECTION -->
    <section class="section faq-section" style="background: var(--off-white);">
      <div class="container faq-grid-layout">
        <!-- LEFT COL: IMAGE & MISSION -->
        <div class="faq-visual-col">
          <div class="faq-image-wrapper">
            <img src="../img/The-Cocoa-Impact-story-1024x683.webp" alt="Farmer at work" class="faq-main-img">
          </div>
          <div class="mission-card">
            <h4 class="mission-label">Our Mission</h4>
            <p class="mission-text">Redefining Ugandan specialty coffee through scientific innovation and disciplined processing — delivering premium, traceable origin at scale while honoring God and uplifting communities.</p>
          </div>
        </div>

        <!-- RIGHT COL: FAQ TITLE & ACCORDIONS -->
        <div class="faq-content-col">
          <div class="section-head" style="text-align: left; margin-bottom: 40px;">
            <span class="section-label">FAQ</span>
            <h2 class="section-title">Have Any <em>Questions?</em></h2>
          </div>

          <div class="faq-list">
            <div v-for="(item, index) in faqs" :key="index" class="faq-item" :class="{ 'active': activeFaq === index }">
              <div class="faq-question" @click="activeFaq = activeFaq === index ? null : index">
                <h3>{{ item.question }}</h3>
                <div class="faq-toggle">
                  <ChevronDown :size="20" />
                </div>
              </div>
              <transition name="slide">
                <div v-if="activeFaq === index" class="faq-answer">
                  <p>{{ item.answer }}</p>
                </div>
              </transition>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA BANNER -->
    <div class="cta-banner">
      <h2>Ready to experience the <em>global benchmark</em> of Ugandan Coffee?</h2>
      <div class="cta-actions">
        <router-link to="/order" class="btn-primary">Place an Order</router-link>
        <router-link to="/services" class="btn-outline">Explore Services</router-link>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { 
  ArrowRight, 
  ChevronDown, 
  Leaf, 
  MapPin, 
  Coffee, 
  Globe,
  BookOpen,
  User,
  FlaskConical,
  Award,
  Users
} from 'lucide-vue-next'

const statsRef = ref(null)
const activeFaq = ref(null)

const stats = ref([
  { label: 'KG Per Month', value: 100, displayValue: 0, suffix: '+' },
  { label: 'Altitude (Metres)', value: 1800, displayValue: 0, suffix: '+' },
  { label: 'Value Chains', value: 3, displayValue: 0, suffix: '' },
  { label: 'Trust & Traceability', value: 100, displayValue: 0, suffix: '%' }
])

const faqs = [
  {
    question: "What makes NUACH coffee 'scientific'?",
    answer: "We bring laboratory-grade rigour to every step. This includes monitoring pH levels, measuring moisture content before and after roasting, and documenting precise roast curves to ensure every bean meets the global specialty benchmark."
  },
  {
    question: "Where is your coffee sourced from?",
    answer: "Our coffee is sourced directly from Ugandan heritage highlands. We focus on traceable Arabica Bugisu AA from Mt. Elgon and Fine Robusta SC1700 from Greater Masaka, maintaining direct relationships with every farm."
  },
  {
    question: "Do you offer wholesale for corporate offices?",
    answer: "Yes, our B2B supply service provides freshly roasted specialty coffee tailored for corporate environments. We help organizations deliver a premium café experience to their staff and clients."
  },
  {
    question: "Why do you choose to roast at origin?",
    answer: "Roasting at origin ensures that the value and dignity of the craft remain within Uganda. It allows us to manage quality more closely while ensuring that the farmers and the local community benefit directly from the roasting margin."
  }
]

const animateStats = () => {
  const duration = 2000
  const startTime = Date.now()
  const animate = () => {
    const elapsed = Date.now() - startTime
    const progress = Math.min(elapsed / duration, 1)
    stats.value.forEach(stat => { stat.displayValue = Math.floor(stat.value * progress) })
    if (progress < 1) requestAnimationFrame(animate)
    else stats.value.forEach(stat => { stat.displayValue = stat.value })
  }
  requestAnimationFrame(animate)
}

const currentSlide = ref(0)
const slides = [
  'https://images.unsplash.com/photo-1498804103079-a6351b050096?auto=format&fit=crop&q=80',
  'https://images.unsplash.com/photo-1442512595331-e89e73853f31?auto=format&fit=crop&q=80',
  'https://images.unsplash.com/photo-1447933631397-8472d1cd2a3b?auto=format&fit=crop&q=80'
]

const pillars = [
  { icon: FlaskConical, title: 'Scientific Foundation', shortDesc: 'Laboratory-grade rigour farm to cup.', fullDesc: 'pH monitoring, moisture measurement, Q-grader cupping protocols, and roast curve documentation ensure verifiable quality claims.' },
  { icon: Award, title: 'The Benchmark Claim', shortDesc: 'The global standard for excellence.', fullDesc: 'Transforming Bugisu AA and SC1700 into the standard other origins are measured against through excellence in craft.' },
  { icon: Users, title: 'Dignity At Every Level', shortDesc: 'The farmer is the story, not the supplier.', fullDesc: 'Roasted at origin because the margin belongs to Uganda. We know the name of every farm we source from.' },
  { icon: Globe, title: 'Uganda To The World', shortDesc: 'Global ambition, Ugandan origin.', fullDesc: 'Building an international brand with a Ugandan identity — creating the African standard the world aspires to match.' }
]

let slideInterval, observer
onMounted(() => {
  slideInterval = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % slides.length
  }, 5000)

  if (statsRef.value) {
    observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => { if (entry.isIntersecting) { animateStats(); observer.unobserve(entry.target) } })
    }, { threshold: 0.5 })
    observer.observe(statsRef.value)
  }
})

onUnmounted(() => {
  clearInterval(slideInterval)
  if (observer) observer.disconnect()
})
</script>

<style scoped>
/* FAQ & Mission Grid Layout Styles */
.faq-grid-layout {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 80px;
  align-items: flex-start;
}

.faq-visual-col {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.faq-image-wrapper {
  width: 100%;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.faq-main-img {
  width: 100%;
  height: auto;
  display: block;
}

.mission-card {
  background: var(--irish-coffee);
  padding: 30px 40px;
  border-radius: 4px;
  color: #fff;
}

.mission-label {
  color: #fff;
  font-family: var(--heading-font);
  font-size: 1.1rem;
  margin-bottom: 12px;
}

.mission-text {
  font-size: clamp(0.9rem, 2.5vw, 1rem);
  line-height: 1.6;
  opacity: 0.9;
}

/* Hub Cards V2 (Cinematic) */
.hub-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.hub-card-v2 {
  position: relative;
  height: 420px;
  border-radius: 20px;
  overflow: hidden;
  text-decoration: none;
  display: flex;
  align-items: flex-end;
  transition: all 0.5s var(--ease);
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
}

.card-img-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  filter: grayscale(100%) brightness(0.6);
  transition: all 0.7s var(--ease);
  z-index: 1;
}

.card-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to top, rgba(28, 21, 12, 0.95) 0%, rgba(28, 21, 12, 0.4) 50%, transparent 100%);
  z-index: 2;
  transition: all 0.5s var(--ease);
}

.card-content {
  position: relative;
  z-index: 3;
  padding: 40px;
  width: 100%;
  transform: translateY(20px);
  transition: all 0.5s var(--ease);
}

.card-icon {
  width: 50px;
  height: 50px;
  background: var(--atlantis);
  color: var(--irish-coffee);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
  box-shadow: 0 10px 20px rgba(137, 198, 48, 0.3);
}

.hub-card-v2 h3 {
  font-family: var(--heading-font);
  color: #fff;
  font-size: 1.6rem;
  margin-bottom: 15px;
}

.hub-card-v2 p {
  font-size: 0.95rem;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 24px;
}

.card-link {
  font-size: 0.85rem;
  font-weight: 800;
  color: var(--atlantis);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  display: flex;
  align-items: center;
  gap: 8px;
}

.hub-card-v2:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
}

.hub-card-v2:hover .card-img-bg {
  filter: grayscale(0%) brightness(0.8) scale(1.1);
}

.hub-card-v2:hover .card-content {
  transform: translateY(0);
}

@media (max-width: 1100px) {
  .hub-grid { grid-template-columns: 1fr 1fr; }
  .hub-card-v2:last-child { grid-column: 1 / -1; height: 350px; }
}

@media (max-width: 768px) {
  .hub-grid { grid-template-columns: 1fr; }
  .hub-card-v2 { height: 400px !important; grid-column: auto !important; }
  .card-content { padding: 30px; }
}

.faq-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.faq-item {
  background: var(--off-white);
  border-radius: 8px;
  overflow: hidden;
  transition: all 0.3s var(--ease);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.03);
  border: 1px solid rgba(0, 0, 0, 0.02);
}

.faq-item.active {
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  border-color: var(--atlantis);
}

.faq-question {
  padding: 24px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
}

.faq-question h3 {
  font-size: 1rem;
  font-weight: 600;
  color: var(--irish-coffee);
  margin: 0;
}

.faq-toggle {
  background: rgba(137, 198, 48, 0.1);
  color: var(--atlantis);
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s var(--ease);
}

.active .faq-toggle {
  background: var(--atlantis);
  color: var(--irish-coffee);
  transform: rotate(180deg);
}

.faq-answer {
  padding: 0 30px 24px;
}

.faq-answer p {
  font-size: 0.9rem;
  line-height: 1.6;
  color: var(--muted);
  margin: 0;
}

@media (max-width: 1024px) {
  .faq-grid-layout { grid-template-columns: 1fr; gap: 60px; }
  .faq-visual-col { order: 2; }
  .faq-content-col { order: 1; }
}

/* Slide Transition */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
  max-height: 400px;
}

.slide-enter-from,
.slide-leave-to {
  max-height: 0;
  opacity: 0;
  overflow: hidden;
}
</style>
