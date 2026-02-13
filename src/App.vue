<script setup lang="ts">
import { useTestStore } from '@/stores/test'

const a = 1
const store = useTestStore()
</script>

<template>
  <button @click="store.increment">Count: {{ store.count }}</button>
  <button class="bg-blue-600 text-white px-4 py-2 rounded">Tailwind Test</button>
</template>
