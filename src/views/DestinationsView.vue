<script setup>
import { computed, ref } from 'vue'
import { destinations } from '../data/destinations'
import DestinationCard from '../components/DestinationCard.vue'
const search = ref('')
const category = ref('Semua')
const categories = ['Semua', ...new Set(destinations.map(item => item.category))]
const filtered = computed(() => destinations.filter(item => {
  const matchCategory = category.value === 'Semua' || item.category === category.value
  const query = search.value.toLowerCase()
  const matchSearch = item.name.toLowerCase().includes(query) || item.location.toLowerCase().includes(query)
  return matchCategory && matchSearch
}))
</script>

<template>
  <section class="listing-hero">
    <div class="listing-hero-inner"><p class="eyebrow light">THE LOKA COLLECTION</p><h1>Places to<br /><em>fall in love with.</em></h1><p>Little escapes, big views, and places you'll want to come back to.</p></div>
  </section>
  <section class="section-wrap listing-section">
    <div class="listing-toolbar">
      <div class="listing-count"><strong>{{ filtered.length }}</strong> places to discover</div>
      <div class="search-box"><span>⌕</span><input v-model="search" type="search" placeholder="Search a place..." /></div>
    </div>
    <div class="filters">
      <button v-for="item in categories" :key="item" :class="{ selected: category === item }" @click="category = item">{{ item }}</button>
    </div>
    <div v-if="filtered.length" class="destination-grid">
      <DestinationCard v-for="destination in filtered" :key="destination.id" :destination="destination" />
    </div>
    <div v-else class="empty-state"><span>⌕</span><h3>No places found</h3><p>Try another keyword or category.</p><button class="button button-dark" @click="search = ''; category = 'Semua'">Reset search</button></div>
  </section>
</template>