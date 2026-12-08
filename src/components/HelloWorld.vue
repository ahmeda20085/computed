<script setup>
const NUMBER_OF_DICE = 8;
</script>


<template>
  <button @click="rollDice">Gooi!</button>
  <table>
    <thead>
      <tr>
        <th>Getal</th>
        <th>Aantal</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(aantal, getal) in count" :key="getal">
        <td>{{ getal }}</td>
        <td>{{ aantal }}</td>
      </tr>
    </tbody>
  </table>
</template>
