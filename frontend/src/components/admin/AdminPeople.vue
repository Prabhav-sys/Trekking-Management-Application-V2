<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { del, get, post, put, qs } from '../../api'
import { toast } from '../../store'
import Modal from '../common/Modal.vue'

const props = defineProps({ kind: String })
const isStaff = computed(() => props.kind === 'staff')
const rows = ref([])
const loading = ref(true)
const q = ref('')
const showForm = ref(false)
const editingId = ref(null)
const error = ref('')
const blank = () => ({ name: '', email: '', contact: '', password: '', experience_years: 0, specialization: '' })
const f = reactive(blank())

async function load() {
  loading.value = true
  try { rows.value = await get(`/admin/${props.kind}` + qs({ q: q.value })) } catch (e) { toast(e.message, 'error') } finally { loading.value = false }
}
let timer
watch(q, () => { clearTimeout(timer); timer = setTimeout(load, 250) })
onMounted(load)

async function setStatus(u, status) {
  const verb = { blacklisted: 'blacklist', inactive: 'deactivate', active: 'reactivate' }[status]
  if (!confirm(`Do you want to ${verb} ${u.name}?`)) return
  try { await put(`/admin/users/${u.id}/status`, { status }); toast(`${u.name} is now ${status}`, 'success'); load() } catch (e) { toast(e.message, 'error') }
}
function openNew() { Object.assign(f, blank()); editingId.value = null; error.value = ''; showForm.value = true }
function openEdit(u) { Object.assign(f, blank(), u, { password: '' }); editingId.value = u.id; error.value = ''; showForm.value = true }
async function save() {
  error.value = ''
  try {
    if (editingId.value) await put(`/admin/staff/${editingId.value}`, f)
    else await post('/admin/staff', f)
    toast(editingId.value ? 'Staff updated' : 'Staff created', 'success')
    showForm.value = false
    load()
  } catch (e) { error.value = e.message }
}
async function remove(u) {
  if (!confirm(`Delete ${u.name}? Their treks will become unassigned.`)) return
  try { await del(`/admin/staff/${u.id}`); toast('Staff removed', 'success'); load() } catch (e) { toast(e.message, 'error') }
}
</script>

<template>
  <div class="page-head">
    <div>
      <h1>{{ isStaff ? 'Trekking Staff' : 'Users (Trekkers)' }}</h1>
      <p>{{ isStaff ? 'Create staff accounts and manage their access.' : 'Blacklisted users cannot log in or book treks.' }}</p>
    </div>
    <button v-if="isStaff" class="btn" @click="openNew">+ Add Trekking Staff</button>
  </div>

  <div class="card flush">
    <div class="card-head"><input v-model="q" class="input" style="max-width:320px" type="search" :placeholder="`Search ${isStaff ? 'staff' : 'users'} by name or email…`" aria-label="Search" /></div>
    <div v-if="loading" class="spinner"></div>
    <div v-else class="table-wrap">
      <table>
        <thead><tr>
          <th>ID</th><th>Name</th><th>Email</th><th>Contact</th>
          <th v-if="isStaff">Experience</th><th v-if="isStaff">Assigned treks</th>
          <th>Status</th><th>Actions</th>
        </tr></thead>
        <tbody>
          <tr v-for="u in rows" :key="u.id">
            <td>{{ isStaff ? 'T' : 'U' }}{{ String(u.id).padStart(3, '0') }}</td>
            <td><b>{{ u.name }}</b></td><td>{{ u.email }}</td><td>{{ u.contact || '—' }}</td>
            <td v-if="isStaff">{{ u.experience_years || 0 }} yrs<div class="small muted">{{ u.specialization }}</div></td>
            <td v-if="isStaff" class="small">{{ u.assigned_treks.join(', ') || '—' }}</td>
            <td><span class="badge" :class="u.status">{{ u.status }}</span></td>
            <td><div class="actions">
              <button v-if="isStaff" class="btn sm ghost" @click="openEdit(u)">Edit</button>
              <button v-if="u.status !== 'blacklisted'" class="btn sm danger ghost" @click="setStatus(u, 'blacklisted')">Blacklist</button>
              <button v-if="u.status === 'active'" class="btn sm ghost" @click="setStatus(u, 'inactive')">Deactivate</button>
              <button v-if="u.status !== 'active'" class="btn sm ok ghost" @click="setStatus(u, 'active')">Whitelist</button>
              <button v-if="isStaff" class="btn sm danger ghost" @click="remove(u)">Delete</button>
            </div></td>
          </tr>
          <tr v-if="!rows.length"><td colspan="8" class="empty">Nobody found.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <Modal v-if="showForm" :title="editingId ? 'Edit Trekking Staff' : 'Create New Trekking Staff'" @close="showForm = false">
    <form @submit.prevent="save">
      <div class="modal-body">
        <div v-if="error" class="error-box" role="alert">{{ error }}</div>
        <div class="form-grid">
          <div class="field"><label for="sn">Full name</label><input id="sn" v-model="f.name" class="input" required minlength="2" /></div>
          <div class="field"><label for="se">Email address</label><input id="se" v-model="f.email" class="input" type="email" required :disabled="!!editingId" /></div>
          <div class="field"><label for="sc">Contact number</label><input id="sc" v-model="f.contact" class="input" type="tel" required pattern="[0-9+\- ]{7,15}" /></div>
          <div class="field"><label for="sp">{{ editingId ? 'New password (optional)' : 'Password' }}</label>
            <input id="sp" v-model="f.password" class="input" type="password" minlength="6" :required="!editingId" /></div>
          <div class="field"><label for="sx">Experience (years)</label><input id="sx" v-model.number="f.experience_years" class="input" type="number" min="0" max="60" /></div>
          <div class="field"><label for="ss">Specialization</label><input id="ss" v-model="f.specialization" class="input" placeholder="e.g. High Altitude, First Aid" /></div>
        </div>
        <div class="info-box">Share the email and password with the staff member so they can log in.</div>
      </div>
      <div class="modal-foot"><button type="button" class="btn ghost" @click="showForm = false">Cancel</button><button class="btn">{{ editingId ? 'Save changes' : 'Create staff' }}</button></div>
    </form>
  </Modal>
</template>
