<script setup lang="ts">
import { ref } from 'vue'
defineProps<{ name: string; role: string }>()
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
