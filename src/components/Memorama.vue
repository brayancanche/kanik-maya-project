<!-- components/Memorama.vue -->

<template>
  <div class="game">

    <!-- Botón volver -->
    <button class="back-btn" @click="emit('volver')">
      ⬅ Volver al menú
    </button>

    <!-- Fondo -->
    <video class="bg-video" autoplay muted loop>
      <source src="https://vjs.zencdn.net/v/oceans.mp4" type="video/mp4" />
    </video>

    <!-- Menú principal -->
    <div v-if="!started && !win && !lose" class="menu">
      <h1>🌿 KANIK MAYA</h1>
      <p>Memorama Cultural Maya</p>
      <button @click="startGame">INICIAR</button>
    </div>

    <!-- HUD -->
    <div v-if="started && !win && !lose" class="hud">
      🏆 Puntos: {{ score }} |
      ⏳ Tiempo: {{ time }} |
      ❤️ Vidas: {{ lives }} |
      🌟 Nivel: {{ level }}
    </div>

    <!-- Grid -->
    <div v-if="started && !win && !lose" class="grid">
      <div
        v-for="card in cards"
        :key="card.id"
        class="card"
        :class="{ flipped: card.flipped, removed: card.matched }"
        @click="flip(card)"
      >
        <div class="card-inner">
          <div class="front">❔</div>
          <div class="back">{{ card.value }}</div>
        </div>
      </div>
    </div>

    <!-- Victoria -->
    <div v-if="win" class="screen">
      <h1>🏆 GANASTE</h1>
      <button @click="restart">JUGAR OTRA VEZ</button>
    </div>

    <!-- Derrota -->
    <div v-if="lose" class="screen">
      <h1>💀 GAME OVER</h1>
      <button @click="restart">REINTENTAR</button>
    </div>

  </div>
</template>

<script setup>
import { ref } from "vue"

const emit = defineEmits(["volver"])

const score = ref(0)
const time = ref(60)
const lives = ref(3)
const level = ref(1)

const started = ref(false)
const win = ref(false)
const lose = ref(false)

let cards = ref([])
let first = null
let lock = false
let interval = null

const base = ["Maiz","Maiz","Ka'sh","Ka'sh","Pee'k","Pee'k"]

function shuffle(arr) {
  return arr.sort(() => Math.random() - 0.5)
}

function generate() {
  const set = shuffle([...base])

  cards.value = set.map((v, i) => ({
    id: i + Math.random(),
    value: v,
    flipped: false,
    matched: false
  }))
}

function startGame() {
  started.value = true
  generate()

  clearInterval(interval)

  interval = setInterval(() => {
    if (time.value > 0 && !win.value && !lose.value) {
      time.value--
    } else {
      lose.value = true
      clearInterval(interval)
    }
  }, 1000)
}

function flip(card) {
  if (lock || card.flipped || card.matched) return

  card.flipped = true

  if (!first) {
    first = card
    return
  }

  lock = true

  if (first.value === card.value) {
    setTimeout(() => {
      first.matched = true
      card.matched = true
      score.value += 10

      first = null
      lock = false

      if (cards.value.every(c => c.matched)) {
        win.value = true
        started.value = false
        clearInterval(interval)
      }
    }, 400)
  } else {
    setTimeout(() => {
      first.flipped = false
      card.flipped = false

      first = null
      lock = false

      lives.value--

      if (lives.value <= 0) {
        lose.value = true
        clearInterval(interval)
      }
    }, 700)
  }
}

function restart() {
  score.value = 0
  time.value = 60
  lives.value = 3
  level.value = 1

  started.value = false
  win.value = false
  lose.value = false

  cards.value = []
  clearInterval(interval)
}
</script>

<style scoped>
.game {
  min-height: 100vh;
  color: white;
  text-align: center;
  padding: 30px;
  position: relative;
}

.bg-video {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.2;
  z-index: -1;
}

.back-btn {
  margin-bottom: 20px;
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  background: #2563eb;
  color: white;
  cursor: pointer;
  font-weight: bold;
}

.back-btn:hover {
  background: #1d4ed8;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 120px);
  gap: 20px;
  justify-content: center;
  margin-top: 30px;
}

.card {
  background: #222;
  border-radius: 12px;
  padding: 30px;
  cursor: pointer;
  font-size: 30px;
}

button {
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
}
</style>