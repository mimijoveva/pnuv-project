<script setup>
import data from '../data/hbsc-data.json'
</script>

<template>
  <section class="day-section">
    <div class="wrap">
      <span class="eyebrow">Проблемот</span>
      <h2>Кога онлајн животот почнува да го поместува вистинскиот</h2>
      <p class="lead">
        HBSC студијата се спроведува на секои четири години во {{ '44' }} земји, а Македонија е дел
        од мрежата уште од 2002 година. Последниот циклус (2021/22) откри три поврзани трендови
        кои директно ја погодуваат нашата генерација млади:
      </p>

      <div class="problems">
        <article class="card">
          <span class="pnum">1</span>
          <h3>Сајбер-булингот расте</h3>
          <p>
            Во Македонија, приближно <strong>1 од 6 ученици</strong> доживеал сајбер-булинг во
            последните месеци, а истражувачите бележат значителен пораст на сите форми на
            врсничко насилство по пандемијата. Онлајн просторот за многу млади престана да
            биде безбеден.
          </p>
        </article>
        <article class="card">
          <span class="pnum">2</span>
          <h3>Екраните ја заменуваат рамнотежата</h3>
          <p>
            Проблематичната употреба на социјални мрежи на европско ниво порасна од
            <strong>7% на 11%</strong> за само четири години, а повеќе од третина од младите се
            во постојан онлајн контакт — што остава сè помалку простор за сон, движење и
            дружење во живо.
          </p>
        </article>
        <article class="card">
          <span class="pnum">3</span>
          <h3>Менталното здравје трпи</h3>
          <p>
            Кај 15-годишниците во Македонија, <strong>53% од девојчињата</strong> и
            <strong>19% од момчињата</strong> пријавуваат депресивно расположение, а само 68%
            од младите во регионот чувствуваат висока семејна поддршка — најнизок резултат
            досега.
          </p>
        </article>
      </div>

      <p class="mk-note">{{ data.meta.mkNote }}</p>
    </div>
  </section>
</template>

<style scoped>
h2 { font-size: clamp(1.5rem, 3.6vw, 2.2rem); margin-bottom: 1rem; max-width: 40rem; }

.problems {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.2rem;
  margin-top: 2.2rem;
}

.pnum {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 2.2rem; height: 2.2rem;
  border-radius: 50%;
  font-family: var(--font-display);
  font-weight: 800;
  background: var(--night);
  color: var(--sun);
  margin-bottom: 0.9rem;
}

.card h3 { font-size: 1.05rem; margin-bottom: 0.6rem; }
.card p { font-size: 0.95rem; color: var(--ink-soft); }
.card strong { color: var(--coral); }

.mk-note {
  margin-top: 2rem;
  font-size: 0.85rem;
  color: var(--ink-soft);
  border-left: 3px solid var(--sun);
  padding-left: 0.9rem;
  max-width: 44rem;
}
</style>
