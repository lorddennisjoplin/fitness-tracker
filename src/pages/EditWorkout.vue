<template>
  <div class="container my-5">

    <!-- Loading -->
    <div v-if="loading" class="alert alert-info py-2">
      Loading workout...
    </div>

    <!-- After Loading -->
    <div v-else>

      <!-- ADMIN: EDIT PRODUCT FORM -->
      <div class="card p-4 mt-3">
        <h1 class="mb-3">Edit Workout</h1>
        <form @submit.prevent="handleEditWorkout">
          <input v-model="form.name" type="text" class="form-control mb-2" placeholder="Workout Name *" required />
          <textarea v-model="form.duration" class="form-control mb-2" placeholder="Duration * (e.g. 30 mins)" required></textarea>
          <div class="mb-3">
			  <label for="statusSelect" class="form-label">Status</label>
			  <select v-model="form.status" id="statusSelect" class="form-select" required>
			    <option value="Pending">Pending</option>
			    <option value="Ongoing">Ongoing</option>
			    <option value="Completed">Completed</option>
			  </select>
			</div>

          <button class="btn btn-primary btn-sm me-2" :disabled="editing">
            <span v-if="editing">
              <span class="spinner-border spinner-border-sm me-1"></span>
              Saving...
            </span>
            <span v-else>
              Save Changes
            </span>
          </button>
          
          <button class="btn btn-secondary btn-sm me-2"  @click="cancelOrder">Cancel</button>
        </form>
      </div>

      <!-- Display error -->
		<div v-if="errorMessage" class="alert alert-danger py-2">
		  {{ errorMessage }}
		</div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, reactive } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import api from '../services/api.js';

const route = useRoute()
const router = useRouter()
// const auth = useUserStore()

const workout = ref(null)
const loading = ref(true)
const editing = ref(false)

const form = reactive({
  name: '',
  duration: '',
  status: 'Pending'
})

const moreWorkouts = ref([])

// Load workout
onMounted(async () => {
  try {
    const res = await api.get(`/workouts/workout/${route.params.id}`);

    // Normalize status to lowercase to match select values
    const workoutData = { ...res.data };
    if (workoutData.status) workoutData.status = workoutData.status.toLowerCase();

    Object.assign(form, res.data); // form gets populated with current workout
  } catch (err) {
    console.error(err);
  } finally {
    loading.value = false;
  }
});

const cancelOrder = () => router.push('/workouts')

const handleEditWorkout = async () => {
  try {
    editing.value = true
    await api.patch(`/workouts/updateWorkout/${route.params.id}`, form)

    router.push("/workouts")
  } catch (err) {
    console.error(err)
    errorMessage.value = err.response?.data?.message || "Failed to update workout."
  } finally {
    editing.value = false
  }
}
</script>