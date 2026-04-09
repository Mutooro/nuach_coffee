<script setup>
import { ref } from 'vue'
import { 
  User, 
  MapPin, 
  Navigation, 
  Coffee, 
  Award, 
  Layers, 
  Search,
  ExternalLink,
  ChevronRight
} from 'lucide-vue-next'

const farmers = ref([
  {
    id: 'farmer-001',
    name: 'Mr. Cheptegei Silas',
    region: 'Mt. Elgon, Kapchorwa',
    altitude: '1,900m',
    lot: 'NCC-2026-041',
    cuppingScore: 84.5,
    landSize: '2.5 Acres',
    process: 'Washed',
    story: 'Silas is a legacy farmer on the slopes of Mt. Elgon. His cherries are consistently high density, thrive in volcanic soil, and form the core of our Arabica Bugisu AA.',
    image: 'https://images.unsplash.com/photo-1542601906990-b4d3fb778b09?auto=format&fit=crop&q=80'
  },
  {
    id: 'farmer-002',
    name: 'Mrs. Nakitende Resty',
    region: 'Greater Masaka',
    altitude: '1,250m',
    lot: 'NCC-2026-040',
    cuppingScore: 82.0,
    landSize: '4.0 Acres',
    process: 'Natural',
    story: 'A leader in the Masaka Fine Robusta community, Resty specialises in raised-bed drying protocols that ensure extremely clean cup profiles for our Robusta SC1700.',
    image: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&q=80'
  },
  {
    id: 'farmer-003',
    name: 'Mr. Bwambale Jofrey',
    region: 'Bundibugyo District',
    altitude: '1,100m',
    lot: 'Pending Harvest',
    cuppingScore: 83.5,
    landSize: '3.2 Acres',
    process: 'Honey',
    story: 'Jofrey is a pioneer in Bundibugyo, working with NUACH Coffee to implement high-altitude Fine Robusta processing. His upcoming lot is expected to be a milestone for the region.',
    image: 'https://images.unsplash.com/photo-1501333198491-d3a71f4524db?auto=format&fit=crop&q=80'
  }
])

const selectedFarmer = ref(null)

const selectFarmer = (farmer) => {
  selectedFarmer.value = farmer
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <div class="farmers-page">
    <!-- HERO -->
    <section class="hero" style="min-height: 50vh;">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1542601906990-b4d3fb778b09?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-badge"><User :size="14" /> Partnership Programme</span>
        <h1>The <em>Faces</em> Behind the Cup.</h1>
        <p>Traceable coffee means knowing the name of the farmer, the location of their land, and the dignity they bring to their craft. Our partnership programme profiles the people who supply NUACH Coffee.</p>
      </div>
    </section>

    <!-- FARMER DIRECTORY -->
    <section class="section farmers-directory" style="background: var(--light);">
      <div class="container">
        
        <!-- SELECTED FARMER HIGHLIGHT (Single View) -->
        <transition name="fade" mode="out-in">
          <div v-if="selectedFarmer" class="farmer-detail-view" :key="selectedFarmer.id">
            <button @click="selectedFarmer = null" class="back-link">
              <ChevronRight :size="18" class="rotate-180" /> Back to Directory
            </button>
            <div class="detail-grid">
              <div class="detail-img-wrap">
                <img :src="selectedFarmer.image" :alt="selectedFarmer.name" class="detail-img">
                <div class="traceability-barcode">
                  <span class="barcode-label">Lot Trace Entry</span>
                  <span class="barcode-val">{{ selectedFarmer.lot }}</span>
                </div>
              </div>
              <div class="detail-info">
                <div class="detail-header">
                  <span class="detail-region"><MapPin :size="16" /> {{ selectedFarmer.region }}</span>
                  <h2 class="detail-name">{{ selectedFarmer.name }}</h2>
                </div>
                
                <div class="specs-mini-grid">
                  <div class="spec-mini-item">
                    <Navigation :size="16" />
                    <span class="spec-label">Altitude</span>
                    <span class="spec-val">{{ selectedFarmer.altitude }}</span>
                  </div>
                  <div class="spec-mini-item">
                    <Layers :size="16" />
                    <span class="spec-label">Farm Size</span>
                    <span class="spec-val">{{ selectedFarmer.landSize }}</span>
                  </div>
                  <div class="spec-mini-item">
                    <Coffee :size="16" />
                    <span class="spec-label">Process</span>
                    <span class="spec-val">{{ selectedFarmer.process }}</span>
                  </div>
                  <div class="spec-mini-item">
                    <Award :size="16" />
                    <span class="spec-label">Cupping Score</span>
                    <span class="spec-val">{{ selectedFarmer.cuppingScore }}</span>
                  </div>
                </div>

                <p class="detail-story">{{ selectedFarmer.story }}</p>

                <div class="detail-actions">
                  <router-link to="/roast-lab" class="btn-primary">View Batch Records <ExternalLink :size="18" /></router-link>
                  <router-link to="/order" class="btn-outline">Order This Lot</router-link>
                </div>
              </div>
            </div>
          </div>

          <!-- DIRECTORY GRID -->
          <div v-else class="directory-list">
            <div class="section-head" style="margin-bottom: 40px; text-align: center;">
              <span class="section-label">Farmer Directory</span>
              <h2 class="section-title">Current <em>Partners</em></h2>
              <p style="max-width: 600px; margin: 0 auto; color: var(--muted); padding-top: 10px;">Select a profile to view the full traceability details and origin story of their current coffee lot.</p>
            </div>

            <div class="farmers-grid">
              <div 
                v-for="farmer in farmers" 
                :key="farmer.id" 
                class="farmer-card"
                @click="selectFarmer(farmer)"
              >
                <div class="farmer-card-img" :style="{ backgroundImage: `url(${farmer.image})` }">
                  <div class="score-chip">{{ farmer.cuppingScore }}</div>
                </div>
                <div class="farmer-card-body">
                  <span class="card-region"><MapPin :size="14" /> {{ farmer.region }}</span>
                  <h3 class="card-name">{{ farmer.name }}</h3>
                  <div class="card-meta">
                    <span>{{ farmer.landSize }}</span>
                    <span>{{ farmer.process }}</span>
                  </div>
                  <button class="view-profile-btn">View Traceability <ArrowRight :size="14" /></button>
                </div>
              </div>
            </div>
          </div>
        </transition>
      </div>
    </section>

    <!-- TRACEABILITY MAP INFO -->
    <section class="section map-section" style="background: var(--off-white);">
      <div class="container map-info-layout">
        <div class="map-text">
          <span class="section-label">Traceability Map</span>
          <h2 class="section-title">From <em>Farm</em> to Port</h2>
          <p>We leverage geospatial data to map every partner farm. This isn't just about geography — it's about accountability. When a buyer in Kampala or abroad asks exactly where their coffee came from, we can point to the specific acre on the specific mountain.</p>
          <div class="map-stats">
            <div class="map-stat">
              <span class="stat-num">3</span>
              <span class="stat-label">Core Districts</span>
            </div>
            <div class="map-stat">
              <span class="stat-num">45+</span>
              <span class="stat-label">Family Farms</span>
            </div>
            <div class="map-stat">
              <span class="stat-num">100%</span>
              <span class="stat-label">Traceable Lots</span>
            </div>
          </div>
        </div>
        <div class="map-graphic-placeholder">
          <div class="placeholder-content">
            <MapPin :size="60" />
            <h3>Digital Traceability Map</h3>
            <p>Interative farm mapping is currently in development. Our harvest season data is being compiled.</p>
            <span class="coming-soon-pill">Launching June 2026</span>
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

/* Detail View */
.farmer-detail-view {
  background: #fff;
  border-radius: 12px;
  padding: 60px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.08);
}

.back-link {
  background: none;
  border: none;
  color: var(--atlantis);
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  margin-bottom: 40px;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.rotate-180 { transform: rotate(180deg); }

.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.detail-img-wrap {
  position: relative;
}

.detail-img {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  border-radius: 12px;
}

.traceability-barcode {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background: rgba(28, 28, 28, 0.9);
  color: #fff;
  padding: 12px 20px;
  border-radius: 8px;
  backdrop-filter: blur(4px);
  display: flex;
  flex-direction: column;
}

.barcode-label { font-size: 0.6rem; text-transform: uppercase; letter-spacing: 0.1em; opacity: 0.8; }
.barcode-val { font-family: 'Courier New', monospace; font-weight: 700; color: var(--atlantis); margin-top: 4px; }

.detail-header {
  margin-bottom: 30px;
}

.detail-region {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--atlantis);
  font-weight: 700;
  font-size: 0.9rem;
  margin-bottom: 15px;
}

.detail-name {
  font-family: var(--heading-font);
  font-size: 2.5rem;
  color: var(--irish-coffee);
}

.specs-mini-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  margin-bottom: 30px;
}

.spec-mini-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.spec-mini-item svg { color: var(--atlantis); margin-bottom: 6px; }
.spec-label { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); font-weight: 700; }
.spec-val { font-size: 1.1rem; font-weight: 600; color: var(--irish-coffee); }

.detail-story {
  font-size: 1.05rem;
  line-height: 1.7;
  color: var(--muted);
  margin-bottom: 40px;
  font-style: italic;
}

.detail-actions {
  display: flex;
  gap: 16px;
}

/* Grid View */
.farmers-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 30px;
}

.farmer-card {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  cursor: pointer;
  transition: all 0.3s var(--ease);
}

.farmer-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
}

.farmer-card-img {
  height: 280px;
  background-size: cover;
  background-position: center;
  position: relative;
}

.score-chip {
  position: absolute;
  top: 15px;
  right: 15px;
  background: var(--atlantis);
  color: var(--irish-coffee);
  padding: 6px 12px;
  border-radius: 6px;
  font-weight: 800;
  font-size: 0.9rem;
}

.farmer-card-body {
  padding: 24px;
}

.card-region {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.78rem;
  font-weight: 700;
  color: var(--muted);
  margin-bottom: 12px;
}

.card-name {
  font-family: var(--heading-font);
  font-size: 1.3rem;
  color: var(--irish-coffee);
  margin-bottom: 15px;
}

.card-meta {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--muted);
}

.view-profile-btn {
  background: none;
  border: none;
  color: var(--atlantis);
  font-weight: 700;
  font-size: 0.85rem;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

/* Map Section */
.map-info-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.map-stats {
  display: flex;
  gap: 40px;
  margin-top: 40px;
}

.stat-num {
  display: block;
  font-size: 2.2rem;
  font-family: var(--heading-font);
  color: var(--atlantis);
}

.stat-label {
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--muted);
}

.map-graphic-placeholder {
  background: var(--light);
  border-radius: 20px;
  padding: 80px 40px;
  text-align: center;
  border: 2px dashed rgba(0, 0, 0, 0.05);
}

.placeholder-content {
  max-width: 300px;
  margin: 0 auto;
}

.placeholder-content svg { color: var(--atlantis); margin-bottom: 24px; opacity: 0.6; }
.placeholder-content h3 { font-family: var(--heading-font); color: var(--irish-coffee); margin-bottom: 16px; }
.placeholder-content p { font-size: 0.88rem; color: var(--muted); line-height: 1.6; margin-bottom: 24px; }

.coming-soon-pill {
  display: inline-block;
  padding: 6px 14px;
  background: rgba(92, 70, 33, 0.1);
  color: var(--irish-coffee);
  font-weight: 700;
  font-size: 0.72rem;
  border-radius: 4px;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

@media (max-width: 1024px) {
  .detail-grid { grid-template-columns: 1fr; gap: 40px; }
  .map-info-layout { grid-template-columns: 1fr; gap: 40px; }
}

@media (max-width: 768px) {
  .farmer-detail-view { padding: 40px 20px; }
  .detail-name { font-size: 2rem; }
  .detail-actions { flex-direction: column; }
  .map-stats { flex-direction: column; gap: 24px; }
}
</style>
