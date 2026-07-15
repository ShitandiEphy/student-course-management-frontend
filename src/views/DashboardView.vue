<script setup>
import { ref, onMounted } from 'vue'
import apiClient from '../api/client'

const totalStudents = ref(0)
const totalCourses = ref(0)
const totalEnrollments = ref(0)
const isLoading = ref(true)
const errorMessage = ref('')

async function fetchStats() {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const [studentsRes, coursesRes, enrollmentsRes] = await Promise.all([
      apiClient.get('/students'),
      apiClient.get('/courses'),
      apiClient.get('/enrollments'),
    ])

    totalStudents.value = studentsRes.data.total
    totalCourses.value = coursesRes.data.total
    totalEnrollments.value = enrollmentsRes.data.total
  } catch (error) {
    errorMessage.value = 'Failed to load dashboard stats. Is the API running?'
    console.error(error)
  } finally {
    isLoading.value = false
  }
}

onMounted(fetchStats)
</script>

<template>
  <div>
    <h1>Dashboard</h1>

    <p v-if="isLoading">Loading stats...</p>
    <p v-else-if="errorMessage" class="error">{{ errorMessage }}</p>

    <div v-else class="stats-grid">
      <div class="stat-card">
        <div class="stat-number">{{ totalStudents }}</div>
        <div class="stat-label">Total Students</div>
      </div>
      <div class="stat-card">
        <div class="stat-number">{{ totalCourses }}</div>
        <div class="stat-label">Total Courses</div>
      </div>
      <div class="stat-card">
        <div class="stat-number">{{ totalEnrollments }}</div>
        <div class="stat-label">Total Enrollments</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-top: 1.5rem;
}

.stat-card {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 1.5rem;
  text-align: center;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 700;
  color: #1e293b;
}

.stat-label {
  margin-top: 0.5rem;
  color: #64748b;
  font-size: 0.9rem;
}

.error {
  color: #dc2626;
}
</style>