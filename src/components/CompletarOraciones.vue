<template>
  <div class="page">

    <div class="bg-gradient"></div>

    <button class="back-btn" @click="emit('volver')">
      ⬅ Volver al menú
    </button>

    <div class="content">

      <div class="icon">🌿</div>

      <h1>KanikMaya - Lengua Maya</h1>

      <p class="sub">
        Completa la frase en lengua maya
      </p>

      <div class="game-box">

        <h2 class="sentence">
          {{ fraseActual.parte1 }}
          <span class="blank">_____</span>
          {{ fraseActual.parte2 }}
        </h2>

        <div class="options">
          <button
            v-for="(op, i) in opcionesActuales"
            :key="i"
            @click="verificar(op)"
            :disabled="respondido"
          >
            {{ op }}
          </button>
        </div>

        <p v-if="resultado === true" class="ok">✔ Kóokay (correcto)</p>
        <p v-if="resultado === false" class="bad">✘ Ma' k'áat (incorrecto)</p>

        <button v-if="respondido" class="next" @click="siguiente">
          Siguiente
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
    parte1: "In k'aaba' ",
    respuesta: "Juan",
    parte2: " (Mi nombre es Juan)"
  },
  {
    parte1: "Ba'ax ka wa'alik",
    respuesta: "in k'aaba'",
    parte2: " (¿Cómo te llamas?)"
  },
  {
    parte1: "In k'áate' ",
    respuesta: "máax",
    parte2: " (Yo quiero quién / alguien)"
  },
  {
    parte1: "Ka wa'alik ",
    respuesta: "ba'ax",
    parte2: " (¿Qué dices?)"
  }
]

const index = ref(0)
const resultado = ref(null)
const respondido = ref(false)

const fraseActual = computed(() => frases[index.value])

const opcionesActuales = computed(() => {
  const correct = fraseActual.value.respuesta

  const distractores = ["k'iin", "ja'", "wíinik", "yéetel"]

  return shuffle([correct, ...distractores]).slice(0, 3)
})

function verificar(op) {
  if (respondido.value) return

  respondido.value = true
  resultado.value = op === fraseActual.value.respuesta
}

function siguiente() {
  index.value = (index.value + 1) % frases.length
  resultado.value = null
  respondido.value = false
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
  background: radial-gradient(circle at top, #065f46, transparent),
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

.sentence {
  font-size: 22px;
  margin-bottom: 20px;
}

.blank {
  color: #34d399;
  font-weight: bold;
}

.options {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
}

.options button {
  padding: 10px 16px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  background: #059669;
  color: white;
}

.ok { color: #22c55e; margin-top: 10px; }
.bad { color: #ef4444; margin-top: 10px; }

.next {
  margin-top: 15px;
  padding: 10px 16px;
  border-radius: 10px;
  background: #22c55e;
  border: none;
  cursor: pointer;
}
</style>