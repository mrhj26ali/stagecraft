<script setup lang="ts">
/**
 * Where Phase 1 loses claims. The 74 wrong labels on claims with evidence are
 * split by the first stage that went wrong; below, how often the classifier
 * answers a NO INFO claim anyway. Reveals left to right when `active` is true.
 */
withDefaults(defineProps<{ active?: boolean }>(), { active: true })

interface Cause { n: number; pct: number; name: string; text: string; color: string }
const causes: Cause[] = [
  { n: 39, pct: 53, name: 'Retrieval', text: 'The right abstract was never ranked first', color: '#D97706' },
  { n: 27, pct: 36, name: 'Interpretation', text: 'Right sentence found, label still wrong', color: '#0F4C81' },
  { n: 8, pct: 11, name: 'Sentence choice', text: 'A different sentence was picked', color: '#0D9488' },
]
const TOTAL = 74
</script>

<template>
  <div class="errors" :class="{ on: active }">
    <p class="cap">Wrong labels on the 188 claims with evidence: <strong>{{ TOTAL }}</strong></p>
    <div class="band" aria-hidden="true">
      <span
        v-for="c in causes"
        :key="c.name"
        class="seg"
        :style="{ flexGrow: c.n, background: c.color }"
      />
    </div>
    <ul>
      <li v-for="(c, i) in causes" :key="c.name" :style="{ '--i': i, '--c': c.color }">
        <span class="chip" aria-hidden="true" />
        <span class="num">{{ c.n }}<small>{{ c.pct }}%</small></span>
        <span class="what"><b>{{ c.name }}</b>{{ c.text }}</span>
      </li>
    </ul>
    <div class="noinfo">
      <p class="cap"><strong>60 of 112</strong> No info claims still received a verdict</p>
      <div class="meter" aria-hidden="true"><span class="meter-fill" /></div>
    </div>
  </div>
</template>

<style scoped>
.errors {
  width: 100%;
}
.cap {
  margin: 0 0 12px;
  font-size: 17px;
  color: #4b5d75;
}
.cap strong {
  color: #12263f;
  font-weight: 700;
}
.band {
  display: flex;
  gap: 4px;
  height: 30px;
  clip-path: inset(0 100% 0 0 round 4px);
  transition: clip-path 1.5s cubic-bezier(0.65, 0, 0.35, 1) 0.25s;
}
.on .band {
  clip-path: inset(0 0 0 0 round 4px);
}
.seg {
  flex-basis: 0;
  border-radius: 4px;
}
ul {
  list-style: none;
  margin: 22px 0 28px;
  padding: 0;
  display: grid;
  gap: 14px;
}
li {
  display: grid;
  grid-template-columns: 14px 98px 1fr;
  align-items: baseline;
  gap: 14px;
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 0.6s ease, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
  transition-delay: calc(1s + var(--i) * 0.25s);
}
.on li {
  opacity: 1;
  transform: none;
}
.chip {
  width: 14px;
  height: 14px;
  border-radius: 4px;
  background: var(--c);
  align-self: center;
}
.num {
  font-family: 'Newsreader', Georgia, serif;
  font-size: 38px;
  line-height: 1;
  font-weight: 500;
  color: #12263f;
  font-variant-numeric: tabular-nums;
}
.num small {
  margin-left: 8px;
  font-family: 'Hanken Grotesk', system-ui, sans-serif;
  font-size: 15px;
  font-weight: 600;
  color: #5b6b80;
}
.what {
  font-size: 17px;
  line-height: 1.35;
  color: #4b5d75;
}
.what b {
  display: block;
  font-size: 19px;
  font-weight: 650;
  color: #12263f;
}
.noinfo .cap {
  margin-bottom: 10px;
}
.meter {
  height: 12px;
  border-radius: 6px;
  background: #dde4ee;
  overflow: hidden;
}
.meter-fill {
  display: block;
  height: 100%;
  width: 53.6%;
  border-radius: 6px;
  background: #D97706;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 1.2s cubic-bezier(0.65, 0, 0.35, 1) 1.6s;
}
.on .meter-fill {
  transform: scaleX(1);
}
@media (prefers-reduced-motion: reduce) {
  .band, li, .meter-fill { transition-duration: 0.01s; transition-delay: 0s; }
}
</style>
