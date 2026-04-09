<script setup>
import { ref, computed } from 'vue'
import { 
  BookOpen, 
  Search, 
  FlaskConical, 
  Globe, 
  Leaf, 
  Coffee, 
  Menu,
  ChevronRight,
  Navigation,
  Wind,
  Droplets,
  Sun
} from 'lucide-vue-next'

const searchQuery = ref('')
const activeSection = ref('genetics')

const glossary = [
  { term: 'AA', definition: 'The highest grade of Arabica coffee beans in East Africa based on size, typically grown above 1,800m.' },
  { term: 'Anaerobic', definition: 'A processing method where coffee cherries are fermented in oxygen-deprived tanks to develop complex, fruity acidity.' },
  { term: 'Arabica', definition: 'Coffea arabica; known for high acidity, sweetness, and complexity. Uganda’s best grows on Mt. Elgon and Mt. Rwenzori.' },
  { term: 'Body', definition: 'The physical sensation or weight of the coffee in the mouth, often described as light, medium, or full.' },
  { term: 'Canephora', definition: 'The botanical species name for Robusta coffee. Uganda is one of the primary origins and centres of diversity for this species.' },
  { term: 'Clean Cup', definition: 'A cupping term referring to the absence of defects or negative tastes, allowing the positive attributes of the coffee to shine.' },
  { term: 'Complexity', definition: 'The presence of multiple layers of flavour (fruit, floral, chocolate, spicy) within a single cup.' },
  { term: 'Cupping', definition: 'The standardized professional procedure for tasting and evaluating coffee quality using the SCA protocol.' },
  { term: 'Dry Milling', definition: 'The process where the parchment or dried fruit layer (husk) is mechanically removed from the green bean before export.' },
  { term: 'Fine Robusta', definition: 'Robusta coffee that has been grown, harvested, and processed to meet the Specialty Grade standards, free of primary defects.' },
  { term: 'Honey Process', definition: 'A hybrid process where the coffee skin is removed but some mucilage is left on the bean during drying, adding sweetness.' },
  { term: 'Micro-lot', definition: 'A small, high-quality batch of coffee from a single day’s harvest or a specific plot of land, kept separate for its unique profile.' },
  { term: 'Mucilage', definition: 'The sticky, sugary layer between the coffee cherry skin and the bean, critical in fermentation.' },
  { term: 'Natural Process', definition: 'The traditional method where coffee cherries are dried whole with the fruit still on the bean, resulting in bold, fruity flavours.' },
  { term: 'Notes', definition: 'Descriptive words (e.g. "Citrus," "Hazelnut") used to identify specific flavours or aromas found in the coffee.' },
  { term: 'Parchment', definition: 'The protective layer surrounding the coffee bean during drying after wet-processing.' },
  { term: 'Processing', definition: 'The method used to transform the raw coffee cherry into stable green beans (Washed, Natural, Honey).' },
  { term: 'Q-Grader', definition: 'A professional certified by the CQI to grade and score coffee using international standards.' },
  { term: 'Roast Profile', definition: 'The specific "recipe" of time and temperature used to roast a batch of coffee.' },
  { term: 'Robusta SC1700', definition: 'A specific high-quality Robusta variety grown in Uganda, known for its bold body and clean finish.' },
  { term: 'SCA Score', definition: 'A numerical score out of 100 given to a coffee lot. Specialty grade must score 80 or above.' },
  { term: 'Selective Picking', definition: 'The process of harvesting only blood-red, fully ripe cherries by hand, leaving under-ripe ones for later.' },
  { term: 'Single Origin', definition: 'Coffee sourced from a single geographic region, farm, or cooperative.' },
  { term: 'Specialty Coffee', definition: 'Coffee that scores 80+ points and is free of primary defects, representing the top tier of global production.' },
  { term: 'Terroir', definition: 'The environmental factors (soil, climate, altitude) that give coffee from a specific region its unique character.' },
  { term: 'Traceability', definition: 'The ability to track a batch of coffee from the final cup back to the specific farmer and harvest date.' },
  { term: 'Uganda Bugisu', definition: 'A premium Arabica origin on the slopes of Mt. Elgon, named after the Bugisu people.' },
  { term: 'Washed Process', definition: 'A method where the fruit is completely removed before the beans are dried, resulting in bright, clean acidity.' }
]

const filteredGlossary = computed(() => {
  if (!searchQuery.value) return glossary
  const q = searchQuery.value.toLowerCase()
  return glossary.filter(item => 
    item.term.toLowerCase().includes(q) || 
    item.definition.toLowerCase().includes(q)
  )
})

const sections = [
  { id: 'genetics', label: 'Genetics of Canephora', chapter: 'Chapter 01', icon: FlaskConical },
  { id: 'geography', label: 'Uganda Coffee Origins', chapter: 'Chapter 02', icon: Globe },
  { id: 'processing', label: 'Processing Sciences', chapter: 'Chapter 03', icon: Coffee },
  { id: 'glossary', label: 'Coffee Glossary', chapter: 'Glossary', icon: BookOpen }
]

const changeSection = (id) => {
  activeSection.value = id
  if (window.innerWidth <= 768) {
    const el = document.getElementById('module-content')
    el?.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="education-page">
    <!-- HERO -->
    <section class="hero-immersive">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="container hero-container">
        <div class="hero-body">
          <span class="hero-badge"><BookOpen :size="14" /> Education Hub</span>
          <h1 class="hero-title">Scientific <em>Authority</em>.</h1>
          <p class="hero-p">From the genetics of lake-region Robustas to the high-altitude volcanic origins of Mt. Elgon. A free expert resource for the specialty coffee world.</p>
        </div>
      </div>
    </section>

    <!-- HUB CONTENT -->
    <section class="section study-section" style="background: var(--off-white); min-height: 100vh;">
      <div class="container study-layout">
        
        <!-- CHAPTER SELECTOR -->
        <aside class="study-sidebar">
          <div class="chapter-nav-wrap">
            <h3 class="chapter-nav-title">Field Guide <em>Modules</em></h3>
            <div class="chapter-list">
              <button 
                v-for="s in sections" 
                :key="s.id"
                class="chapter-item"
                :class="{ active: activeSection === s.id }"
                @click="changeSection(s.id)"
              >
                <div class="chapter-icon"><component :is="s.icon" :size="20" /></div>
                <div class="chapter-info">
                  <span class="chapter-num">{{ s.chapter }}</span>
                  <span class="chapter-label">{{ s.label }}</span>
                </div>
                <ChevronRight :size="16" class="chapter-arrow" />
              </button>
            </div>
            
            <div class="certified-box">
              <div class="certified-seal"><Award :size="20" /></div>
              <p>Content reviewed by Willy Nelson Kisenyi (Certified Q Robusta Grader).</p>
            </div>
          </div>
        </aside>

        <!-- MODULE VIEWPORT -->
        <main id="module-content" class="study-main">
          <transition name="fade-slide" mode="out-in">
            
            <!-- MODULE: GENETICS -->
            <div v-if="activeSection === 'genetics'" class="module-view" key="genetics">
              <div class="module-header">
                <span class="chapter-slug">Module 01</span>
                <h2 class="module-h">The Genetics of <em>Canephora</em></h2>
              </div>

              <div class="module-paragraph">
                <p>Uganda is one of the primary centres of diversity for <strong>Coffea canephora</strong>. Unlike many countries where coffee was introduced, Robusta is indigenous to the lake regions of Uganda. Our work focuses on preserving this wild heritage through scientific selection.</p>
              </div>

              <div class="comparison-grid">
                <div class="comp-box">
                  <div class="comp-icon"><Droplets :size="30" /></div>
                  <h4>Self-Pollinating</h4>
                  <p>Arabica (Self-fertile)</p>
                  <p class="comp-txt">Leads to genetic stability but vulnerability to singular pests.</p>
                </div>
                <div class="comp-box highlight">
                  <div class="comp-icon"><Wind :size="30" /></div>
                  <h4>Cross-Pollinating</h4>
                  <p>Canephora (Open-fertile)</p>
                  <p class="comp-txt">Leads to high genetic variability and superior resilience to climate change.</p>
                </div>
              </div>

              <div class="feature-box">
                <h4>Why SC1700?</h4>
                <p>Our specific SC1700 variety is selected for clean cup profiles, bridging the gap between traditional Robusta and Specialty Arabica. It is a scientific answer to the global demand for durable specialty origins.</p>
              </div>

              <img src="https://images.unsplash.com/photo-1544075171-f92502c395bc?auto=format&fit=crop&q=80" alt="Genetics" class="module-featured-img">
            </div>

            <!-- MODULE: GEOGRAPHY -->
            <div v-else-if="activeSection === 'geography'" class="module-view" key="geography">
              <div class="module-header">
                <span class="chapter-slug">Module 02</span>
                <h2 class="module-h">The Terroir of <em>Uganda Coffee</em></h2>
              </div>
              
              <div class="geography-list">
                <div class="origin-infographic">
                  <div class="infographic-sidebar">
                    <div class="info-dot active"></div>
                    <div class="info-line"></div>
                    <div class="info-dot"></div>
                    <div class="info-line"></div>
                    <div class="info-dot"></div>
                  </div>
                  <div class="infographic-content">
                    <article class="origin-entry">
                      <div class="origin-header">
                        <span class="origin-tag">Mt. Elgon (Bugisu)</span>
                        <h3>Volcanic <em>Complexity</em></h3>
                      </div>
                      <div class="origin-metrics">
                        <span class="metric"><b>Elev:</b> 1,800m – 2,200m</span>
                        <span class="metric"><b>Species:</b> Arabica</span>
                      </div>
                      <p>High altitude maturation results in bright acidity and floral notes. Known globally for the 'Bugisu AA' standard.</p>
                    </article>

                    <article class="origin-entry">
                      <div class="origin-header">
                        <span class="origin-tag">Greater Masaka</span>
                        <h3>Indigenous <em>Power</em></h3>
                      </div>
                      <div class="origin-metrics">
                        <span class="metric"><b>Elev:</b> 1,100m – 1,300m</span>
                        <span class="metric"><b>Species:</b> Fine Robusta</span>
                      </div>
                      <p>Centuries of volcanic-loam soil enrichment across Masaka produces heavy-bodied coffee with chocolate and nut profiles.</p>
                    </article>

                    <article class="origin-entry">
                      <div class="origin-header">
                        <span class="origin-tag">Rwenzori</span>
                        <h3>Glacial <em>Purity</em></h3>
                      </div>
                      <div class="origin-metrics">
                        <span class="metric"><b>Elev:</b> 1,500m – 1,800m</span>
                        <span class="metric"><b>Species:</b> Both</span>
                      </div>
                      <p>Mineral-rich soils from glacial runoff produce high-potential lots with extremely clean cup profiles and vibrant citrus notes.</p>
                    </article>
                  </div>
                </div>
              </div>
            </div>

            <!-- MODULE: PROCESSING -->
            <div v-else-if="activeSection === 'processing'" class="module-view" key="processing">
              <div class="module-header">
                <span class="chapter-slug">Module 03</span>
                <h2 class="module-h">The Science of <em>Processing</em></h2>
              </div>

              <div class="process-flow-grid">
                <div class="process-flow-card">
                  <div class="flow-step">01</div>
                  <div class="flow-visual sun"><Sun :size="40" /></div>
                  <h4>Natural Process</h4>
                  <p>Cherries are dried whole on raised beds. Sugars from the mucilage ferment into the bean.</p>
                  <div class="impact-tag">+ Fruit · + Full Body</div>
                </div>

                <div class="process-flow-card">
                  <div class="flow-step">02</div>
                  <div class="flow-visual droplet"><Droplets :size="40" /></div>
                  <h4>Washed Process</h4>
                  <p>Fruit is removed before drying. Highlights intrinsic terroir notes with no fruit fermentation.</p>
                  <div class="impact-tag">+ Acidity · + Clarity</div>
                </div>

                <div class="process-flow-card">
                  <div class="flow-step">03</div>
                  <div class="flow-visual leaf"><Leaf :size="40" /></div>
                  <h4>Honey Process</h4>
                  <p>Hybrid method. Some mucilage remains, creating a balance of sweetness and clarity.</p>
                  <div class="impact-tag">+ Sweet · + Balance</div>
                </div>
              </div>
            </div>

            <!-- MODULE: GLOSSARY -->
            <div v-else-if="activeSection === 'glossary'" class="module-view" key="glossary">
              <div class="module-header">
                <span class="chapter-slug">Index</span>
                <h2 class="module-h">Expert Coffee <em>Dictionary</em></h2>
              </div>

              <div class="premium-search-wrap">
                <div class="glass-search">
                  <Search :size="18" class="search-ico" />
                  <input 
                    type="text" 
                    v-model="searchQuery" 
                    placeholder="Search 28 key specialty terms..."
                    class="glass-input"
                  />
                </div>
              </div>

              <div class="dictionary-grid">
                <div v-for="item in filteredGlossary" :key="item.term" class="dict-entry">
                  <span class="dict-term">{{ item.term }}</span>
                  <p class="dict-def">{{ item.definition }}</p>
                </div>
                <div v-if="filteredGlossary.length === 0" class="no-results-box">
                  No terms found matching "{{ searchQuery }}".
                </div>
              </div>
            </div>
          </transition>
        </main>
      </div>
    </section>

    <!-- CTA -->
    <section class="cta-floating">
      <div class="container">
        <div class="floating-cta-inner">
          <div class="cta-text">
            <h3>Put knowledge into <em>practice</em>.</h3>
            <p>Book a Sensory workshop or a Barista Origin workshop to see these sciences in action.</p>
          </div>
          <router-link to="/services" class="btn-primary">View Services <ArrowRight :size="18" /></router-link>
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

/* ── Hero Immersive ── */
.hero-immersive {
  position: relative;
  min-height: 50vh;
  display: flex;
  align-items: center;
  color: #fff;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  z-index: -2;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to right, rgba(28, 28, 28, 0.9) 0%, rgba(28, 28, 28, 0.45) 100%);
  z-index: -1;
}

.hero-body {
  max-width: 650px;
  padding-top: 80px;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 6px 14px;
  background: var(--atlantis);
  color: var(--irish-coffee);
  font-weight: 800;
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  border-radius: 4px;
  margin-bottom: 24px;
}

.hero-title {
  font-family: var(--heading-font);
  font-size: clamp(2.5rem, 6vw, 4rem);
  line-height: 1.1;
  margin-bottom: 20px;
}

.hero-p {
  font-size: 1.2rem;
  line-height: 1.6;
  opacity: 0.85;
  border-left: 3px solid var(--atlantis);
  padding-left: 24px;
}

/* ── Study Layout ── */
.study-layout {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 80px;
  align-items: start;
}

.study-sidebar {
  position: sticky;
  top: 100px;
}

.chapter-nav-title {
  font-family: var(--heading-font);
  font-size: 1.1rem;
  color: var(--irish-coffee);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 24px;
}

.chapter-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.chapter-item {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px 24px;
  background: #fff;
  border: 1px solid rgba(0, 0, 0, 0.05);
  border-radius: 16px;
  cursor: pointer;
  text-align: left;
  transition: all 0.4s var(--ease);
  color: var(--muted);
}

.chapter-item:hover {
  border-color: var(--atlantis);
  transform: translateX(8px);
  color: var(--irish-coffee);
}

.chapter-item.active {
  background: var(--irish-coffee);
  color: #fff;
  border-color: var(--irish-coffee);
  box-shadow: 0 10px 30px rgba(92, 70, 33, 0.15);
}

.chapter-icon {
  width: 44px;
  height: 44px;
  background: var(--light);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--atlantis);
  transition: all 0.3s;
}

.chapter-item.active .chapter-icon {
  background: rgba(255, 255, 255, 0.1);
  color: var(--atlantis);
}

.chapter-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.chapter-num {
  font-size: 0.65rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  opacity: 0.5;
}

.chapter-label {
  font-weight: 700;
  font-size: 0.95rem;
}

.chapter-arrow {
  margin-left: auto;
  opacity: 0.3;
}

.chapter-item.active .chapter-arrow {
  opacity: 1;
}

.certified-box {
  margin-top: 40px;
  padding: 24px;
  background: rgba(137, 198, 48, 0.08);
  border-radius: 16px;
  display: flex;
  gap: 16px;
  align-items: flex-start;
}

.certified-seal {
  width: 36px;
  height: 36px;
  background: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--atlantis);
  flex-shrink: 0;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
}

.certified-box p {
  font-size: 0.75rem;
  line-height: 1.5;
  font-weight: 700;
  color: var(--irish-coffee);
}

/* ── Module View ── */
.module-view {
  background: #fff;
  padding: 80px;
  border-radius: 24px;
  box-shadow: 0 10px 60px rgba(0, 0, 0, 0.03);
}

.chapter-slug {
  display: inline-block;
  font-size: 0.75rem;
  font-weight: 800;
  color: var(--atlantis);
  text-transform: uppercase;
  letter-spacing: 0.2em;
  margin-bottom: 12px;
}

.module-h {
  font-family: var(--heading-font);
  font-size: 2.8rem;
  color: var(--irish-coffee);
  margin-bottom: 40px;
  line-height: 1.25;
}

.module-paragraph {
  font-size: 1.15rem;
  line-height: 1.85;
  color: var(--dark);
  margin-bottom: 40px;
}

/* Comparison Grid */
.comparison-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  margin-bottom: 60px;
}

.comp-box {
  padding: 40px;
  border-radius: 20px;
  background: var(--off-white);
  border: 1px solid rgba(0,0,0,0.04);
}

.comp-box.highlight {
  background: var(--irish-coffee);
  color: #fff;
}

.comp-icon { color: var(--atlantis); margin-bottom: 24px; }
.comp-box h4 { font-family: var(--heading-font); font-size: 1.4rem; margin-bottom: 8px; }
.comp-box p:nth-of-type(1) { font-weight: 800; font-size: 0.75rem; text-transform: uppercase; opacity: 0.6; margin-bottom: 15px; }
.comp-txt { font-size: 0.95rem; line-height: 1.6; opacity: 0.8; }

/* Origin Infographic */
.origin-infographic {
  display: flex;
  gap: 40px;
}

.infographic-sidebar {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 10px;
}

.info-dot {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  border: 3px solid var(--atlantis);
  background: #fff;
}

.info-dot.active { background: var(--atlantis); }
.info-line { width: 2px; flex: 1; background: rgba(137, 198, 48, 0.2); margin: 6px 0; }

.origin-entry {
  margin-bottom: 60px;
}

.origin-tag {
  font-size: 0.7rem;
  font-weight: 800;
  text-transform: uppercase;
  color: var(--atlantis);
  letter-spacing: 0.1em;
  margin-bottom: 8px;
  display: block;
}

.origin-header h3 { font-family: var(--heading-font); font-size: 1.8rem; color: var(--irish-coffee); margin-bottom: 12px; }

.origin-metrics {
  display: flex;
  gap: 24px;
  margin-bottom: 16px;
}

.metric {
  font-size: 0.85rem;
  padding: 6px 12px;
  background: var(--off-white);
  border-radius: 4px;
  color: var(--muted);
}

/* Process Cards */
.process-flow-grid {
  display: grid;
  gap: 30px;
}

.process-flow-card {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 60px 40px;
  background: var(--light);
  border-radius: 20px;
  transition: all 0.3s;
}

.process-flow-card:hover { transform: translateY(-5px); background: #fff; box-shadow: 0 10px 40px rgba(0,0,0,0.05); }

.flow-step {
  position: absolute;
  top: 30px;
  left: 30px;
  font-size: 2.5rem;
  font-weight: 900;
  color: rgba(0, 0, 0, 0.05);
  font-family: var(--heading-font);
}

.flow-visual { margin-bottom: 24px; }
.flow-visual.sun { color: #f59e0b; }
.flow-visual.droplet { color: #3b82f6; }
.flow-visual.leaf { color: #10b981; }

.process-flow-card h4 { font-family: var(--heading-font); font-size: 1.5rem; color: var(--irish-coffee); margin-bottom: 15px; }
.process-flow-card p { font-size: 0.95rem; color: var(--muted); line-height: 1.6; margin-bottom: 20px; max-width: 250px; }
.impact-tag { font-size: 0.72rem; font-weight: 800; background: var(--atlantis); color: var(--irish-coffee); padding: 6px 16px; border-radius: 30px; }

/* Glossary Premium */
.glass-search {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(0, 0, 0, 0.08);
  border-radius: 16px;
  padding: 10px 20px;
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 60px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.03);
}

.search-ico { color: var(--atlantis); }
.glass-input { flex: 1; border: none; background: none; font-size: 1.1rem; font-family: var(--body-font); color: var(--irish-coffee); }
.glass-input:focus { outline: none; }

.dictionary-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px 60px;
}

.dict-entry {
  padding-bottom: 25px;
  border-bottom: 1.5px solid var(--light);
}

.dict-term {
  display: block;
  font-size: 1rem;
  font-weight: 800;
  color: var(--atlantis);
  margin-bottom: 8px;
}

.dict-def { font-size: 0.88rem; line-height: 1.6; color: var(--muted); }

/* CTA Floating */
.cta-floating {
  padding: 80px 0;
  background: var(--irish-coffee);
  color: #fff;
}

.floating-cta-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 40px;
}

.cta-text h3 { font-family: var(--heading-font); font-size: 2.2rem; margin-bottom: 15px; }
.cta-text p { font-size: 1.1rem; opacity: 0.8; }

/* Page Transitions */
.fade-slide-enter-active, .fade-slide-leave-active { transition: all 0.5s var(--ease); }
.fade-slide-enter-from { opacity: 0; transform: translateY(20px); }
.fade-slide-leave-to { opacity: 0; transform: translateY(-20px); }

/* Responsive */
@media (max-width: 1024px) {
  .study-layout { grid-template-columns: 1fr; gap: 40px; }
  .study-sidebar { position: static; }
  .module-view { padding: 40px 30px; }
  .chapter-list { flex-direction: row; flex-wrap: wrap; }
  .chapter-item { flex: 1; min-width: 250px; }
}

@media (max-width: 768px) {
  .hero-immersive { min-height: 40vh; }
  .module-h { font-size: 2rem; }
  .comparison-grid { grid-template-columns: 1fr; }
  .dictionary-grid { grid-template-columns: 1fr; }
  .floating-cta-inner { flex-direction: column; text-align: center; }
  .container { padding: 0 20px; }
}
</style>

