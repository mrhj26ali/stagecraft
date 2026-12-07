<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import {
  Chart,
  BarController,
  BarElement,
  CategoryScale,
  LinearScale,
  type Plugin,
} from 'chart.js'

Chart.register(BarController, BarElement, CategoryScale, LinearScale)

/**
 * Train: change in MRR against the lexical anchor, per signal, for abstracts
 * and for sentences. Bars grow from zero whenever `active` turns true.
 */
const props = withDefaults(defineProps<{ active?: boolean }>(), { active: true })

const CATS = ['fastText', 'word2vec', 'LSA', 'GloVe', 'WordNet']
const ABSTRACT = [-0.206, -0.175, -0.115, -0.464, 0.0]
const ABSTRACT_V = ['worse', 'worse', 'worse', 'worse', 'no effect']
const SENTENCE = [0.054, 0.044, 0.009, -0.018, -0.003]
const SENTENCE_V = ['keep', 'keep', 'no effect', 'no effect', 'no effect']
const VALUES = [ABSTRACT, SENTENCE]
const VERDICTS = [ABSTRACT_V, SENTENCE_V]
const COLORS = ['#0F4C81', '#0D9488']
const VERDICT_COLOR: Record<string, string> = { keep: '#0D9488', worse: '#D97706', 'no effect': '#64748b' }
const FONT = '"Hanken Grotesk", system-ui, sans-serif'

const canvas = ref<HTMLCanvasElement | null>(null)
const wrap = ref<HTMLDivElement | null>(null)
type BarChart = Chart<'bar', number[], string>
let chart: BarChart | null = null
let resizeObserver: ResizeObserver | null = null
let timers: number[] = []
let revealed = false

const fmt = (v: number): string => (v === 0 ? '0.000' : `${v < 0 ? '−' : '+'}${Math.abs(v).toFixed(3)}`)

// Direct labels: signed value, then the verdict word, at the end of each bar.
const directLabels: Plugin<'bar', Record<string, never>> = {
  id: 'directLabels',
  afterDatasetsDraw(c) {
    if (!revealed) return
    const ctx = c.ctx
    ctx.save()
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    c.data.datasets.forEach((_, di) => {
      c.getDatasetMeta(di).data.forEach((bar, i) => {
        const v = VALUES[di][i]
        const verdict = VERDICTS[di][i]
        const up = v >= 0
        ctx.fillStyle = '#12263f'
        ctx.font = `700 14px ${FONT}`
        ctx.fillText(fmt(v), bar.x, up ? bar.y - 24 : bar.y + 14)
        ctx.fillStyle = VERDICT_COLOR[verdict]
        ctx.font = `600 12px ${FONT}`
        ctx.fillText(verdict, bar.x, up ? bar.y - 9 : bar.y + 29)
      })
    })
    ctx.restore()
  },
}

function pixelRatio(el: HTMLElement): number {
  const scale = el.getBoundingClientRect().width / Math.max(1, el.clientWidth) || 1
  return Math.min(3, (window.devicePixelRatio || 1) * scale)
}

function build(): void {
  const el = canvas.value
  const box = wrap.value
  if (!el || !box) return
  chart = new Chart<'bar', number[], string>(el, {
    type: 'bar',
    data: {
      labels: CATS,
      datasets: [
        { label: 'Abstracts (505 claims)', data: CATS.map(() => 0), backgroundColor: COLORS[0], borderRadius: 4 },
        { label: 'Sentences (564 pairs)', data: CATS.map(() => 0), backgroundColor: COLORS[1], borderRadius: 4 },
      ],
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      devicePixelRatio: pixelRatio(box),
      animation: { duration: 1100, easing: 'easeOutCubic' },
      layout: { padding: { top: 8, right: 8, bottom: 2, left: 4 } },
      events: [],
      datasets: { bar: { categoryPercentage: 0.72, barPercentage: 0.92 } },
      scales: {
        y: {
          min: -0.6,
          max: 0.15,
          ticks: {
            stepSize: 0.15,
            color: '#5b6b80',
            font: { family: FONT, size: 12 },
            callback: (v) => (Number(v) === 0 ? '0' : Number(v).toFixed(2)),
          },
          grid: { color: (ctx) => (ctx.tick.value === 0 ? '#12263f' : '#e1e7f0') },
          border: { display: false },
        },
        x: {
          ticks: { color: '#33465f', font: { family: FONT, size: 15, weight: 500 }, padding: 8 },
          grid: { display: false },
          border: { display: false },
        },
      },
      plugins: {},
    },
    plugins: [directLabels],
  })
}

function clear(): void {
  timers.forEach((t) => window.clearTimeout(t))
  timers = []
}

function reveal(): void {
  clear()
  if (!chart) return
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const run = (): void => {
    if (!chart) return
    revealed = true
    chart.data.datasets.forEach((ds, i) => { ds.data = [...VALUES[i]] })
    chart.update()
  }
  if (reduce) run()
  else timers.push(window.setTimeout(run, 600))
}

function reset(): void {
  clear()
  revealed = false
  if (!chart) return
  chart.data.datasets.forEach((ds) => { ds.data = CATS.map(() => 0) })
  chart.update('none')
}

function onResize(): void {
  const box = wrap.value
  if (!chart || !box) return
  chart.options.devicePixelRatio = pixelRatio(box)
  chart.resize()
}

watch(() => props.active, (a) => {
  if (a) reveal()
  else timers.push(window.setTimeout(reset, 900))
})

onMounted(() => {
  build()
  if (props.active) reveal()
  if (wrap.value) {
    resizeObserver = new ResizeObserver(onResize)
    resizeObserver.observe(wrap.value)
  }
  window.addEventListener('resize', onResize)
})

onBeforeUnmount(() => {
  clear()
  window.removeEventListener('resize', onResize)
  resizeObserver?.disconnect()
  resizeObserver = null
  chart?.destroy()
  chart = null
})
</script>

<template>
  <div class="signal">
    <div class="legend">
      <span><i style="background: #0F4C81" />Abstracts · 505 claims · lexical anchor MRR 0.784</span>
      <span><i style="background: #0D9488" />Sentences · 564 pairs · lexical anchor MRR 0.654</span>
    </div>
    <div ref="wrap" class="box">
      <canvas ref="canvas" role="img" aria-label="Change in MRR against the lexical anchor for each signal, abstracts and sentences" />
    </div>
  </div>
</template>

<style scoped>
.signal {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}
.legend {
  display: flex;
  gap: 28px;
  margin-bottom: 8px;
  font-size: 14px;
  color: #4b5d75;
}
.legend i {
  display: inline-block;
  width: 12px;
  height: 12px;
  margin-right: 8px;
  border-radius: 3px;
  vertical-align: -1px;
}
.box {
  position: relative;
  flex: 1;
  min-height: 0;
}
</style>
