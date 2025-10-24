<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

const estatDelJoc = ref({
  paraules: [
    { id: 1, text: 'component', estat: 'pendent', errors: 0 },
    { id: 2, text: 'reactivitat', estat: 'pendent', errors: 0 },
    { id: 3, text: 'javascript', estat: 'pendent', errors: 0 },
    { id: 4, text: 'framework', estat: 'pendent', errors: 0 },
    { id: 5, text: 'template', estat: 'pendent', errors: 0 }
  ],
  indexParaulaActiva: 0,
  textEntrat: '',
  estadistiques: [],
});

const paraulaActiva = computed(() => {
  if (estatDelJoc.value.indexParaulaActiva >= estatDelJoc.value.paraules.length) {
    return null;
  }
  return estatDelJoc.value.paraules[estatDelJoc.value.indexParaulaActiva];
});

let tempsIniciParaula = 0;

function validarProgres() {
  if (!paraulaActiva.value) return;

  if (estatDelJoc.value.textEntrat.length === 1 && tempsIniciParaula === 0) {
    tempsIniciParaula = Date.now();
  }

  if (!paraulaActiva.value.text.startsWith(estatDelJoc.value.textEntrat)) {
    paraulaActiva.value.errors++;
  }

  if (estatDelJoc.value.textEntrat === paraulaActiva.value.text) {
    const tempsTrigat = Date.now() - tempsIniciParaula;

    estatDelJoc.value.estadistiques.push({
      paraula: paraulaActiva.value.text,
      temps: tempsTrigat,
      errors: paraulaActiva.value.errors,
    });

    paraulaActiva.value.estat = 'completada';
    estatDelJoc.value.indexParaulaActiva++;
    estatDelJoc.value.textEntrat = '';
    tempsIniciParaula = 0;

    if (estatDelJoc.value.indexParaulaActiva < estatDelJoc.value.paraules.length) {
      // Reset errors for the new word
      estatDelJoc.value.paraules[estatDelJoc.value.indexParaulaActiva].errors = 0;
    } else {
      console.log('Joc acabat!', estatDelJoc.value.estadistiques);
    }
  }
}

function getClasseLletra(indexLletra) {
  const textEntrat = estatDelJoc.value.textEntrat;
  if (indexLletra < textEntrat.length) {
    return textEntrat[indexLletra] === paraulaActiva.value.text[indexLletra] ? 'lletra-correcta' : 'lletra-incorrecta';
  }
  return '';
}

const filesDelTeclat = ref([
  ['Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P'],
  ['A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L'],
  ['Z', 'X', 'C', 'V', 'B', 'N', 'M']
]);

const teclaPremuda = ref('');

function handleKeyDown(event) {
  const key = event.key.toUpperCase();
  teclaPremuda.value = key;
  setTimeout(() => {
    teclaPremuda.value = '';
  }, 200);
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown);
});
</script>

<template>
  <div class="game-engine">
    <div v-if="paraulaActiva" class="game-area">
      <div class="paraules-container">
        <div 
          v-for="(paraula, index) in estatDelJoc.paraules" 
          :key="paraula.id"
          class="paraula"
          :class="{
            'paraula-activa': index === estatDelJoc.indexParaulaActiva,
            'paraula-completada': paraula.estat === 'completada'
          }"
        >
          <span v-if="index === estatDelJoc.indexParaulaActiva">
            <span v-for="(lletra, indexLletra) in paraula.text" :key="indexLletra" :class="getClasseLletra(indexLletra)">
              {{ lletra }}
            </span>
          </span>
          <span v-else>{{ paraula.text }}</span>
        </div>
      </div>
      <input 
        type="text" 
        class="text-input"
        v-model="estatDelJoc.textEntrat"
        @input="validarProgres"
        placeholder="Comença a escriure..."
        autofocus
      />
    </div>
    <div v-else class="vista-container results-screen">
        <h2>Joc Acabat!</h2>
        <h3>Les teves estadístiques:</h3>
        <ul class="estadistiques-llista">
            <li v-for="(resultat, index) in estatDelJoc.estadistiques" :key="index">
                <span>{{ resultat.paraula }}</span>
                <span>{{ resultat.temps }}ms</span>
                <span>{{ resultat.errors }} errors</span>
            </li>
        </ul>
    </div>

    <div class="teclat-container">
      <div v-for="(fila, indexFila) in filesDelTeclat" :key="indexFila" class="fila-teclat">
        <div 
          v-for="tecla in fila" 
          :key="tecla" 
          class="tecla"
          :class="{ 'tecla-premuda': tecla === teclaPremuda }"
        >
          {{ tecla }}
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.game-engine {
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem;
  background-color: var(--container-bg, #fff);
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.game-area {
  margin-bottom: 2rem;
}

.paraules-container {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  padding: 20px;
  background-color: var(--color-background-soft, #f8f8f8);
  border-radius: 8px;
  margin-bottom: 20px;
  font-size: 1.8rem;
  line-height: 1.6;
}

.paraula {
  padding: 5px 10px;
  border-radius: 5px;
  color: #7f8c8d;
  font-weight: 500;
}

.paraula-activa {
  background-color: var(--primary-color, #3498db);
  color: #fff;
  font-weight: 700;
}

.paraula-completada {
  color: #bdc3c7;
  text-decoration: line-through;
}

.lletra-correcta {
  color: #2ecc71;
}

.lletra-incorrecta {
  color: #e74c3c;
  text-decoration: underline;
}

.text-input {
  width: 100%;
  padding: 1rem;
  font-size: 1.2rem;
  border: 2px solid #bdc3c7;
  border-radius: 8px;
  box-sizing: border-box;
}

.results-screen {
  text-align: center;
}

.estadistiques-llista {
  list-style: none;
  padding: 0;
  width: 100%;
}

.estadistiques-llista li {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 1rem;
  padding: 0.8rem 1rem;
  background-color: #f8f9fa;
  border-radius: 5px;
  margin-bottom: 0.5rem;
  font-weight: 500;
  text-align: left;
}

.teclat-container {
  margin-top: 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.fila-teclat {
  display: flex;
  gap: 8px;
}

.tecla {
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #ccc;
  border-radius: 8px;
  background-color: #fff;
  font-weight: bold;
  font-size: 1.1rem;
  transition: background-color 0.1s, transform 0.1s, box-shadow 0.1s;
  box-shadow: 0 2px 0 #ccc;
}

.tecla-premuda {
  background-color: var(--primary-color, #3498db);
  color: #fff;
  transform: translateY(2px) scale(0.98);
  box-shadow: none;
}

.vista-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}
</style>