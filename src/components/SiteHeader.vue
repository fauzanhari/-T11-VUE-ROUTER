<script setup>
import { ref } from "vue";
import { useRoute } from "vue-router";
const route = useRoute();
const menuOpen = ref(false);
const links = [
  { label: "Home", to: "/" },
  { label: "Destinations", to: "/destinasi" },
  { label: "About", to: "/tentang" },
];
</script>

<template>
  <header class="site-header">
    <div class="nav-shell">
      <RouterLink to="/" class="brand" @click="menuOpen = false">
        <span class="brand-mark">L</span>
        <span>LOKA<span class="brand-light">EXPLORE</span></span>
      </RouterLink>
      <button
        class="menu-toggle"
        aria-label="Toggle navigation"
        @click="menuOpen = !menuOpen">
        ☰
      </button>
      <nav :class="{ open: menuOpen }">
        <RouterLink
          v-for="link in links"
          :key="link.to"
          :to="link.to"
          :class="{ active: route.path === link.to }"
          @click="menuOpen = false">
          {{ link.label }}
        </RouterLink>
      </nav>
    </div>
  </header>
</template>
