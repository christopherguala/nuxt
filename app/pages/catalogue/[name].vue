

<template>
  <div class="booster-page" v-if="booster">
    <div class="booster-container">
      <div class="booster-image">
        <img :src="booster.image" :alt="booster.name" />
      </div>

      <div class="booster-info">
        <h2>{{ booster.name }}</h2>
        <p><strong>Tipo:</strong> {{ booster.type }}</p>

        <div class="booster-content">
          <h3>Contenido del Booster</h3>
          <ul>
            <li>Paquetes: {{ booster.booster.pack }}</li>
            <li>Comunes: {{ booster.booster.common }}</li>
            <li>Inusuales: {{ booster.booster.uncommon }}</li>
            <li>Raros: {{ booster.booster.more_rares || booster.booster.rare }}</li>
          </ul>
        </div>

        <button class="btn-primary" @click="goBack">Volver al catálogo</button>
      </div>
    </div>
  </div>

  <div v-else class="loading">
    <p>Cargando booster...</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { getBoosters } from '~/services/products'

const route = useRoute()
const router = useRouter()
const boosterName = decodeURIComponent(route.params.name)

const booster = ref(null)

onMounted(async () => {
  try {
    const response = await getBoosters()
    booster.value = response.data.find(b => b.name === boosterName)
  } catch (error) {
    console.error('Error cargando booster:', error)
  }
})

const goBack = () => {
  router.push('/catalogue')
}
</script>

<style scoped>
.booster-page {
  padding: 2rem;
  display: flex;
  justify-content: center;
}

.booster-container {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  max-width: 900px;
  width: 100%;
}

.booster-image img {
  width: 100%;
  max-width: 400px;
  border-radius: 8px;
  display: block;
  margin: 0 auto;
}

.booster-info h2 {
  margin-bottom: 1rem;
}

.booster-info p {
  margin-bottom: 1rem;
}

.booster-content {
  background-color: #f5f5f5;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
}

.booster-content h3 {
  margin-bottom: 0.5rem;
}

.booster-content ul {
  list-style: none;
  padding: 0;
}

.booster-content li {
  margin-bottom: 0.5rem;
}

.btn-primary {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 0.8rem 1.5rem;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-primary:hover {
  background-color: #0056b3;
}

.loading {
  text-align: center;
  padding: 5rem;
  font-size: 1.2rem;
}
</style>