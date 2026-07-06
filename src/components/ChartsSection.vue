<script setup>
import { Bar, Line, Doughnut } from 'vue-chartjs'
import {
  Chart as ChartJS, Title, Tooltip, Legend,
  BarElement, CategoryScale, LinearScale,
  PointElement, LineElement, ArcElement, Filler
} from 'chart.js'
import data from '../data/hbsc-data.json'

ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale, PointElement, LineElement, ArcElement, Filler)

ChartJS.defaults.font.family = "'Rubik', sans-serif"

const moon = '#b9b3d8'
const grid = 'rgba(185, 179, 216, 0.15)'

const pct = (ctx) => ` ${ctx.parsed.y ?? ctx.parsed}%`

/* 1. Тренд на проблематична употреба на социјални мрежи */
const trendData = {
  labels: data.psmuTrend.labels,
  datasets: [{
    label: 'Проблематична употреба на социјални мрежи (%)',
    data: data.psmuTrend.values,
    borderColor: '#7b6cf6',
    backgroundColor: 'rgba(123, 108, 246, 0.25)',
    fill: true,
    tension: 0.35,
    pointRadius: 7,
    pointBackgroundColor: '#ffb94f'
  }]
}
const trendOpts = {
  responsive: true,
  plugins: { legend: { labels: { color: moon } }, tooltip: { callbacks: { label: pct } } },
  scales: {
    y: { beginAtZero: true, max: 15, ticks: { color: moon, callback: v => v + '%' }, grid: { color: grid } },
    x: { ticks: { color: moon }, grid: { color: grid } }
  }
}

/* 2. Родови разлики */
const genderData = {
  labels: data.psmuGender.labels,
  datasets: [
    { label: 'Девојчиња', data: data.psmuGender.girls, backgroundColor: '#ff6f61', borderRadius: 8 },
    { label: 'Момчиња', data: data.psmuGender.boys, backgroundColor: '#7b6cf6', borderRadius: 8 }
  ]
}
const genderOpts = {
  responsive: true,
  plugins: { legend: { labels: { color: moon } }, tooltip: { callbacks: { label: (c) => ` ${c.dataset.label}: ${c.parsed.y}%` } } },
  scales: {
    y: { beginAtZero: true, max: 20, ticks: { color: moon, callback: v => v + '%' }, grid: { color: grid } },
    x: { ticks: { color: moon, maxRotation: 30, minRotation: 0 }, grid: { display: false } }
  }
}

/* 3. Форми на булинг во МК */
const bullyData = {
  labels: data.bullyingFormsMK.labels,
  datasets: [{
    label: 'Ученици кои го доживеале (%)',
    data: data.bullyingFormsMK.values,
    backgroundColor: ['#ffb94f', '#ff6f61', '#2ec4b6'],
    borderRadius: 8
  }]
}
const bullyOpts = {
  indexAxis: 'y',
  responsive: true,
  plugins: { legend: { display: false }, tooltip: { callbacks: { label: (c) => ` ${c.parsed.x}%` } } },
  scales: {
    x: { beginAtZero: true, max: 30, ticks: { color: moon, callback: v => v + '%' }, grid: { color: grid } },
    y: { ticks: { color: moon }, grid: { display: false } }
  }
}

/* 4. Депресивно расположение МК */
const moodData = {
  labels: data.depressiveMoodMK.labels,
  datasets: [{
    data: data.depressiveMoodMK.values,
    backgroundColor: ['#ff6f61', '#7b6cf6'],
    borderWidth: 0,
    cutout: '62%'
  }]
}
const moodOpts = {
  responsive: true,
  plugins: {
    legend: { position: 'bottom', labels: { color: moon } },
    tooltip: { callbacks: { label: (c) => ` ${c.label}: ${c.parsed}%` } }
  }
}
</script>

<template>
  <section id="podatoci" class="night">
    <div class="wrap">
      <span class="eyebrow">Податоците</span>
      <h2>Што покажуваат бројките</h2>
      <p class="lead">
        Сите визуелизации се базирани на официјални наоди од HBSC циклусот 2021/22 —
        меѓународниот извештај на СЗО и националниот извештај за Македонија. Помини со
        глувчето преку графиците за детали.
      </p>

      <div class="charts-grid">
        <div class="card chart-card">
          <h3>{{ data.psmuTrend.title }}</h3>
          <Line :data="trendData" :options="trendOpts" />
          <p class="chart-note">{{ data.psmuTrend.note }}</p>
        </div>

        <div class="card chart-card">
          <h3>{{ data.psmuGender.title }}</h3>
          <Bar :data="genderData" :options="genderOpts" />
          <p class="chart-note">
            Девојчињата почесто развиваат проблематичен однос кон социјалните мрежи, а
            момчињата кон гејмингот — и почесто сајбер-малтретираат други.
          </p>
        </div>

        <div class="card chart-card">
          <h3>{{ data.bullyingFormsMK.title }}</h3>
          <Bar :data="bullyData" :options="bullyOpts" />
          <p class="chart-note">
            10% од учениците во Македонија се малтретирани најмалку 2–3 пати месечно.
          </p>
        </div>

        <div class="card chart-card">
          <h3>{{ data.depressiveMoodMK.title }}</h3>
          <div class="doughnut-holder">
            <Doughnut :data="moodData" :options="moodOpts" />
          </div>
          <p class="chart-note">
            Разликата девојчиња/момчиња од 34 процентни поени е меѓу најголемите родови
            јазови во студијата.
          </p>
        </div>
      </div>

      <div class="gaming-strip card">
        <div class="g-item">
          <span class="g-num">{{ data.gaming.daily }}%</span>
          <span>играат дигитални игри секој ден</span>
        </div>
        <div class="g-item">
          <span class="g-num">{{ data.gaming.fourPlusHours }}%</span>
          <span>играат по 4+ часа во деновите кога играат</span>
        </div>
        <div class="g-item">
          <span class="g-num">{{ data.gaming.problematicRisk }}%</span>
          <span>се во ризик од проблематичен гејминг</span>
        </div>
        <div class="g-item">
          <span class="g-num">{{ data.familySupport.value }}%</span>
          <span>чувствуваат висока семејна поддршка — пад од 2018</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
h2 { font-size: clamp(1.5rem, 3.6vw, 2.2rem); margin-bottom: 1rem; }

.charts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.4rem;
  margin-top: 2.4rem;
}

.chart-card h3 {
  font-size: 0.95rem;
  font-family: var(--font-body);
  font-weight: 700;
  color: var(--moon-text);
  margin-bottom: 1rem;
}

.doughnut-holder { max-width: 290px; margin: 0 auto; }

.gaming-strip {
  margin-top: 1.4rem;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1.2rem;
}

.g-item { display: flex; flex-direction: column; gap: 0.2rem; font-size: 0.85rem; color: var(--moon-soft); }

.g-num {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.7rem;
  color: var(--teal);
}
</style>
