<script setup lang="ts">
import { ref } from 'vue'
const name: string = 'Shawn'
const role: string = 'Junior Full Stack Developer'
const isAvailable = ref<boolean>(true)
function flipAvailability() {
  isAvailable.value = !isAvailable.value
}
</script>

<template>
  <h2>{{ name }}</h2>
  <p>{{ role }}</p>
  <p>{{ isAvailable ? 'Available' : 'Busy' }}</p>
  <button @click="flipAvailability">Switch</button>
</template>

<style scoped></style>
