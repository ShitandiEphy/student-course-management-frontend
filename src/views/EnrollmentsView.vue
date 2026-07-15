<script setup>
import { ref, onMounted, reactive } from 'vue'
import apiClient from '../api/client'

const enrollments = ref([])
const currentPage = ref(1)
const lastPage = ref(1)
const isLoading = ref(true)
const errorMessage = ref('')

const allStudents = ref([])
const allCourses = ref([])

const formData = reactive({
  student_id: '',
  course_id: '',
  enrollment_date: '',
})
const formErrors = ref({})
const isSaving = ref(false)

async function fetchEnrollments() {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await apiClient.get('/enrollments', {
      params: { page: currentPage.value },
    })

    enrollments.value = response.data.data
    currentPage.value = response.data.current_page
    lastPage.value = response.data.last_page
  } catch (error) {
    errorMessage.value = 'Failed to load enrollments.'
    console.error(error)
  } finally {
    isLoading.value = false
  }
}

function goToPage(page) {
  if (page < 1 || page > lastPage.value) return
  currentPage.value = page
  fetchEnrollments()
}

// Fetch every student/course for the dropdowns.
// We request a large per-page-equivalent by walking pages, since our API paginates at 10.
async function fetchAllForDropdowns() {
  const students = []
  let page = 1
  let lastStudentPage = 1

  do {
    const res = await apiClient.get('/students', { params: { page } })
    students.push(...res.data.data)
    lastStudentPage = res.data.last_page
    page++
  } while (page <= lastStudentPage)

  const courses = []
  page = 1
  let lastCoursePage = 1

  do {
    const res = await apiClient.get('/courses', { params: { page } })
    courses.push(...res.data.data)
    lastCoursePage = res.data.last_page
    page++
  } while (page <= lastCoursePage)

  allStudents.value = students
  allCourses.value = courses
}

async function submitEnrollment() {
  isSaving.value = true
  formErrors.value = {}

  try {
    await apiClient.post('/enrollments', formData)
    formData.student_id = ''
    formData.course_id = ''
    formData.enrollment_date = ''
    currentPage.value = 1
    await fetchEnrollments()
  } catch (error) {
    if (error.response && error.response.status === 422) {
      formErrors.value = error.response.data.errors
    } else {
      errorMessage.value = 'Failed to enroll student.'
      console.error(error)
    }
  } finally {
    isSaving.value = false
  }
}

async function deleteEnrollment(enrollment) {
  const confirmed = window.confirm(
    `Remove ${enrollment.student.first_name} ${enrollment.student.last_name} from ${enrollment.course.code}?`
  )
  if (!confirmed) return

  try {
    await apiClient.delete(`/enrollments/${enrollment.id}`)
    await fetchEnrollments()
  } catch (error) {
    errorMessage.value = 'Failed to remove enrollment.'
    console.error(error)
  }
}

onMounted(() => {
  fetchEnrollments()
  fetchAllForDropdowns()
})
</script>

<template>
  <div>
    <h1>Enrollments</h1>

    <div class="form-panel">
      <h2>Enroll Student</h2>
      <form @submit.prevent="submitEnrollment">
        <div class="form-row">
          <label>Student</label>
          <select v-model="formData.student_id">
            <option value="" disabled>Select a student</option>
            <option v-for="student in allStudents" :key="student.id" :value="student.id">
              {{ student.admission_no }} — {{ student.first_name }} {{ student.last_name }}
            </option>
          </select>
          <span v-if="formErrors.student_id" class="field-error">{{ formErrors.student_id[0] }}</span>
        </div>

        <div class="form-row">
          <label>Course</label>
          <select v-model="formData.course_id">
            <option value="" disabled>Select a course</option>
            <option v-for="course in allCourses" :key="course.id" :value="course.id">
              {{ course.code }} — {{ course.name }}
            </option>
          </select>
          <span v-if="formErrors.course_id" class="field-error">{{ formErrors.course_id[0] }}</span>
        </div>

        <div class="form-row">
          <label>Enrollment Date</label>
          <input v-model="formData.enrollment_date" type="date" />
          <span v-if="formErrors.enrollment_date" class="field-error">{{ formErrors.enrollment_date[0] }}</span>
        </div>

        <div class="form-actions">
          <button type="submit" :disabled="isSaving">
            {{ isSaving ? 'Enrolling...' : 'Enroll Student' }}
          </button>
        </div>
      </form>
    </div>

    <h2>Enrolled Students</h2>

    <p v-if="isLoading">Loading enrollments...</p>
    <p v-else-if="errorMessage" class="error">{{ errorMessage }}</p>

    <table v-else class="data-table">
      <thead>
        <tr>
          <th>Admission No</th>
          <th>Student</th>
          <th>Course</th>
          <th>Enrollment Date</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="enrollments.length === 0">
          <td colspan="5">No enrollments found.</td>
        </tr>
        <tr v-for="enrollment in enrollments" :key="enrollment.id">
          <td>{{ enrollment.student.admission_no }}</td>
          <td>{{ enrollment.student.first_name }} {{ enrollment.student.last_name }}</td>
          <td>{{ enrollment.course.code }} — {{ enrollment.course.name }}</td>
          <td>{{ enrollment.enrollment_date.slice(0, 10) }}</td>
          <td class="actions">
            <button class="danger" @click="deleteEnrollment(enrollment)">Remove</button>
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
.form-row select {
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
  margin-top: 1rem;
}

.form-actions button {
  padding: 0.5rem 1.5rem;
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