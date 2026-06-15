<script setup>
import { ref } from 'vue'
const city = ref('')
const emit = defineEmits(['search'])
function submit() {
  if (city.value.trim()) {
    emit('search', city.value.trim())
    city.value = ''
  }
}
</script>

<template>
  <form @submit.prevent="submit" class="search-bar">
    <input
      v-model="city"
      placeholder="Search city..."
      class="search-input"
    />
    <button type="submit" class="search-btn">Search</button>
  </form>
</template>

<style scoped>
.search-bar { display: flex; gap: 8px; max-width: 400px; margin: 0 auto; }
.search-input {
  flex: 1; padding: 10px 16px; border-radius: 8px;
  border: 1px solid rgba(255,255,255,0.1);
  background: #12121a; color: #e4e4e7;
  font-size: 0.9rem; outline: none;
}
.search-input:focus { border-color: #818cf8; }
.search-btn {
  padding: 10px 20px; border-radius: 8px;
  background: #818cf8; color: #0a0a0f;
  font-weight: 600; border: none; cursor: pointer;
}
.search-btn:hover { background: #6d78f0; }
</style>
