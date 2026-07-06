<script setup>
import { ref, computed } from 'vue'

/*
  Квизот е инспириран од вистинските HBSC прашалници (проблематична употреба на
  социјални мрежи, постојан онлајн контакт, сон, физичка активност), но е
  едукативна самопроценка — не е дијагностички инструмент.
*/

const questions = [
  {
    q: 'Колку често чувствуваш потреба да го провериш телефонот штом ќе се разбудиш?',
    options: [
      { t: 'Ретко или никогаш', score: 0 },
      { t: 'Понекогаш', score: 1 },
      { t: 'Скоро секое утро, пред сè друго', score: 2 }
    ]
  },
  {
    q: 'Дали ти се случило да се обидеш да поминуваш помалку време на социјални мрежи, но да не успееш?',
    options: [
      { t: 'Не, немам таква потреба', score: 0 },
      { t: 'Да, еднаш-двапати', score: 1 },
      { t: 'Да, повеќе пати', score: 2 }
    ]
  },
  {
    q: 'Колку често останувaш буден/на подоцна од планираното поради телефонот?',
    options: [
      { t: 'Речиси никогаш', score: 0 },
      { t: 'Неколку пати неделно', score: 1 },
      { t: 'Скоро секоја вечер', score: 2 }
    ]
  },
  {
    q: 'Дали чувствуваш немир или нервоза кога не можеш да ги провериш пораките?',
    options: [
      { t: 'Не', score: 0 },
      { t: 'Малку, но поминува', score: 1 },
      { t: 'Да, често', score: 2 }
    ]
  },
  {
    q: 'Колку време дневно (надвор од училиште) поминуваш активно — спорт, прошетка, движење?',
    options: [
      { t: 'Повеќе од еден час', score: 0 },
      { t: 'Околу половина час', score: 1 },
      { t: 'Речиси воопшто', score: 2 }
    ]
  },
  {
    q: 'Дали си видел/а или доживеал/а навреди, озборувања или исклучување во онлајн групи?',
    options: [
      { t: 'Не', score: 0 },
      { t: 'Сум видел/а кај други', score: 1 },
      { t: 'Ми се случило мене', score: 2 }
    ]
  },
  {
    q: 'Кога ти е тешко, дали имаш со кого да разговараш во живо (семејство, пријател, наставник)?',
    options: [
      { t: 'Да, секогаш', score: 0 },
      { t: 'Понекогаш', score: 1 },
      { t: 'Чувствувам дека немам', score: 2 }
    ]
  },
  {
    q: 'Колку често се дружиш со пријатели во живо, надвор од училиште?',
    options: [
      { t: 'Неколку пати неделно', score: 0 },
      { t: 'Околу еднаш неделно', score: 1 },
      { t: 'Поретко од тоа', score: 2 }
    ]
  }
]

const answers = ref(Array(questions.length).fill(null))
const current = ref(0)
const finished = ref(false)

const maxScore = questions.length * 2
const score = computed(() => answers.value.reduce((s, a) => s + (a ?? 0), 0))

const result = computed(() => {
  const p = score.value / maxScore
  if (p <= 0.3) return {
    title: 'Стабилен баланс 🌤️',
    color: 'var(--teal)',
    text: 'Твоите навики се поблиску до „заштитната зона“ што HBSC ја поврзува со подобра благосостојба: доволно движење, контакт во живо и контрола врз екраните. Задржи го тоа — и биди поддршка за другите околу тебе.'
  }
  if (p <= 0.6) return {
    title: 'Нишање на вагата ⚖️',
    color: 'var(--sun)',
    text: 'Дел од твоите одговори се совпаѓаат со трендовите што HBSC ги бележи кај сè повеќе млади — доцнење со сон поради екрани, помалку движење или онлајн притисок. Тоа не е аларм, но е момент да вратиш неколку навики во рамнотежа. Погледни ги советите подолу.'
  }
  return {
    title: 'Вагата е накривена 🌙',
    color: 'var(--coral)',
    text: 'Повеќе твои одговори личат на обрасците што HBSC ги поврзува со проблематична употреба на екрани и понизок степен на благосостојба — како кај 11% од младите во Европа. Тоа не значи дека нешто „не е во ред со тебе“ — значи дека вреди да разговараш со некого и свесно да вратиш офлајн време. Ресурсите подолу се добро место за почеток.'
  }
})

function answer(score) {
  answers.value[current.value] = score
  if (current.value < questions.length - 1) current.value++
  else finished.value = true
}

function restart() {
  answers.value = Array(questions.length).fill(null)
  current.value = 0
  finished.value = false
}
</script>

<template>
  <section id="kviz" class="day-section">
    <div class="wrap quiz-wrap">
      <span class="eyebrow">Самопроценка</span>
      <h2>Каде е твојата вага?</h2>
      <p class="lead">
        Осум кратки прашања инспирирани од вистинскиот HBSC прашалник. Одговори искрено —
        резултатот го гледаш само ти. Ова е едукативна самопроценка, не дијагноза.
      </p>

      <div class="card quiz-card">
        <template v-if="!finished">
          <div class="progress">
            <div class="progress-bar" :style="{ width: ((current) / questions.length * 100) + '%' }"></div>
          </div>
          <p class="q-count">Прашање {{ current + 1 }} од {{ questions.length }}</p>
          <h3>{{ questions[current].q }}</h3>
          <div class="options">
            <button
              v-for="(o, i) in questions[current].options"
              :key="i"
              class="option"
              @click="answer(o.score)"
            >{{ o.t }}</button>
          </div>
        </template>

        <template v-else>
          <h3 class="result-title" :style="{ color: result.color }">{{ result.title }}</h3>
          <div class="score-scale">
            <div class="score-fill" :style="{ width: (score / maxScore * 100) + '%', background: result.color }"></div>
          </div>
          <p class="score-caption">{{ score }} / {{ maxScore }} поени · повисок резултат = понакривена вага</p>
          <p class="result-text">{{ result.text }}</p>
          <div class="result-compare">
            <p><strong>За споредба, HBSC 2021/22:</strong> 11% од младите покажуваат проблематична употреба на социјални мрежи, 36% се во постојан онлајн контакт, а во Македонија 1 од 6 ученици доживеал сајбер-булинг.</p>
          </div>
          <button class="btn btn-violet" @click="restart">Реши повторно</button>
        </template>
      </div>
    </div>
  </section>
</template>

<style scoped>
h2 { font-size: clamp(1.5rem, 3.6vw, 2.2rem); margin-bottom: 1rem; }

.quiz-card { max-width: 620px; margin-top: 2.2rem; }

.progress {
  height: 8px;
  background: rgba(36, 31, 61, 0.08);
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 1.1rem;
}
.progress-bar { height: 100%; background: var(--violet); border-radius: 999px; transition: width 0.3s ease; }

.q-count { font-size: 0.8rem; color: var(--ink-soft); margin-bottom: 0.5rem; }

.quiz-card h3 { font-family: var(--font-body); font-weight: 700; font-size: 1.15rem; margin-bottom: 1.2rem; }

.options { display: flex; flex-direction: column; gap: 0.7rem; }

.option {
  text-align: left;
  padding: 0.9rem 1.1rem;
  border-radius: 14px;
  background: var(--day);
  border: 1.5px solid rgba(36, 31, 61, 0.12);
  font-size: 0.98rem;
  transition: border-color 0.15s ease, transform 0.15s ease;
}
.option:hover { border-color: var(--violet); transform: translateX(4px); }

.result-title { font-family: var(--font-display) !important; font-size: 1.5rem !important; }

.score-scale {
  height: 12px;
  border-radius: 999px;
  background: rgba(36, 31, 61, 0.08);
  overflow: hidden;
  margin: 1.1rem 0 0.4rem;
}
.score-fill { height: 100%; border-radius: 999px; transition: width 0.6s ease; }

.score-caption { font-size: 0.8rem; color: var(--ink-soft); margin-bottom: 1rem; }

.result-text { margin-bottom: 1.2rem; }

.result-compare {
  background: rgba(123, 108, 246, 0.08);
  border-left: 3px solid var(--violet);
  border-radius: 0 12px 12px 0;
  padding: 0.9rem 1.1rem;
  font-size: 0.9rem;
  margin-bottom: 1.4rem;
}
</style>
