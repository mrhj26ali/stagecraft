<script setup lang="ts">
/**
 * The Phase 1 baseline as a path through space: three stops joined by a curve
 * that draws itself when `active` turns true. The order is real (each step
 * feeds the next), so the stops are numbered.
 */
withDefaults(defineProps<{ active?: boolean }>(), { active: true })

interface Step { title: string; text: string; color: string }
const steps: Step[] = [
  { title: 'Find the abstract', text: 'TF-IDF over words and word pairs, claim against all 5,183 abstracts.', color: '#0F4C81' },
  { title: 'Find the sentence', text: 'Score every sentence of the best abstract the same way and keep the top 3.', color: '#0D9488' },
  { title: 'Choose the label', text: 'Logistic regression on 11 clues: similarity, negation, up and down words.', color: '#D97706' },
]
</script>

<template>
  <div class="flow" :class="{ on: active }">
    <svg class="path" viewBox="0 0 200 310" preserveAspectRatio="none" aria-hidden="true">
      <path d="M 18 38 C 18 92, 70 70, 70 118 L 70 156 C 70 205, 122 190, 122 234" pathLength="1" />
    </svg>
    <ol>
      <li v-for="(s, i) in steps" :key="s.title" :style="{ '--i': i, '--c': s.color }">
        <span class="dot">{{ i + 1 }}</span>
        <div class="copy">
          <h3>{{ s.title }}</h3>
          <p>{{ s.text }}</p>
        </div>
      </li>
    </ol>
  </div>
</template>

<style scoped>
.flow {
  position: relative;
  width: 100%;
  height: 100%;
}
.path {
  position: absolute;
  left: 0;
  top: 0;
  width: 200px;
  height: 310px;
  overflow: visible;
}
.path path {
  fill: none;
  stroke: #9fb6d0;
  stroke-width: 2.5;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  stroke-linecap: round;
  transition: stroke-dashoffset 1.6s cubic-bezier(0.65, 0, 0.35, 1) 0.3s;
}
.flow.on .path path {
  stroke-dashoffset: 0;
}
ol {
  list-style: none;
  margin: 0;
  padding: 0;
  position: relative;
  height: 100%;
}
li {
  position: absolute;
  display: flex;
  gap: 18px;
  align-items: flex-start;
  opacity: 0;
  transform: translateX(-14px);
  transition: opacity 0.7s ease, transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
  transition-delay: calc(0.35s + var(--i) * 0.55s);
}
.flow.on li {
  opacity: 1;
  transform: none;
}
li:nth-child(1) { left: 0; top: 0; }
li:nth-child(2) { left: 52px; top: 118px; }
li:nth-child(3) { left: 104px; top: 236px; }
.dot {
  flex: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: var(--c);
  color: #fff;
  font-weight: 700;
  font-size: 17px;
  display: grid;
  place-items: center;
  box-shadow: 0 6px 14px -4px color-mix(in srgb, var(--c) 60%, transparent);
}
h3 {
  margin: 4px 0 4px;
  font-size: 23px;
  font-weight: 650;
  letter-spacing: -0.01em;
  color: #12263f;
}
p {
  margin: 0;
  max-width: 400px;
  font-size: 16.5px;
  line-height: 1.45;
  color: #4b5d75;
}
@media (prefers-reduced-motion: reduce) {
  .path path, li { transition-duration: 0.01s; transition-delay: 0s; }
}
</style>
