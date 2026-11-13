<script setup>
import { onMounted, ref } from 'vue'
import { get } from '../../api'
import { store, toast } from '../../store'
import StatCard from '../common/StatCard.vue'
import TrekCard from '../common/TrekCard.vue'

const dash = ref(null)
const treks = ref([])
const loading = ref(true)

onMounted(async () => {
  try {
    const [d, t] = await Promise.all([get('/dashboard'), get('/treks?status=Open')])
    dash.value = d
    treks.value = t.filter((x) => x.available_slots > 0).slice(0, 3)
  } catch (e) { toast(e.message, 'error') } finally { loading.value = false }
})
</script>

<template>
  <div class="page-head"><div><h1>Welcome, {{ store.user.name.split(' ')[0] }}!</h1><p>Your treks and what's open for booking.</p></div>
    <router-link class="btn" to="/browse">Browse all treks</router-link></div>
  <div v-if="loading" class="spinner"></div>
  <template v-else>
    <div class="grid cols-3 mb">
      <StatCard icon="🎟️" label="Upcoming treks" :value="dash.booked" />
      <StatCard icon="🏁" label="Completed treks" :value="dash.completed" />
      <StatCard icon="↩️" label="Cancelled" :value="dash.cancelled" tone="amber" />
    </div>

    <h2>Available treks</h2>
    <div v-if="treks.length" class="grid cards mb"><TrekCard v-for="t in treks" :key="t.id" :trek="t" /></div>
    <div v-else class="card empty mb">No treks are open for booking right now.</div>

    <div class="card flush">
      <div class="card-head"><h3>My Bookings</h3><router-link to="/bookings">View all bookings →</router-link></div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Trek</th><th>Trek dates</th><th>Trek status</th><th>Booking</th></tr></thead>
          <tbody>
            <tr v-for="b in dash.upcoming" :key="b.id">
              <td><b>{{ b.trek_name }}</b><div class="small muted">{{ b.location }}</div></td>
              <td>{{ b.start_date }} → {{ b.end_date }}</td>
              <td><span class="badge" :class="b.trek_status">{{ b.trek_status }}</span></td>
              <td><span class="badge" :class="b.status">{{ b.status }}</span></td>
            </tr>
            <tr v-if="!dash.upcoming.length"><td colspan="4" class="empty">You haven't booked any trek yet.</td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </template>
</template>
