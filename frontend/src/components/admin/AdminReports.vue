<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { get, post, qs } from '../../api'
import { toast } from '../../store'
import ChartCanvas from '../common/ChartCanvas.vue'

const a = ref(null)
const now = new Date()
const month = ref(`${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`)
const report = ref(null)
const sending = ref(false)

const ym = computed(() => month.value.split('-').map(Number))
async function loadReport() {
  try { report.value = await get('/admin/report/preview' + qs({ year: ym.value[0], month: ym.value[1] })) } catch (e) { toast(e.message, 'error') }
}
async function sendReport() {
  sending.value = true
  try { const r = await post('/admin/report/send', { year: ym.value[0], month: ym.value[1] }); toast(r.message, 'success') } catch (e) { toast(e.message, 'error') } finally { sending.value = false }
}
watch(month, loadReport)
onMounted(async () => {
  try { a.value = await get('/admin/analytics') } catch (e) { toast(e.message, 'error') }
  loadReport()
})
</script>

<template>
  <div class="page-head"><div><h1>Reports &amp; Statistics</h1><p>Trekking activity at a glance.</p></div></div>
  <div v-if="!a" class="spinner"></div>
  <template v-else>
    <div class="grid cols-2 mb">
      <div class="card"><h3>Popular treks</h3>
        <ChartCanvas v-if="a.popular_treks.length" type="bar" label="Bookings" :labels="a.popular_treks.map((x) => x.name)" :values="a.popular_treks.map((x) => x.bookings)" />
        <p v-else class="empty">No bookings yet.</p></div>
      <div class="card"><h3>Bookings per month</h3>
        <ChartCanvas v-if="a.monthly_bookings.length" type="line" label="Bookings" :labels="a.monthly_bookings.map((x) => x.month)" :values="a.monthly_bookings.map((x) => x.bookings)" />
        <p v-else class="empty">No data yet.</p></div>
      <div class="card"><h3>Treks by status</h3>
        <ChartCanvas type="doughnut" :labels="a.trek_status.map((x) => x.status)" :values="a.trek_status.map((x) => x.count)" /></div>
      <div class="card"><h3>Most active trekkers</h3>
        <ChartCanvas v-if="a.top_users.length" type="bar" label="Treks booked" :labels="a.top_users.map((x) => x.name)" :values="a.top_users.map((x) => x.bookings)" :colors="['#d9822b']" />
        <p v-else class="empty">No participation yet.</p></div>
    </div>

    <div class="card">
      <div class="row between mb">
        <div><h3 style="margin:0">Monthly activity report</h3><p class="muted small" style="margin:0">Generated automatically on the 1st of every month and mailed to the admin.</p></div>
        <div class="row">
          <input v-model="month" type="month" class="input" style="width:auto" aria-label="Report month" />
          <button class="btn amber" :disabled="sending" @click="sendReport">{{ sending ? 'Queuing…' : '✉ Send to my email' }}</button>
        </div>
      </div>
      <iframe v-if="report" class="report" sandbox="" :srcdoc="report.html" title="Monthly report preview"></iframe>
    </div>
  </template>
</template>
