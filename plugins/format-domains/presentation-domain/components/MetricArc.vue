<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, watch } from 'vue'
import gsap from 'gsap'

/**
 * Scientific 0–100 arc gauge: 270° sweep, outer vernier scale (ticks every 2,
 * numerals every 20), a hairline inner scale that echoes the reading, and the
 * metric name directly beneath. Fills whenever `active` turns true.
 */
const props = withDefaults(defineProps<{
  value: number
  label: string
  detail?: string
  color?: string
  active?: boolean
  delay?: number
}>(), { detail: '', color: '#0F4C81', active: true, delay: 0 })

const CX = 140
const CY = 140
const R = 88
const R_INNER = 74
const START = 135
const SWEEP = 270

const state = reactive({ v: 0 })

const rad = (d: number): number => (d * Math.PI) / 180
function pt(v: number, r: number): [number, number] {
  const a = rad(START + (SWEEP * v) / 100)
  return [CX + r * Math.cos(a), CY + r * Math.sin(a)]
}
function arc(r: number): string {
  const [x0, y0] = pt(0, r)
  const [x1, y1] = pt(100, r)
  return `M ${x0.toFixed(2)} ${y0.toFixed(2)} A ${r} ${r} 0 1 1 ${x1.toFixed(2)} ${y1.toFixed(2)}`
}

const trackD = arc(R)
const innerD = arc(R_INNER)
const LEN = R * rad(SWEEP)
const LEN_INNER = R_INNER * rad(SWEEP)

interface Tick { x1: number; y1: number; x2: number; y2: number; major: boolean }
interface Numeral { x: number; y: number; text: string }

const ticks: Tick[] = []
const numerals: Numeral[] = []
for (let v = 0; v <= 100; v += 2) {
  const major = v % 10 === 0
  const [x1, y1] = pt(v, R + 11)
  const [x2, y2] = pt(v, R + (major ? 22 : 16))
  ticks.push({ x1, y1, x2, y2, major })
  if (v % 20 === 0) {
    const [x, y] = pt(v, R + 37)
    numerals.push({ x, y, text: String(v) })
  }
}

const dashOffset = computed(() => LEN * (1 - state.v / 100))
const dashOffsetInner = computed(() => LEN_INNER * (1 - state.v / 100))
const marker = computed(() => pt(state.v, R))
const shown = computed(() => Math.round(state.v))

type Tween = ReturnType<typeof gsap.to>
let tween: Tween | null = null
let pendingReset: Tween | null = null

const reduce = (): boolean => window.matchMedia('(prefers-reduced-motion: reduce)').matches

function play(): void {
  pendingReset?.kill()
  pendingReset = null
  tween?.kill()
  state.v = 0
  tween = gsap.to(state, {
    v: props.value,
    duration: reduce() ? 0 : 1.7,
    delay: reduce() ? 0 : props.delay,
    ease: 'power3.out',
  })
}

function scheduleReset(): void {
  tween?.kill()
  pendingReset = gsap.delayedCall(0.9, () => {
    state.v = 0
  })
}

watch(() => props.active, (a) => { if (a) play(); else scheduleReset() })
onMounted(() => { if (props.active) play() })
onBeforeUnmount(() => {
  tween?.kill()
  pendingReset?.kill()
  gsap.killTweensOf(state)
})
</script>

<template>
  <figure class="arc" :style="{ '--arc': color }">
    <svg viewBox="0 0 280 244" role="img" :aria-label="`${label}: ${value} out of 100`">
      <g class="scale">
        <line
          v-for="(t, i) in ticks"
          :key="i"
          :x1="t.x1" :y1="t.y1" :x2="t.x2" :y2="t.y2"
          :class="t.major ? 'tick major' : 'tick'"
        />
        <text
          v-for="n in numerals"
          :key="n.text"
          :x="n.x" :y="n.y"
          class="numeral"
          text-anchor="middle"
          dominant-baseline="central"
        >{{ n.text }}</text>
      </g>
      <path :d="innerD" class="hair" />
      <path
        :d="innerD"
        class="hair-fill"
        :stroke-dasharray="LEN_INNER"
        :stroke-dashoffset="dashOffsetInner"
      />
      <path :d="trackD" class="track" />
      <path
        :d="trackD"
        class="fill"
        :stroke-dasharray="LEN"
        :stroke-dashoffset="dashOffset"
      />
      <circle :cx="marker[0]" :cy="marker[1]" r="8" class="knob" />
      <circle :cx="marker[0]" :cy="marker[1]" r="3" class="knob-dot" />
      <text x="140" y="146" class="reading" text-anchor="middle">{{ shown }}</text>
      <text x="140" y="172" class="of" text-anchor="middle">out of 100</text>
    </svg>
    <figcaption>
      <span class="name">{{ label }}</span>
      <span v-if="detail" class="detail">{{ detail }}</span>
    </figcaption>
  </figure>
</template>

<style scoped>
.arc {
  margin: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
}
svg {
  width: 100%;
  height: auto;
  overflow: visible;
}
.tick {
  stroke: #9aa9bc;
  stroke-width: 1;
}
.tick.major {
  stroke: #4b5d75;
  stroke-width: 1.6;
}
.numeral {
  fill: #5b6b80;
  font-size: 11px;
  font-weight: 500;
  font-variant-numeric: tabular-nums;
}
.track {
  fill: none;
  stroke: #dde4ee;
  stroke-width: 10;
  stroke-linecap: round;
}
.fill {
  fill: none;
  stroke: var(--arc);
  stroke-width: 10;
  stroke-linecap: round;
}
.hair {
  fill: none;
  stroke: #c9d3e0;
  stroke-width: 1;
}
.hair-fill {
  fill: none;
  stroke: var(--arc);
  stroke-width: 1.8;
  stroke-linecap: round;
}
.knob {
  fill: #fff;
  stroke: var(--arc);
  stroke-width: 3;
  filter: drop-shadow(0 2px 3px rgba(15, 40, 70, 0.25));
}
.knob-dot {
  fill: var(--arc);
}
.reading {
  font-size: 58px;
  font-weight: 700;
  letter-spacing: -0.03em;
  fill: #12263f;
  font-variant-numeric: tabular-nums;
}
.of {
  font-size: 12px;
  fill: #5b6b80;
}
figcaption {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  margin-top: -6px;
  text-align: center;
}
.name {
  font-size: 22px;
  font-weight: 650;
  color: #12263f;
  letter-spacing: -0.01em;
}
.detail {
  font-size: 15px;
  line-height: 1.35;
  color: #5b6b80;
  max-width: 300px;
  text-wrap: balance;
}
</style>
