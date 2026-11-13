<script setup>
defineProps({ icon: String, label: String, value: [Number, String], tone: String })
</script>

<template>
  <div class="card stat" :class="tone">
    <div class="ico">{{ icon }}</div>
    <div><div class="num">{{ value }}</div><div class="lbl">{{ label }}</div></div>
  </div>
</template>
