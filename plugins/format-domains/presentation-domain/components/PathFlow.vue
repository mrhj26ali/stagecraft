<script setup lang="ts">
import { computed } from 'vue'

/**
 * Ordered steps joined by a curve that draws itself when `active` turns true.
 * The order is real (each step feeds the next), so the stops are numbered.
 */
interface Step { title: string; text: string; color: string }

const props = withDefaults(defineProps<{
  steps: Step[]
  dx?: number
  dy?: number
  active?: boolean
}>(), { dx: 44, dy: 96, active: true })

const boxW = computed(() => props.steps.length * props.dx + 40)
const boxH = computed(() => props.steps.length * props.dy + 40)
const pathD = computed(() => {
  const pts = props.steps.map((_, i) => [18 + i * props.dx, 18 + i * props.dy])
  if (pts.length === 0) return ''
  let d = `M ${pts[0][0]} ${pts[0][1]}`
  const k = props.dy * 0.55
  for (let i = 1; i < pts.length; i++) {
    const [x0, y0] = pts[i - 1]
    const [x1, y1] = pts[i]
    d += ` C ${x0} ${y0 + k}, ${x1} ${y1 - k}, ${x1} ${y1}`
  }
  return d
})
</script>

<template>
  <div class="flow" :class="{ on: active }" :style="{ height: boxH + 'px' }">
    <svg class="path" :width="boxW" :height="boxH" :viewBox="`0 0 ${boxW} ${boxH}`" aria-hidden="true">
      <path :d="pathD" pathLength="1" />
    </svg>
    <ol>
      <li
        v-for="(s, i) in steps"
        :key="s.title"
        :style="{ '--i': i, '--c': s.color, left: i * dx + 'px', top: i * dy + 'px' }"
      >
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
}
.path {
  position: absolute;
  left: 0;
  top: 0;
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
  gap: 16px;
  align-items: flex-start;
  opacity: 0;
  transform: translateX(-14px);
  transition: opacity 0.7s ease, transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
  transition-delay: calc(0.35s + var(--i) * 0.5s);
}
.flow.on li {
  opacity: 1;
  transform: none;
}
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
  margin: 4px 0 3px;
  font-size: 21px;
  font-weight: 650;
  letter-spacing: -0.01em;
  color: #12263f;
}
p {
  margin: 0;
  max-width: 400px;
  font-size: 15.5px;
  line-height: 1.4;
  color: #4b5d75;
}
@media (prefers-reduced-motion: reduce) {
  .path path, li { transition-duration: 0.01s; transition-delay: 0s; }
}
</style>
