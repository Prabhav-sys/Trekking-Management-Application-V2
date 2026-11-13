<script setup>
import { computed, onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { get, post } from '../../api'
import { toast } from '../../store'
import MountainArt from '../common/MountainArt.vue'
import Modal from '../common/Modal.vue'

const route = useRoute()
const router = useRouter()
const trek = ref(null)
const mine = ref(null)
const error = ref('')
const paying = ref(false)
const busy = ref(false)
const method = ref('upi')

const canBook = computed(() => trek.value && trek.value.status === 'Open' && trek.value.available_slots > 0 && !mine.value)
const blocker = computed(() => {
  if (!trek.value) return ''
  if (mine.value) return 'You have already booked this trek.'
  if (trek.value.status !== 'Open') return `Booking is not available: this trek is ${trek.value.status.toLowerCase()}.`
  if (trek.value.available_slots === 0) return 'Sorry, this trek is full.'
  return ''
})

async function load() {
  try {
    trek.value = await get(`/treks/${route.params.id}`)
    const all = await get('/bookings')
    mine.value = all.find((b) => b.trek_id === trek.value.id && b.status === 'Booked') || null
  } catch (e) { error.value = e.message }
}
onMounted(load)

async function confirmBooking() {
  busy.value = true
  try {
    await post(`/treks/${trek.value.id}/book`)
    toast('Booking confirmed! Have a great trek.', 'success')
    paying.value = false
    router.push('/bookings')
  } catch (e) {
    toast(e.message, 'error')
    paying.value = false
    load()
  } finally { busy.value = false }
}
</script>

<template>
  <router-link to="/browse" class="small">← Back to treks</router-link>
  <div v-if="error" class="error-box mt">{{ error }}</div>
  <div v-else-if="!trek" class="spinner"></div>
  <article v-else class="card flush mt">
    <MountainArt :difficulty="trek.difficulty" :seed="trek.id" style="height:200px" />
    <div style="padding:1.4rem">
      <div class="row between">
        <div><h1 style="margin-bottom:.2rem">{{ trek.name }}</h1><div class="muted">📍 {{ trek.location }}</div></div>
        <div class="price" style="font-size:1.6rem">{{ trek.price ? '₹' + trek.price.toLocaleString('en-IN') : 'Free' }}</div>
      </div>
      <div class="tag-row mt">
        <span class="badge" :class="trek.difficulty">{{ trek.difficulty }}</span>
        <span class="badge" :class="trek.status">{{ trek.status }}</span>
        <span class="badge" :class="trek.available_slots > 0 ? 'green' : 'red'">{{ trek.available_slots }} of {{ trek.total_slots }} slots left</span>
      </div>
      <dl class="kv mt">
        <dt>Duration</dt><dd>{{ trek.duration_days }} days</dd>
        <dt>Dates</dt><dd>{{ trek.start_date }} → {{ trek.end_date }}</dd>
        <dt v-if="trek.altitude_m">Max altitude</dt><dd v-if="trek.altitude_m">{{ trek.altitude_m }} m</dd>
        <dt>Trek leader</dt><dd>{{ trek.staff_name || 'To be announced' }}</dd>
      </dl>
      <h3 class="mt">About this trek</h3><p>{{ trek.description || 'Details coming soon.' }}</p>
      <h3>What to know</h3><p>{{ trek.instructions || 'Carry ID proof, water and comfortable trekking shoes.' }}</p>
      <div class="row mt">
        <button class="btn" :disabled="!canBook" @click="paying = true">Book this trek</button>
        <span v-if="blocker" class="muted small">{{ blocker }}</span>
      </div>
    </div>
  </article>

  <Modal v-if="paying" title="Confirm booking" @close="paying = false">
    <div class="modal-body">
      <p>You're booking <b>{{ trek.name }}</b> starting <b>{{ trek.start_date }}</b>.</p>
      <div class="field"><label for="pm">Payment method (simulated)</label>
        <select id="pm" v-model="method" class="input"><option value="upi">UPI</option><option value="card">Card</option><option value="net">Net banking</option></select></div>
      <div class="info-box">This is a payment simulation. No real money is charged. Amount: <b>{{ trek.price ? '₹' + trek.price.toLocaleString('en-IN') : 'Free' }}</b></div>
    </div>
    <div class="modal-foot"><button class="btn ghost" @click="paying = false">Cancel</button><button class="btn amber" :disabled="busy" @click="confirmBooking">{{ busy ? 'Booking…' : 'Pay & confirm' }}</button></div>
  </Modal>
</template>
