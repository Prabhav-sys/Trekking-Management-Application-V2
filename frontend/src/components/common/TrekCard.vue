<script setup>
import MountainArt from './MountainArt.vue'

defineProps({ trek: Object })
const fmt = (d) => new Date(d).toLocaleDateString('en-IN', { day: 'numeric', month: 'short', year: 'numeric' })
</script>

<template>
  <article class="card trek-card">
    <div style="position:relative">
      <MountainArt :difficulty="trek.difficulty" :seed="trek.id" />
      <span class="pill badge" :class="trek.status" style="position:absolute;top:.6rem;right:.6rem">{{ trek.status }}</span>
    </div>
    <div class="trek-body">
      <h3>{{ trek.name }}</h3>
      <div class="meta"><span>📍 {{ trek.location }}</span><span>⏱ {{ trek.duration_days }} days</span></div>
      <div class="tag-row">
        <span class="badge" :class="trek.difficulty">{{ trek.difficulty }}</span>
        <span class="badge" :class="trek.available_slots > 0 ? 'green' : 'red'">
          {{ trek.available_slots > 0 ? trek.available_slots + ' slots left' : 'Full' }}
        </span>
      </div>
      <div class="small muted">Starts {{ fmt(trek.start_date) }}</div>
      <div class="trek-foot">
        <span class="price">{{ trek.price ? '₹' + trek.price.toLocaleString('en-IN') : 'Free' }}</span>
        <router-link class="btn sm" :class="{ ghost: trek.status !== 'Open' || trek.available_slots === 0 }" :to="`/treks/${trek.id}`">
          {{ trek.status === 'Open' && trek.available_slots > 0 ? 'View & Book' : 'View Details' }}
        </router-link>
      </div>
    </div>
  </article>
</template>
