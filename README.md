# Student Course Management System — Frontend

A **Vue 3** single-page application for managing students, courses, and course enrollments, built with Vite and Vue Router.

This is the frontend half of a two-part project. It consumes a Laravel REST API from a separate repository: [student-course-management (backend)](https://github.com/ShitandiEphy/student-course-management).

## Tech Stack

- Vue 3 (Composition API, `<script setup>`)
- Vue Router
- Axios
- Vite

## Pages

- **Dashboard** — total students, courses, and enrollments at a glance
- **Students** — searchable, paginated table with create, view, edit, and delete
- **Courses** — create, edit, delete, and list courses
- **Enrollments** — enroll a student in a course via dropdowns, view and remove enrollments

## Setup

### Prerequisites
- Node.js 18+
- The [backend API](https://github.com/ShitandiEphy/student-course-management) running locally on `http://127.0.0.1:8000`

### Installation

```bash
git clone https://github.com/ShitandiEphy/student-course-management-frontend.git
cd student-course-management-frontend
npm install
```

### Run the dev server

```bash
npm run dev
```

App will be available at `http://localhost:5173`.

## Running the Full Project

This frontend expects the backend API to be running at `http://127.0.0.1:8000/api` (configured in `src/api/client.js`). Make sure both projects are running simultaneously:

1. Backend: `php artisan serve` (in the [backend repo](https://github.com/ShitandiEphy/student-course-management))
2. Frontend: `npm run dev` (this repo)