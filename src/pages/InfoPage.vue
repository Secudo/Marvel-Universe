<template>
  <q-page class="info-page">
    <div class="info-wrap">
      <div class="eyebrow">CINEMATIC ARCHIVE</div>
      <h1>{{ title }}</h1>
      <p class="info-lead">{{ lead }}</p>
      <div class="info-content"><slot /></div>
      <router-link to="/" class="back-link"><q-icon name="arrow_back" /> Back to the movie guide</router-link>
    </div>
  </q-page>
</template>
<script>
import { defineComponent } from 'vue'
export default defineComponent({ name: 'InfoPage', props: { title: { type: String, required: true }, lead: { type: String, required: true } } })
</script>
