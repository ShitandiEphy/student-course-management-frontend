<script setup>
import { ref, onMounted, watch, reactive } from 'vue'
import apiClient from '../api/client'

const students = ref([])
const currentPage = ref(1)
const lastPage = ref(1)
const searchTerm = ref('')
const isLoading = ref(true)
const errorMessage = ref('')

const viewingStudent = ref(null)

function openView(student) {
  viewingStudent.value = student
}

function closeView() {
  viewingStudent.value = null
}

let searchDebounceTimer = null

async function fetchStudents() {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await apiClient.get('/students', {
      params: {
        page: currentPage.value,
        search: searchTerm.value || undefined,
      },
    })

    students.value = response.data.data
    currentPage.value = response.data.current_page
    lastPage.value = response.data.last_page
  } catch (error) {
    errorMessage.value = 'Failed to load students.'
    console.error(error)
  } finally {
    isLoading.value = false
  }
}

function goToPage(page) {
  if (page < 1 || page > lastPage.value) return
  currentPage.value = page
  fetchStudents()
}

watch(searchTerm, () => {
  clearTimeout(searchDebounceTimer)
  searchDebounceTimer = setTimeout(() => {
    currentPage.value = 1
    fetchStudents()
  }, 400)
})

// --- Create / Edit shared form ---

const showForm = ref(false)
const isEditing = ref(false)
const editingId = ref(null)
const isSaving = ref(false)
const formErrors = ref({})

const formData = reactive({
  admission_no: '',
  first_name: '',
  last_name: '',
  email: '',
  phone: '',
  date_of_birth: '',
})

function resetForm() {
  formData.admission_no = ''
  formData.first_name = ''
  formData.last_name = ''
  formData.email = ''
  formData.phone = ''
  formData.date_of_birth = ''
  formErrors.value = {}
}

function openCreateForm() {
  resetForm()
  isEditing.value = false
  editingId.value = null
  showForm.value = true
}

function openEditForm(student) {
  formData.admission_no = student.admission_no
  formData.first_name = student.first_name
  formData.last_name = student.last_name
  formData.email = student.email
  formData.phone = student.phone
  // API returns date_of_birth as a full ISO timestamp (e.g. "2000-05-14T00:00:00.000000Z")
  // but the <input type="date"> field requires just "YYYY-MM-DD", so we slice it.
  formData.date_of_birth = student.date_of_birth.slice(0, 10)
  formErrors.value = {}
  isEditing.value = true
  editingId.value = student.id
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
      await apiClient.put(`/students/${editingId.value}`, formData)
    } else {
      await apiClient.post('/students', formData)
      currentPage.value = 1
    }
    showForm.value = false
    resetForm()
    await fetchStudents()
  } catch (error) {
    if (error.response && error.response.status === 422) {
      formErrors.value = error.response.data.errors
    } else {
      errorMessage.value = 'Failed to save student.'
      console.error(error)
    }
  } finally {
    isSaving.value = false
  }
}

async function deleteStudent(student) {
  const confirmed = window.confirm(
    `Delete ${student.first_name} ${student.last_name} (${student.admission_no})? This will also remove their enrollments.`
  )
  if (!confirmed) return

  try {
    await apiClient.delete(`/students/${student.id}`)
    await fetchStudents()
  } catch (error) {
    errorMessage.value = 'Failed to delete student.'
    console.error(error)
  }
}

onMounted(fetchStudents)
</script>

<template>
  <div>
    <h1>Students</h1>

    <div class="toolbar">
      <input
        v-model="searchTerm"
        type="text"
        placeholder="Search by admission no, name, or email..."
        class="search-input"
      />
      <button @click="openCreateForm">+ Add Student</button>
    </div>

    <div v-if="showForm" class="form-panel">
      <h2>{{ isEditing ? 'Edit Student' : 'New Student' }}</h2>
      <form @submit.prevent="submitForm">
        <div class="form-row">
          <label>Admission Number</label>
          <input v-model="formData.admission_no" type="text" />
          <span v-if="formErrors.admission_no" class="field-error">{{ formErrors.admission_no[0] }}</span>
        </div>

        <div class="form-row">
          <label>First Name</label>
          <input v-model="formData.first_name" type="text" />
          <span v-if="formErrors.first_name" class="field-error">{{ formErrors.first_name[0] }}</span>
        </div>

        <div class="form-row">
          <label>Last Name</label>
          <input v-model="formData.last_name" type="text" />
          <span v-if="formErrors.last_name" class="field-error">{{ formErrors.last_name[0] }}</span>
        </div>

        <div class="form-row">
          <label>Email</label>
          <input v-model="formData.email" type="email" />
          <span v-if="formErrors.email" class="field-error">{{ formErrors.email[0] }}</span>
        </div>

        <div class="form-row">
          <label>Phone</label>
          <input v-model="formData.phone" type="text" />
          <span v-if="formErrors.phone" class="field-error">{{ formErrors.phone[0] }}</span>
        </div>

        <div class="form-row">
          <label>Date of Birth</label>
          <input v-model="formData.date_of_birth" type="date" />
          <span v-if="formErrors.date_of_birth" class="field-error">{{ formErrors.date_of_birth[0] }}</span>
        </div>

        <div class="form-actions">
          <button type="submit" :disabled="isSaving">
            {{ isSaving ? 'Saving...' : (isEditing ? 'Update Student' : 'Save Student') }}
          </button>
          <button type="button" @click="cancelForm">Cancel</button>
        </div>
      </form>
    </div>

    <div v-if="viewingStudent" class="form-panel">
      <h2>Student Details</h2>
      <p><strong>Admission No:</strong> {{ viewingStudent.admission_no }}</p>
      <p><strong>Name:</strong> {{ viewingStudent.first_name }} {{ viewingStudent.last_name }}</p>
      <p><strong>Email:</strong> {{ viewingStudent.email }}</p>
      <p><strong>Phone:</strong> {{ viewingStudent.phone }}</p>
      <p><strong>Date of Birth:</strong> {{ viewingStudent.date_of_birth.slice(0, 10) }}</p>

      <p><strong>Enrolled Courses:</strong></p>
        <ul v-if="viewingStudent.courses && viewingStudent.courses.length > 0">
          <li v-for="course in viewingStudent.courses" :key="course.id">
           {{ course.code }} — {{ course.name }}
          </li>
        </ul>
      <p v-else>Not enrolled in any courses.</p>

      <button @click="closeView">Close</button>
    </div>

    <p v-if="isLoading">Loading students...</p>
    <p v-else-if="errorMessage" class="error">{{ errorMessage }}</p>

    <table v-else class="data-table">
      <thead>
        <tr>
          <th>Admission No</th>
          <th>Name</th>
          <th>Email</th>
          <th>Phone</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="students.length === 0">
          <td colspan="5">No students found.</td>
        </tr>
        <tr v-for="student in students" :key="student.id">
          <td>{{ student.admission_no }}</td>
          <td>{{ student.first_name }} {{ student.last_name }}</td>
          <td>{{ student.email }}</td>
          <td>{{ student.phone }}</td>
          <td class="actions">
            <button @click="openView(student)">View</button>
            <button @click="openEditForm(student)">Edit</button>
            <button class="danger" @click="deleteStudent(student)">Delete</button>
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
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  gap: 1rem;
}

.search-input {
  flex: 1;
  max-width: 400px;
  padding: 0.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 4px;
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

.form-row input {
  padding: 0.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 4px;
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