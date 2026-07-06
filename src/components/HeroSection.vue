<script setup>
import { ref, onMounted } from 'vue'
import data from '../data/hbsc-data.json'

const stats = data.heroStats
const shown = ref(stats.map(() => 0))

onMounted(() => {
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  stats.forEach((s, i) => {
    if (reduced) { shown.value[i] = s.value; return }
    const dur = 1200
    const t0 = performance.now()
    const tick = (t) => {
      const p = Math.min((t - t0) / dur, 1)
      shown.value[i] = Math.round(s.value * (1 - Math.pow(1 - p, 3)))
      if (p < 1) requestAnimationFrame(tick)
    }
    requestAnimationFrame(tick)
  })
})

function scrollTo(id) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <header class="hero">
    <!-- ноќна половина: онлајн -->
    <div class="sky">
      <span v-for="n in 26" :key="n" class="star" :style="{
        left: (n * 37 % 100) + '%',
        top: (n * 53 % 90) + '%',
        animationDelay: (n * 0.35) + 's'
      }"></span>
      <div class="moon"></div>
      <div class="sun-disc"></div>
    </div>

    <div class="wrap hero-inner">
      <p class="hero-eyebrow">Дигитално решение инспирирано од HBSC студијата 2021/22</p>
      <h1>
        <span class="w-night">Онлајн.</span>
        <span class="w-day">Офлајн.</span>
        <span class="w-balance">Балансирај.</span>
      </h1>
      <p class="hero-lead">
        Меѓународната HBSC студија ги прашува младите на 11, 13 и 15 години како навистина
        живеат — и бројките покажуваат дека рамнотежата помеѓу екранот и реалниот живот
        сè повеќе се губи. Погледни ги податоците за Македонија и Европа, па провери
        каде си ти.
      </p>
      <div class="hero-actions">
        <button class="btn btn-sun" @click="scrollTo('kviz')">Провери го својот баланс</button>
        <button class="btn btn-ghost" @click="scrollTo('podatoci')">Погледни ги податоците</button>
      </div>

      <ul class="stat-row">
        <li v-for="(s, i) in stats" :key="i" class="stat">
          <span class="stat-num">{{ shown[i] }}{{ s.suffix }}</span>
          <span class="stat-label">{{ s.label }}</span>
        </li>
      </ul>
    </div>
  </header>
</template>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  background: linear-gradient(115deg, var(--night-deep) 0%, var(--night) 55%, #4a3c78 78%, #b0685a 92%, var(--sun) 120%);
  color: var(--moon-text);
  padding: 5.5rem 1.5rem 4.5rem;
}

.sky { position: absolute; inset: 0; pointer-events: none; }

.star {
  position: absolute;
  width: 3px; height: 3px;
  border-radius: 50%;
  background: #fff;
  opacity: 0.7;
  animation: twinkle 3.4s ease-in-out infinite;
}
@keyframes twinkle { 0%, 100% { opacity: 0.15; } 50% { opacity: 0.85; } }

.moon {
  position: absolute;
  top: 3rem; left: 6%;
  width: 74px; height: 74px;
  border-radius: 50%;
  background: radial-gradient(circle at 32% 30%, #fdfaff, #c9c0f2);
  box-shadow: 0 0 60px rgba(201, 192, 242, 0.5);
}

.sun-disc {
  position: absolute;
  bottom: -60px; right: -40px;
  width: 240px; height: 240px;
  border-radius: 50%;
  background: radial-gradient(circle at 40% 35%, #ffd98a, var(--sun));
  box-shadow: 0 0 120px rgba(255, 185, 79, 0.55);
  opacity: 0.9;
}

.hero-inner { position: relative; }

.hero-eyebrow {
  font-size: 0.8rem;
  letter-spacing: 0.13em;
  text-transform: uppercase;
  color: var(--violet-soft);
  font-weight: 700;
  margin-bottom: 1.2rem;
}

h1 {
  font-size: clamp(2rem, 6vw, 3.6rem);
  font-weight: 800;
  display: flex;
  flex-wrap: wrap;
  gap: 0.4em;
  margin-bottom: 1.4rem;
}
.w-night { color: var(--violet-soft); }
.w-day { color: var(--sun); }
.w-balance {
  background: linear-gradient(90deg, var(--violet-soft), var(--sun));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.hero-lead { max-width: 44rem; font-size: 1.12rem; color: var(--moon-soft); }

.hero-actions { display: flex; flex-wrap: wrap; gap: 0.9rem; margin: 1.8rem 0 3rem; }

.btn-ghost {
  background: transparent;
  color: var(--moon-text);
  border: 1.5px solid rgba(240, 237, 255, 0.4);
}
.btn-ghost:hover { border-color: var(--sun); color: var(--sun); }

.stat-row {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 1rem;
}

.stat {
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(169, 157, 249, 0.2);
  border-radius: var(--radius);
  padding: 1.1rem 1.2rem;
  backdrop-filter: blur(4px);
}

.stat-num {
  display: block;
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 2rem;
  color: var(--sun);
}

.stat-label { font-size: 0.85rem; color: var(--moon-soft); }
</style>
