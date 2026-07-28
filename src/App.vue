<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="layout">
    <aside class="sidebar">
      <h1 class="app-title">Student Course Management</h1>
      <nav>
        <RouterLink to="/">Dashboard</RouterLink>
        <RouterLink to="/students">Students</RouterLink>
        <RouterLink to="/courses">Courses</RouterLink>
        <RouterLink to="/enrollments">Enrollments</RouterLink>
      </nav>
    </aside>
    <main class="content">
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
.layout {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  width: 220px;
  flex-shrink: 0;
  background-color: #1e293b;
  color: white;
  padding: 1.5rem 1rem;
  box-sizing: border-box;
}

.app-title {
  font-size: 1.1rem;
  margin: 0 0 1.5rem 0;
  line-height: 1.4;
}

nav {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

nav a {
  color: #cbd5e1;
  text-decoration: none;
  font-weight: 500;
  padding: 0.5rem 0.75rem;
  border-radius: 6px;
}

nav a:hover {
  background-color: #334155;
}

nav a.router-link-exact-active {
  color: white;
  background-color: #334155;
  border-left: 3px solid white;
}

.content {
  flex: 1;
  padding: 2rem;
  max-width: 1000px;
  box-sizing: border-box;
}
</style>