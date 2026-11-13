<script setup>
import { computed } from 'vue'

const props = defineProps({ difficulty: String, seed: { type: Number, default: 1 } })
const palette = {
  Easy: ['#cfe8d5', '#7fbf96', '#3f8a63'],
  Moderate: ['#fbe3c3', '#e9a867', '#b9692b'],
  Hard: ['#d8dff0', '#8e9fcb', '#46578d'],
}
const colors = computed(() => palette[props.difficulty] || palette.Easy)
const peak = computed(() => 40 + ((props.seed * 37) % 35))
const peak2 = computed(() => 55 + ((props.seed * 53) % 30))
</script>

<template>
  <svg class="trek-art" viewBox="0 0 300 130" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
    <rect width="300" height="130" :fill="colors[0]" />
    <circle :cx="60 + (seed * 41) % 180" cy="30" r="14" fill="#fff" opacity=".65" />
    <path :d="`M-10 130 L70 ${peak2} L120 ${peak2 + 30} L170 ${peak} L250 ${peak2 + 18} L310 130 Z`" :fill="colors[1]" />
    <path :d="`M-10 130 L40 ${peak2 + 35} L100 ${peak2 + 52} L160 ${peak + 40} L230 ${peak2 + 44} L310 130 Z`" :fill="colors[2]" />
    <path :d="`M170 ${peak} l-14 20 l9 -5 l5 8 l6 -9 l8 6 z`" fill="#fff" opacity=".9" />
  </svg>
</template>
