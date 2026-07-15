<script setup>
import { ref, onMounted, reactive } from 'vue'
import apiClient from '../api/client'

const courses = ref([])
const currentPage = ref(1)
const lastPage = ref(1)
const isLoading = ref(true)
const errorMessage = ref('')

async function fetchCourses() {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await apiClient.get('/courses', {
      params: { page: currentPage.value },
    })

    courses.value = response.data.data
    currentPage.value = response.data.current_page
    lastPage.value = response.data.last_page
  } catch (error) {
    errorMessage.value = 'Failed to load courses.'
    console.error(error)
  } finally {
    isLoading.value = false
  }
}

function goToPage(page) {
  if (page < 1 || page > lastPage.value) return
  currentPage.value = page
  fetchCourses()
}

// --- Create / Edit shared form ---

const showForm = ref(false)
const isEditing = ref(false)
const editingId = ref(null)
const isSaving = ref(false)
const formErrors = ref({})

const formData = reactive({
  code: '',
  name: '',
  description: '',
})

function resetForm() {
  formData.code = ''
  formData.name = ''
  formData.description = ''
  formErrors.value = {}
}

function openCreateForm() {
  resetForm()
  isEditing.value = false
  editingId.value = null
  showForm.value = true
}

function openEditForm(course) {
  formData.code = course.code
  formData.name = course.name
  formData.description = course.description || ''
  formErrors.value = {}
  isEditing.value = true
  editingId.value = course.id
  showForm.value = true
}

function cancelForm() {
  showForm.value = false
  resetForm()
}

async function submitForm() {
  isSaving.value = true
  formErrors.value = {}

  try {
    if (isEditing.value) {
      await apiClient.put(`/courses/${editingId.value}`, formData)
    } else {
      await apiClient.post('/courses', formData)
      currentPage.value = 1
    }
    showForm.value = false
    resetForm()
    await fetchCourses()
  } catch (error) {
    if (error.response && error.response.status === 422) {
      formErrors.value = error.response.data.errors
    } else {
      errorMessage.value = 'Failed to save course.'
      console.error(error)
    }
  } finally {
    isSaving.value = false
  }
}

async function deleteCourse(course) {
  const confirmed = window.confirm(
    `Delete ${course.code} — ${course.name}? This will also remove any enrollments in this course.`
  )
  if (!confirmed) return

  try {
    await apiClient.delete(`/courses/${course.id}`)
    await fetchCourses()
  } catch (error) {
    errorMessage.value = 'Failed to delete course.'
    console.error(error)
  }
}

onMounted(fetchCourses)
</script>

<template>
  <div>
    <h1>Courses</h1>

    <div class="toolbar">
      <button @click="openCreateForm">+ Add Course</button>
    </div>

    <div v-if="showForm" class="form-panel">
      <h2>{{ isEditing ? 'Edit Course' : 'New Course' }}</h2>
      <form @submit.prevent="submitForm">
        <div class="form-row">
          <label>Code</label>
          <input v-model="formData.code" type="text" />
          <span v-if="formErrors.code" class="field-error">{{ formErrors.code[0] }}</span>
        </div>

        <div class="form-row">
          <label>Name</label>
          <input v-model="formData.name" type="text" />
          <span v-if="formErrors.name" class="field-error">{{ formErrors.name[0] }}</span>
        </div>

        <div class="form-row">
          <label>Description</label>
          <textarea v-model="formData.description" rows="3"></textarea>
          <span v-if="formErrors.description" class="field-error">{{ formErrors.description[0] }}</span>
        </div>

        <div class="form-actions">
          <button type="submit" :disabled="isSaving">
            {{ isSaving ? 'Saving...' : (isEditing ? 'Update Course' : 'Save Course') }}
          </button>
          <button type="button" @click="cancelForm">Cancel</button>
        </div>
      </form>
    </div>

    <p v-if="isLoading">Loading courses...</p>
    <p v-else-if="errorMessage" class="error">{{ errorMessage }}</p>

    <table v-else class="data-table">
      <thead>
        <tr>
          <th>Code</th>
          <th>Name</th>
          <th>Description</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="courses.length === 0">
          <td colspan="4">No courses found.</td>
        </tr>
        <tr v-for="course in courses" :key="course.id">
          <td>{{ course.code }}</td>
          <td>{{ course.name }}</td>
          <td>{{ course.description || '—' }}</td>
          <td class="actions">
            <button @click="openEditForm(course)">Edit</button>
            <button class="danger" @click="deleteCourse(course)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>

    <div v-if="!isLoading && !errorMessage" class="pagination">
      <button :disabled="currentPage === 1" @click="goToPage(currentPage - 1)">Previous</button>
      <span>Page {{ currentPage }} of {{ lastPage }}</span>
      <button :disabled="currentPage === lastPage" @click="goToPage(currentPage + 1)">Next</button>
    </div>
  </div>
</template>

<style scoped>
.toolbar {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 1rem;
}

.toolbar button {
  padding: 0.5rem 1rem;
  cursor: pointer;
}

.form-panel {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
}

.form-row {
  margin-bottom: 0.9rem;
  display: flex;
  flex-direction: column;
  max-width: 400px;
}

.form-row label {
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.form-row input,
.form-row textarea {
  padding: 0.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 4px;
  font-family: inherit;
}

.field-error {
  color: #dc2626;
  font-size: 0.8rem;
  margin-top: 0.2rem;
}

.form-actions {
  display: flex;
  gap: 0.75rem;
  margin-top: 1rem;
}

.form-actions button {
  padding: 0.5rem 1rem;
  cursor: pointer;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
}

.data-table th,
.data-table td {
  text-align: left;
  padding: 0.6rem;
  border-bottom: 1px solid #e2e8f0;
}

.actions button {
  margin-right: 0.5rem;
  padding: 0.3rem 0.6rem;
  cursor: pointer;
}

.actions .danger {
  color: #dc2626;
}

.pagination {
  margin-top: 1rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.error {
  color: #dc2626;
}
</style>