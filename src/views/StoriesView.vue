<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue'
import { 
  BookOpen, 
  ChevronRight, 
  Calendar, 
  MapPin, 
  User, 
  ArrowRight,
  Play,
  Share2,
  Clock,
  Quote
} from 'lucide-vue-next'

const stories = ref([
  {
    id: 'elgon-ep1',
    title: 'The Steep Slopes of Kapchorwa',
    series: 'Mt. Elgon Origin Series',
    episode: 'Episode 1',
    date: 'March 2026',
    author: 'Nakayiwa Joanita',
    readingTime: '5 min read',
    location: 'Kapchorwa, Uganda',
    excerpt: 'My journey back to the high-altitude farms of Kapchorwa isn’t just a business trip — it’s a reunion with the volcanic soil and the people who make Arabica Bugisu AA legendary.',
    content: `
      <p class="drop-cap reveal">I remember the first time I stood at 1,900 metres in Kapchorwa. The air is thinner, the soil is darker, and the coffee trees look different — stronger, more resilient. This is the birthplace of our Arabica Bugisu AA.</p>
      <p class="reveal">In this first episode of our Origin Series, I follow the lot that would eventually become <strong>NCC-2026-041</strong>. It starts with the farmer, Mr. Cheptegei, who has been tending these specific trees for twenty years. We talk about the rain, the shade trees, and why the volcanic soil here produce that signature bright acidity.</p>
      <blockquote class="editorial-quote reveal">
        “The mountain doesn't give its coffee easily. You have to earn it through patience and precise picking.” 
        <cite>— Mr. Cheptegei, Lead Farmer</cite>
      </blockquote>
      <p class="reveal">We spent three days documenting the selective picking process. Only the blood-red cherries make the cut. Any hint of green or yellow is left for another day. This level of discipline at the farm gate is the only way to ensure the cupping scores we demand in Kampala.</p>
      <div class="story-divider reveal"></div>
      <p class="reveal">The result of this specific lot was exceptional — 84.5 points on the SCA scale. But more importantly, it represents a sustainable income for four households in the Chebonet sub-county. That is the impact we are documenting here.</p>
    `,
    image: 'https://images.unsplash.com/photo-1501333198491-d3a71f4524db?auto=format&fit=crop&q=80',
    tags: ['Mt. Elgon', 'Arabica', 'Traceability']
  },
  {
    id: 'robusta-ep1',
    title: 'The Guardians of Greater Masaka',
    series: 'Fine Robusta Series',
    episode: 'Coming Soon',
    date: 'April 2026',
    author: 'Nakayiwa Joanita',
    readingTime: '4 min read',
    location: 'Masaka, Uganda',
    excerpt: 'Fine Robusta is a science, not a secret. Next week, we travel to the heart of the Masaka region to profile the families transforming Ugandan Robusta into a specialty-grade experience.',
    content: '',
    image: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&q=80',
    tags: ['Masaka', 'Fine Robusta', 'Processing']
  },
  {
    id: 'elgon-ep2',
    title: 'Washed vs Honey: The Drying Bed Debate',
    series: 'Mt. Elgon Origin Series',
    episode: 'Coming Soon',
    date: 'May 2026',
    author: 'Nakayiwa Joanita',
    readingTime: '6 min read',
    location: 'Kapchorwa, Uganda',
    excerpt: 'Does the altitude of Kapchorwa favour the Honey process? We return to the mountain to test new processing protocols with our primary farmer groups.',
    content: '',
    image: 'https://images.unsplash.com/photo-1559056199-641a0ac8b55e?auto=format&fit=crop&q=80',
    tags: ['Mt. Elgon', 'Processing', 'Innovation']
  }
])

const activeStory = ref(stories.value[0])
const isExpanded = ref(false)
const readerElem = ref(null)
const readingProgress = ref(0)
let observer = null

const handleScroll = () => {
  if (!isExpanded.value || !readerElem.value) return
  
  const rect = readerElem.value.getBoundingClientRect()
  const windowHeight = window.innerHeight
  const totalHeight = readerElem.value.scrollHeight
  const progress = Math.max(0, Math.min(100, ((windowHeight - rect.top) / totalHeight) * 100))
  readingProgress.value = progress
}

const setupObserver = () => {
  if (observer) observer.disconnect()
  
  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('active')
      }
    })
  }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' })

  nextTick(() => {
    const reveals = document.querySelectorAll('.reveal')
    reveals.forEach(el => observer.observe(el))
  })
}

const selectStory = (story) => {
  if (story.content) {
    activeStory.value = story
    isExpanded.value = false
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

watch(isExpanded, (val) => {
  if (val) {
    window.addEventListener('scroll', handleScroll)
    nextTick(() => setupObserver())
  } else {
    window.removeEventListener('scroll', handleScroll)
    readingProgress.value = 0
  }
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  if (observer) observer.disconnect()
})
</script>

<template>
  <div class="stories-page">
    <!-- HERO / FEATURED STORY -->
    <section class="featured-hero" v-if="activeStory">
      <div class="hero-bg" :style="{ backgroundImage: `url(${activeStory.image})` }"></div>
      <div class="hero-overlay"></div>
      
      <div class="container hero-container">
        <div class="hero-content-wrap">
          <span class="hero-badge">{{ activeStory.series }} · {{ activeStory.episode }}</span>
          <h1 class="hero-title">{{ activeStory.title }}</h1>
          
          <div class="hero-meta">
            <div class="m-stat">
              <Clock :size="14" />
              <span>{{ activeStory.readingTime }}</span>
            </div>
            <div class="m-stat">
              <MapPin :size="14" />
              <span>{{ activeStory.location }}</span>
            </div>
            <div class="m-stat author-stat">
              <User :size="14" />
              <span>By {{ activeStory.author }}</span>
            </div>
          </div>

          <p class="hero-excerpt">{{ activeStory.excerpt }}</p>

          <div class="hero-actions">
            <button @click="isExpanded = !isExpanded" class="btn-primary">
              {{ isExpanded ? 'Close Story' : 'Read Full Story' }}
              <ChevronRight :size="18" :class="{ 'rotate-90': isExpanded }" />
            </button>
            <button class="btn-outline-glass">
              <Share2 :size="18" /> Share Story
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- FULL STORY CONTENT (EDITED READER) -->
    <transition name="expand">
      <section v-if="isExpanded" class="story-reader" ref="readerElem">
        <!-- Parallax Background Overlay -->
        <div class="reader-parallax-bg" :style="{ backgroundImage: `url(${activeStory.image})` }"></div>
        <div class="reader-noise"></div>
        
        <!-- Reading Progress Bar -->
        <div class="reading-progress-wrap">
          <div class="progress-bar" :style="{ width: readingProgress + '%' }"></div>
        </div>

        <div class="container reader-container">
          <div class="reader-grid">
            <!-- Main Content (70%) -->
            <div class="reader-main">
              <div class="reader-header reveal">
                <Quote :size="40" class="entry-quote" />
              </div>
              
              <div class="story-body">
                <div v-html="activeStory.content" class="story-content-render"></div>
              </div>
              
              <!-- Founder Signature -->
              <div class="founder-signoff reveal">
                <div class="signoff-sep"></div>
                <div class="signoff-body">
                  <div class="signoff-text">
                    <p class="s-name">Nakayiwa Joanita</p>
                    <p class="s-title">Founder & Certified Q-Grader, NUACH Coffee</p>
                  </div>
                  <div class="signoff-seal">
                    <span>Verified Traceability</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Sticky Sidebar (30%) -->
            <aside class="reader-sidebar">
              <div class="sidebar-sticky-wrap">
                <!-- Lot Snapshot Card -->
                <div class="sidebar-card lot-card reveal">
                  <h4>Traceability Snapshot</h4>
                  <div class="lot-metrics">
                    <div class="l-metric">
                      <span class="l-label">Current Lot</span>
                      <span class="l-value">NCC-2026-041</span>
                    </div>
                    <div class="l-metric">
                      <span class="l-label">Cupping Score</span>
                      <span class="l-value highlight">84.5 pts</span>
                    </div>
                    <div class="l-metric">
                      <span class="l-label">Elevation</span>
                      <span class="l-value">1,900 — 2,050m</span>
                    </div>
                    <div class="l-metric">
                      <span class="l-label">Process</span>
                      <span class="l-value">Washed / Origin</span>
                    </div>
                  </div>
                  <div class="l-map-min">
                    <MapPin :size="14" />
                    <span>Kapchorwa, Mt. Elgon</span>
                  </div>
                </div>

                <!-- Chapters Navigator -->
                <div class="sidebar-card nav-card reveal">
                  <h4>Series Chapters</h4>
                  <nav class="side-nav">
                    <div 
                      v-for="story in stories" 
                      :key="'side-' + story.id" 
                      class="side-nav-item"
                      :class="{ 'active': activeStory.id === story.id, 'disabled': !story.content }"
                      @click="selectStory(story)"
                    >
                      <span class="nav-ep">{{ story.episode }}</span>
                      <span class="nav-title">{{ story.title }}</span>
                    </div>
                  </nav>
                </div>

                <!-- Share -->
                <div class="sidebar-share reveal">
                  <p>Involve the community</p>
                  <div class="share-row">
                    <button class="s-btn"><Share2 :size="16" /></button>
                    <button class="s-btn">FB</button>
                    <button class="s-btn">TW</button>
                  </div>
                </div>
              </div>
            </aside>
          </div>

          <div class="story-footer reveal">
            <div class="story-tags">
              <span v-for="tag in activeStory.tags" :key="tag" class="tag-pill">#{{ tag }}</span>
            </div>
            <div class="story-newsletter">
              <div class="newsletter-icon"><BookOpen :size="24" /></div>
              <h3>Traceability Tapes</h3>
              <p>Join 280+ coffee buyers receiving bi-weekly field updates directly from the source.</p>
              <div class="mini-form">
                <input type="email" placeholder="email@example.com" class="mini-input" />
                <button class="btn-primary mini-btn">Join List</button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </transition>

    <!-- RECENT EPISODES GRID -->

    <section class="section feed-section" style="background: var(--light);">
      <div class="container">
        <div class="section-head" style="margin-bottom: 50px;">
          <span class="section-label">Origin Log</span>
          <h2 class="section-title">Documentary <em>Chapters</em></h2>
        </div>

        <div class="stories-grid">
          <div 
            v-for="story in stories" 
            :key="story.id" 
            class="story-card"
            :class="{ 'active': activeStory.id === story.id, 'is-future': !story.content }"
            @click="selectStory(story)"
          >
            <div class="story-card-img" :style="{ backgroundImage: `url(${story.image})` }">
              <div v-if="!story.content" class="coming-soon-badge">Coming Soon</div>
              <div v-if="story.content" class="play-indicator"><Play :size="16" fill="currentColor" /></div>
            </div>
            <div class="story-card-body">
              <div class="card-top">
                <span class="card-series">{{ story.series }}</span>
                <span class="card-ep">{{ story.episode }}</span>
              </div>
              <h3 class="card-title">{{ story.title }}</h3>
              <p class="card-excerpt">{{ story.excerpt }}</p>
              <div class="card-footer">
                <span class="card-date">{{ story.date }}</span>
                <span v-if="story.content" class="read-more">Read Chapter <ArrowRight :size="14" /></span>
                <span v-else class="notify-me">Notify Me</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CALL TO ACTION -->
    <section class="cta-banner traceability-cta">
      <div class="container">
        <h2>Want to trace your specific <em>harvest</em>?</h2>
        <p>Use our Roast Lab to find the lot documentation for every coffee we roast.</p>
        <router-link to="/roast-lab" class="btn-primary">Connect to Lab</router-link>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* ── Story Reader (Cinematic Mode) ── */
.story-reader {
  position: relative;
  background: #fdfdfd;
  padding: 160px 0;
  min-height: 100vh;
  z-index: 10;
}

.reader-parallax-bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  opacity: 0.08; /* Very subtle depth */
  z-index: -1;
  pointer-events: none;
}

.reader-noise {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
  opacity: 0.04;
  z-index: 100;
  pointer-events: none;
}

/* Reading Progress */
.reading-progress-wrap {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background: rgba(137, 198, 48, 0.1);
  z-index: 1000;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, var(--atlantis) 0%, var(--off-white) 100%);
  transition: width 0.1s ease-out;
}

/* Reveal Animations */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.reveal.active {
  opacity: 1;
  transform: translateY(0);
}

.reader-container {
  max-width: 1150px;
  padding-inline: 40px;
}

.reader-grid {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 80px;
  align-items: flex-start;
}

.reader-header {
  margin-bottom: 80px;
  color: rgba(137, 198, 48, 0.2);
}

.story-body {
  font-size: 1.25rem;
  line-height: 1.95;
  color: #2D2D2D;
  font-family: var(--body-font);
}

.story-body :deep(p) {
  margin-bottom: 45px;
}

.story-body :deep(.drop-cap::first-letter) {
  float: left;
  font-size: 5.5rem;
  line-height: 1;
  font-family: var(--heading-font);
  color: var(--irish-coffee);
  margin-right: 25px;
  padding-top: 10px;
  margin-bottom: -5px;
  text-shadow: 4px 4px 0 var(--atlantis);
}

.story-body :deep(.editorial-quote) {
  margin: 100px -60px;
  padding: 80px;
  background: #fff;
  border-left: 6px solid var(--atlantis);
  box-shadow: 0 30px 60px rgba(0,0,0,0.08); /* More refined shadow */
  font-family: var(--heading-font);
  font-size: 1.6rem;
  color: var(--irish-coffee);
  position: relative;
  line-height: 1.5;
}

.story-body :deep(.editorial-quote cite) {
  display: block;
  font-family: var(--body-font);
  font-size: 0.9rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 2px;
  color: var(--muted);
  margin-top: 30px;
  font-style: normal;
}

.story-body :deep(.story-divider) {
  width: 100%;
  height: 40px;
  margin: 100px 0;
  background-image: url("data:image/svg+xml,%3Csvg width='100' height='40' viewBox='0 0 100 40' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M10,20 Q30,5 50,20 T90,20' fill='none' stroke='%2389C630' stroke-width='2' stroke-linecap='round'/%3E%3Ccircle cx='50' cy='20' r='3' fill='%235C4621'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: center;
}

/* Founder Signoff */
.founder-signoff {
  margin-top: 140px;
}

.signoff-sep {
  width: 100%;
  height: 1px;
  background: linear-gradient(to right, var(--atlantis), transparent);
  margin-bottom: 40px;
}

.signoff-body {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.s-name {
  font-family: var(--heading-font);
  font-size: 1.8rem;
  color: var(--irish-coffee);
  margin-bottom: 5px;
}

.s-title {
  font-size: 0.85rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--muted);
}

.signoff-seal {
  padding: 8px 16px;
  border: 1px solid var(--atlantis);
  border-radius: 4px;
  color: var(--atlantis);
  font-size: 0.65rem;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

/* Sidebar Styling (Solid Editorial Mode) */
.reader-sidebar {
  position: relative;
}

.sidebar-sticky-wrap {
  position: sticky;
  top: 120px;
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.sidebar-card {
  background: #fff;
  border-radius: 16px;
  padding: 30px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.03);
  border: 1px solid var(--light);
}

.sidebar-card h4 {
  font-family: var(--heading-font);
  color: var(--irish-coffee);
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 1px solid var(--light);
}

.lot-metrics {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}

.l-metric {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.l-label {
  font-size: 0.75rem;
  font-weight: 700;
  color: var(--muted);
  text-transform: uppercase;
}

.l-value {
  font-size: 0.9rem;
  font-weight: 800;
  color: var(--irish-coffee);
}

.l-value.highlight {
  color: var(--atlantis);
}

.l-map-min {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.8rem;
  color: var(--muted);
  padding-top: 15px;
  border-top: 1px dashed var(--light);
}

/* Side Nav */
.side-nav {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.side-nav-item {
  display: flex;
  flex-direction: column;
  padding: 12px 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  border: 1px solid transparent;
}

.side-nav-item:hover:not(.disabled) {
  background: var(--light);
}

.side-nav-item.active {
  background: var(--off-white);
  border-color: var(--atlantis);
}

.side-nav-item.disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.nav-ep {
  font-size: 0.65rem;
  font-weight: 800;
  color: var(--atlantis);
  text-transform: uppercase;
}

.nav-title {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--irish-coffee);
}

/* Sidebar Share */
.sidebar-share {
  text-align: center;
  background: var(--off-white);
  padding: 20px;
  border-radius: 12px;
}

.sidebar-share p {
  font-size: 0.75rem;
  font-weight: 800;
  color: var(--muted);
  text-transform: uppercase;
  margin-bottom: 15px;
}

.share-row {
  display: flex;
  justify-content: center;
  gap: 12px;
}

.s-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid var(--light);
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--irish-coffee);
  cursor: pointer;
  transition: all 0.3s;
}

.s-btn:hover {
  background: var(--atlantis);
  color: #fff;
  border-color: var(--atlantis);
}

@media (max-width: 1200px) {
  .reader-grid { gap: 40px; }
  .reader-container { max-width: 1000px; }
}

@media (max-width: 1024px) {
  .reader-grid { grid-template-columns: 1fr; }
  .reader-sidebar { order: -1; margin-bottom: 60px; }
  .sidebar-sticky-wrap { position: static; flex-direction: row; flex-wrap: wrap; }
  .sidebar-card { flex: 1; min-width: 280px; }
  .story-body :deep(.editorial-quote) { margin: 60px 0; padding: 50px; }
  .reader-parallax-bg { display: none; } /* Better perf on tablet/mobile */
}

@media (max-width: 768px) {
  .hero-actions { flex-direction: column; }
  .mini-form { flex-direction: column; }
  .signoff-body { flex-direction: column; align-items: flex-start; gap: 20px; }
  .story-reader { padding: 80px 0; }
  .sidebar-sticky-wrap { flex-direction: column; }
}
</style>
