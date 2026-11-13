<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { post } from '../api'
import { homeFor, setSession, toast } from '../store'

const router = useRouter()
const role = ref('user')
const email = ref('')
const password = ref('')
const error = ref('')
const busy = ref(false)
const roles = [['admin', '🛡️', 'Admin'], ['staff', '🧭', 'Trekking Staff'], ['user', '🥾', 'User (Trekker)']]

async function submit() {
  error.value = ''
  busy.value = true
  try {
    const data = await post('/auth/login', { email: email.value, password: password.value, role: role.value })
    setSession(data.token, data.user)
    toast(`Welcome back, ${data.user.name.split(' ')[0]}!`, 'success')
    router.push(homeFor(data.user.role))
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
        <h1>Plan, manage and book every trek in one place.</h1>
        <p class="hide-sm">Admins approve routes, staff run the trails and trekkers book their next adventure.</p>
      </div>
      <svg class="peaks" viewBox="0 0 600 200" preserveAspectRatio="none" aria-hidden="true">
        <path d="M0 200 L90 90 L150 140 L240 40 L330 150 L410 80 L500 150 L600 70 L600 200Z" fill="#153a2c" opacity=".55" />
        <path d="M0 200 L70 150 L160 110 L250 165 L350 100 L450 170 L540 120 L600 160 L600 200Z" fill="#0f2e22" />
      </svg>
    </section>

    <section class="auth-side">
      <form class="auth-card card" @submit.prevent="submit">
        <h2>Welcome back!</h2>
        <p class="muted">Login to your account</p>

        <div class="role-pick" role="radiogroup" aria-label="Login as">
          <button v-for="[key, icon, label] in roles" :key="key" type="button" :class="{ on: role === key }" @click="role = key">
            <span>{{ icon }}</span>{{ label }}
          </button>
        </div>

        <div v-if="error" class="error-box" role="alert">{{ error }}</div>
        <div class="field"><label for="email">Email address</label>
          <input id="email" v-model="email" class="input" type="email" required autocomplete="username" placeholder="you@example.com" /></div>
        <div class="field"><label for="pw">Password</label>
          <input id="pw" v-model="password" class="input" type="password" required minlength="6" autocomplete="current-password" placeholder="••••••••" /></div>
        <button class="btn block" :disabled="busy">{{ busy ? 'Signing in…' : 'Login' }}</button>

        <p class="center small mt">Don't have an account? <router-link to="/register">Register as User (Trekker)</router-link></p>
        <div class="info-box">Only Users (Trekkers) can register themselves. Trekking Staff accounts are created by the Admin.</div>
      </form>
    </section>
  </div>
</template>
