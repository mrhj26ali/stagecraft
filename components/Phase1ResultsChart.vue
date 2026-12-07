<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { Chart, registerables } from 'chart.js'

Chart.register(...registerables)

const canvasRef = ref<HTMLCanvasElement>()
let chart: Chart | null = null

onMounted(() => {
  if (!canvasRef.value) return

  const ctx = canvasRef.value.getContext('2d')
  if (!ctx) return

  chart = new Chart(ctx, {
    type: 'bar',
    data: {
      labels: ['Raw', '+Tokenizer', '+Lowercase', '+Stemming', '+Bigrams', '+Stopword Removal'],
      datasets: [
        {
          label: 'Abstract Top-1 (%)',
          data: [52, 56, 62, 64, 63, 61],
          backgroundColor: 'rgba(15, 76, 129, 0.8)',
          borderColor: '#0F4C81',
          borderWidth: 2,
          borderRadius: 8
        },
        {
          label: 'Sentence Top-1 (%)',
          data: [49, 45, 45, 45, 50, 48],
          backgroundColor: 'rgba(13, 148, 136, 0.8)',
          borderColor: '#0D9488',
          borderWidth: 2,
          borderRadius: 8
        },
        {
          label: 'Abstract MRR (×100)',
          data: [69, 69, 67, 71, 73, 73],
          backgroundColor: 'rgba(217, 119, 6, 0.8)',
          borderColor: '#D97706',
          borderWidth: 2,
          borderRadius: 8
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      animation: {
        duration: 1500,
        easing: 'easeOutQuart'
      },
      plugins: {
        legend: {
          position: 'top',
          labels: {
            font: {
              size: 14,
              weight: 'bold'
            },
            padding: 20
          }
        },
        tooltip: {
          backgroundColor: 'rgba(255, 255, 255, 0.95)',
          titleColor: '#0F4C81',
          bodyColor: '#666',
          borderColor: '#0F4C81',
          borderWidth: 2,
          padding: 12,
          displayColors: true
        }
      },
      scales: {
        y: {
          beginAtZero: true,
          max: 100,
          ticks: {
            font: {
              size: 12
            }
          },
          grid: {
            color: 'rgba(0, 0, 0, 0.05)'
          }
        },
        x: {
          ticks: {
            font: {
              size: 12,
              weight: 'bold'
            }
          },
          grid: {
            display: false
          }
        }
      }
    }
  })
})

onUnmounted(() => {
  if (chart) {
    chart.destroy()
  }
})
</script>

<template>
  <div class="w-full max-w-4xl" style="height: 400px;">
    <canvas ref="canvasRef"></canvas>
  </div>
</template>