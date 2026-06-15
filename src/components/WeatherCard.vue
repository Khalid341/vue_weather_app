<script setup>
defineProps({ weather: Object })
</script>

<template>
  <div class="weather-card" v-if="weather">
    <div class="main">
      <h2 class="city">{{ weather.name }}, {{ weather.sys.country }}</h2>
      <div class="temp">{{ Math.round(weather.main.temp) }}°C</div>
      <p class="desc">{{ weather.weather[0].description }}</p>
    </div>
    <div class="details">
      <div class="detail"><span>Feels like</span><strong>{{ Math.round(weather.main.feels_like) }}°C</strong></div>
      <div class="detail"><span>Humidity</span><strong>{{ weather.main.humidity }}%</strong></div>
      <div class="detail"><span>Wind</span><strong>{{ weather.wind.speed }} m/s</strong></div>
      <div class="detail"><span>Pressure</span><strong>{{ weather.main.pressure }} hPa</strong></div>
    </div>
  </div>
</template>

<style scoped>
.weather-card {
  background: #12121a;
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 16px;
  padding: 32px;
  text-align: center;
}
.city { font-size: 1.3rem; font-weight: 600; margin-bottom: 8px; }
.temp { font-size: 4rem; font-weight: 800; color: #818cf8; margin: 8px 0; }
.desc { font-size: 1rem; color: #a1a1aa; text-transform: capitalize; }
.details {
  display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px;
  margin-top: 32px; padding-top: 24px;
  border-top: 1px solid rgba(255,255,255,0.06);
}
.detail { display: flex; flex-direction: column; gap: 4px; }
.detail span { font-size: 0.78rem; color: #71717a; }
.detail strong { font-size: 0.95rem; }
</style>
