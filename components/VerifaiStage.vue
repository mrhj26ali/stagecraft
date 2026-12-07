<script setup lang="ts">
import { computed } from 'vue'
import GalleryScene from './GalleryScene.vue'
import MetricArc from './MetricArc.vue'
import PhaseOneResultsChart from './PhaseOneResultsChart.vue'
import PipelineFlow from './PipelineFlow.vue'
import ErrorFlow from './ErrorFlow.vue'

/**
 * VerifAI · Phase 1. One continuous space, six views driven by Slidev's
 * `$clicks`: 0 hero, 1 task, 2 baseline, 3 results, 4 scorecard, 5 limits.
 */
const props = withDefaults(defineProps<{
  clicks?: number
  author?: string
  github?: string
}>(), {
  clicks: 0,
  author: '[YOUR NAME]',
  github: 'github.com/[your-handle]/verifai',
})

const LAST = 5
const view = computed(() => Math.max(0, Math.min(LAST, Math.floor(props.clicks))))
const githubHref = computed(() => (/^https?:\/\//.test(props.github) ? props.github : `https://${props.github}`))
const rail = [0, 1, 2, 3, 4, 5]
</script>

<template>
  <div class="stage">
    <GalleryScene :view="view" />

    <!-- Persistent wordmark -->
    <header class="mark" :class="{ on: view > 0 }">
      <span class="mark-name">VerifAI</span>
      <span class="mark-phase">Phase 1 · lexical baseline</span>
      <span class="mark-early">Early stages</span>
    </header>

    <!-- 0 · Hero -->
    <section class="view hero" :class="{ on: view === 0 }" :aria-hidden="view !== 0">
      <p class="tagline r" style="--i: 3">Checking scientific claims against the papers behind them.</p>
      <p class="meta r" style="--i: 4">
        <span>Phase 1 · lexical baseline</span><i aria-hidden="true" /><span class="early">Early stages</span>
      </p>
      <p class="byline r" style="--i: 5">
        <span class="author">{{ author }}</span>
        <a :href="githubHref" target="_blank" rel="noopener">
          <svg viewBox="0 0 16 16" width="18" height="18" aria-hidden="true">
            <path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82a7.5 7.5 0 0 1 4 0c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" />
          </svg>
          {{ github }}
        </a>
      </p>
    </section>

    <!-- 1 · The task -->
    <section class="view task" :class="{ on: view === 1 }" :aria-hidden="view !== 1">
      <h2 class="r" style="--i: 0">Does the paper back the claim?</h2>
      <p class="lede r" style="--i: 1">Give VerifAI one claim. It finds the abstract, cites the sentences that matter, and returns a verdict.</p>
      <blockquote class="r" style="--i: 2">
        <p class="claim">“ALDH1 expression is associated with poorer prognosis in breast cancer.”</p>
        <p class="evidence">…expression of ALDH1 detected by immunostaining correlated with poor prognosis. <b>Support</b></p>
      </blockquote>
      <ul class="verdicts">
        <li class="r" style="--i: 3; --c: #0D9488"><b>Support</b><span>The abstract shows the claim is true</span></li>
        <li class="r" style="--i: 4; --c: #D97706"><b>Contradict</b><span>The abstract shows it is false</span></li>
        <li class="r" style="--i: 5; --c: #64748b"><b>No info</b><span>Related, but it does not settle the claim</span></li>
      </ul>
      <dl class="facts r" style="--i: 6">
        <div><dt>5,183</dt><dd>biomedical abstracts</dd></div>
        <div><dt>300</dt><dd>expert-written dev claims</dd></div>
        <div><dt>188</dt><dd>with evidence, about 2 sentences each</dd></div>
      </dl>
    </section>

    <!-- 2 · Baseline -->
    <section class="view base" :class="{ on: view === 2 }" :aria-hidden="view !== 2">
      <h2 class="r" style="--i: 0">A baseline built from word matching only</h2>
      <p class="lede r" style="--i: 1">Phase 1 stays simple on purpose, so we can see exactly where plain n-gram matching fails before reaching for neural models.</p>
      <div class="flow-slot"><PipelineFlow :active="view === 2" /></div>
      <p class="prep r" style="--i: 5">
        Text preparation: NLTK tokens, lowercase, Porter stems. Stopwords stay, because “not” changes the meaning.
      </p>
    </section>

    <!-- 3 · Results -->
    <section class="view results" :class="{ on: view === 3 }" :aria-hidden="view !== 3">
      <h2 class="r" style="--i: 0">Cleaning the text lifted Top-1 from 52% to 64%</h2>
      <p class="lede r" style="--i: 1">How often the correct abstract lands in the top 1, 3 and 10 of 5,183, after each change to the preparation recipe.</p>
      <div class="chart-slot r" style="--i: 2"><PhaseOneResultsChart :active="view === 3" /></div>
      <p class="foot r" style="--i: 3">Steps after stemming sit inside the ±7 point interval (95%, 188 claims), so they are not significant. Planned recipe: 63% <span class="nb">Top-1</span>, 91% <span class="nb">Top-10</span>, MRR 0.73.</p>
    </section>

    <!-- 4 · Scorecard -->
    <section class="view score" :class="{ on: view === 4 }" :aria-hidden="view !== 4">
      <h2 class="r" style="--i: 0">Phase 1 scorecard</h2>
      <p class="lede r" style="--i: 1">TF-IDF baseline on the SciFact dev set.</p>
      <div class="arcs">
        <MetricArc :value="63" label="Abstract top-1" detail="Right abstract ranked first · MRR 0.73" color="#0F4C81" :active="view === 4" :delay="0.2" />
        <MetricArc :value="80" label="Sentence top-3" detail="Evidence in the top 3 · random order gets 37%" color="#0D9488" :active="view === 4" :delay="0.5" />
        <MetricArc :value="55" label="Label accuracy" detail="Full pipeline · macro-F1 0.52 · always guessing Support gets 0.41" color="#D97706" :active="view === 4" :delay="0.8" />
      </div>
    </section>

    <!-- 5 · Limits and next -->
    <section class="view limits" :class="{ on: view === 5 }" :aria-hidden="view !== 5">
      <h2 class="r" style="--i: 0">Where Phase 1 loses claims</h2>
      <div class="err-slot"><ErrorFlow :active="view === 5" /></div>
      <div class="side">
        <div class="r" style="--i: 3">
          <h3>Known limit</h3>
          <p>Word matching cannot see meaning: paraphrases and synonyms slip past <span class="nb">TF-IDF</span>, so retrieval is the biggest source of errors, and more than half of the No info claims still get a verdict.</p>
        </div>
        <div class="r" style="--i: 4">
          <h3>Next</h3>
          <p>Phase 2 adds syntactic analysis, so VerifAI can read sentence structure such as negation and direction instead of only counting words.</p>
        </div>
      </div>
    </section>

    <!-- Position rail -->
    <div class="rail" aria-hidden="true">
      <i v-for="n in rail" :key="n" :class="{ cur: n === view, past: n < view }" />
    </div>
  </div>
</template>

<style scoped>
.stage {
  --ink: #12263f;
  --muted: #4b5d75;
  --cobalt: #0f4c81;
  --teal-ink: #0a6f66;
  --amber-ink: #9a5203;
  position: absolute;
  inset: 0;
  overflow: hidden;
  font-family: 'Hanken Grotesk', system-ui, sans-serif;
  color: var(--ink);
  background:
    radial-gradient(1200px 700px at 72% 28%, #ffffff 0%, rgba(255, 255, 255, 0) 70%),
    #f4f6f9;
}

/* Wordmark */
.mark {
  position: absolute;
  left: 56px;
  top: 34px;
  display: flex;
  align-items: baseline;
  gap: 14px;
  opacity: 0;
  transform: translateY(-6px);
  transition: opacity 0.7s ease, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
  z-index: 3;
}
.mark.on { opacity: 1; transform: none; }
.mark-name { font-size: 22px; font-weight: 800; letter-spacing: -0.02em; color: var(--cobalt); }
.mark-phase { font-size: 15px; color: var(--muted); }
.mark-early {
  font-size: 13px;
  font-weight: 600;
  color: var(--amber-ink);
  padding: 2px 9px;
  border: 1.5px solid #d97706;
  border-radius: 99px;
}

/* View plumbing */
.view {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 2;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.4s ease, visibility 0s linear 0.4s;
}
.view.on {
  pointer-events: auto;
  opacity: 1;
  visibility: visible;
  transition: opacity 0.2s ease;
}
.r {
  opacity: 0;
  transform: translateY(14px);
  filter: blur(4px);
  transition: opacity 0.55s ease, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1), filter 0.6s ease;
}
.view.on .r {
  opacity: 1;
  transform: none;
  filter: none;
  transition-delay: calc(0.55s + var(--i, 0) * 0.14s);
}

h2 {
  margin: 0;
  font-size: 42px;
  line-height: 1.08;
  font-weight: 650;
  letter-spacing: -0.028em;
}
.lede {
  margin: 14px 0 0;
  max-width: 560px;
  font-size: 20px;
  line-height: 1.45;
  color: var(--muted);
}

/* 0 · Hero */
.hero { text-align: center; }
.hero > * { position: absolute; left: 0; right: 0; margin: 0; }
.tagline {
  bottom: 188px;
  font-family: 'Newsreader', Georgia, serif;
  font-style: italic;
  font-size: 30px;
  color: var(--ink);
}
.meta {
  bottom: 148px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 14px;
  font-size: 17px;
  color: var(--muted);
}
.meta i { width: 4px; height: 4px; border-radius: 50%; background: #9aa9bc; }
.meta .early { color: var(--amber-ink); font-weight: 600; }
.byline {
  bottom: 68px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}
.author { font-size: 24px; font-weight: 650; letter-spacing: -0.01em; }
.byline a {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 18px;
  color: var(--cobalt);
  text-decoration: none;
  border-bottom: 1.5px solid rgba(15, 76, 129, 0.35);
  padding-bottom: 1px;
}
.byline a:hover { border-bottom-color: var(--cobalt); }

/* 1 · Task */
.task > * { position: absolute; left: 56px; margin: 0; }
.task h2 { top: 104px; width: 760px; }
.task .lede { top: 172px; }
blockquote { top: 280px; width: 540px; padding-left: 20px; border-left: 3px solid #0f4c81; }
.claim {
  margin: 0;
  font-family: 'Newsreader', Georgia, serif;
  font-style: italic;
  font-size: 27px;
  line-height: 1.28;
}
.evidence { margin: 10px 0 0; font-size: 15px; line-height: 1.45; color: var(--muted); }
.evidence b { color: var(--teal-ink); font-weight: 650; margin-left: 4px; }
.verdicts {
  top: 438px;
  width: 540px;
  list-style: none;
  padding: 0;
  display: grid;
  gap: 8px;
}
.verdicts li { display: flex; align-items: baseline; gap: 12px; font-size: 16.5px; color: var(--muted); }
.verdicts li::before {
  content: '';
  flex: none;
  width: 11px;
  height: 11px;
  border-radius: 50%;
  background: var(--c);
  transform: translateY(1px);
}
.verdicts b { min-width: 86px; color: var(--ink); font-weight: 650; }
.facts { top: 566px; display: flex; gap: 34px; }
.facts div { display: flex; flex-direction: column; gap: 2px; max-width: 150px; }
.facts dt { font-family: 'Newsreader', Georgia, serif; font-size: 36px; line-height: 1; color: var(--cobalt); font-variant-numeric: tabular-nums; }
.facts dd { margin: 0; font-size: 14px; line-height: 1.3; color: var(--muted); }

/* 2 · Baseline */
.base > * { position: absolute; left: 56px; margin: 0; }
.base h2 { top: 104px; width: 600px; }
.base .lede { top: 238px; max-width: 520px; font-size: 19px; }
.flow-slot { top: 352px; width: 640px; height: 320px; left: 56px; }
.prep {
  left: auto !important;
  right: 56px;
  bottom: 58px;
  width: 360px;
  font-size: 15px;
  line-height: 1.45;
  color: var(--muted);
  text-align: right;
}

/* 3 · Results */
.results > * { position: absolute; left: 56px; margin: 0; }
.results h2 { top: 98px; width: 1100px; }
.results .lede { top: 156px; max-width: 760px; font-size: 19px; }
.chart-slot { left: 40px !important; top: 232px; width: 1190px; height: 380px; }
.foot { bottom: 40px; max-width: 980px; font-size: 15px; line-height: 1.45; color: var(--muted); }

/* 4 · Scorecard */
.score h2, .score .lede { position: absolute; left: 0; right: 0; text-align: center; margin: 0 auto; }
.score h2 { top: 98px; }
.score .lede { top: 158px; max-width: none; }
.arcs {
  position: absolute;
  left: 70px;
  right: 70px;
  top: 214px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

/* 5 · Limits */
.nb { white-space: nowrap; }
.limits > * { position: absolute; margin: 0; }
.limits h2 { left: 56px; top: 98px; }
.err-slot { left: 56px; top: 190px; width: 590px; }
.side { right: 56px; top: 206px; width: 420px; display: grid; gap: 34px; }
.side h3 { margin: 0 0 8px; font-size: 20px; font-weight: 650; }
.side p { margin: 0; font-size: 19px; line-height: 1.5; color: var(--muted); }
.side > div { padding-left: 20px; border-left: 3px solid #d97706; }
.side > div + div { border-left-color: #0d9488; }

/* Position rail (vernier ticks) */
.rail {
  position: absolute;
  left: 50%;
  bottom: 18px;
  transform: translateX(-50%);
  display: flex;
  align-items: flex-end;
  gap: 10px;
  z-index: 3;
}
.rail i { width: 2px; height: 8px; background: #b6c2d3; transition: height 0.5s ease, background 0.5s ease; }
.rail i.past { background: #7e92ab; }
.rail i.cur { height: 16px; background: var(--cobalt); }

@media (prefers-reduced-motion: reduce) {
  .r, .mark, .rail i { transition-duration: 0.01s; transition-delay: 0s !important; filter: none; }
}
</style>
