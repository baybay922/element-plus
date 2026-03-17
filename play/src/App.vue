<template>
  <div class="app-root">
    <TheNavbar />
    <main>
      <TheHero />
      <!-- Additional sections (About, Products, Solutions, Marketing, Contact)
           can be added here as separate components -->
    </main>
  </div>
</template>

<script setup lang="ts">
import TheNavbar from './components/TheNavbar.vue'
import TheHero from './components/TheHero.vue'
</script>

<style lang="scss">
/* ── Global Reset & Base Styles ── */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  /* Color palette */
  --color-bg: #06091a;
  --color-bg-surface: #0c1130;
  --color-primary: #00d2ff;
  --color-secondary: #7b2ff7;
  --color-accent: #ff6b9d;
  --color-text: #ffffff;
  --color-text-muted: rgba(255, 255, 255, 0.6);

  /* Typography */
  --font-sans:
    'PingFang SC', 'Helvetica Neue', Helvetica, 'Segoe UI', Arial, sans-serif;

  /* Spacing & radii */
  --radius-sm: 6px;
  --radius-md: 12px;
  --radius-lg: 20px;
  --radius-xl: 32px;
}

html {
  scroll-behavior: smooth;
  font-size: 16px;
}

body {
  font-family: var(--font-sans);
  background-color: var(--color-bg);
  color: var(--color-text);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  overflow-x: hidden;
}

/* Element Plus overrides for dark theme */
.el-button--primary {
  --el-button-bg-color: var(--color-primary);
  --el-button-border-color: var(--color-primary);
  --el-button-hover-bg-color: #33daff;
  --el-button-hover-border-color: #33daff;
}

.app-root {
  min-height: 100vh;
  width: 100%;
  background: var(--color-bg);
}

/* Scrollbar styling */
::-webkit-scrollbar {
  width: 6px;
}

::-webkit-scrollbar-track {
  background: var(--color-bg);
}

::-webkit-scrollbar-thumb {
  background: rgba(0, 210, 255, 0.25);
  border-radius: 3px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(0, 210, 255, 0.5);
}
</style>
