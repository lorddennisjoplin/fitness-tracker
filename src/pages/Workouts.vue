<template>
  <div class="container my-5 text-start">
    <h1 class="mb-4">My Workouts</h1>

    <div class="mb-3">
      <button class="btn btn-sm btn-primary me-2" @click="showForm = !showForm">
        Add Workout
      </button>
    </div>

    <div
      v-if="message"
      :class="[
        'alert py-2',
        messageType === 'success' ? 'alert-success' : 'alert-danger'
      ]"
    >
      {{ message }}
    </div>

    <div v-if="showForm" class="card p-3 my-3 text-start">
      <h2 class="mb-3">Add Workout</h2>

      <!-- Success / Error Alert -->
      <div
        v-if="message && workouts.value?.length === 0"
        :class="[
          'alert py-2',
          messageType === 'success' ? 'alert-success' : 'alert-danger'
        ]"
      >
        {{ message }}
      </div>

      <form @submit.prevent="handleAddWorkout">
        <input v-model="form.name" type="text" class="form-control mb-2" placeholder="Name *" required />
        <input v-model="form.duration" class="form-control mb-2" placeholder="Duration * (e.g. 30 mins)" required>

        <button type="submit" class="btn btn-sm btn-primary me-2" :disabled="adding">
          <span v-if="adding">
            <span class="spinner-border spinner-border-sm me-1"></span>
            Adding...
          </span>
          <span v-else>
            Save
          </span>
        </button>

        <button type="button" class="btn btn-sm btn-secondary me-2" @click="cancelForm" :disabled="adding">
          Cancel
        </button>
      </form>
    </div>

    <div class="mt-4 text-start">
      <div v-if="loading" class="alert alert-info py-2">Loading workouts...</div>

      <div v-else-if="paginatedWorkouts.length">
        <h2 class="mb-3">All Activities</h2>
        <div class="table-responsive">
          <table class="table table-bordered">
            <thead class="table-light">
              <tr>
                <th class="text-center">Name</th>
                <th class="text-center">Duration</th>
                <th class="text-center">Status</th>
                <th class="text-center">Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="workout in paginatedWorkouts" :key="workout._id">
                <td class="text-center">{{ workout.name }}</td>
                <td class="text-center">{{ workout.duration }}</td>
                <td class="text-center">{{ workout.status }}</td>
                <td class="text-center" style="white-space: nowrap;">
                  <button class="btn btn-sm btn-primary me-2" @click="editWorkout(workout._id)">
                    Edit
                  </button>
                  <button
                    class="btn btn-sm me-2"
                    :class="workout.status === 'Completed' ? 'btn-warning' : 'btn-success'"
                    @click="CompleteWorkout(workout)"
                  >
                    {{ workout.status === 'Completed' ? 'Mark Ongoing' : 'Mark Complete' }}
                  </button>
                  <button class="btn btn-sm btn-danger" @click="DeleteWorkout(workout._id)">
                    Delete
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Pagination -->
        <nav v-if="totalPages > 1" class="mt-3">
          <ul class="pagination justify-content-center">
            <li class="page-item" :class="{ disabled: currentPage === 1 }">
              <button class="page-link" @click="currentPage--" :disabled="currentPage === 1">Previous</button>
            </li>

            <li
              v-for="page in totalPages"
              :key="page"
              class="page-item"
              :class="{ active: page === currentPage }"
            >
              <button class="page-link" @click="currentPage = page">{{ page }}</button>
            </li>

            <li class="page-item" :class="{ disabled: currentPage === totalPages }">
              <button class="page-link" @click="currentPage++" :disabled="currentPage === totalPages">Next</button>
            </li>
          </ul>
        </nav>
      </div>

      <div v-else class="alert alert-info py-2">No workouts available.</div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
// import { useUserStore } from '../stores/user'
import api from '../services/api.js'; 

// const auth = useUserStore()
const router = useRouter()

// Message system
const showForm = ref(false)
const message = ref('')
const messageType = ref('success')
const adding = ref(false)

const form = reactive({
  name: '',
  duration: '',
})

// Workouts
const workouts = ref([])
const loading = ref(true)
const itemsPerPage = 10
const currentPage = ref(1)

const activeWorkouts = computed(() => workouts.value.filter(p => p.isActive))
const totalPages = computed(() => Math.ceil(workouts.value.length / itemsPerPage))
const paginatedWorkouts = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage
  return workouts.value.slice(start, start + itemsPerPage)
})

// Fetch workouts
const fetchWorkouts = async () => {
  loading.value = true
  try {
    const res = await api.get("/workouts/getMyWorkouts")

    const fetched = res.data.workouts || []

    fetched.sort((a, b) => b._id.localeCompare(a._id))

    workouts.value = fetched

    message.value = ""
  } catch (err) {
    console.error(err)
    workouts.value = []
    message.value = err.response?.data?.message || "Failed to fetch workouts."
    messageType.value = "error"
  } finally {
    loading.value = false
  }
}

// Add workout
const handleAddWorkout = async () => {
  try {
    adding.value = true
    const res = await api.post('/workouts/addWorkout', form)

    workouts.value.unshift(res.data)
    currentPage.value = 1

    cancelForm()

    message.value = 'Workout added successfully.'
    messageType.value = 'success'

    setTimeout(() => message.value = '', 1500)

  } catch (err) {
    message.value = err.response?.data?.message || err.message
    messageType.value = 'error'
  } finally {
    adding.value = false
  }
}

const cancelForm = () => {
  Object.assign(form, { name: '', duration: '' })
  showForm.value = false
}

// Admin actions
const editWorkout = (id) => router.push(`/workouts/workout/${id}`)

const CompleteWorkout = async (workout) => {
  try {
    let endpoint;
    let newStatus;

    if (workout.status === 'Completed') {
      // Mark as Ongoing
      newStatus = 'Ongoing';
      endpoint = `/workouts/updateWorkout/${workout._id}`;
      await api.patch(endpoint, { status: newStatus });
    } else {
      // Mark as Completed
      newStatus = 'Completed';
      endpoint = `/workouts/completeWorkoutStatus/${workout._id}`;
      await api.patch(endpoint);
    }

    // Update local state
    workout.status = newStatus;

    message.value = `Workout marked ${newStatus}.`;
    messageType.value = 'success';

    // Clear the message automatically after 3 seconds
    setTimeout(() => {
      message.value = '';
    }, 3000);

  } catch (err) {
    console.error(err);
    message.value = 'Failed to update workout status.';
    messageType.value = 'error';
    setTimeout(() => { message.value = '' }, 3000);
  }
}

const DeleteWorkout = async (workoutId) => {
  try {
    // Confirm deletion
    if (!confirm("Are you sure you want to delete this workout?")) return;

    // Call API
    await api.delete(`/workouts/deleteWorkout/${workoutId}`);

    // Remove workout locally
    workouts.value = workouts.value.filter(w => w._id !== workoutId);

    // Show success message
    message.value = "Workout deleted successfully.";
    messageType.value = "success";

    // Clear message after 3 seconds
    setTimeout(() => { message.value = '' }, 3000);

  } catch (err) {
    console.error(err);
    message.value = err.response?.data?.message || "Failed to delete workout.";
    messageType.value = "error";

    setTimeout(() => { message.value = '' }, 3000);
  }
};

const goToWorkout = (id) => router.push(`/workout/${id}`)

onMounted(() => {
  fetchWorkouts()
})
</script>