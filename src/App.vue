<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
    <nav>
      <RouterLink to="/">Login</RouterLink>
      <RouterLink to="/dashboard">Dashboard</RouterLink>
    </nav>
  </header>

  <main>
    <RouterView />
  </main>
</template>

<style scoped>
.router-link-active {
  font-weight: bold;
  color: #42b983;
}
nav {
  display: flex;
  gap: 1rem;
  padding: 1rem;
}
</style>
