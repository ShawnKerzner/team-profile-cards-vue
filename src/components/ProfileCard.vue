<script setup lang="ts">
import { ref } from 'vue'
import { computed } from 'vue'
const props = defineProps<{ name: string; role: string; id: number }>()
const emit = defineEmits<{ remove: [id: number] }>()
const initials = computed(() => {
  const newString: string[] = []
  const nameArray: string[] = props.name.split('')
  if (nameArray[0] !== undefined) {
    newString.push(nameArray[0])
  }

  for (let i = 0; i < nameArray.length; i++) {
    const currentLetter = nameArray[i]
    if (nameArray[i - 1] === ' ' && currentLetter !== undefined) {
      newString.push(currentLetter)
    }
  }
  return newString.join('')
})
const isAvailable = ref<boolean>(true)
function flipAvailability() {
  isAvailable.value = !isAvailable.value
}
</script>

<template>
  <div class="initials">{{ initials }}</div>
  <h2>{{ name }}</h2>
  <p>{{ role }}</p>
  <p v-if="isAvailable">Available</p>
  <p v-else="!isAvailable">Busy</p>
  <button @click="flipAvailability">Switch</button>
  <button @click="emit('remove', id)">Remove</button>
</template>
