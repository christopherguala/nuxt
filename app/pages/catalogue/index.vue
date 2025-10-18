

<template>
  <div class="catalogue-container">
    <h1 class="title">Catalogue</h1>
    <div class="grid">
      <div
        class="card"
        v-for="booster in boosters"
        :key="booster.id"
        @click="goToDetail(booster.name)"
      >
        <img :src="booster.image" :alt="booster.name" class="card-image" />
        <div class="card-name">{{ booster.name }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { getBoosters } from '~/services/products'

const boosters = ref([])
const router = useRouter()

onMounted(async () => {
  try {
    const response = await getBoosters()
    boosters.value = response.data.sort((a, b) => a.id - b.id)
  } catch (error) {
    console.error('Error cargando boosters:', error)
  }
})

const goToDetail = (name) => {
  router.push(`/catalogue/${encodeURIComponent(name)}`)
}
</script>

<style scoped>
.catalogue-container {
  padding: 2rem;
}

.title {
  text-align: center;
  margin-bottom: 2rem;
  font-size: 2rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1.5rem;
}

.card {
  background-color: #f0f4f8;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 1rem;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}

.card-image {
  width: 100%;
  height: 200px;
  object-fit: contain;
  margin-bottom: 1rem;
}

.card-name {
  font-weight: bold;
  font-size: 1rem;
  color: #333;
}
</style>