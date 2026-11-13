<script setup>
import { ref, watch } from 'vue'
import { get, qs } from '../../api'
import { toast } from '../../store'

const q = ref('')
const res = ref(null)
let timer
watch(q, () => {
  clearTimeout(timer)
  timer = setTimeout(async () => {
    if (!q.value.trim()) return (res.value = null)
    try { res.value = await get('/admin/search' + qs({ q: q.value.trim() })) } catch (e) { toast(e.message, 'error') }
  }, 300)
})
</script>

<template>
  <div class="page-head"><div><h1>Search</h1><p>Find users, trekking staff or treks.</p></div></div>
  <input v-model="q" class="input mb" type="search" placeholder="Type a name, email, trek or location…" aria-label="Search everything" autofocus />
  <div v-if="!res" class="card empty">Start typing to search.</div>
  <div v-else class="grid">
    <div class="card flush">
      <div class="card-head"><h3>Treks ({{ res.treks.length }})</h3></div>
      <div class="table-wrap"><table><tbody>
        <tr v-for="t in res.treks" :key="t.id"><td><b>{{ t.name }}</b></td><td>{{ t.location }}</td><td><span class="badge" :class="t.difficulty">{{ t.difficulty }}</span></td><td>{{ t.available_slots }}/{{ t.total_slots }} slots</td><td><span class="badge" :class="t.status">{{ t.status }}</span></td></tr>
        <tr v-if="!res.treks.length"><td class="empty">No treks match.</td></tr>
      </tbody></table></div>
    </div>
    <div class="card flush">
      <div class="card-head"><h3>Trekking Staff ({{ res.staff.length }})</h3></div>
      <div class="table-wrap"><table><tbody>
        <tr v-for="u in res.staff" :key="u.id"><td><b>{{ u.name }}</b></td><td>{{ u.email }}</td><td>{{ u.contact }}</td><td><span class="badge" :class="u.status">{{ u.status }}</span></td></tr>
        <tr v-if="!res.staff.length"><td class="empty">No staff match.</td></tr>
      </tbody></table></div>
    </div>
    <div class="card flush">
      <div class="card-head"><h3>Users ({{ res.users.length }})</h3></div>
      <div class="table-wrap"><table><tbody>
        <tr v-for="u in res.users" :key="u.id"><td><b>{{ u.name }}</b></td><td>{{ u.email }}</td><td>{{ u.contact }}</td><td><span class="badge" :class="u.status">{{ u.status }}</span></td></tr>
        <tr v-if="!res.users.length"><td class="empty">No users match.</td></tr>
      </tbody></table></div>
    </div>
  </div>
</template>
