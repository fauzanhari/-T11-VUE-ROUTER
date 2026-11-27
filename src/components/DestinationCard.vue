<script setup>
defineProps({ destination: { type: Object, required: true } })
</script>

<template>
  <RouterLink :to="`/destinasi/${destination.id}`" class="destination-card">
    <div class="card-image">
      <img :src="destination.image" :alt="destination.imageAlt" loading="lazy" />
      <span class="category-pill">{{ destination.category }}</span>
      <span class="card-arrow">↗</span>
    </div>
    <div class="card-info">
      <div class="card-location">⌖ {{ destination.location }}</div>
      <h3>{{ destination.name }}</h3>
      <div class="card-bottom"><span>★ {{ destination.rating }}</span><span>{{ destination.duration }}</span></div>
    </div>
  </RouterLink>
</template>