<!-- src/components/Home.vue -->

<script setup>
import { ref } from "vue"

import Memorama from "./Memorama.vue"
import CompletarOraciones from "./CompletarOraciones.vue"
import PalabrasMagicas from "./PalabrasMagicas.vue"
import OrdenarFrases from "./OrdenarFrases.vue"
import RelacionColumnas from "./RelacionColumnas.vue"

const mostrarMemorama = ref(false)
const mostrarCompletar = ref(false)
const mostrarPalabras = ref(false)
const mostrarOrdenar = ref(false)
const mostrarRelacion = ref(false)
</script>

<template>
  <!-- DASHBOARD -->
  <div
    v-if="
      !mostrarMemorama &&
      !mostrarCompletar &&
      !mostrarPalabras &&
      !mostrarOrdenar &&
      !mostrarRelacion
    "
    class="dashboard"
  >
    <!-- Fondo -->
    <div class="bg-main"></div>
    <div class="bg-glow glow-1"></div>
    <div class="bg-glow glow-2"></div>

    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-icon">🌳🍃</div>
        <div>
          <h2>KanikMaya</h2>
          <p>Aprende Jugando</p>
        </div>
      </div>

      <nav class="menu">
        <a href="#">🏠 Inicio</a>
        <a href="#">🎮 Actividades</a>
        <a href="#">📈 Progreso</a>
        <a href="#">🏆 Ranking</a>
        <a href="#">⚙ Configuración</a>
      </nav>

      <div class="user-card">
        <h4>👤 Usuario</h4>
        <p>Nivel 4 • 240 XP</p>
      </div>
    </aside>

    <!-- MAIN -->
    <main class="main-content">

      <!-- TOPBAR -->
      <section class="topbar">
        <div>
          <p class="welcome">Bienvenido de nuevo 👋</p>
          <h1>Aprende jugando</h1>
        </div>

        <div class="top-stats">
          <div class="mini-card">
            <span>🔥</span>
            <p>7 días</p>
          </div>

          <div class="mini-card">
            <span>⭐</span>
            <p>240 pts</p>
          </div>
        </div>
      </section>

      <!-- HERO -->
      <section class="hero-card">
        <div class="hero-left">
          <span class="badge">
            Plataforma educativa interactiva
          </span>

          <h2>
            Convierte el aprendizaje
            en una experiencia divertida
          </h2>

          <p>
            Juegos modernos, actividades dinámicas
            y retos visuales diseñados para mejorar
            el aprendizaje en móvil, tablet y escritorio.
          </p>

          <button class="hero-btn">
            Explorar actividades
          </button>
        </div>

        <div class="hero-right">
          <div class="progress-box">
            <h3>Progreso semanal</h3>

            <div class="progress-bar">
              <div class="progress-fill"></div>
            </div>

            <p>78% completado</p>
          </div>
        </div>
      </section>

      <!-- ACTIVIDADES -->
      <section class="games-section">
        <div class="section-title">
          <h2>Actividades disponibles</h2>
          <p>Selecciona una experiencia para comenzar</p>
        </div>

        <div class="games-grid">

          <!-- MEMORAMA -->
          <div class="game-card featured">
            <div class="game-icon">🎴</div>

            <h3>Memorama</h3>

            <p>
              Encuentra parejas y mejora
              tu memoria visual.
            </p>

            <button @click="mostrarMemorama = true">
              Jugar ahora
            </button>
          </div>

          <!-- COMPLETAR -->
          <div class="game-card">
            <div class="game-icon">✍</div>

            <h3>Completar Oraciones</h3>

            <p>
              Refuerza conceptos completando frases.
            </p>

            <button @click="mostrarCompletar = true">
              Jugar ahora
            </button>
          </div>

          <!-- PALABRAS -->
          <div class="game-card">
            <div class="game-icon">✨</div>

            <h3>Palabras Mágicas</h3>

            <p>
              Descubre palabras ocultas mediante pistas.
            </p>

            <button @click="mostrarPalabras = true">
              Jugar ahora
            </button>
          </div>

          <!-- ORDENAR -->
          <div class="game-card">
            <div class="game-icon">📝</div>

            <h3>Ordenar Frases</h3>

            <p>
              Organiza correctamente ideas y conceptos.
            </p>

            <button @click="mostrarOrdenar = true">
              Jugar ahora
            </button>
          </div>

          <!-- RELACIÓN -->
          <div class="game-card">
            <div class="game-icon">🔗</div>

            <h3>Relación de Columnas</h3>

            <p>
              Une conceptos con respuestas correctas.
            </p>

            <button @click="mostrarRelacion = true">
              Jugar ahora
            </button>
          </div>

        </div>
      </section>

    </main>
  </div>

  <!-- MÓDULOS -->
  <Memorama
    v-else-if="mostrarMemorama"
    @volver="mostrarMemorama = false"
  />

  <CompletarOraciones
    v-else-if="mostrarCompletar"
    @volver="mostrarCompletar = false"
  />

  <PalabrasMagicas
    v-else-if="mostrarPalabras"
    @volver="mostrarPalabras = false"
  />

  <OrdenarFrases
    v-else-if="mostrarOrdenar"
    @volver="mostrarOrdenar = false"
  />

  <RelacionColumnas
    v-else-if="mostrarRelacion"
    @volver="mostrarRelacion = false"
  />
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.dashboard {
  min-height: 100vh;
  display: flex;
  color: white;
  font-family: Arial, sans-serif;
  position: relative;
  overflow-x: hidden;
  background: #020617;
}

/* Fondo */
.bg-main {
  position: fixed;
  inset: 0;
  z-index: -3;
  background: #020617;
}

.bg-glow {
  position: fixed;
  border-radius: 999px;
  filter: blur(100px);
  opacity: 0.25;
  z-index: -2;
}

.glow-1 {
  width: 400px;
  height: 400px;
  background: #3b82f6;
  top: -100px;
  left: -100px;
}

.glow-2 {
  width: 450px;
  height: 450px;
  background: #8b5cf6;
  right: -100px;
  top: 200px;
}

/* Sidebar */
.sidebar {
  width: 280px;
  min-height: 100vh;
  padding: 30px;
  background: rgba(255,255,255,0.04);
  backdrop-filter: blur(16px);
  border-right: 1px solid rgba(255,255,255,0.06);
}

.brand {
  display: flex;
  gap: 14px;
  align-items: center;
  margin-bottom: 50px;
}

.brand-icon {
  font-size: 30px;
}

.brand h2 {
  margin: 0;
}

.brand p {
  margin: 0;
  opacity: 0.7;
  font-size: 14px;
}

.menu {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.menu a {
  text-decoration: none;
  color: white;
  padding: 14px;
  border-radius: 14px;
  transition: 0.3s;
}

.menu a:hover {
  background: rgba(255,255,255,0.08);
}

.user-card {
  margin-top: 60px;
  padding: 20px;
  border-radius: 20px;
  background: rgba(255,255,255,0.06);
}

/* Main */
.main-content {
  flex: 1;
  padding: 40px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 40px;
}

.welcome {
  opacity: 0.7;
  margin-bottom: 8px;
}

.topbar h1 {
  margin: 0;
  font-size: 42px;
}

.top-stats {
  display: flex;
  gap: 16px;
}

.mini-card {
  padding: 18px 24px;
  border-radius: 18px;
  background: rgba(255,255,255,0.06);
  text-align: center;
}

.hero-card {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 30px;
  margin-bottom: 50px;
  padding: 35px;
  border-radius: 28px;
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(18px);
}

.badge {
  display: inline-block;
  padding: 10px 16px;
  border-radius: 999px;
  background: rgba(59,130,246,0.18);
  margin-bottom: 20px;
}

.hero-left h2 {
  font-size: 42px;
  margin-bottom: 20px;
}

.hero-left p {
  line-height: 1.7;
  opacity: 0.9;
  margin-bottom: 25px;
}

.hero-btn {
  padding: 16px 28px;
  border: none;
  border-radius: 16px;
  background: #2563eb;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

.progress-box {
  padding: 30px;
  border-radius: 24px;
  background: rgba(255,255,255,0.05);
}

.progress-bar {
  width: 100%;
  height: 14px;
  border-radius: 999px;
  background: rgba(255,255,255,0.08);
  margin: 20px 0;
  overflow: hidden;
}

.progress-fill {
  width: 78%;
  height: 100%;
  background: #3b82f6;
  border-radius: 999px;
}

/* Games */
.section-title {
  margin-bottom: 25px;
}

.section-title p {
  opacity: 0.7;
}

.games-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 22px;
}

.game-card {
  padding: 28px;
  border-radius: 24px;
  background: rgba(255,255,255,0.05);
  transition: 0.3s;
  border: 1px solid rgba(255,255,255,0.05);
}

.game-card:hover {
  transform: translateY(-6px);
}

.featured {
  border: 1px solid rgba(59,130,246,0.4);
}

.game-icon {
  font-size: 42px;
  margin-bottom: 15px;
}

.game-card p {
  min-height: 60px;
  opacity: 0.9;
}

.game-card button {
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 14px;
  background: #2563eb;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

@media (max-width: 1000px) {
  .dashboard {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
    min-height: auto;
  }

  .hero-card {
    grid-template-columns: 1fr;
  }

  .topbar {
    flex-direction: column;
    align-items: flex-start;
    gap: 20px;
  }

  .hero-left h2 {
    font-size: 30px;
  }

  .topbar h1 {
    font-size: 32px;
  }
}
</style>