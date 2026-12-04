<script setup>
import { ref } from 'vue';
import ChildComponent from './components/ChildComponent.vue';

const message = ref('Welkom in Vue 3!');
</script>

<template>
  <div>
    <h1>Oudercomponent</h1>
    <p>Bericht in ouder: {{ message }}</p>

    <ChildComponent v-model:message="message" />
  </div>
</template>