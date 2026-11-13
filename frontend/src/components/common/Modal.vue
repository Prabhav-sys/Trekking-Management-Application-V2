<script setup>
import { onBeforeUnmount, onMounted } from 'vue'

const props = defineProps({ title: String, wide: Boolean })
const emit = defineEmits(['close'])
const onKey = (e) => e.key === 'Escape' && emit('close')
onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onKey))
</script>

<template>
  <div class="modal-back" @mousedown.self="emit('close')">
    <div class="modal" role="dialog" aria-modal="true" :aria-label="title" :style="wide ? 'max-width:760px' : ''">
      <div class="modal-head"><h3>{{ title }}</h3><button class="icon-btn" aria-label="Close" @click="emit('close')">✕</button></div>
      <slot />
    </div>
  </div>
</template>
