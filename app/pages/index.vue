<template>
  <div>
    <nav class="navbar">
      <div class="navbar-brand">Digimon TCG</div>
      <ul class="navbar-nav">
        <li class="nav-item" @click="goToCatalogue">Catálogo</li>
      </ul>
    </nav>
    <main class="home-container">
      <h1>¡Bienvenido a Digimon TCG!</h1>
      <p>Explora los boosters y sets disponibles en nuestro catálogo.</p>

      <button class="btn-primary" @click="goToCatalogue">
        Ir al Catálogo
      </button>

    </main>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const goToCatalogue = () => {
  router.push('/catalogue')
}
</script>

<style scoped>

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #007bff;
  color: white;
}

.navbar-brand {
  font-weight: bold;
  font-size: 1.5rem;
}

.navbar-nav {
  list-style: none;
  display: flex;
  gap: 1rem;
  margin: 0;
  padding: 0;
}

.nav-item {
  cursor: pointer;
  transition: opacity 0.2s;
}

.nav-item:hover {
  opacity: 0.8;
}

.home-container {
  text-align: center;
  max-width: 800px;
  margin: 3rem auto;
  padding: 0 1rem;
}

h1 {
  margin-bottom: 1rem;
  font-size: 2rem;
}

p {
  margin-bottom: 2rem;
  font-size: 1.2rem;
}

.btn-primary {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 0.8rem 1.5rem;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-primary:hover {
  background-color: #0056b3;
}

</style>