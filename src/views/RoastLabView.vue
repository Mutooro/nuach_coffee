<script setup>
import { ref } from 'vue'
import { 
  FlaskConical,
  FileCheck,
  Calendar,
  MapPin,
  Thermometer,
  Award,
  TrendingUp,
  Coffee
} from 'lucide-vue-next'

const batchRecords = ref([
  {
    lot: 'NCC-2026-041',
    origin: 'Arabica Bugisu AA',
    region: 'Mt. Elgon, Kapchorwa',
    processing: 'Washed',
    roastDate: '04 April 2026',
    profile: 'Medium — City+',
    score: 84.5,
    notes: 'Bright acidity, caramel sweetness, citrus finish. Clean cup.'
  },
  {
    lot: 'NCC-2026-040',
    origin: 'Robusta SC1700',
    region: 'Greater Masaka',
    processing: 'Natural',
    roastDate: '02 April 2026',
    profile: 'Medium — Full City',
    score: 82.0,
    notes: 'Deep chocolate, roasted hazelnuts, persistent crema. Bold body.'
  },
  {
    lot: 'NCC-2026-039',
    origin: 'House Blend',
    region: 'Mt. Elgon + Masaka',
    processing: 'Washed / Natural blend',
    roastDate: '30 March 2026',
    profile: 'Medium',
    score: 83.0,
    notes: 'Balanced sweetness, smooth body, chocolate base. Approachable.'
  },
  {
    lot: 'NCC-2026-038',
    origin: 'Arabica Bugisu AA',
    region: 'Mt. Elgon, Kapchorwa',
    processing: 'Honey',
    roastDate: '28 March 2026',
    profile: 'Medium — City+',
    score: 85.5,
    notes: 'Stone fruit sweetness, floral aroma, syrupy body. Exceptional lot.'
  },
  {
    lot: 'NCC-2026-037',
    origin: 'Robusta SC1700',
    region: 'Greater Masaka',
    processing: 'Washed',
    roastDate: '25 March 2026',
    profile: 'Medium — Full City',
    score: 81.5,
    notes: 'Dark chocolate, earthy-sweet, full body. Consistent quality.'
  },
  {
    lot: 'NCC-2026-036',
    origin: 'Arabica Bugisu AA',
    region: 'Mt. Elgon, Kapchorwa',
    processing: 'Natural',
    roastDate: '22 March 2026',
    profile: 'Medium',
    score: 86.0,
    notes: 'Blueberry, tropical fruit, wine-like acidity. Top lot this season.'
  },
  {
    lot: 'NCC-2026-035',
    origin: 'House Blend',
    region: 'Mt. Elgon + Masaka',
    processing: 'Washed / Natural blend',
    roastDate: '20 March 2026',
    profile: 'Medium',
    score: 82.5,
    notes: 'Clean finish, balanced cup, chocolate undertones. Office-ready.'
  }
])

const getScoreClass = (score) => {
  if (score >= 85) return 'score-excellent'
  if (score >= 83) return 'score-great'
  return 'score-good'
}

const getOriginClass = (origin) => {
  if (origin.includes('Arabica')) return 'origin-arabica'
  if (origin.includes('Robusta')) return 'origin-robusta'
  return 'origin-blend'
}
</script>

<template>
  <div class="roast-lab-page">
    <!-- HERO -->
    <section class="hero" style="min-height: 60vh;">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1495774856032-8b90bbb32b32?auto=format&fit=crop&q=80');"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-badge"><FlaskConical :size="14" /> Roast Lab</span>
        <h1>Batch <em>Records</em>.</h1>
        <p>Every batch is cupped. Every score is recorded. Every record is public. This is the NUACH Coffee quality guarantee — verified, not claimed.</p>
      </div>
    </section>

    <!-- QUALITY COMMITMENT -->
    <section class="section commitment-section" style="background: var(--off-white);">
      <div class="container">
        <div class="commitment-grid">
          <div class="commitment-card">
            <FlaskConical :size="32" class="commitment-icon" />
            <h3>Q-Grader Cupped</h3>
            <p>Every production roast is cupped by a CQI Certified Q Robusta Grader using the SCA cupping protocol.</p>
          </div>
          <div class="commitment-card">
            <FileCheck :size="32" class="commitment-icon" />
            <h3>Publicly Recorded</h3>
            <p>Cupping scores, roast profiles, and lot details are published here — no other Ugandan roastery does this.</p>
          </div>
          <div class="commitment-card">
            <TrendingUp :size="32" class="commitment-icon" />
            <h3>Continuously Improving</h3>
            <p>The batch log builds into a historical record of consistent quality improvement — evidence, not marketing.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- BATCH RECORDS -->
    <section class="section records-section" style="background: var(--light);">
      <div class="container">
        <div class="section-head" style="text-align: center; margin-bottom: 60px;">
          <span class="section-label">Production Log</span>
          <h2 class="section-title">Recent <em>Batch Records</em></h2>
          <p class="records-subtitle">Updated after every production roast. Each entry shows origin, processing, roast profile, and cupping score.</p>
        </div>

        <!-- Desktop Table -->
        <div class="records-table-wrap desktop-only">
          <table class="records-table">
            <thead>
              <tr>
                <th>Lot #</th>
                <th>Origin</th>
                <th>Region</th>
                <th>Processing</th>
                <th>Roast Date</th>
                <th>Profile</th>
                <th>Score</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="batch in batchRecords" :key="batch.lot">
                <td class="lot-cell">{{ batch.lot }}</td>
                <td>
                  <span class="origin-badge" :class="getOriginClass(batch.origin)">{{ batch.origin }}</span>
                </td>
                <td class="region-cell">{{ batch.region }}</td>
                <td>{{ batch.processing }}</td>
                <td>{{ batch.roastDate }}</td>
                <td class="profile-cell">{{ batch.profile }}</td>
                <td>
                  <span class="score-badge" :class="getScoreClass(batch.score)">{{ batch.score }}</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Mobile Cards -->
        <div class="records-cards mobile-only">
          <div v-for="batch in batchRecords" :key="batch.lot" class="record-card">
            <div class="record-card-header">
              <span class="record-lot">{{ batch.lot }}</span>
              <span class="score-badge" :class="getScoreClass(batch.score)">{{ batch.score }}</span>
            </div>
            <h4 class="record-origin">{{ batch.origin }}</h4>
            <div class="record-meta">
              <div class="record-meta-item">
                <MapPin :size="14" />
                <span>{{ batch.region }}</span>
              </div>
              <div class="record-meta-item">
                <Calendar :size="14" />
                <span>{{ batch.roastDate }}</span>
              </div>
              <div class="record-meta-item">
                <Thermometer :size="14" />
                <span>{{ batch.profile }}</span>
              </div>
              <div class="record-meta-item">
                <Coffee :size="14" />
                <span>{{ batch.processing }}</span>
              </div>
            </div>
            <p class="record-notes">{{ batch.notes }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- TASTING NOTES CARDS -->
    <section class="section notes-section" style="background: var(--irish-coffee); color: #fff;">
      <div class="container">
        <div class="section-head" style="text-align: center; margin-bottom: 60px;">
          <span class="section-label" style="color: var(--atlantis);">Cupping Notes</span>
          <h2 class="section-title" style="color: #fff;">What Our <em>Q-Grader</em> Found</h2>
        </div>

        <div class="notes-grid">
          <div v-for="batch in batchRecords.slice(0, 4)" :key="batch.lot + '-note'" class="note-card">
            <div class="note-card-top">
              <span class="note-origin" :class="getOriginClass(batch.origin)">{{ batch.origin }}</span>
              <span class="note-score" :class="getScoreClass(batch.score)">{{ batch.score }}</span>
            </div>
            <p class="note-text">{{ batch.notes }}</p>
            <div class="note-footer">
              <span>{{ batch.lot }}</span>
              <span>{{ batch.roastDate }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <div class="cta-banner">
      <h2>Want cupping reports with <em>every delivery</em>?</h2>
      <p style="color: rgba(255,255,255,0.7); margin-bottom: 30px; font-size: 1.1rem;">Our Hotel & Restaurant Supply programme includes monthly cupping reports for every lot delivered.</p>
      <div class="cta-actions">
        <router-link to="/order" class="btn-primary">Place an Order</router-link>
        <router-link to="/services" class="btn-outline">View Supply Services</router-link>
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

.records-subtitle {
  max-width: 650px;
  margin: 0 auto;
  color: var(--muted);
}

/* Commitment Grid */
.commitment-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.commitment-card {
  text-align: center;
  padding: 40px 30px;
  background: var(--light);
  border-radius: 12px;
  transition: transform 0.3s var(--ease);
}

.commitment-card:hover {
  transform: translateY(-4px);
}

.commitment-icon {
  color: var(--atlantis);
  margin-bottom: 20px;
}

.commitment-card h3 {
  font-family: var(--heading-font);
  color: var(--irish-coffee);
  margin-bottom: 12px;
  font-size: 1.2rem;
}

.commitment-card p {
  font-size: 0.9rem;
  color: var(--muted);
  line-height: 1.6;
}

/* Records Table */
.records-table-wrap {
  overflow-x: auto;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.06);
}

.records-table {
  width: 100%;
  border-collapse: collapse;
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
}

.records-table thead {
  background: var(--irish-coffee);
  color: #fff;
}

.records-table th {
  padding: 16px 20px;
  text-align: left;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  font-weight: 700;
}

.records-table td {
  padding: 18px 20px;
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  font-size: 0.9rem;
  color: var(--dark);
}

.records-table tbody tr {
  transition: background 0.2s;
}

.records-table tbody tr:hover {
  background: rgba(137, 198, 48, 0.04);
}

.lot-cell {
  font-weight: 700;
  font-family: 'Courier New', monospace;
  font-size: 0.85rem;
  color: var(--irish-coffee);
}

.region-cell {
  font-size: 0.85rem;
  color: var(--muted);
}

.profile-cell {
  font-size: 0.85rem;
}

/* Origin Badge */
.origin-badge {
  padding: 4px 12px;
  border-radius: 30px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.origin-arabica {
  background: rgba(137, 198, 48, 0.12);
  color: #5a8c10;
}

.origin-robusta {
  background: rgba(139, 105, 20, 0.12);
  color: #8B6914;
}

.origin-blend {
  background: rgba(92, 70, 33, 0.1);
  color: var(--irish-coffee);
}

/* Score Badge */
.score-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 6px 14px;
  border-radius: 8px;
  font-weight: 800;
  font-size: 0.95rem;
  min-width: 48px;
}

.score-excellent {
  background: rgba(137, 198, 48, 0.15);
  color: #4a7a0a;
}

.score-great {
  background: rgba(255, 193, 7, 0.15);
  color: #8a6d00;
}

.score-good {
  background: rgba(92, 70, 33, 0.1);
  color: var(--irish-coffee);
}

/* Mobile Record Cards */
.records-cards {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.record-card {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
}

.record-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.record-lot {
  font-family: 'Courier New', monospace;
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--muted);
}

.record-origin {
  font-family: var(--heading-font);
  color: var(--irish-coffee);
  font-size: 1.1rem;
  margin-bottom: 12px;
}

.record-meta {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-bottom: 14px;
}

.record-meta-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.8rem;
  color: var(--muted);
}

.record-meta-item svg {
  color: var(--atlantis);
}

.record-notes {
  font-size: 0.85rem;
  color: var(--muted);
  line-height: 1.5;
  font-style: italic;
  padding-top: 12px;
  border-top: 1px solid rgba(0, 0, 0, 0.06);
}

/* Cupping Notes Grid */
.notes-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.note-card {
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  padding: 30px;
  transition: all 0.3s;
}

.note-card:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-3px);
}

.note-card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.note-origin {
  padding: 4px 14px;
  border-radius: 30px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.note-score {
  font-size: 1.1rem;
  font-weight: 800;
}

.note-text {
  font-size: 0.95rem;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.8);
  font-style: italic;
  margin-bottom: 20px;
}

.note-footer {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.4);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-family: 'Courier New', monospace;
}

/* Responsive */
@media (max-width: 1024px) {
  .commitment-grid { grid-template-columns: 1fr 1fr; }
  .notes-grid { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .container { padding: 0 20px; }
  .commitment-grid { grid-template-columns: 1fr; }
  .section { padding: 60px 0; }
}
</style>
