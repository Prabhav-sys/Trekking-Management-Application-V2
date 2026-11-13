<script setup>
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { post } from '../api'
import { toast } from '../store'

const router = useRouter()
const f = reactive({ name: '', email: '', password: '', confirm: '', contact: '' })
const error = ref('')
const busy = ref(false)

async function submit() {
  error.value = ''
  if (f.password !== f.confirm) return (error.value = 'Passwords do not match')
  busy.value = true
  try {
    await post('/auth/register', { name: f.name, email: f.email, password: f.password, contact: f.contact })
    toast('Account created. Please log in.', 'success')
    router.push('/login')
  } catch (e) {
    error.value = e.message
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <div class="auth">
    <section class="auth-hero">
      <div class="brand" style="padding:0"><img src="/icon.svg" alt="" /> TrekHub</div>
      <div>
        <h1>Your next summit starts here.</h1>
        <p class="hide-sm">Create a trekker account to browse approved treks, book slots and keep your trekking history.</p>
      </div>
      <svg class="peaks" viewBox="0 0 600 200" preserveAspectRatio="none" aria-hidden="true">
        <path d="M0 200 L90 90 L150 140 L240 40 L330 150 L410 80 L500 150 L600 70 L600 200Z" fill="#153a2c" opacity=".55" />
        <path d="M0 200 L70 150 L160 110 L250 165 L350 100 L450 170 L540 120 L600 160 L600 200Z" fill="#0f2e22" />
      </svg>
    </section>
    <section class="auth-side">
      <form class="auth-card card" @submit.prevent="submit">
        <h2>Create User Account</h2>
        <p class="muted">Register as a Trekker</p>
        <div v-if="error" class="error-box" role="alert">{{ error }}</div>
        <div class="field"><label for="n">Full name</label><input id="n" v-model="f.name" class="input" required minlength="2" maxlength="100" /></div>
        <div class="field"><label for="e">Email address</label><input id="e" v-model="f.email" class="input" type="email" required /></div>
        <div class="field"><label for="c">Contact number</label><input id="c" v-model="f.contact" class="input" type="tel" required pattern="[0-9+\- ]{7,15}" title="7 to 15 digits" /></div>
        <div class="form-grid">
          <div class="field"><label for="p">Password</label><input id="p" v-model="f.password" class="input" type="password" required minlength="6" /></div>
          <div class="field"><label for="cp">Confirm password</label><input id="cp" v-model="f.confirm" class="input" type="password" required minlength="6" /></div>
        </div>
        <button class="btn block" :disabled="busy">{{ busy ? 'Creating…' : 'Register' }}</button>
        <p class="center small mt">Already have an account? <router-link to="/login">Login here</router-link></p>
      </form>
    </section>
  </div>
</template>
