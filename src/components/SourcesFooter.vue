<script setup>
import data from '../data/hbsc-data.json'
</script>

<template>
  <footer>
    <div class="wrap">
      <h2>Извори на податоци</h2>
      <p class="meta">{{ data.meta.study }} · {{ data.meta.coverage }}</p>
      <ul>
        <li v-for="s in data.sources" :key="s.url">
          <a :href="s.url" target="_blank" rel="noopener">{{ s.label }}</a>
        </li>
      </ul>
      <p class="disclaimer">
        „Балансирај“ е студентски едукативен проект инспириран од HBSC студијата.
        Квизот е самопроценка со информативна цел и не претставува дијагностички или
        медицински инструмент.
      </p>
    </div>
  </footer>
</template>

<style scoped>
footer {
  background: var(--night-deep);
  color: var(--moon-soft);
  padding: 3rem 1.5rem;
  font-size: 0.85rem;
}

h2 { font-size: 1rem; color: var(--moon-text); margin-bottom: 0.4rem; }

.meta { margin-bottom: 1.2rem; }

ul { list-style: none; display: flex; flex-direction: column; gap: 0.4rem; margin-bottom: 1.4rem; }

a { color: var(--violet-soft); text-decoration: none; }
a:hover { color: var(--sun); text-decoration: underline; }

.disclaimer { max-width: 46rem; opacity: 0.75; }
</style>
