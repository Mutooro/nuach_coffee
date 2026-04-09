<template>
  <footer>
    <div class="footer-grid">
      <!-- Brand — always full-width on mobile -->
      <div class="footer-brand">
        <img src="../img/logo.jpeg" alt="NUACH Coffee" class="footer-logo">
        <p>Specialty coffee roasted in Kampala, Uganda. Traceable, scientific, and dignified from Uganda to the world.</p>
        <p class="footer-tagline">"Roasted with purpose. Grown with pride."</p>
        <div class="social-links">
          <a href="https://www.linkedin.com/in/nuach-coffee-limited-5407813b9" target="_blank" aria-label="LinkedIn">
            <Linkedin :size="22" />
          </a>
          <a href="https://instagram.com/nuachagroenterprise" target="_blank" aria-label="Instagram">
            <Instagram :size="22" />
          </a>
        </div>
      </div>

      <!-- Navigate -->
      <div class="footer-links">
        <h4>Navigation</h4>
        <ul>
          <li><router-link to="/">Home</router-link></li>
          <li><router-link to="/products">Products</router-link></li>
          <li><router-link to="/services">Services</router-link></li>
          <li><router-link to="/about">Our Story</router-link></li>
          <li><router-link to="/contact">Contact</router-link></li>
          <li><router-link to="/order" class="footer-nav-order">Order Now →</router-link></li>
        </ul>
      </div>

      <!-- Traceability Hub -->
      <div class="footer-links">
        <h4>Traceability</h4>
        <ul>
          <li><router-link to="/stories">Origin Stories</router-link></li>
          <li><router-link to="/farmers">Farmer Profiles</router-link></li>
          <li><router-link to="/roast-lab">Roast Lab</router-link></li>
          <li><router-link to="/education">Education Hub</router-link></li>
        </ul>
      </div>

      <!-- Connect -->
      <div class="footer-links">
        <h4>Connect</h4>
        <ul>
          <li class="contact-row">
            <Phone :size="14" class="contact-icon" />
            <a href="tel:+256759824245">0759 824 245</a>
          </li>
          <li class="contact-row">
            <Phone :size="14" class="contact-icon" />
            <a href="tel:+256789307703">0789 307 703</a>
          </li>
          <li class="contact-row">
            <Mail :size="14" class="contact-icon" />
            <span class="contact-email">nuachagroenterprise<br>@gmail.com</span>
          </li>
          <li class="contact-row">
            <MapPin :size="14" class="contact-icon" />
            <span>Nakawa, Kampala</span>
          </li>
        </ul>
      </div>

      <!-- Vision — spans full width on mobile -->
      <div class="footer-vision">
        <p class="vision-quote">
          "To make our Fine and Specialty coffees the undisputed global benchmark for excellence, purpose, and human dignity."
        </p>
        <router-link to="/order" class="footer-order-btn">Place an Order</router-link>
      </div>
    </div>

    <div class="footer-bottom">
      <p>&copy; 2026 NUACH Coffee Limited · Nakawa, Kampala, Uganda</p>
    </div>
  </footer>
</template>

<script setup>
import { Linkedin, Instagram, Mail, MapPin, Phone } from 'lucide-vue-next'
</script>

<style scoped>
/* ── Footer Grid ── */
.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  grid-template-rows: auto auto;
  gap: 50px 40px;
  margin-bottom: 50px;
}

/* Brand takes left column, spans both rows */
.footer-brand {
  grid-column: 1;
  grid-row: 1 / 3;
}

/* Nav columns sit top-right */
.footer-links:nth-of-type(1) { grid-column: 2; grid-row: 1; }
.footer-links:nth-of-type(2) { grid-column: 3; grid-row: 1; }
.footer-links:nth-of-type(3) { grid-column: 4; grid-row: 1; }

/* Vision spans columns 2–4, row 2 */
.footer-vision {
  grid-column: 2 / 5;
  grid-row: 2;
}

.footer-logo {
  height: 70px;
  width: auto;
  margin-bottom: 18px;
}

.footer-brand p {
  font-size: 0.88rem;
  line-height: 1.65;
  opacity: 0.7;
}

.footer-tagline {
  font-style: italic;
  color: rgba(255,255,255,0.4);
  font-size: 0.8rem;
  margin-top: 8px;
}

.social-links {
  display: flex;
  gap: 18px;
  margin-top: 22px;
}
.social-links a {
  color: rgba(255,255,255,0.55);
  transition: color 0.3s;
}
.social-links a:hover { color: var(--atlantis); }

/* ── Nav col ── */
.footer-links h4 {
  color: #fff;
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  margin-bottom: 18px;
}
.footer-links ul { list-style: none; }
.footer-links li { margin-bottom: 10px; }
.footer-links a {
  color: rgba(255,255,255,0.6);
  text-decoration: none;
  font-size: 0.87rem;
  transition: color 0.3s;
}
.footer-links a:hover { color: var(--atlantis); }
.footer-links a.router-link-active { color: var(--atlantis); }

.footer-nav-order {
  color: var(--atlantis) !important;
  font-weight: 700;
  margin-top: 4px;
  display: inline-block;
}

/* ── Contact rows ── */
.contact-row {
  display: flex;
  align-items: flex-start;
  gap: 9px;
  margin-bottom: 10px;
}
.contact-icon {
  color: var(--atlantis);
  flex-shrink: 0;
  margin-top: 2px;
}
.contact-row a,
.contact-row span {
  color: rgba(255,255,255,0.6);
  text-decoration: none;
  font-size: 0.85rem;
  line-height: 1.45;
  transition: color 0.3s;
}
.contact-row a:hover { color: var(--atlantis); }
.contact-email { word-break: break-word; }

/* ── Vision ── */
.vision-quote {
  font-style: italic;
  font-size: 0.88rem;
  line-height: 1.65;
  opacity: 0.65;
  margin-bottom: 20px;
  max-width: 100%;
}

.footer-order-btn {
  display: inline-block;
  padding: 12px 28px;
  background: rgba(137, 198, 48, 0.12);
  border: 1.5px solid rgba(137, 198, 48, 0.3);
  color: var(--atlantis);
  border-radius: 4px;
  font-size: 0.82rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  text-decoration: none;
  transition: all 0.3s;
}
.footer-order-btn:hover {
  background: var(--atlantis);
  color: var(--irish-coffee);
}

/* ── Bottom bar ── */
.footer-bottom {
  border-top: 1px solid rgba(255,255,255,0.08);
  padding-top: 24px;
  text-align: center;
  font-size: 0.82rem;
  opacity: 0.55;
}

/* ── Responsive: tablet ── */
@media (max-width: 1024px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto auto auto;
    gap: 36px 40px;
  }
  .footer-brand {
    grid-column: 1 / -1;
    grid-row: 1;
  }
  .footer-links:nth-of-type(1) { grid-column: 1; grid-row: 2; }
  .footer-links:nth-of-type(2) { grid-column: 2; grid-row: 2; }
  .footer-vision {
    grid-column: 1 / -1;
    grid-row: 3;
  }
}

/* ── Responsive: mobile ── */
@media (max-width: 768px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto auto auto;
    gap: 28px 24px;
    margin-bottom: 30px;
  }

  /* Brand: full width top */
  .footer-brand {
    grid-column: 1 / -1;
    grid-row: 1;
    text-align: center;
  }
  .footer-brand .social-links {
    justify-content: center;
  }
  .footer-logo {
    height: 60px;
    margin-bottom: 14px;
  }

  /* Nav + Connect side by side */
  .footer-links:nth-of-type(1) { grid-column: 1; grid-row: 2; }
  .footer-links:nth-of-type(2) { grid-column: 2; grid-row: 2; }
  .footer-links h4 { font-size: 0.72rem; margin-bottom: 12px; }
  .footer-links li { margin-bottom: 8px; }
  .footer-links a { font-size: 0.82rem; }

  /* Vision: full width bottom */
  .footer-vision {
    grid-column: 1 / -1;
    grid-row: 3;
    text-align: center;
  }
  .footer-order-btn {
    width: 100%;
    text-align: center;
    padding: 12px;
  }

  .footer-bottom {
    padding-top: 16px;
    font-size: 0.75rem;
  }
}

/* ── Responsive: small phones ── */
@media (max-width: 400px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
  .footer-links:nth-of-type(1) { grid-column: 1; grid-row: 2; }
  .footer-links:nth-of-type(2) { grid-column: 1; grid-row: 3; }
  .footer-vision { grid-column: 1; grid-row: 4; }
}
</style>
