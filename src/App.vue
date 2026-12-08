<script setup>
import { ref } from "vue";
import DiceRoller from "./DiceRoller.vue";
</script>

<template>
  <h1>JavaScript dobbelstenen</h1>
  <DiceRoller v-model="count" />
  <p>Totaal aantal 6'en: {{ count[6] }}</p>
</template>