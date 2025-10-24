<script setup>
import { ref } from 'vue';
import GameEngine from './components/GameEngine.vue';
import communicationManager from './services/communicationManager.js';

const vistaActual = ref('salaEspera');
const nomJugador = ref('');
const jugadors = ref([]);

function connectarAlServidor() {
  if (nomJugador.value.trim() === '') {
    alert('Per favor, introdueix un nom.');
    return;
  }

  communicationManager.connect(nomJugador.value);

  communicationManager.onUpdatePlayerList((llistaDeJugadors) => {
    jugadors.value = llistaDeJugadors;
  });

  vistaActual.value = 'lobby';
}
</script>

<template>
  <main>
    <div v-if="vistaActual === 'salaEspera'" class="vista-container">
      <h1 class="title">Type Racer Royale</h1>
      <p class="subtitle">Demostra la teva velocitat</p>
      <input type="text" v-model="nomJugador" @keyup.enter="connectarAlServidor" placeholder="El teu nom de pilot" />
      <button @click="connectarAlServidor">Entra al Lobby</button>
    </div>

    <div v-else-if="vistaActual === 'lobby'" class="vista-container lobby">
      <h2>Jugadors Connectats</h2>
      <ul class="jugadors-llista">
        <li v-for="jugador in jugadors" :key="jugador.id">{{ jugador.name }}</li>
      </ul>
      <button @click="vistaActual = 'joc'">Comença la Cursa!</button>
    </div>

    <div v-else-if="vistaActual === 'joc'" class="vista-container-joc">
      <GameEngine />
    </div>
  </main>
</template>

<style>
:root {
  --primary-color: #3498db;
  --secondary-color: #2ecc71;
  --background-color: #ecf0f1;
  --text-color: #2c3e50;
  --container-bg: #ffffff;
}

body, html {
  margin: 0;
  padding: 0;
  background-color: var(--background-color);
  color: var(--text-color);
  font-family: 'Roboto', sans-serif;
}

main {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  box-sizing: border-box;
  background-image: linear-gradient(45deg, #f9f9f9 25%, transparent 25%), 
                    linear-gradient(-45deg, #f9f9f9 25%, transparent 25%),
                    linear-gradient(45deg, transparent 75%, #f9f9f9 75%),
                    linear-gradient(-45deg, transparent 75%, #f9f9f9 75%);
  background-size: 20px 20px;
}

.vista-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  padding: 3rem 4rem;
  background-color: var(--container-bg);
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  text-align: center;
}

.vista-container-joc {
  width: 100%;
  max-width: 900px;
}

.title {
  font-size: 3rem;
  font-weight: 900;
  color: var(--primary-color);
  margin: 0;
}

.subtitle {
  font-size: 1.2rem;
  color: #7f8c8d;
  margin-top: -1rem;
  margin-bottom: 1rem;
}

h2 {
  font-size: 2.2rem;
  color: var(--text-color);
  font-weight: 700;
}

input[type="text"] {
  padding: 1rem;
  font-size: 1rem;
  border: 2px solid #bdc3c7;
  border-radius: 8px;
  width: 300px;
  transition: border-color 0.3s;
}

input[type="text"]:focus {
  outline: none;
  border-color: var(--primary-color);
}

button {
  padding: 1rem 2rem;
  font-size: 1.1rem;
  font-weight: bold;
  color: #fff;
  background-color: var(--primary-color);
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s, transform 0.2s;
}

button:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
}

.lobby {
  width: 400px;
}

.jugadors-llista {
  list-style: none;
  padding: 0;
  margin: 0;
  width: 100%;
  text-align: left;
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 1rem;
}

.jugadors-llista li {
  padding: 0.8rem 1rem;
  background-color: #e9ecef;
  border-radius: 5px;
  margin-bottom: 0.5rem;
  font-weight: 500;
}
</style>