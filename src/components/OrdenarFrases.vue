<template>
  <div class="page">

    <div class="bg-gradient"></div>

    <button class="back-btn" @click="emit('volver')">
      ⬅ Volver al menú
    </button>

    <div class="content">

      <div class="icon">🧩</div>

      <h1>KanikMaya - Ordena la frase</h1>

      <p class="sub">
        Ordena las palabras correctamente en lengua maya
      </p>

      <div class="game-box">

        <h3 class="instruction">Arma la frase correcta:</h3>

        <!-- PALABRAS DESORDENADAS -->
        <div class="words">
          <button
            v-for="(w, i) in palabrasMezcladas"
            :key="i"
            @click="seleccionar(w)"
            :disabled="usadas.includes(w)"
          >
            {{ w }}
          </button>
        </div>

        <!-- RESPUESTA -->
        <div class="answer">
          <span
            v-for="(w, i) in respuesta"
            :key="i"
          >
            {{ w }}
          </span>
        </div>

        <!-- RESULTADO -->
        <p v-if="correcto === true" class="ok">
          ✔ Frase correcta
        </p>

        <p v-if="correcto === false" class="bad">
          ✘ Intenta otra vez
        </p>

        <button
          v-if="respuesta.length === fraseActual.length"
          class="next"
          @click="verificar"
        >
          Verificar
        </button>

        <button v-if="termino" class="next" @click="siguiente">
          Siguiente frase
        </button>

      </div>

    </div>

  </div>
</template>

<script setup>
import { ref, computed } from "vue"

const emit = defineEmits(["volver"])

const frases = [
  {
    frase: ["In", "k'aaba'", "Juan"]
  },
  {
    frase: ["Ba'ax", "ka", "wa'alik"]
  },
  {
    frase: ["In", "k'áate'", "máax"]
  },
  {
    frase: ["Káa", "xan", "k'íin"]
  }
]

const index = ref(0)

const respuesta = ref([])
const usadas = ref([])
const correcto = ref(null)
const termino = ref(false)

const fraseActual = computed(() => frases[index.value].frase)

const palabrasMezcladas = computed(() => {
  return shuffle([...fraseActual.value])
})

function seleccionar(palabra) {
  if (usadas.value.includes(palabra)) return

  respuesta.value.push(palabra)
  usadas.value.push(palabra)
}

function verificar() {
  const correcta = fraseActual.value.join(" ")
  const actual = respuesta.value.join(" ")

  correcto.value = correcta === actual
  termino.value = true
}

function siguiente() {
  index.value = (index.value + 1) % frases.length

  respuesta.value = []
  usadas.value = []
  correcto.value = null
  termino.value = false
}

function shuffle(arr) {
  return [...arr].sort(() => Math.random() - 0.5)
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 30px;
  color: white;
  font-family: Arial;
  display: flex;
  flex-direction: column;
  position: relative;
}

.bg-gradient {
  position: fixed;
  inset: 0;
  background: radial-gradient(circle at top, #16a34a, transparent),
              radial-gradient(circle at bottom, #0f172a, #020617);
  z-index: -1;
}

.back-btn {
  padding: 10px 16px;
  border-radius: 10px;
  background: rgba(255,255,255,0.1);
  border: none;
  color: white;
  cursor: pointer;
}

.content {
  text-align: center;
  margin: auto;
}

.icon {
  font-size: 60px;
}

.game-box {
  margin-top: 30px;
  padding: 20px;
  background: rgba(255,255,255,0.05);
  border-radius: 20px;
}

.instruction {
  margin-bottom: 15px;
}

.words {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 20px;
}

.words button {
  padding: 10px 14px;
  border: none;
  border-radius: 10px;
  background: #059669;
  color: white;
  cursor: pointer;
}

.answer {
  min-height: 40px;
  padding: 10px;
  border-radius: 10px;
  background: rgba(255,255,255,0.08);
  margin-bottom: 15px;
}

.answer span {
  margin: 0 5px;
}

.ok { color: #22c55e; }
.bad { color: #ef4444; }

.next {
  padding: 10px 16px;
  border-radius: 10px;
  background: #22c55e;
  border: none;
  cursor: pointer;
}
</style>