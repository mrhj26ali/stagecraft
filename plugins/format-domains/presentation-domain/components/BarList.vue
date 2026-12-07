<script setup lang="ts">
/**
 * Horizontal bars with a direct value label. Bars grow from the left when
 * `active` turns true and collapse again when it turns false.
 */
interface Item { label: string; value: number; color: string; note?: string }

const props = withDefaults(defineProps<{
  items: Item[]
  max: number
  decimals?: number
  suffix?: string
  active?: boolean
}>(), { decimals: 1, suffix: '', active: true })

const pct = (v: number): number => Math.max(0, Math.min(100, (v / props.max) * 100))
</script>

<template>
  <ul class="bars" :class="{ on: active }">
    <li v-for="(it, i) in items" :key="it.label" :style="{ '--i': i, '--c': it.color }">
      <span class="who"><b>{{ it.label }}</b><small v-if="it.note">{{ it.note }}</small></span>
      <span class="track" aria-hidden="true"><span class="fill" :style="{ width: pct(it.value) + '%' }" /></span>
      <span class="val">{{ it.value.toFixed(decimals) }}{{ suffix }}</span>
    </li>
  </ul>
</template>

<style scoped>
.bars {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 14px;
}
li {
  display: grid;
  grid-template-columns: 150px 1fr 86px;
  align-items: center;
  gap: 14px;
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 0.6s ease, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
  transition-delay: calc(0.3s + var(--i) * 0.2s);
}
.on li {
  opacity: 1;
  transform: none;
}
.who b {
  display: block;
  font-size: 16px;
  font-weight: 650;
  color: #12263f;
}
.who small {
  display: block;
  font-size: 13px;
  color: #5b6b80;
}
.track {
  height: 14px;
  border-radius: 7px;
  background: #dde4ee;
  overflow: hidden;
}
.fill {
  display: block;
  height: 100%;
  border-radius: 7px;
  background: var(--c);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 1.1s cubic-bezier(0.65, 0, 0.35, 1);
  transition-delay: calc(0.5s + var(--i) * 0.2s);
}
.on .fill {
  transform: scaleX(1);
}
.val {
  font-family: 'Newsreader', Georgia, serif;
  font-size: 30px;
  line-height: 1;
  font-weight: 500;
  color: #12263f;
  font-variant-numeric: tabular-nums;
}
@media (prefers-reduced-motion: reduce) {
  li, .fill { transition-duration: 0.01s; transition-delay: 0s; }
}
</style>
