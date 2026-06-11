# NUACH Coffee — Code Review & SEO Recommendations

**Repository:** [Mutooro/nuach_coffee](https://github.com/Mutooro/nuach_coffee.git)  
**Tech Stack:** Vue 3 + Vite + Vue Router + Vanilla CSS  
**Review Date:** 2026-06-11  
**Reviewer:** AI Assistant

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Architecture Overview](#2-architecture-overview)
3. [Critical SEO Issues](#3-critical-seo-issues)
4. [Important SEO Improvements](#4-important-seo-improvements)
5. [Content & Keyword Opportunities](#5-content--keyword-opportunities)
6. [Implementation Priority](#6-implementation-priority)
7. [Code Examples](#7-code-examples)
8. [Meta Tags Mapping](#8-meta-tags-mapping)
9. [Appendix: Files Reviewed](#9-appendix-files-reviewed)

---

## 1. Executive Summary

NUACH Coffee is a premium Ugandan specialty coffee brand website built as a Vue 3 Single Page Application (SPA). The codebase is well-organized with 10 distinct views, lazy-loaded routes, and a strong content strategy around traceability, science, and farmer empowerment.

**Overall Assessment:** The site has excellent content and brand positioning but **lacks fundamental SEO infrastructure** for a SPA. Without fixes, search engines will struggle to index the rich content properly, and social sharing will show generic previews for all pages.

**Key Risks:**
- No per-page meta titles/descriptions → poor click-through rates from search results
- No structured data → missing rich snippets (products, reviews, FAQs)
- No SSR/prerendering → crawlers see mostly empty HTML
- No sitemap/robots.txt → incomplete indexing

---

## 2. Architecture Overview

### Project Structure
```
nuach_coffee/
├── index.html
├── package.json
├── vite.config.js
├── public/
│   ├── robots.txt          ← MISSING
│   └── sitemap.xml         ← MISSING
└── src/
    ├── main.js
    ├── App.vue
    ├── router/
    │   └── index.js          ← 10 routes, lazy loading, scroll behavior
    └── views/
        ├── HomeView.vue      ← Hero, stats, mission, pillars, FAQ
        ├── AboutView.vue     ← Legacy, vision, ethos, testimonials
        ├── ProductsView.vue  ← Coffee range, gift sets, pricing
        ├── ServicesView.vue  ← B2B supply, training, consulting
        ├── RoastLabView.vue  ← Batch records, cupping scores
        ├── StoriesView.vue   ← Documentary series, traceability
        ├── FarmersView.vue   ← Farmer profiles, traceability map
        ├── EducationView.vue ← Coffee science, processing glossary
        ├── OrderView.vue     ← Order form, pricing, process
        └── ContactView.vue   ← Contact form
```

### Dependencies
```json
{
  "vue": "^3.5.0",
  "vue-router": "^4.4.0",
  "lucide-vue-next": "^1.0.0",
  "vite": "^5.4.0",
  "@vitejs/plugin-vue": "^5.1.0"
}
```

**Observations:**
- Clean dependency tree — no bloat
- Vue Router 4 with `createWebHistory` (good for SEO-friendly URLs)
- Lazy loading via `() => import()` (good for performance)
- `scrollBehavior` implemented (good UX)
- **Missing:** Any head/meta management library

---

## 3. Critical SEO Issues

### 3.1 No Meta Tags / Head Management

**Severity:** 🔴 Critical  
**Impact:** Every page shares the same `<title>` and `<meta name="description">`. Search engines cannot distinguish between `/products` and `/about`. Social shares (Facebook, LinkedIn, Twitter) will show identical previews for all pages.

**Evidence:** No `vue-meta`, `@vueuse/head`, or custom head management found in `package.json` or view files.

**Fix:** Install `@vueuse/head` (lightweight, Vue 3 native):

```bash
npm install @vueuse/head
```

Update `src/main.js`:
```javascript
import { createApp } from 'vue'
import { createHead } from '@vueuse/head'
import App from './App.vue'
import router from './router'

const app = createApp(App)
const head = createHead()

app.use(router)
app.use(head)
app.mount('#app')
```

Then in every view component:
```javascript
import { useHead } from '@vueuse/head'

useHead({
  title: 'Ugandan Specialty Coffee | NUACH Coffee Limited',
  meta: [
    { name: 'description', content: 'Premium Ugandan Arabica and Robusta...' },
    { property: 'og:title', content: '...' },
    { property: 'og:description', content: '...' },
    { property: 'og:image', content: 'https://nuachcoffee.com/og-image.jpg' },
    { property: 'og:type', content: 'website' },
    { property: 'og:url', content: 'https://nuachcoffee.com/' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:site', content: '@ma_mutooro' },
  ],
  link: [
    { rel: 'canonical', href: 'https://nuachcoffee.com/' }
  ]
})
```

---

### 3.2 No Structured Data (Schema.org)

**Severity:** 🔴 Critical  
**Impact:** Missing rich snippets in Google search results. No product listings, no star ratings, no FAQ accordions, no organization knowledge panel.

**Fix:** Add JSON-LD `<script type="application/ld+json">` dynamically per page.

**HomeView.vue — Organization + LocalBusiness:**
```javascript
useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "Organization",
        "name": "NUACH Coffee Limited",
        "url": "https://nuachcoffee.com",
        "logo": "https://nuachcoffee.com/logo.png",
        "description": "Premium Ugandan specialty coffee. CQI Q-Grader approved, fully traceable, roasted fresh in Kampala.",
        "founder": {
          "@type": "Person",
          "name": "Nakayiwa Joanita",
          "jobTitle": "Founder & Certified Q-Grader"
        },
        "address": {
          "@type": "PostalAddress",
          "addressLocality": "Kampala",
          "addressCountry": "UG"
        },
        "contactPoint": {
          "@type": "ContactPoint",
          "contactType": "customer service",
          "availableLanguage": ["English"]
        },
        "sameAs": [
          "https://twitter.com/ma_mutooro",
          "https://linkedin.com/company/nuach-coffee"
        ]
      })
    }
  ]
})
```

**ProductsView.vue — Product Schema (per coffee):**
```javascript
const productSchema = {
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Bugisu AA Arabica",
  "description": "High-altitude Arabica from the slopes of Mt. Elgon. Bright acidity, floral notes, fully traceable.",
  "brand": { "@type": "Brand", "name": "NUACH Coffee" },
  "origin": {
    "@type": "Place",
    "name": "Mt. Elgon, Uganda",
    "elevation": "1800-2200m"
  },
  "offers": {
    "@type": "AggregateOffer",
    "lowPrice": "25000",
    "highPrice": "85000",
    "priceCurrency": "UGX",
    "availability": "https://schema.org/InStock",
    "seller": {
      "@type": "Organization",
      "name": "NUACH Coffee Limited"
    }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "47"
  }
}
```

**HomeView.vue FAQ Section — FAQPage Schema:**
```javascript
const faqSchema = {
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": faqItems.value.map(item => ({
    "@type": "Question",
    "name": item.question,
    "acceptedAnswer": {
      "@type": "Answer",
      "text": item.answer
    }
  }))
}
```

**AboutView.vue Testimonials — Review Schema:**
```javascript
const reviewSchema = {
  "@context": "https://schema.org",
  "@type": "Review",
  "itemReviewed": {
    "@type": "Organization",
    "name": "NUACH Coffee Limited"
  },
  "reviewRating": {
    "@type": "Rating",
    "ratingValue": "5"
  },
  "author": {
    "@type": "Person",
    "name": testimonial.author
  },
  "reviewBody": testimonial.text
}
```

---

### 3.3 Missing Sitemap & Robots.txt

**Severity:** 🔴 Critical  
**Impact:** Search engines don't know which pages exist or how often to crawl them.

**Fix:** Create `public/robots.txt`:
```
User-agent: *
Allow: /
Disallow: /admin
Disallow: /checkout

Sitemap: https://nuachcoffee.com/sitemap.xml
```

Create `public/sitemap.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://nuachcoffee.com/</loc>
    <priority>1.0</priority>
    <changefreq>weekly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/products</loc>
    <priority>0.9</priority>
    <changefreq>weekly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/about</loc>
    <priority>0.8</priority>
    <changefreq>monthly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/services</loc>
    <priority>0.8</priority>
    <changefreq>monthly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/roast-lab</loc>
    <priority>0.8</priority>
    <changefreq>daily</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/stories</loc>
    <priority>0.7</priority>
    <changefreq>weekly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/farmers</loc>
    <priority>0.7</priority>
    <changefreq>monthly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/education</loc>
    <priority>0.7</priority>
    <changefreq>monthly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/order</loc>
    <priority>0.9</priority>
    <changefreq>weekly</changefreq>
  </url>
  <url>
    <loc>https://nuachcoffee.com/contact</loc>
    <priority>0.6</priority>
    <changefreq>monthly</changefreq>
  </url>
</urlset>
```

---

### 3.4 No SSR / Prerendering

**Severity:** 🔴 Critical  
**Impact:** Googlebot and other crawlers receive mostly empty `<div id="app"></div>` HTML. While Google can execute JavaScript, it's slower, less reliable, and other search engines (Bing, DuckDuckGo) struggle with SPAs.

**Options:**

**Option A: Vite Prerender (Quick Fix)**
```bash
npm install -D vite-plugin-prerender
```
```javascript
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import prerender from 'vite-plugin-prerender'

export default defineConfig({
  plugins: [
    vue(),
    prerender({
      routes: [
        '/', '/products', '/about', '/services', '/roast-lab',
        '/stories', '/farmers', '/education', '/order', '/contact'
      ]
    })
  ]
})
```

**Option B: Migrate to Nuxt 3 (Recommended Long-term)**
Nuxt 3 provides SSR, automatic meta management, and sitemap generation out of the box. This is the most robust solution for SEO but requires a migration effort.

---

## 4. Important SEO Improvements

### 4.1 Image Alt Text & Optimization

**Severity:** 🟡 High  
**Issue:** Images like the farmer photo lack `alt` attributes. Search engines and screen readers cannot interpret them.

**Fix:**
```html
<!-- Before -->
<img src="/farmer-sorting.jpg">

<!-- After -->
<img 
  src="/farmer-sorting.webp" 
  alt="Ugandan coffee farmer sorting freshly harvested Robusta beans on raised drying beds in Masaka region, Uganda"
  loading="lazy"
  width="800"
  height="600"
  srcset="/farmer-sorting-400.webp 400w, /farmer-sorting-800.webp 800w"
>
```

**Additional:**
- Convert all images to WebP/AVIF with JPEG fallback
- Implement responsive images with `srcset`
- Add structured data for images where relevant

---

### 4.2 Semantic HTML & Heading Hierarchy

**Severity:** 🟡 High  
**Issue:** The templates use generic `<div>` containers extensively. Missing semantic elements reduce accessibility and SEO clarity.

**Fix:**
```html
<!-- Before -->
<div class="hero">
  <div class="hero-content">
    <h2>Home of Greener Ugandan Origin</h2>
  </div>
</div>

<!-- After -->
<header class="hero" role="banner">
  <section class="hero-content">
    <h1>Home of Greener Ugandan Origin</h1>
    <p>NUACH Coffee Limited focuses on consistent roast profiles...</p>
  </section>
</header>

<main>
  <section aria-labelledby="mission-heading">
    <h2 id="mission-heading">Our Mission</h2>
    <article>
      <h3>Redefining Specialty coffee through science</h3>
      <p>...</p>
    </article>
  </section>
</main>

<footer>
  <p>NUACH Coffee Limited — Crafting Excellence, One Cup at a Time.</p>
</footer>
```

**Heading Rules:**
- One `<h1>` per page
- Logical hierarchy: `h1` → `h2` → `h3` (no skipping)
- Use `id` attributes on section headings for anchor links

---

### 4.3 Breadcrumb Navigation

**Severity:** 🟡 High  
**Benefit:** Improves UX and enables breadcrumb rich snippets in Google.

**Fix:** Add to `App.vue` or a `Breadcrumb.vue` component:
```html
<nav aria-label="breadcrumb">
  <ol itemscope itemtype="https://schema.org/BreadcrumbList">
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/">
        <span itemprop="name">Home</span>
      </a>
      <meta itemprop="position" content="1">
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/products">
        <span itemprop="name">Products</span>
      </a>
      <meta itemprop="position" content="2">
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem" aria-current="page">
      <span itemprop="name">Bugisu AA Arabica</span>
      <meta itemprop="position" content="3">
    </li>
  </ol>
</nav>
```

---

### 4.4 Page Speed Optimization

**Severity:** 🟡 High  

**Actions:**
1. **Preload critical resources** in `index.html`:
```html
<head>
  <link rel="preload" href="/fonts/brand-font.woff2" as="font" type="font/woff2" crossorigin>
  <link rel="preload" href="/images/hero-coffee.webp" as="image" type="image/webp">
</head>
```

2. **Add resource hints:**
```html
<link rel="dns-prefetch" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin>
```

3. **Lazy load below-fold images** (already mentioned above)

4. **Minimize CSS** — consider splitting CSS per route

---

### 4.5 Analytics & Search Console Setup

**Severity:** 🟡 High  

**Add to `index.html`:**
```html
<!-- Google Analytics 4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>

<!-- Google Search Console -->
<meta name="google-site-verification" content="YOUR_VERIFICATION_CODE">
```

**Also set up:**
- Bing Webmaster Tools
- Google Business Profile (for local Kampala searches)

---

## 5. Content & Keyword Opportunities

### 5.1 High-Value Keywords to Target

| Keyword | Search Intent | Target Page |
|---------|-------------|-------------|
| "Ugandan specialty coffee" | Informational/Commercial | Home, Products |
| "Bugisu AA Arabica" | Commercial | Products |
| "Fine Robusta Uganda" | Informational | Education, Products |
| "CQI Q-Grader Uganda" | Informational | About, Services |
| "traceable coffee Uganda" | Commercial | Farmers, Roast Lab |
| "coffee roasting Kampala" | Local/Commercial | Services, Home |
| "Mt. Elgon coffee" | Informational | Stories, Products |
| "Masaka Robusta SC1700" | Informational | Education, Products |
| "sustainable coffee Uganda" | Informational | About, Farmers |
| "coffee cupping Kampala" | Local/Commercial | Services, Roast Lab |

### 5.2 Content Gaps

**Missing Blog/Article Content:**
The site has no blog, which limits long-tail SEO potential. Recommended articles:

1. **"Understanding Uganda's Indigenous Robusta: The SC1700 Story"**
   - Target: "Uganda Robusta SC1700", "indigenous coffee Uganda"
   - Link from: EducationView.vue, ProductsView.vue

2. **"Mt. Elgon vs. Masaka: A Guide to Ugandan Coffee Regions"**
   - Target: "Mt. Elgon coffee", "Masaka coffee", "Ugandan coffee regions"
   - Link from: HomeView.vue, ProductsView.vue

3. **"What is a CQI Q-Grader and Why It Matters for Your Coffee"**
   - Target: "CQI Q-Grader", "coffee grading Uganda"
   - Link from: AboutView.vue, ServicesView.vue

4. **"The Science of Roast Profiles: How NUACH Documents Every Batch"**
   - Target: "coffee roast profiles", "specialty coffee roasting"
   - Link from: RoastLabView.vue

5. **"From Farm to Port: A Day in the Life of a NUACH Coffee Farmer"**
   - Target: "coffee farming Uganda", "direct trade coffee"
   - Link from: FarmersView.vue, StoriesView.vue

**Product Pages:**
Each coffee should have its own dedicated URL:
- `/products/bugisu-aa-arabica`
- `/products/masaka-sc1700-robusta`
- `/products/house-blend`

With unique content including:
- Origin story (200+ words)
- Processing details
- Cupping notes
- Farmer profile
- Brewing recommendations
- Customer reviews

---

## 6. Implementation Priority

| Priority | Task | Effort | Impact |
|----------|------|--------|--------|
| 🔴 **Critical** | Install `@vueuse/head` + add per-page titles/meta | 2-3 hrs | Very High |
| 🔴 **Critical** | Add JSON-LD Schema.org structured data | 3-4 hrs | Very High |
| 🔴 **Critical** | Create `robots.txt` + `sitemap.xml` | 30 min | High |
| 🔴 **Critical** | Set up prerendering (vite-plugin-prerender) | 2-3 hrs | Very High |
| 🟡 **High** | Add image alt text + lazy loading | 1-2 hrs | High |
| 🟡 **High** | Implement semantic HTML + heading hierarchy | 2-3 hrs | Medium |
| 🟡 **High** | Add breadcrumb navigation with schema | 1-2 hrs | Medium |
| 🟡 **High** | Set up Google Analytics 4 + Search Console | 30 min | High |
| 🟢 **Medium** | Create blog content (5 starter articles) | 1-2 days | High |
| 🟢 **Medium** | Optimize images (WebP/AVIF conversion) | 2-3 hrs | Medium |
| 🟢 **Medium** | Add individual product detail pages | 1 day | High |
| 🔵 **Low** | Consider Nuxt 3 migration for full SSR | 1-2 days | Very High |

---

## 7. Code Examples

### 7.1 Complete SEO-Enhanced HomeView.vue Setup

```vue
<script setup>
import { useHead } from '@vueuse/head'

useHead({
  title: 'NUACH Coffee | Premium Ugandan Specialty Coffee',
  titleTemplate: '%s | NUACH Coffee Limited',
  meta: [
    {
      name: 'description',
      content: 'Premium Ugandan Arabica and Robusta coffee. CQI Q-Grader approved, fully traceable, roasted fresh in Kampala. Taste Uganda in every cup.'
    },
    { property: 'og:title', content: 'NUACH Coffee | Premium Ugandan Specialty Coffee' },
    { property: 'og:description', content: 'Premium Ugandan Arabica and Robusta...' },
    { property: 'og:image', content: 'https://nuachcoffee.com/og-home.jpg' },
    { property: 'og:type', content: 'website' },
    { property: 'og:url', content: 'https://nuachcoffee.com/' },
    { property: 'og:site_name', content: 'NUACH Coffee Limited' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:site', content: '@ma_mutooro' },
    { name: 'twitter:creator', content: '@ma_mutooro' },
    { name: 'keywords', content: 'Ugandan coffee, specialty coffee, Bugisu AA, Fine Robusta, Kampala coffee roaster, traceable coffee' }
  ],
  link: [
    { rel: 'canonical', href: 'https://nuachcoffee.com/' }
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        "@context": "https://schema.org",
        "@graph": [
          {
            "@type": "Organization",
            "name": "NUACH Coffee Limited",
            "url": "https://nuachcoffee.com",
            "logo": "https://nuachcoffee.com/logo.png",
            "description": "Premium Ugandan specialty coffee...",
            "founder": {
              "@type": "Person",
              "name": "Nakayiwa Joanita"
            },
            "address": {
              "@type": "PostalAddress",
              "addressLocality": "Kampala",
              "addressCountry": "UG"
            },
            "sameAs": [
              "https://twitter.com/ma_mutooro",
              "https://linkedin.com/company/nuach-coffee"
            ]
          },
          {
            "@type": "WebSite",
            "url": "https://nuachcoffee.com",
            "name": "NUACH Coffee Limited",
            "potentialAction": {
              "@type": "SearchAction",
              "target": "https://nuachcoffee.com/search?q={search_term_string}",
              "query-input": "required name=search_term_string"
            }
          }
        ]
      })
    }
  ]
})
</script>
```

### 7.2 SEO-Enhanced Router with Meta Data

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/',
    name: 'home',
    component: () => import('../views/HomeView.vue'),
    meta: {
      title: 'NUACH Coffee | Premium Ugandan Specialty Coffee',
      description: 'Premium Ugandan Arabica and Robusta...',
      ogImage: 'https://nuachcoffee.com/og-home.jpg'
    }
  },
  {
    path: '/products',
    name: 'products',
    component: () => import('../views/ProductsView.vue'),
    meta: {
      title: 'Our Coffee | Bugisu AA & Fine Robusta | NUACH',
      description: 'Explore single origins and house blends...',
      ogImage: 'https://nuachcoffee.com/og-products.jpg'
    }
  },
  // ... other routes
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes,
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) return savedPosition
    return { top: 0 }
  }
})

// Global afterEach for analytics and meta fallback
router.afterEach((to) => {
  // Google Analytics page tracking
  if (window.gtag) {
    window.gtag('event', 'page_view', {
      page_path: to.path,
      page_title: to.meta.title || 'NUACH Coffee'
    })
  }
})

export default router
```

### 7.3 Reusable SEO Composable

```javascript
// src/composables/useSeo.js
import { useHead } from '@vueuse/head'
import { computed } from 'vue'

export function useSeo({
  title,
  description,
  ogImage = 'https://nuachcoffee.com/og-default.jpg',
  ogType = 'website',
  canonicalPath = ''
} = {}) {
  const siteUrl = 'https://nuachcoffee.com'
  const fullTitle = title ? `${title} | NUACH Coffee Limited` : 'NUACH Coffee Limited'
  const fullUrl = canonicalPath ? `${siteUrl}${canonicalPath}` : siteUrl

  useHead({
    title: fullTitle,
    meta: [
      { name: 'description', content: description },
      { property: 'og:title', content: fullTitle },
      { property: 'og:description', content: description },
      { property: 'og:image', content: ogImage },
      { property: 'og:type', content: ogType },
      { property: 'og:url', content: fullUrl },
      { name: 'twitter:card', content: 'summary_large_image' },
    ],
    link: [
      { rel: 'canonical', href: fullUrl }
    ]
  })
}

// Usage in any view:
// useSeo({
//   title: 'Our Coffee',
//   description: 'Premium Ugandan Arabica...',
//   canonicalPath: '/products'
// })
```

---

## 8. Meta Tags Mapping

Complete title and meta description for every route:

| Route | Title (≤60 chars) | Description (≤160 chars) |
|-------|-------------------|--------------------------|
| `/` | NUACH Coffee \| Premium Ugandan Specialty Coffee | Premium Ugandan Arabica & Robusta from Uganda. CQI Q-Grader approved, fully traceable, roasted fresh in Kampala. |
| `/products` | Our Coffee \| Bugisu AA & Fine Robusta \| NUACH | Explore our single origins and house blends. 100% Ugandan, roasted fresh, with full lot traceability. |
| `/about` | About Us \| Our Vision & Mission \| NUACH Coffee | Meet Nakayiwa Joanita and discover how we're redefining Ugandan specialty coffee through science and faith. |
| `/services` | B2B Coffee Supply & Training \| NUACH Coffee | Office supply, hotel programmes, white-label roasting, and CQI-certified training across Uganda. |
| `/roast-lab` | Roast Lab \| Public Batch Records \| NUACH Coffee | Every batch cupped and scored by a CQI Q-Grader. Full transparency — no other Ugandan roastery does this. |
| `/farmers` | Our Farmers \| Traceable Partnerships \| NUACH | Meet the 50+ farming households behind our harvests. Full traceability from Mt. Elgon to your cup. |
| `/stories` | Origin Stories \| Documentary Series \| NUACH | Bi-weekly field updates from Uganda's coffee regions. Follow the journey from farm to port. |
| `/education` | Coffee Education \| Uganda's Indigenous Robusta \| NUACH | Deep intelligence on Coffea canephora. A free expert resource on Uganda's native coffee heritage. |
| `/order` | Order Coffee \| Kampala Delivery \| NUACH Coffee | Place your order for premium Ugandan coffee. Single packs, weekly supply, or B2B agreements. |
| `/contact` | Contact Us \| NUACH Coffee Limited | Reach the NUACH Coffee team in Kampala. Orders, partnerships, and general enquiries. |

---

## 9. Appendix: Files Reviewed

| File | Status | Notes |
|------|--------|-------|
| `package.json` | ✅ Reviewed | Clean deps, missing head/meta libs |
| `vite.config.js` | ❌ Failed to fetch | — |
| `index.html` | ❌ Failed to fetch | Likely missing preload/resource hints |
| `src/main.js` | ❌ Failed to fetch | Needs `createHead()` integration |
| `src/App.vue` | ❌ Failed to fetch | Needs semantic HTML + breadcrumb |
| `src/router/index.js` | ✅ Reviewed | Good structure, add meta fields |
| `src/views/HomeView.vue` | ✅ Reviewed | Rich content, needs schema + meta |
| `src/views/AboutView.vue` | ✅ Reviewed | Great story content, needs schema |
| `src/views/ProductsView.vue` | ✅ Reviewed | Needs product schema + individual pages |
| `src/views/ServicesView.vue` | ✅ Reviewed | Good B2B content |
| `src/views/RoastLabView.vue` | ✅ Reviewed | Unique transparency feature — highlight in schema |
| `src/views/StoriesView.vue` | ✅ Reviewed | Needs Article schema |
| `src/views/FarmersView.vue` | ✅ Reviewed | Needs Person/Organization schema per farmer |
| `src/views/EducationView.vue` | ✅ Reviewed | Excellent content, needs Article schema |
| `src/views/OrderView.vue` | ✅ Reviewed | Needs conversion tracking + form schema |
| `src/views/ContactView.vue` | ❌ Failed to fetch | — |

---

*Review generated on 2026-06-11. For questions or implementation support, refer to the code examples in Section 7.*
