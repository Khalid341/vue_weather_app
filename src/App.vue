<script setup>
import { ref, onMounted } from 'vue'
import SearchBar from './components/SearchBar.vue'
import WeatherCard from './components/WeatherCard.vue'
import ForecastCard from './components/ForecastCard.vue'

const API_KEY = import.meta.env.VITE_WEATHER_API_KEY || 'YOUR_API_KEY'
const weather = ref(null)
const forecast = ref([])
const error = ref('')

async function fetchWeather(city) {
  error.value = ''
  try {
    const res = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${API_KEY}`
    )
    if (!res.ok) throw new Error('City not found')
    weather.value = await res.json()

    const forecastRes = await fetch(
      `https://api.openweathermap.org/data/2.5/forecast?q=${city}&units=metric&appid=${API_KEY}`
    )
    const forecastData = await forecastRes.json()
    forecast.value = forecastData.list.filter((_, i) => i % 8 === 0).slice(0, 5)
  } catch (e) {
    error.value = e.message
    weather.value = null
    forecast.value = []
  }
}

async function fetchByCoords(lat, lon) {
  error.value = ''
  try {
    const res = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${lon}&units=metric&appid=${API_KEY}`
    )
    weather.value = await res.json()

    const forecastRes = await fetch(
      `https://api.openweathermap.org/data/2.5/forecast?lat=${lat}&lon=${lon}&units=metric&appid=${API_KEY}`
    )
    const forecastData = await forecastRes.json()
    forecast.value = forecastData.list.filter((_, i) => i % 8 === 0).slice(0, 5)
  } catch (e) {
    error.value = e.message
  }
}

onMounted(() => {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      (pos) => fetchByCoords(pos.coords.latitude, pos.coords.longitude),
      () => fetchWeather('Riyadh')
    )
  } else {
    fetchWeather('Riyadh')
  }
})
</script>

<template>
  <div class="app">
    <header class="header">
      <h1 class="title">Vue<span>Weather</span></h1>
      <SearchBar @search="fetchWeather" />
    </header>

    <p v-if="error" class="error">{{ error }}</p>

    <WeatherCard v-if="weather" :weather="weather" />

    <div v-if="forecast.length" class="forecast">
      <h2 class="section-title">5-Day Forecast</h2>
      <div class="forecast-grid">
        <ForecastCard v-for="day in forecast" :key="day.dt" :data="day" />
      </div>
    </div>
  </div>
</template>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  font-family: 'Inter', -apple-system, sans-serif;
  background: #0a0a0f;
  color: #e4e4e7;
  min-height: 100vh;
}
.app { max-width: 800px; margin: 0 auto; padding: 32px 24px; }
.header { text-align: center; margin-bottom: 40px; }
.title { font-size: 2rem; font-weight: 700; margin-bottom: 20px; }
.title span { color: #818cf8; }
.error { color: #ef4444; text-align: center; margin-bottom: 16px; }
.section-title { font-size: 1.1rem; font-weight: 600; margin-bottom: 16px; }
.forecast { margin-top: 48px; }
.forecast-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 12px; }
</style>
