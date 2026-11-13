<script setup>
import { onMounted, reactive, ref, watch } from 'vue'
import { get, qs } from '../../api'
import { toast } from '../../store'
import TrekCard from '../common/TrekCard.vue'

const treks = ref([])
const locations = ref([])
const loading = ref(true)
const f = reactive({ q: '', difficulty: '', location: '', duration: '' })
const DURATIONS = { '': 'Any duration', '1-3': '1 - 3 days', '4-7': '4 - 7 days', '8-14': '8 - 14 days', '15-60': '15+ days' }

async function load() {
  loading.value = true
  const [min, max] = f.duration ? f.duration.split('-') : ['', '']
  try {
    treks.value = await get('/treks' + qs({ q: f.q, difficulty: f.difficulty, location: f.location, min_days: min, max_days: max }))
  } catch (e) { toast(e.message, 'error') } finally { loading.value = false }
}
let timer
watch(f, () => { clearTimeout(timer); timer = setTimeout(load, 250) })
const reset = () => Object.assign(f, { q: '', difficulty: '', location: '', duration: '' })
onMounted(async () => {
  load()
  try { locations.value = await get('/treks/locations') } catch {}
})
</script>

<template>
  <div class="page-head"><div><h1>Browse Treks</h1><p>Find a trek that fits your pace and calendar.</p></div></div>
  <div class="card mb">
    <div class="filters">
      <div><label for="fq">Search</label><input id="fq" v-model="f.q" class="input" type="search" placeholder="Search treks…" /></div>
      <div><label for="fd">Difficulty</label>
        <select id="fd" v-model="f.difficulty" class="input"><option value="">All</option><option>Easy</option><option>Moderate</option><option>Hard</option></select></div>
      <div><label for="fl">Location</label>
        <select id="fl" v-model="f.location" class="input"><option value="">All</option><option v-for="l in locations" :key="l">{{ l }}</option></select></div>
      <div><label for="fu">Duration</label>
        <select id="fu" v-model="f.duration" class="input"><option v-for="(label, v) in DURATIONS" :key="v" :value="v">{{ label }}</option></select></div>
      <button class="btn ghost" @click="reset">Reset</button>
    </div>
  </div>
  <div v-if="loading" class="spinner"></div>
  <div v-else-if="treks.length" class="grid cards"><TrekCard v-for="t in treks" :key="t.id" :trek="t" /></div>
  <div v-else class="card empty">No treks match your filters.</div>
</template>
