<script setup>
import { ref } from "vue";
import dobbledsteen from "./HelloWorld.vue";
</script>

<template>
  <h1>JavaScript dobbelstenen</h1>
  <Dobblesteen v-model="count" />
  <p>Totaal aantal 6'en: {{ count[6] }}</p>
</template>