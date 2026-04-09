<template>
  <nav :class="{ 'scrolled': isScrolled, 'menu-open': isMenuOpen }">
    <router-link to="/" class="nav-logo" @click="isMenuOpen = false">
      <img src="../img/logo.jpeg" alt="NUACH Coffee" class="logo-img">
    </router-link>

    <div class="menu-toggle" @click="toggleMenu">
      <div class="hamburger">
        <span></span>
        <span></span>
        <span></span>
      </div>
    </div>

    <ul class="nav-links" :class="{ 'active': isMenuOpen }">
      <li><router-link to="/" @click="isMenuOpen = false">Home</router-link></li>
      <li><router-link to="/products" @click="isMenuOpen = false">Products</router-link></li>
      <li><router-link to="/services" @click="isMenuOpen = false">Services</router-link></li>
      
      <!-- Traceability Dropdown -->
      <li class="has-dropdown" :class="{ 'dropdown-open': activeDropdown === 'traceability' }">
        <button class="dropdown-trigger" @click="toggleDropdown('traceability')">
          Traceability <ChevronDown :size="14" class="dropdown-chevron" />
        </button>
        <ul class="dropdown-menu">
          <li><router-link to="/stories" @click="closeMenu">Origin Stories</router-link></li>
          <li><router-link to="/farmers" @click="closeMenu">Farmer Profiles</router-link></li>
          <li><router-link to="/roast-lab" @click="closeMenu">Roast Lab</router-link></li>
          <li><router-link to="/education" @click="closeMenu">Education Hub</router-link></li>
        </ul>
      </li>

      <li><router-link to="/about" @click="isMenuOpen = false">Our Story</router-link></li>
      <li><router-link to="/contact" @click="isMenuOpen = false">Contact</router-link></li>
      <li class="mobile-only">
        <router-link to="/order" class="nav-cta" @click="isMenuOpen = false">
          Order Now
        </router-link>
      </li>
    </ul>

    <router-link to="/order" class="nav-cta desktop-only">
      Order Now
    </router-link>

    <!-- Scroll to Top -->
    <button 
      class="scroll-top" 
      :class="{ 'visible': isScrolled }"
      @click="scrollToTop"
      aria-label="Scroll to top"
    >
      <ArrowUp :size="20" />
    </button>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { ArrowUp, ChevronDown } from 'lucide-vue-next'

const isScrolled = ref(false)
const isMenuOpen = ref(false)
const activeDropdown = ref(null)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 400
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
  if (!isMenuOpen.value) activeDropdown.value = null
  if (isMenuOpen.value) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
}

const toggleDropdown = (name) => {
  if (window.innerWidth <= 768) {
    activeDropdown.value = activeDropdown.value === name ? null : name
  }
}

const closeMenu = () => {
  isMenuOpen.value = false
  activeDropdown.value = null
  document.body.style.overflow = ''
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  document.body.style.overflow = ''
})
</script>

<style scoped>
.logo-img {
  height: 50px;
  width: auto;
  transition: height 0.4s var(--ease);
}

.scrolled .logo-img {
  height: 40px;
}

/* ── Dropdown ── */
.has-dropdown {
  position: relative;
}

.dropdown-trigger {
  background: none;
  border: none;
  color: #fff;
  font-family: var(--body-font);
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 0;
  transition: color 0.3s;
}

.dropdown-trigger:hover, .dropdown-open .dropdown-trigger {
  color: var(--atlantis);
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  background: #fff;
  min-width: 200px;
  border-radius: 8px;
  padding: 12px 0;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  opacity: 0;
  visibility: hidden;
  transform: translateY(10px);
  transition: all 0.3s var(--ease);
  list-style: none;
  z-index: 100;
}

.has-dropdown:hover .dropdown-menu {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-menu li {
  margin: 0 !important;
}

.dropdown-menu a {
  display: block;
  padding: 10px 24px !important;
  color: var(--irish-coffee) !important;
  font-size: 0.88rem !important;
  font-weight: 700 !important;
  text-decoration: none;
  transition: background 0.2s, color 0.2s;
}

.dropdown-menu a:hover {
  background: rgba(137, 198, 48, 0.1);
  color: var(--atlantis) !important;
}

/* ── Scroll to Top ── */
.scroll-top {
  position: fixed;
  bottom: 24px;
  right: 24px;
  width: 48px;
  height: 48px;
  background: var(--atlantis);
  color: var(--irish-coffee);
  border: none;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  opacity: 0;
  visibility: hidden;
  transition: all 0.4s var(--ease);
  z-index: 1200;
}

.scroll-top.visible {
  opacity: 1;
  visibility: visible;
}

.scroll-top:hover {
  transform: translateY(-4px);
  background: var(--irish-coffee);
  color: var(--atlantis);
}

@media (max-width: 768px) {
  .scroll-top {
    bottom: 20px;
    right: 20px;
    width: 44px;
    height: 44px;
  }

  /* Mobile Dropdown */
  .has-dropdown {
    width: 100%;
  }

  .dropdown-trigger {
    width: 100%;
    justify-content: center;
    font-size: 1.1rem;
    padding: 10px 0;
  }

  .dropdown-menu {
    position: static;
    opacity: 1;
    visibility: visible;
    transform: none;
    box-shadow: none;
    background: rgba(0, 0, 0, 0.2);
    padding: 0;
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.4s ease;
  }

  .dropdown-open .dropdown-menu {
    max-height: 400px;
    margin-top: 10px;
    padding: 10px 0;
  }

  .dropdown-menu a {
    color: #fff !important;
    text-align: center;
    padding: 12px 0 !important;
    font-size: 1rem !important;
    opacity: 0.8;
  }

  .dropdown-menu a:active {
    background: rgba(255, 255, 255, 0.1);
  }

  .dropdown-chevron {
    transition: transform 0.3s;
  }

  .dropdown-open .dropdown-chevron {
    transform: rotate(180deg);
  }
}
</style>
