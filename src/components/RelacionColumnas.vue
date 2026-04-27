<template>
  <div class="page">

    <div class="bg-gradient"></div>

    <button class="back-btn" @click="emit('volver')">
      ⬅ Volver al menú
    </button>

    <div class="content">

      <div class="icon">🔗</div>

      <h1>Relación de Columnas (Maya - Español)</h1>

      <p class="subtitle">
        Une la palabra en lengua maya con su significado en español.
      </p>

      <div class="game">

        <!-- IZQUIERDA -->
        <div class="column">
          <h3>Maya</h3>

          <button
            v-for="(item, index) in left"
            :key="index"
            :class="['item', selectedLeft === index ? 'active' : '']"
            @click="selectLeft(index)"
          >
            {{ item }}
          </button>
        </div>

        <!-- DERECHA -->
        <div class="column">
          <h3>Español</h3>

          <button
            v-for="(item, index) in right"
            :key="index"
            :class="['item', selectedRight === index ? 'active' : '']"
            @click="selectRight(index)"
          >
            {{ item }}
          </button>
        </div>

      </div>

      <button class="check-btn" @click="check">
        Verificar
      </button>

      <p class="result">{{ result }}</p>

      <button class="reset-btn" @click="reset">
        Reiniciar
      </button>

    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const emit = defineEmits(["volver"])

// Datos MAYA ↔ ESPAÑOL
const left = ref(["Bix", "Ba'ax ka wa'alik", "Ki'imak"])
const right = ref(["Hola", "¿Cómo estás?", "Feliz"])

const correct = {
  0: 0,
  1: 1,
  2: 2
}

const selectedLeft = ref(null)
const selectedRight = ref(null)

const matched = ref([])
const result = ref("")

function selectLeft(i) {
  selectedLeft.value = i
}

function selectRight(i) {
  selectedRight.value = i
}

function check() {
  if (selectedLeft.value === null || selectedRight.value === null) {
    result.value = "Selecciona ambas columnas"
    return
  }

  if (correct[selectedLeft.value] === selectedRight.value) {
    result.value = "✔ Correcto"
    matched.value.push(selectedLeft.value)
  } else {
    result.value = "❌ Incorrecto"
  }

  selectedLeft.value = null
  selectedRight.value = null
}

function reset() {
  selectedLeft.value = null
  selectedRight.value = null
  matched.value = []
  result.value = ""
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 30px;
  color: white;
  font-family: Arial;
  position: relative;
}

.bg-gradient {
  position: fixed;
  inset: 0;
  z-index: -1;
  background: radial-gradient(circle at top, #0ea5e9, #020617);
}

.back-btn {
  padding: 12px 18px;
  border: none;
  border-radius: 12px;
  background: rgba(255,255,255,0.1);
  color: white;
  cursor: pointer;
  margin-bottom: 20px;
}

.content {
  max-width: 900px;
  margin: auto;
  text-align: center;
}

.icon {
  font-size: 60px;
}

h1 {
  margin: 10px 0;
}

.subtitle {
  opacity: 0.8;
  margin-bottom: 20px;
}

.game {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-top: 20px;
}

.column {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.item {
  padding: 12px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  background: rgba(255,255,255,0.1);
  color: white;
}

.item.active {
  background: #3b82f6;
}

.check-btn {
  margin-top: 25px;
  padding: 12px 20px;
  border-radius: 12px;
  border: none;
  background: #22c55e;
  color: white;
  cursor: pointer;
}

.reset-btn {
  margin-top: 10px;
  padding: 10px 16px;
  border-radius: 10px;
  border: none;
  background: #ef4444;
  color: white;
  cursor: pointer;
}

.result {
  margin-top: 15px;
}
</style>