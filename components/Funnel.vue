<script setup lang="ts">
/**
 * Evidence funnel on the 188 dev claims with evidence: how many survive each
 * stage, per ladder rung. Cells reveal row by row when `active` is true.
 */
withDefaults(defineProps<{ active?: boolean }>(), { active: true })

interface Rung { id: string; name: string; v: number[]; note: string; color: string }
const COLS = ['Claims with evidence', 'Abstract found', 'Evidence found', 'Label right']
const TOTAL = 188
const rungs: Rung[] = [
  { id: 'S0', name: 'Frozen lexical', v: [188, 119, 99, 79], note: 'baseline', color: '#0F4C81' },
  { id: 'S1', name: '+ semantic abstracts', v: [188, 125, 104, 81], note: 'retrieval +6, sentence +5, label +2', color: '#0D9488' },
  { id: 'S2', name: '+ semantic sentences', v: [188, 125, 104, 72], note: 'same evidence found, 9 labels lost', color: '#D97706' },
  { id: 'S4', name: '+ two-stage gate', v: [188, 125, 104, 58], note: 'the funnel punishes abstention', color: '#64748b' },
]
</script>

<template>
  <div class="funnel" :class="{ on: active }">
    <div class="head">
      <span />
      <span v-for="c in COLS" :key="c">{{ c }}</span>
    </div>
    <div v-for="(r, ri) in rungs" :key="r.id" class="rung" :style="{ '--r': ri, '--c': r.color }">
      <div class="name">
        <b><i>{{ r.id }}</i>{{ r.name }}</b>
        <small>{{ r.note }}</small>
      </div>
      <div v-for="(n, ci) in r.v" :key="ci" class="cell" :class="{ last: ci === 3 }">
        <span class="n">{{ n }}</span>
        <span class="bar"><span class="fill" :style="{ width: (n / TOTAL) * 100 + '%' }" /></span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.funnel {
  width: 100%;
  display: grid;
  gap: 10px;
}
.head,
.rung {
  display: grid;
  grid-template-columns: 190px repeat(4, 1fr);
  gap: 14px;
  align-items: center;
}
.head span {
  font-size: 13px;
  font-weight: 600;
  color: #5b6b80;
}
.rung {
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 0.6s ease, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
  transition-delay: calc(0.3s + var(--r) * 0.3s);
}
.on .rung {
  opacity: 1;
  transform: none;
}
.name b {
  display: block;
  font-size: 15px;
  font-weight: 650;
  color: #12263f;
}
.name i {
  display: inline-block;
  min-width: 28px;
  margin-right: 6px;
  font-style: normal;
  font-weight: 800;
  color: var(--c);
}
.name small {
  display: block;
  margin-left: 34px;
  font-size: 12.5px;
  line-height: 1.3;
  color: #5b6b80;
}
.n {
  font-family: 'Newsreader', Georgia, serif;
  font-size: 26px;
  line-height: 1;
  color: #12263f;
  font-variant-numeric: tabular-nums;
}
.last .n {
  color: var(--c);
  font-weight: 600;
}
.bar {
  display: block;
  margin-top: 4px;
  height: 7px;
  border-radius: 4px;
  background: #dde4ee;
  overflow: hidden;
}
.fill {
  display: block;
  height: 100%;
  background: #9fb6d0;
  border-radius: 4px;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 1s cubic-bezier(0.65, 0, 0.35, 1);
  transition-delay: calc(0.5s + var(--r) * 0.3s);
}
.last .fill {
  background: var(--c);
}
.on .fill {
  transform: scaleX(1);
}
@media (prefers-reduced-motion: reduce) {
  .rung, .fill { transition-duration: 0.01s; transition-delay: 0s; }
}
</style>
