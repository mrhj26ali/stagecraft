<script setup lang="ts">
import { computed } from 'vue'

/**
 * Forest plot: each row is an effect with its 95% interval. Colour carries the
 * verdict rule (keep / no effect / worse). Rows reveal top to bottom when
 * `active` turns true and reset when it turns false.
 */
interface Row {
  label: string
  est?: number
  lo?: number
  hi?: number
  verdict?: string
  text?: string
  header?: boolean
}

const props = withDefaults(defineProps<{
  rows: Row[]
  min: number
  max: number
  ticks: number[]
  active?: boolean
  labelW?: number
  plotW?: number
  numW?: number
  rowH?: number
}>(), { active: true, labelW: 230, plotW: 300, numW: 230, rowH: 32 })

const COLORS: Record<string, string> = { keep: '#0D9488', none: '#64748b', worse: '#D97706' }
const WORDS: Record<string, string> = { keep: 'keep', none: 'no effect', worse: 'worse' }

const W = computed(() => props.labelW + props.plotW + props.numW)
const H = computed(() => props.rows.length * props.rowH + 30)
const axisY = computed(() => props.rows.length * props.rowH)

const x = (v: number): number => props.labelW + ((v - props.min) / (props.max - props.min)) * props.plotW
const y = (i: number): number => i * props.rowH + props.rowH / 2
const color = (v?: string): string => (v && COLORS[v]) || '#64748b'
const word = (v?: string): string => (v && WORDS[v]) || ''
const tick = (n: number): string => (n === 0 ? '0' : `${n < 0 ? '−' : '+'}${Math.abs(n).toFixed(2)}`)
const fmt = (r: Row): string => {
  if (r.text) return r.text
  const f = (n: number): string => `${n < 0 ? '−' : '+'}${Math.abs(n).toFixed(3)}`
  return `${f(r.est ?? 0)} [${f(r.lo ?? 0)}, ${f(r.hi ?? 0)}]`
}
</script>

<template>
  <svg
    class="forest"
    :class="{ on: active }"
    :viewBox="`0 0 ${W} ${H}`"
    :width="W"
    :height="H"
    role="img"
    aria-label="Effect sizes with 95% confidence intervals"
  >
    <g class="axis">
      <line :x1="x(0)" y1="0" :x2="x(0)" :y2="axisY" class="zero" />
      <line :x1="labelW" :y1="axisY + 4" :x2="labelW + plotW" :y2="axisY + 4" class="base" />
      <g v-for="t in ticks" :key="t">
        <line :x1="x(t)" :y1="axisY + 4" :x2="x(t)" :y2="axisY + 9" class="base" />
        <text :x="x(t)" :y="axisY + 24" text-anchor="middle" class="tick">{{ tick(t) }}</text>
      </g>
    </g>
    <g v-for="(r, i) in rows" :key="r.label + i" class="row" :style="{ '--i': i }">
      <text v-if="r.header" :x="0" :y="y(i) + 5" class="head">{{ r.label }}</text>
      <template v-else>
        <text :x="0" :y="y(i) + 5" class="lab">{{ r.label }}</text>
        <rect
          class="whisk"
          :x="x(r.lo ?? 0)"
          :y="y(i) - 1.5"
          :width="Math.max(2, x(r.hi ?? 0) - x(r.lo ?? 0))"
          height="3"
          rx="1.5"
          :fill="color(r.verdict)"
          opacity="0.55"
        />
        <circle class="dot" :cx="x(r.est ?? 0)" :cy="y(i)" r="6" fill="#F4F6F9" :stroke="color(r.verdict)" stroke-width="2.6" />
        <text :x="labelW + plotW + 16" :y="y(i) + 5" class="num">{{ fmt(r) }}</text>
        <text :x="W" :y="y(i) + 5" text-anchor="end" class="verdict" :fill="color(r.verdict)">{{ word(r.verdict) }}</text>
      </template>
    </g>
  </svg>
</template>

<style scoped>
.forest {
  display: block;
  overflow: visible;
  font-family: 'Hanken Grotesk', system-ui, sans-serif;
}
.zero {
  stroke: #12263f;
  stroke-width: 1.4;
  stroke-dasharray: 3 3;
}
.base {
  stroke: #c9d3e0;
  stroke-width: 1;
}
.tick {
  fill: #5b6b80;
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}
.head {
  fill: #4b5d75;
  font-size: 14px;
  font-weight: 650;
}
.lab {
  fill: #12263f;
  font-size: 15px;
  font-weight: 500;
}
.num {
  fill: #33465f;
  font-size: 14px;
  font-variant-numeric: tabular-nums;
}
.verdict {
  font-size: 13px;
  font-weight: 700;
}
.row {
  opacity: 0;
  transform: translateX(-8px);
  transition: opacity 0.5s ease, transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
}
.on .row {
  opacity: 1;
  transform: none;
  transition-delay: calc(0.3s + var(--i) * 0.11s);
}
.whisk,
.dot {
  transform-box: fill-box;
  transform-origin: center;
  transform: scale(0);
  transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
}
.on .whisk,
.on .dot {
  transform: none;
  transition-delay: calc(0.5s + var(--i) * 0.11s);
}
@media (prefers-reduced-motion: reduce) {
  .row, .whisk, .dot { transition-duration: 0.01s; transition-delay: 0s !important; }
}
</style>
