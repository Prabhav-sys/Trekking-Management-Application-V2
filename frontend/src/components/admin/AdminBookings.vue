<script setup>
import { onMounted, ref, watch } from 'vue'
import { get, qs } from '../../api'
import { toast } from '../../store'

const rows = ref([])
const loading = ref(true)
const q = ref('')
const status = ref('')

async function load() {
  loading.value = true
  try { rows.value = await get('/admin/bookings' + qs({ q: q.value, status: status.value })) } catch (e) { toast(e.message, 'error') } finally { loading.value = false }
}
let timer
watch([q, status], () => { clearTimeout(timer); timer = setTimeout(load, 250) })
onMounted(load)
</script>

<template>
  <div class="page-head"><div><h1>Bookings</h1><p>Every booking ever made, including completed and cancelled treks.</p></div></div>
  <div class="card flush">
    <div class="card-head">
      <input v-model="q" class="input" style="max-width:320px" type="search" placeholder="Search by user or trek…" aria-label="Search bookings" />
      <select v-model="status" class="input" style="width:auto" aria-label="Filter by status">
        <option value="">All</option><option>Booked</option><option>Completed</option><option>Cancelled</option>
      </select>
    </div>
    <div v-if="loading" class="spinner"></div>
    <div v-else class="table-wrap">
      <table>
        <thead><tr><th>ID</th><th>User</th><th>Trek</th><th>Location</th><th>Trek dates</th><th>Booked on</th><th>Payment</th><th>Status</th></tr></thead>
        <tbody>
          <tr v-for="b in rows" :key="b.id">
            <td>{{ b.id }}</td><td><b>{{ b.user_name }}</b><div class="small muted">{{ b.user_email }}</div></td>
            <td>{{ b.trek_name }}</td><td>{{ b.location }}</td><td>{{ b.start_date }} → {{ b.end_date }}</td><td>{{ b.booking_date }}</td>
            <td><span class="badge" :class="b.payment_status">{{ b.payment_status }}</span></td>
            <td><span class="badge" :class="b.status">{{ b.status }}</span></td>
          </tr>
          <tr v-if="!rows.length"><td colspan="8" class="empty">No bookings found.</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
