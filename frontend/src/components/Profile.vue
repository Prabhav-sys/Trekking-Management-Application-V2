<script setup>
import { reactive, ref } from 'vue'
import { put } from '../api'
import { store, toast, updateUser } from '../store'

const f = reactive({ name: store.user.name, contact: store.user.contact || '', current_password: '', new_password: '' })
const error = ref('')
const busy = ref(false)

async function save() {
  error.value = ''
  busy.value = true
  try {
    const body = { name: f.name, contact: f.contact }
    if (f.new_password) Object.assign(body, { current_password: f.current_password, new_password: f.new_password })
    const data = await put('/auth/me', body)
    updateUser(data.user)
    f.current_password = f.new_password = ''
    toast('Profile updated', 'success')
  } catch (e) {
    error.value = e.message
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <div class="page-head"><div><h1>My Profile</h1><p>Update your details and password.</p></div></div>
  <form class="card" style="max-width:640px" @submit.prevent="save">
    <div v-if="error" class="error-box" role="alert">{{ error }}</div>
    <div class="form-grid">
      <div class="field"><label for="pn">Full name</label><input id="pn" v-model="f.name" class="input" required minlength="2" /></div>
      <div class="field"><label for="pe">Email (cannot be changed)</label><input id="pe" :value="store.user.email" class="input" disabled /></div>
      <div class="field"><label for="pc">Contact number</label><input id="pc" v-model="f.contact" class="input" type="tel" pattern="[0-9+\- ]{7,15}" title="7 to 15 digits" /></div>
      <div class="field"><label>Role</label><input :value="store.user.role" class="input" disabled style="text-transform:capitalize" /></div>
    </div>
    <h3 class="mt">Change password</h3>
    <p class="muted small">Leave blank to keep your current password.</p>
    <div class="form-grid">
      <div class="field"><label for="cp">Current password</label><input id="cp" v-model="f.current_password" class="input" type="password" :required="!!f.new_password" autocomplete="current-password" /></div>
      <div class="field"><label for="np">New password</label><input id="np" v-model="f.new_password" class="input" type="password" minlength="6" autocomplete="new-password" /></div>
    </div>
    <button class="btn" :disabled="busy">{{ busy ? 'Saving…' : 'Save changes' }}</button>
  </form>
</template>
