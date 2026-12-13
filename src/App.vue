<script setup lang="ts">
import ProfileCard from './components/ProfileCard.vue'
import { ref } from 'vue'
interface TeamMember {
  id: number
  name: string
  role: string
}

const team = ref<TeamMember[]>([
  { id: 1, name: 'Shawn Kerzner', role: 'Fullstack Engineer' },
  { id: 2, name: 'Sahar Aviv', role: 'SOC 2 Analyst' },
  { id: 3, name: 'Becky Litvinksi', role: 'Director of Silliness' },
  { id: 4, name: 'Charlie Goldschmiedt', role: 'Sales Development Rep' },
])

function removeMember(id: number) {
  team.value = team.value.filter((member) => member.id !== id)
}
</script>

<template>
  <main>
    <ProfileCard
      v-for="member in team"
      :key="member.id"
      :name="member.name"
      :role="member.role"
      :id="member.id"
      @remove="removeMember"
    />
  </main>
</template>

<style scoped></style>
