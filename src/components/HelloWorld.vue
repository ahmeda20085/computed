<script setup>
const message = defineModel('message');
</script>

<template>
  <div>
    <h2>Kindcomponent</h2>
    <label>Pas het bericht aan:</label>
    <input type="text" v-model="message" />
    <p>Huidig bericht: {{ message }}</p>
  </div>
</template>
          
