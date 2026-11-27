<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { destinations } from '../data/destinations'
const route = useRoute()
const destination = computed(() => destinations.find(item => item.id === Number(route.params.id)))
</script>

<template>
  <div v-if="destination" class="detail-page">
    <div class="detail-cover"><img :src="destination.image" :alt="destination.imageAlt" /><div class="cover-shade"></div><div class="detail-cover-text"><RouterLink to="/destinasi" class="back-link">← Back to destinations</RouterLink><span class="category-pill">{{ destination.category }}</span><h1>{{ destination.name }}</h1><p>⌖ {{ destination.location }}</p></div></div>
    <section class="detail-content section-wrap">
      <div class="detail-main"><p class="eyebrow">A PLACE TO REMEMBER</p><h2>Get to know<br /><em>the place.</em></h2><p class="detail-description">{{ destination.description }}</p><h3>Little highlights</h3><ul class="highlight-list"><li v-for="highlight in destination.highlights" :key="highlight"><span>✦</span>{{ highlight }}</li></ul></div>
      <aside class="detail-info"><div class="info-row"><span>Entrance / Cost</span><strong>{{ destination.price }}</strong></div><div class="info-row"><span>Best time</span><strong>{{ destination.bestTime }}</strong></div><div class="info-row"><span>Suggested time</span><strong>{{ destination.duration }}</strong></div><div class="info-row"><span>Visitor rating</span><strong>★ {{ destination.rating }}</strong></div><RouterLink to="/destinasi" class="button button-dark full-button">Explore another place ↗</RouterLink></aside>
    </section>
  </div>
  <section v-else class="not-found-page"><span class="not-found-number">404</span><h1>Place not found.</h1><p>Looks like this destination is off the map.</p><RouterLink to="/destinasi" class="button button-dark">Back to destinations ↗</RouterLink></section>
</template>