<script setup lang="ts">
/**
 * A single band split into proportional segments, with a legend row per
 * segment. Reveals left to right when `active` is true.
 */
interface Part { n: number; pct: number; name: string; text: string; color: string }

withDefaults(defineProps<{
  strong: string
  caption: string
  items: Part[]
  active?: boolean
}>(), { active: true })
</script>

<template>
  <div class="split" :class="{ on: active }">
    <p class="cap"><strong>{{ strong }}</strong> {{ caption }}</p>
    <div class="band" aria-hidden="true">
      <span v-for="c in items" :key="c.name" class="seg" :style="{ flexGrow: c.n, background: c.color }" />
    </div>
    <ul>
      <li v-for="(c, i) in items" :key="c.name" :style="{ '--i': i, '--c': c.color }">
        <span class="chip" aria-hidden="true" />
        <span class="num">{{ c.n }}<small>{{ c.pct }}%</small></span>
        <span class="what"><b>{{ c.name }}</b>{{ c.text }}</span>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.split {
  width: 100%;
}
.cap {
  margin: 0 0 12px;
  font-size: 16px;
  color: #4b5d75;
}
.cap strong {
  color: #12263f;
  font-weight: 700;
}
.band {
  display: flex;
  gap: 4px;
  height: 28px;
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
  margin: 18px 0 0;
  padding: 0;
  display: grid;
  gap: 12px;
}
li {
  display: grid;
  grid-template-columns: 14px 92px 1fr;
  align-items: baseline;
  gap: 12px;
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
  font-size: 34px;
  line-height: 1;
  font-weight: 500;
  color: #12263f;
  font-variant-numeric: tabular-nums;
}
.num small {
  margin-left: 6px;
  font-family: 'Hanken Grotesk', system-ui, sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #5b6b80;
}
.what {
  font-size: 15px;
  line-height: 1.35;
  color: #4b5d75;
}
.what b {
  display: block;
  font-size: 17px;
  font-weight: 650;
  color: #12263f;
}
@media (prefers-reduced-motion: reduce) {
  .band, li { transition-duration: 0.01s; transition-delay: 0s; }
}
</style>
