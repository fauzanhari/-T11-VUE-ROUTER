<script setup>
import { destinations } from '../data/destinations'
import DestinationCard from '../components/DestinationCard.vue'
const featured = destinations.slice(0, 3)
</script>

<template>
  <div class="home-page">
    <section class="hero">
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <p class="eyebrow light">THE ISLAND IS CALLING</p>
        <h1>Find your own<br /><em>kind of paradise.</em></h1>
        <p class="hero-copy">From quiet coastlines to hidden waterfalls, find a little wonder in every corner of Lombok.</p>
        <RouterLink to="/destinasi" class="button button-light">Explore destinations <span>↗</span></RouterLink>
      </div>
      <div class="hero-note"><span>01 / 08</span><span>Discover Lombok, Indonesia</span></div>
    </section>

    <section class="intro section-wrap">
      <div class="intro-label"><span class="tiny-dot"></span> A LITTLE ISLAND, A LOT TO DISCOVER</div>
      <div class="intro-grid">
        <h2>Some places just<br />make you <em>feel alive.</em></h2>
        <div class="intro-text">
          <p>Take the scenic route. Chase the waves. Find a spot where time slows down. LOKA is your little guide to discovering the beautiful side of Lombok.</p>
          <RouterLink to="/destinasi" class="text-link">Browse all destinations <span>↗</span></RouterLink>
        </div>
      </div>
    </section>

    <section class="featured section-wrap">
      <div class="section-heading">
        <div><p class="eyebrow">THE GOOD PLACES</p><h2>Worth the <em>journey.</em></h2></div>
        <RouterLink to="/destinasi" class="text-link">See all places <span>↗</span></RouterLink>
      </div>
      <div class="destination-grid">
        <DestinationCard v-for="destination in featured" :key="destination.id" :destination="destination" />
      </div>
    </section>

    <section class="quote-band">
      <div class="quote-inner"><span class="quote-mark">“</span><p>Travel isn't always about going far.<br />Sometimes, it's about seeing what's close in a new way.</p><span class="quote-caption">LOKA NOTES · 01</span></div>
    </section>

    <section class="cta-section section-wrap">
      <div class="cta-image"><img src="https://images.unsplash.com/photo-1500375592092-40eb2168fd21?auto=format&fit=crop&w=1400&q=85" alt="Laut Lombok" /></div>
      <div class="cta-content"><p class="eyebrow">YOUR NEXT STORY STARTS HERE</p><h2>Take the long way<br />to <em>something beautiful.</em></h2><RouterLink to="/destinasi" class="button button-dark">Let's explore <span>↗</span></RouterLink></div>
    </section>
  </div>
</template>