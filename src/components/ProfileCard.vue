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
  <p v-if="isAvailable">Available</p>
  <p v-else="!isAvailable">Busy</p>
  <button @click="flipAvailability">Switch</button>
</template>
