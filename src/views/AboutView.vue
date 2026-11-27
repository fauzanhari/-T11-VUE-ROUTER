<script setup>
import { destinations } from "../data/destinations";
const studentName = "FAUZAN HARI RAMDANI";
const studentNim = "F1D02410047";
</script>

<template>
  <section class="about-hero">
    <div class="about-hero-inner">
      <p class="eyebrow light">A NOTE FROM US</p>
      <h1>Made for the<br /><em>curious ones.</em></h1>
      <p>
        For the ones who take a detour, stop for the view, and always want to
        know what's around the corner.
      </p>
    </div>
  </section>
  <section class="section-wrap about-content">
    <div class="about-story">
      <p class="eyebrow">OUR LITTLE IDEA</p>
      <h2>Explore closer.<br />Feel <em>more.</em></h2>
      <p>
        LOKA Explore is a simple destination catalog that brings a few beautiful
        places in Lombok into one friendly space. It's made to help you get
        inspired, find a destination, and plan your next small adventure.
      </p>
      <p>
        Whether you're looking for a beach, a waterfall, a hill, or a quiet
        green corner, we hope this little guide gives you a reason to step
        outside.
      </p>
    </div>
    <div class="about-card">
      <span class="about-icon">L</span>
      <p class="eyebrow">PROJECT DETAILS</p>
      <h3>LOKA Explore</h3>
      <div class="about-line">
        <span>NAME</span><strong>{{ studentName }}</strong>
      </div>
      <div class="about-line">
        <span>NIM </span><strong>{{ studentNim }}</strong>
      </div>
      <div class="about-line">
        <span>Destination data</span
        ><strong>{{ destinations.length }} places</strong>
      </div>
      <div class="about-line">
        <span>Built with</span><strong>Vue 3 · Vue Router</strong>
      </div>
    </div>
  </section>
  <section class="about-bottom section-wrap">
    <p class="eyebrow">KEEP EXPLORING</p>
    <h2>There's always<br /><em>more to discover.</em></h2>
    <RouterLink to="/destinasi" class="button button-dark"
      >Find your next place ↗</RouterLink
    >
  </section>
</template>
