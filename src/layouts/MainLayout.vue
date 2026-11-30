<template>
  <q-layout view="hHh lpR fFf" class="site-shell">
    <q-header class="site-header" elevated>
      <q-toolbar class="site-toolbar">
        <router-link to="/" class="brand-link">
          <div class="brand-mark">MU</div>
          <div>
            <div class="brand-name">CINEMATIC ARCHIVE</div>
            <div class="brand-subtitle">An independent superhero movie guide</div>
          </div>
        </router-link>
        <q-space />
        <div class="desktop-nav">
          <router-link to="/" class="nav-link">Movie guide</router-link>
          <router-link to="/about" class="nav-link">About</router-link>
          <router-link to="/disclaimer" class="nav-link">Disclaimer</router-link>
          <router-link to="/privacy" class="nav-link">Privacy</router-link>
          <router-link to="/contact" class="nav-link">Contact</router-link>
        </div>
        <q-btn flat round dense icon="menu" class="mobile-menu-btn">
          <q-menu>
            <q-list style="min-width: 180px">
              <q-item clickable v-close-popup to="/"><q-item-section>Movie guide</q-item-section></q-item>
              <q-item clickable v-close-popup to="/about"><q-item-section>About</q-item-section></q-item>
              <q-item clickable v-close-popup to="/disclaimer"><q-item-section>Disclaimer</q-item-section></q-item>
              <q-item clickable v-close-popup to="/privacy"><q-item-section>Privacy</q-item-section></q-item>
              <q-item clickable v-close-popup to="/contact"><q-item-section>Contact</q-item-section></q-item>
            </q-list>
          </q-menu>
        </q-btn>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>

    <q-footer class="site-footer">
      <div class="footer-inner">
        <div class="footer-brand">CINEMATIC ARCHIVE</div>
        <div class="footer-copy">An independent fan-made movie reference. Not affiliated with, endorsed by, or sponsored by Marvel, Disney, or any film studio.</div>
        <div class="footer-links">
          <router-link to="/about">About</router-link>
          <router-link to="/privacy">Privacy policy</router-link>
          <router-link to="/disclaimer">Disclaimer</router-link>
          <router-link to="/contact">Contact</router-link>
        </div>
        <div class="copyright">© {{ new Date().getFullYear() }} Cinematic Archive. All rights reserved.</div>
      </div>
    </q-footer>
  </q-layout>
</template>

<script>
import { defineComponent } from 'vue'

export default defineComponent({ name: 'MainLayout' })
</script>
