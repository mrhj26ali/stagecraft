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
 * Dev ladder. Two lines across S0 to S4: accuracy when the correct abstract is
 * handed over (setting A) and Macro-F1 with the system's own retrieval
 * (setting B). The S2 column is highlighted: it drops even in setting A.
 * Lines draw one after another whenever `active` turns true.
 */
const props = withDefaults(defineProps<{ active?: boolean }>(), { active: true })

const LABELS: string[][] = [
  ['S0', 'frozen lexical'],
  ['S1', '+ semantic', 'abstracts'],
  ['S2', '+ semantic', 'sentences'],
  ['S3', '+ class weight', 'and C'],
  ['S4', '+ two-stage', 'gate'],
]
const SERIES = [
  { name: 'Accuracy, gold abstract (A)', short: 'Acc(A)', color: '#0F4C81', data: [0.657, 0.657, 0.623, 0.617, 0.587], dy: -17 },
  { name: 'Macro-F1, retrieved (B)', short: 'F1(B)', color: '#D97706', data: [0.52, 0.52, 0.455, 0.506, 0.491], dy: 24 },
]
const MIN = 0.4
const MAX = 0.7
const FONT = '"Hanken Grotesk", system-ui, sans-serif'

const canvas = ref<HTMLCanvasElement | null>(null)
const wrap = ref<HTMLDivElement | null>(null)
type LineChart = Chart<'line', (number | null)[], string[]>
let chart: LineChart | null = null
let resizeObserver: ResizeObserver | null = null
let timers: number[] = []

const band: Plugin<'line', Record<string, never>> = {
  id: 'band',
  beforeDatasetsDraw(c) {
    const xs = c.scales.x
    const area = c.chartArea
    const cx = xs.getPixelForValue(2)
    const half = (xs.getPixelForValue(1) - xs.getPixelForValue(0)) * 0.32
    c.ctx.save()
    c.ctx.fillStyle = 'rgba(217, 119, 6, 0.09)'
    c.ctx.fillRect(cx - half, area.top, half * 2, area.bottom - area.top)
    c.ctx.restore()
  },
}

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
      ctx.font = `700 14px ${FONT}`
      ctx.textAlign = 'left'
      ctx.fillText(SERIES[di].short, last.x + 14, last.y)
      ctx.font = `600 14px ${FONT}`
      ctx.textAlign = 'center'
      meta.data.forEach((p, i) => {
        const v = ds.data[i]
        if (typeof v === 'number') ctx.fillText(v.toFixed(3), p.x, p.y + SERIES[di].dy)
      })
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
    tension: 0.2,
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
      layout: { padding: { top: 8, right: 60, bottom: 4, left: 4 } },
      events: [],
      scales: {
        y: {
          min: MIN,
          max: MAX,
          ticks: { stepSize: 0.05, color: '#5b6b80', font: { family: FONT, size: 12 }, callback: (v) => Number(v).toFixed(2) },
          grid: { color: '#e1e7f0' },
          border: { display: false },
        },
        x: {
          ticks: { color: '#33465f', font: { family: FONT, size: 13, weight: 500 }, padding: 8 },
          grid: { display: false },
          border: { color: '#c9d3e0' },
        },
      },
      plugins: {},
    },
    plugins: [band, directLabels],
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
  <div ref="wrap" class="ladder-chart">
    <canvas ref="canvas" role="img" aria-label="Dev ladder: accuracy with the gold abstract and Macro-F1 with retrieved abstracts, rungs S0 to S4" />
  </div>
</template>

<style scoped>
.ladder-chart {
  position: relative;
  width: 100%;
  height: 100%;
}
</style>
