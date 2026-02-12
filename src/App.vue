<script setup>
import {ref } from 'vue'
import Navbar from './components/Navbar.vue';
import Hero from './components/Hero.vue';
import HomeCards from './components/HomeCards.vue';
import JobListings from './components/JobListings.vue';


</script>

<template>
  <div>
    <Navbar />
    <Hero title = 'Test Title' subtitle = 'Test Subtitle'/>
    <HomeCards />
    <JobListings :limit="3" :showBtn = "true" />
  </div>
</template>
