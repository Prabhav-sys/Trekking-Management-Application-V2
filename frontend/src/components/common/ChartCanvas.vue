<script setup>
import { Chart, registerables } from 'chart.js'
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

Chart.register(...registerables)
const props = defineProps({
  type: { type: String, default: 'bar' },
  labels: Array,
  values: Array,
  label: { type: String, default: 'Count' },
  colors: { type: Array, default: () => ['#2f6b52', '#d9822b', '#46578d', '#b83a2e', '#7fbf96', '#e9a867'] },
})
const canvas = ref(null)
let chart = null

function draw() {
  chart?.destroy()
  const round = props.type === 'doughnut' || props.type === 'pie'
  chart = new Chart(canvas.value, {
    type: props.type,
    data: {
      labels: props.labels,
      datasets: [{
        label: props.label, data: props.values,
        backgroundColor: round ? props.colors : props.type === 'line' ? 'rgba(47,107,82,.15)' : props.colors[0],
        borderColor: props.type === 'line' ? props.colors[0] : undefined,
        fill: props.type === 'line', tension: .3, borderRadius: 6,
      }],
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { display: round, position: 'bottom' } },
      scales: round ? {} : { y: { beginAtZero: true, ticks: { precision: 0 } }, x: { grid: { display: false } } },
    },
  })
}
onMounted(draw)
watch(() => [props.labels, props.values], draw, { deep: true })
onBeforeUnmount(() => chart?.destroy())
</script>

<template><div class="chart-box"><canvas ref="canvas"></canvas></div></template>
