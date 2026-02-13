<script setup lang="ts">
import { useTestStore } from '@/stores/test'

const a = 1
const store = useTestStore()
</script>

<template>
  <button @click="store.increment">Count: {{ store.count }}</button>
</template>
