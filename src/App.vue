<script setup lang="ts">
import ProfileCard from './components/ProfileCard.vue'
interface TeamMember {
  id: number
  name: string
  role: string
}

const Team: TeamMember[] = [
  { id: 1, name: 'Shawn Kerzner', role: 'Fullstack Engineer' },
  { id: 2, name: 'Sahar Aviv', role: 'SOC 2 Analyst' },
  { id: 3, name: 'Becky Litvinksi', role: 'Director of Silliness' },
  { id: 4, name: 'Charlie Goldschmiedt', role: 'Sales Development Rep' },
]
</script>

<template>
  <main>
    <ProfileCard v-for="member in Team" :key="member.id" :name="member.name" :role="member.role" />
  </main>
</template>

<style scoped></style>
