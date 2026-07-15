<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
    <h1 class="app-title">Student Course Management</h1>
    <nav>
      <RouterLink to="/">Dashboard</RouterLink>
      <RouterLink to="/students">Students</RouterLink>
      <RouterLink to="/courses">Courses</RouterLink>
      <RouterLink to="/enrollments">Enrollments</RouterLink>
    </nav>
  </header>
  <main>
    <RouterView />
  </main>
</template>

<style scoped>
header {
  background-color: #1e293b;
  color: white;
  padding: 1rem 2rem;
}

.app-title {
  margin: 0 0 0.75rem 0;
  font-size: 1.25rem;
}

nav {
  display: flex;
  gap: 1.5rem;
}

nav a {
  color: #cbd5e1;
  text-decoration: none;
  font-weight: 500;
}

nav a.router-link-exact-active {
  color: white;
  border-bottom: 2px solid white;
}

main {
  padding: 2rem;
  max-width: 1000px;
  margin: 0 auto;
}
</style>