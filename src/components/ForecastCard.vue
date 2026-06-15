<script setup>
defineProps({ data: Object })
function dayName(timestamp) {
  const days = ['Sun','Mon','Tue','Wed','Thu','Fri','Sat']
  return days[new Date(timestamp * 1000).getDay()]
}
</script>

<template>
  <div class="forecast-card">
    <div class="day">{{ dayName(data.dt) }}</div>
    <div class="temp">{{ Math.round(data.main.temp) }}°C</div>
    <div class="desc">{{ data.weather[0].description }}</div>
  </div>
</template>

<style scoped>
.forecast-card {
  background: #12121a;
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 12px;
  padding: 16px;
  text-align: center;
}
.day { font-size: 0.85rem; font-weight: 600; margin-bottom: 8px; }
.temp { font-size: 1.2rem; font-weight: 700; color: #818cf8; margin-bottom: 4px; }
.desc { font-size: 0.72rem; color: #a1a1aa; text-transform: capitalize; }
</style>
