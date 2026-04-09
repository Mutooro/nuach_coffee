<template>
  <div class="about-page">
    <section class="hero" style="min-height: 60vh;">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1442512595331-e89e73853f31?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-badge">Our Legacy</span>
        <h1>Roasted with <em>Purpose</em>.</h1>
        <p>Nakayiwa Joanita, founder of NUACH Coffee, believes that when you drink our coffee, you are tasting Uganda.</p>
      </div>
    </section>

    <!-- VISION & MISSION -->
    <section class="section vision-mission" style="background: var(--off-white);">
      <div class="container vision-mission-grid">
        <div class="vm-card">
          <div class="vm-icon"><Target :size="32" /></div>
          <span class="section-label">Vision</span>
          <h2 class="section-title">The Global <em>Benchmark</em></h2>
          <p class="vm-text">“To make our Fine and Specialty coffees the undisputed global benchmark for excellence, purpose, and human dignity, proving that the world's finest coffee can come from Ugandan soil, rooted in faith, and lifted by the people who grow it.”</p>
        </div>
        <div class="vm-card">
          <div class="vm-icon"><Compass :size="32" /></div>
          <span class="section-label">Mission</span>
          <h2 class="section-title">Scientific <em>Innovation</em></h2>
          <p class="vm-text">“Redefining Specialty and Fine coffees from Uganda through scientific innovation, excellence and disciplined processing excellence, delivering premium, traceable coffee at scale, generating sustainable returns, while honouring God, uplifting communities, and restoring dignity in every life we touch from Uganda to the world.”</p>
        </div>
      </div>
    </section>

    <!-- CORE VALUES -->
    <section class="section values-section" style="background: var(--light);">
      <div class="container section-head section-head--center" style="max-width: 800px; margin: 0 auto 60px; text-align: center;">
        <span class="section-label">Our Ethos</span>
        <h2 class="section-title">The Seven <em>Principles</em></h2>
        <p>Faith first, then science, truth, dignity, excellence, impact, and identity.</p>
      </div>

      <div class="container values-grid">
        <div v-for="(v, index) in values" :key="index" class="value-card">
          <h4 class="value-title">{{ v.title }}</h4>
          <p class="value-desc">{{ v.desc }}</p>
        </div>
      </div>
    </section>

    <!-- PROMISES -->
    <section class="section promises-section" style="background: var(--irish-coffee); color: #fff;">
      <div class="container section-head section-head--center" style="text-align: center; margin-bottom: 60px;">
        <span class="section-label" style="color: var(--atlantis);">Unconditional Promises</span>
        <h2 class="section-title" style="color: #fff;">The Four <em>Commitments</em></h2>
      </div>

      <div class="container promises-grid">
        <div v-for="p in promises" :key="p.to" class="promise-card">
          <h3 class="promise-to">To {{ p.to }}</h3>
          <p class="promise-text">{{ p.text }}</p>
        </div>
      </div>
    </section>

    <!-- TESTIMONIALS SLIDER -->
    <section class="section testimonials-section" style="background: var(--off-white);">
      <div class="container">
        <div class="section-head section-head--center" style="text-align: center; margin-bottom: 60px;">
          <span class="section-label">Testimonials</span>
          <h2 class="section-title">What our <em>Clients Say</em> about us</h2>
        </div>

        <div class="testimonial-slider" @mouseenter="stopTimer" @mouseleave="startTimer">
          <div class="testimonial-track">
            <transition name="fade" mode="out-in">
              <div :key="activeTestimonial" class="testimonial-content">
                <div class="quote-icon"><Quote :size="40" /></div>
                <p class="testimonial-text">{{ testimonials[activeTestimonial].text }}</p>
                <div class="testimonial-author">
                  <h4 class="author-name">{{ testimonials[activeTestimonial].name }}</h4>
                  <p class="author-title">{{ testimonials[activeTestimonial].title }}</p>
                </div>
              </div>
            </transition>
          </div>

          <div class="slider-controls">
            <button @click="prevTestimonial" class="slider-btn" aria-label="Previous testimonial">
              <ChevronLeft :size="24" />
            </button>
            <div class="slider-dots">
              <span 
                v-for="(t, index) in testimonials" 
                :key="index" 
                class="slider-dot" 
                :class="{ active: activeTestimonial === index }"
                @click="activeTestimonial = index"
              ></span>
            </div>
            <button @click="nextTestimonial" class="slider-btn" aria-label="Next testimonial">
              <ChevronRight :size="24" />
            </button>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Quote, ChevronLeft, ChevronRight, Target, Compass } from 'lucide-vue-next'

const activeTestimonial = ref(0)
let timer = null

const values = [
  { title: "Faith First", desc: "Test decisions against what is right before profitable." },
  { title: "Scientific Rigour", desc: "Certified Q Grader methodology in every process." },
  { title: "Traceable Truth", desc: "Every origin is recorded, auditable, and documented." },
  { title: "Dignity", desc: "Know the name of every farm. The roasting margin stays in Uganda." },
  { title: "Excellence At Scale", desc: "Systems discipline independent of the founder's presence." },
  { title: "Sustainable Impact", desc: "What remains in the community when we leave the room." },
  { title: "Uganda Pride", desc: "Building the standard the world aspires to match." }
]

const promises = [
  { to: "God", text: "\"We will build this business as an act of worship — conducting every harvest with integrity.\"" },
  { to: "Uganda", text: "\"We will build the brand that proves Uganda belongs at the top table of global specialty coffee.\"" },
  { to: "The Farmer", text: "\"Your mountain, your work, and your dignity will not disappear when the cherry leaves your farm.\"" },
  { to: "The World", text: "\"Every cup is backed by science, documented origin, and a community uplifted.\"" }
]

const testimonials = [
  {
    name: "Mutooro Martin",
    title: "Coffee & Cocoa Stakeholder, Kasese District",
    text: "I've known Nuach coffee to be actively involved in promoting sustainable agricultural practices in cocoa and coffee growing areas to mitigate and adapt to climate change. The company has been embarking on farmer trainings on soil conservation, irrigation and agroforestry, thereby promoting farmer resilience against climate change."
  },
  {
    name: "Joylet Musimenta",
    title: "Cocoa Buyer, Kasese",
    text: "The first consignment I bought from Nuach coffee was cocoa and its quality told a story of commitment to meeting customer needs and changing lives of farming communities. Their model with climate change activism puts sustainability at the forefront — I'm sure of continued partnership."
  },
  {
    name: "Mbabazi Flaviah",
    title: "Environmentalist, Bundibugyo",
    text: "I have visited Nuach coffee model farms for both cocoa and coffee — providing a learning opportunity in the areas of farming and trade. Nuach coffee provides market for cocoa and coffee produced by small holder farmers in districts of Kasese and Bundibugyo, thereby touching farmers' livelihoods."
  }
]

const nextTestimonial = () => {
  activeTestimonial.value = (activeTestimonial.value + 1) % testimonials.length
}

const prevTestimonial = () => {
  activeTestimonial.value = (activeTestimonial.value - 1 + testimonials.length) % testimonials.length
}

const startTimer = () => {
  timer = setInterval(nextTestimonial, 8000)
}

const stopTimer = () => {
  if (timer) clearInterval(timer)
}

onMounted(() => {
  startTimer()
})

onUnmounted(() => {
  stopTimer()
})
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
}

.vm-text { 
  font-size: 1.1rem; 
  line-height: 1.8; 
  color: var(--muted); 
  margin-top: 25px; 
}

.vision-mission-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 100px;
}

.vm-card {
  padding: 40px 0;
}

.vm-icon {
  width: 70px;
  height: 70px;
  background: var(--light);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--atlantis);
  margin-bottom: 30px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.05);
}

@media (max-width: 1024px) {
  .vision-mission-grid { grid-template-columns: 1fr; gap: 40px; }
  .vm-card { padding: 20px 0; }
}

.values-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}

.value-card {
  padding: 30px;
  border-left: 3px solid var(--atlantis);
  background: var(--off-white);
  border-radius: 4px;
}

.value-title {
  color: var(--irish-coffee);
  margin-bottom: 15px;
  font-family: var(--heading-font);
  font-size: 1.2rem;
}

.value-desc {
  font-size: 0.9rem;
  line-height: 1.6;
  color: var(--muted);
}

.promises-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
}

.promise-card {
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 40px;
  border-radius: 8px;
}

.promise-to {
  color: var(--atlantis);
  margin-bottom: 15px;
  font-family: var(--heading-font);
}

.promise-text {
  font-style: italic;
  color: rgba(255,255,255,0.8);
}

/* Testimonials Styles */
.testimonial-slider {
  max-width: 800px;
  margin: 0 auto;
  position: relative;
  text-align: center;
}

.testimonial-content {
  padding: 40px 0;
}

.quote-icon {
  color: var(--atlantis);
  margin-bottom: 20px;
  opacity: 0.5;
}

.testimonial-text {
  font-size: 1.5rem;
  font-family: var(--heading-font);
  color: var(--irish-coffee);
  line-height: 1.4;
  margin-bottom: 30px;
  font-style: italic;
}

.author-name {
  font-weight: 700;
  color: var(--irish-coffee);
  margin-bottom: 5px;
}

.author-title {
  font-size: 0.85rem;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.slider-controls {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 30px;
  margin-top: 40px;
}

.slider-btn {
  background: none;
  border: none;
  color: var(--irish-coffee);
  cursor: pointer;
  padding: 10px;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.slider-btn:hover {
  color: var(--atlantis);
}

.slider-dots {
  display: flex;
  gap: 10px;
}

.slider-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(92, 70, 33, 0.2);
  cursor: pointer;
  transition: all 0.3s;
}

.slider-dot.active {
  background: var(--atlantis);
  transform: scale(1.5);
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .container { padding: 0 20px; }
  .promises-grid { grid-template-columns: 1fr; }
  .section { padding: 60px 0; }
  .testimonial-text { font-size: 1.25rem; }
}
</style>
