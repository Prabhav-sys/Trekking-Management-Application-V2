<script setup>
import { onMounted, ref } from 'vue'
import { get } from '../../api'
import StatCard from '../common/StatCard.vue'

const s = ref(null)
const error = ref('')
onMounted(async () => {
  try { s.value = await get('/admin/stats') } catch (e) { error.value = e.message }
})
</script>

<template>
  <div class="page-head"><div><h1>Dashboard</h1><p>A quick look at the whole trekking system.</p></div></div>
  <div v-if="error" class="error-box">{{ error }}</div>
  <div v-else-if="!s" class="spinner"></div>
  <template v-else>
    <div class="grid cols-4 mb">
      <StatCard icon="🏔️" label="Total Treks" :value="s.total_treks" />
      <StatCard icon="🥾" label="Total Users (Trekkers)" :value="s.total_users" />
      <StatCard icon="🧭" label="Total Trekking Staff" :value="s.total_staff" tone="amber" />
      <StatCard icon="🎟️" label="Total Bookings" :value="s.total_bookings" />
    </div>
    <div class="grid cols-3 mb">
      <StatCard icon="✅" label="Active bookings" :value="s.active_bookings" />
      <StatCard icon="🏁" label="Completed treks" :value="s.completed_treks" />
      <div class="card row" style="justify-content:center">
        <router-link class="btn" to="/admin/treks">+ Add New Trek</router-link>
        <router-link class="btn ghost" to="/admin/reports">View reports</router-link>
      </div>
    </div>
    <div class="card flush">
      <div class="card-head"><h3>Recent Bookings</h3><router-link to="/admin/bookings">View all bookings →</router-link></div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Booking</th><th>User</th><th>Trek</th><th>Date</th><th>Status</th></tr></thead>
          <tbody>
            <tr v-for="b in s.recent_bookings" :key="b.id">
              <td>#{{ b.id }}</td><td>{{ b.user_name }}</td><td>{{ b.trek_name }}</td><td>{{ b.booking_date }}</td>
              <td><span class="badge" :class="b.status">{{ b.status }}</span></td>
            </tr>
            <tr v-if="!s.recent_bookings.length"><td colspan="5" class="empty">No bookings yet.</td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </template>
</template>
