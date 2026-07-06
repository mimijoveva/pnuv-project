<script setup>
import data from '../data/hbsc-data.json'

const tips = [
  {
    icon: '🌙',
    title: 'Врати го сонот',
    text: 'Екран-стоп 45 минути пред спиење и телефон надвор од дофат преку ноќ. HBSC покажува дека доцните екрани се меѓу главните причини за „социјалниот џет-лег“ кај младите.'
  },
  {
    icon: '🏃',
    title: 'Замени еден скрол со движење',
    text: 'Не мора теретана — прошетка, кошарка во маало, велосипед. Истражувањата поврзани со HBSC покажуваат дека дури и 1 ден физичка активност неделно ги намалува шансите за депресивни симптоми.'
  },
  {
    icon: '💬',
    title: 'Зборувај — во живо',
    text: 'Само 68% од младите чувствуваат висока семејна поддршка. Ако ти е тешко, не чекај „вистински момент“ — еден искрен разговор со родител, пријател или наставник менува многу.'
  },
  {
    icon: '🛡️',
    title: 'Реагирај на сајбер-булинг',
    text: 'Слика од екран како доказ, блокирај, пријави — на платформата и кај возрасен на доверба. Молкот е сојузник на насилството: 1 од 6 твои врсници го доживеал истото.'
  }
]
</script>

<template>
  <section class="night support">
    <div class="wrap">
      <span class="eyebrow">Што можеш ти</span>
      <h2>Мали навики, голема разлика</h2>
      <p class="lead">
        Податоците не се тука за да исплашат — туку за да покажат каде вреди да се вложи.
        Овие четири навики се директно поврзани со факторите што HBSC ги идентификува како
        заштитни.
      </p>

      <div class="tips">
        <article v-for="t in tips" :key="t.title" class="card tip">
          <span class="tip-icon">{{ t.icon }}</span>
          <h3>{{ t.title }}</h3>
          <p>{{ t.text }}</p>
        </article>
      </div>

      <div class="help card">
        <h3>📞 Поддршка во Македонија — бесплатно и доверливо</h3>
        <ul>
          <li v-for="h in data.helplines" :key="h.name">
            <strong>{{ h.name }}</strong> — {{ h.phone }}
          </li>
        </ul>
        <p class="help-note">
          Ако ти или некој близок се соочува со насилство или тешки чувства, разговорот со
          стручно лице не е слабост — тоа е најпаметниот прв чекор.
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped>
h2 { font-size: clamp(1.5rem, 3.6vw, 2.2rem); margin-bottom: 1rem; }

.tips {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 1.2rem;
  margin-top: 2.2rem;
}

.tip-icon { font-size: 1.8rem; display: block; margin-bottom: 0.7rem; }

.tip h3 { font-size: 1rem; margin-bottom: 0.5rem; color: var(--sun); }
.tip p { font-size: 0.88rem; color: var(--moon-soft); }

.help { margin-top: 1.6rem; border-color: rgba(46, 196, 182, 0.4) !important; }
.help h3 { color: var(--teal); font-family: var(--font-body); font-size: 1.05rem; margin-bottom: 0.9rem; }
.help ul { list-style: none; display: flex; flex-direction: column; gap: 0.5rem; font-size: 0.92rem; color: var(--moon-text); }
.help-note { margin-top: 1rem; font-size: 0.85rem; color: var(--moon-soft); }
</style>
