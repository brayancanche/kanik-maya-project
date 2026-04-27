<template>
  <div class="page">

    <div class="bg-gradient"></div>

    <button class="back-btn" @click="emit('volver')">
      ⬅ Volver al menú
    </button>

    <div class="content">

      <div class="icon">PM</div>

      <h1>KanikMaya - Palabras MAGICAS</h1>

      <p class="sub">
        Descubre la palabra en lengua maya usando la pista
      </p>

      <div class="game-box">

        <h3 class="hint">
          🧠 Pista: {{ palabraActual.pista }}
        </h3>

        <input
          v-model="respuesta"
          placeholder="Escribe la palabra en maya..."
        />

        <button class="check" @click="verificar" :disabled="terminado">
          Comprobar
        </button>

        <p v-if="resultado === true" class="ok">
          ✔ ¡Correcto!
        </p>

        <p v-if="resultado === false" class="bad">
          ✘ Intenta de nuevo
        </p>

        <button v-if="terminado" class="next" @click="siguiente">
          Siguiente palabra
        </button>

      </div>

    </div>

  </div>
</template>

<script setup>
import { ref, computed } from "vue"

const emit = defineEmits(["volver"])

const palabras = [
  {
    palabra: "ja'",
    pista: "Significa agua en lengua maya"
  },
  {
    palabra: "k'iin",
    pista: "Significa sol o día"
  },
  {
    palabra: "wíinik",
    pista: "Significa persona o ser humano"
  },
  {
    palabra: "k'áax",
    pista: "Significa selva o monte"
  }
]

const index = ref(0)
const respuesta = ref("")
const resultado = ref(null)
const terminado = ref(false)

const palabraActual = computed(() => palabras[index.value])

function verificar() {
  if (terminado.value) return

  terminado.value = true
  resultado.value =
    respuesta.value.trim().toLowerCase() ===
    palabraActual.value.palabra.toLowerCase()
}

function siguiente() {
  index.value = (index.value + 1) % palabras.length
  respuesta.value = ""
  resultado.value = null
  terminado.value = false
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
  background: radial-gradient(circle at top, #7c3aed, transparent),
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

.hint {
  margin-bottom: 15px;
  color: #a78bfa;
}

input {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  border: none;
  margin-bottom: 15px;
  text-align: center;
}

.check {
  padding: 10px 16px;
  border-radius: 10px;
  border: none;
  background: #7c3aed;
  color: white;
  cursor: pointer;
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