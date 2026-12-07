<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import {
  Chart,
  CategoryScale,
  LinearScale,
  LineController,
  LineElement,
  PointElement,
  type ChartDataset,
  type Plugin,
} from 'chart.js'

Chart.register(CategoryScale, LinearScale, LineController, LineElement, PointElement)

/**
 * Phase 1, step 1: share of the 188 evidence claims whose correct abstract
 * lands in the top 1 / 3 / 10, after each text-preparation change.
 * The three lines draw in one after another whenever `active` turns true.
 */
const props = withDefaults(defineProps<{ active?: boolean }>(), { active: true })

const LABELS: string[][] = [
  ['Raw'],
  ['+ Tokenizer'],
  ['+ Lowercase'],
  ['+ Stemming'],
  ['+ Bigrams', '(planned recipe)'],
  ['+ Stopword', 'removal'],
]
const SERIES = [
  { name: 'Top-1', color: '#0F4C81', data: [52, 56, 62, 64, 63, 61] },
  { name: 'Top-3', color: '#0D9488', data: [70, 79, 81, 84, 80, 81] },
  { name: 'Top-10', color: '#D97706', data: [86, 88, 91, 93, 91, 90] },
]
const FLOOR = 40 // y-axis minimum

const canvas = ref<HTMLCanvasElement | null>(null)
const wrap = ref<HTMLDivElement | null>(null)
type LineChart = Chart<'line', (number | null)[], string[]>
let chart: LineChart | null = null
let resizeObserver: ResizeObserver | null = null
let timers: number[] = []

const FONT = '"Hanken Grotesk", system-ui, sans-serif'

// Direct labels: series name at the right end, values above the Top-1 line.
const directLabels: Plugin<'line', Record<string, never>> = {
  id: 'directLabels',
  afterDatasetsDraw(c) {
    const ctx = c.ctx
    ctx.save()
    ctx.textBaseline = 'middle'
    c.data.datasets.forEach((ds, di) => {
      const meta = c.getDatasetMeta(di)
      const last = meta.data[meta.data.length - 1]
      const lastVal = ds.data[ds.data.length - 1]
      if (!last || typeof lastVal !== 'number') return
      ctx.fillStyle = String(ds.borderColor)
      ctx.font = `700 15px ${FONT}`
      ctx.textAlign = 'left'
      ctx.fillText(ds.label ?? '', last.x + 16, last.y)
    })
    const top1 = c.getDatasetMeta(0)
    const ds0 = c.data.datasets[0]
    ctx.font = `600 14px ${FONT}`
    ctx.textAlign = 'center'
    ctx.fillStyle = '#0F4C81'
    top1.data.forEach((p, i) => {
      const v = ds0.data[i]
      if (typeof v === 'number') ctx.fillText(`${v}%`, p.x, p.y + 24)
    })
    ctx.restore()
  },
}

function pixelRatio(el: HTMLElement): number {
  const scale = el.getBoundingClientRect().width / Math.max(1, el.clientWidth) || 1
  return Math.min(3, (window.devicePixelRatio || 1) * scale)
}

function emptyDatasets(): ChartDataset<'line', (number | null)[]>[] {
  return SERIES.map((s) => ({
    label: s.name,
    data: s.data.map(() => null),
    borderColor: s.color,
    backgroundColor: s.color,
    borderWidth: 3.5,
    pointRadius: 5.5,
    pointHoverRadius: 5.5,
    pointBackgroundColor: '#F4F6F9',
    pointBorderColor: s.color,
    pointBorderWidth: 3,
    tension: 0.32,
  }))
}

function build(): void {
  const el = canvas.value
  const box = wrap.value
  if (!el || !box) return
  chart = new Chart<'line', (number | null)[], string[]>(el, {
    type: 'line',
    data: { labels: LABELS, datasets: emptyDatasets() },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      devicePixelRatio: pixelRatio(box),
      animation: { duration: 1100, easing: 'easeOutCubic' },
      layout: { padding: { top: 8, right: 76, bottom: 4, left: 4 } },
      events: [],
      scales: {
        y: {
          min: FLOOR,
          max: 100,
          ticks: { stepSize: 10, color: '#5b6b80', font: { family: FONT, size: 13 }, callback: (v) => `${v}%` },
          grid: { color: '#e1e7f0' },
          border: { display: false },
        },
        x: {
          ticks: { color: '#33465f', font: { family: FONT, size: 14, weight: 500 }, padding: 10 },
          grid: { display: false },
          border: { color: '#c9d3e0' },
        },
      },
      plugins: {},
    },
    plugins: [directLabels],
  })
}

function reveal(): void {
  clear()
  if (!chart) return
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  SERIES.forEach((s, i) => {
    const run = (): void => {
      if (!chart) return
      chart.data.datasets[i].data = [...s.data]
      chart.update()
    }
    if (reduce) run()
    else timers.push(window.setTimeout(run, 500 + i * 650))
  })
}

function clear(): void {
  timers.forEach((t) => window.clearTimeout(t))
  timers = []
}

function reset(): void {
  clear()
  if (!chart) return
  chart.data.datasets.forEach((ds, i) => { ds.data = SERIES[i].data.map(() => null) })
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
  <div ref="wrap" class="results-chart">
    <canvas ref="canvas" role="img" aria-label="Share of correct abstracts ranked in the top 1, 3 and 10 after each text preparation change" />
  </div>
</template>

<style scoped>
.results-chart {
  position: relative;
  width: 100%;
  height: 100%;
}
</style>
