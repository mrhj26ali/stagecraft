<script setup lang="ts">
import { computed } from 'vue'
import Phase3Scene from './Phase3Scene.vue'
import ForestPlot from './ForestPlot.vue'
import BarList from './BarList.vue'
import BandBreakdown from './BandBreakdown.vue'
import PathFlow from './PathFlow.vue'
import SignalChart from './SignalChart.vue'
import LadderChart from './LadderChart.vue'
import Funnel from './Funnel.vue'

/**
 * VerifAI · Phase 3. One continuous space, fourteen views driven by Slidev's
 * `$clicks`: 0 hero, 1 where we stand, 2 toolbox, 3 protocol, 4 audits,
 * 5 train signals, 6 train label stage, 7 dev retrieval, 8 dev ladder,
 * 9 where claims go, 10 why, 11 verdict, 12 phase 4, 13 limits.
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

const LAST = 13
const view = computed(() => Math.max(0, Math.min(LAST, Math.floor(props.clicks))))
const githubHref = computed(() => (/^https?:\/\//.test(props.github) ? props.github : `https://${props.github}`))
const rail = Array.from({ length: LAST + 1 }, (_, n) => n)

// 3 · protocol
const protocol = [
  { title: 'Select on train', text: '809 claims, 505 with evidence, 564 sentence pairs. Five-fold cross-validation, paired bootstrap.', color: '#0F4C81' },
  { title: 'Freeze', text: 'The configuration is written to a write-once file.', color: '#0D9488' },
  { title: 'Score dev once', text: '300 claims, scored a single time with the frozen configuration.', color: '#D97706' },
  { title: 'Never touch test', text: 'Test labels stay hidden throughout.', color: '#64748b' },
]

// 4 · audits
const oov = [
  { label: 'GloVe (general)', value: 77.5, color: '#D97706', note: '93.0% of tokens usable' },
  { label: 'word2vec (in-domain)', value: 26.8, color: '#0D9488', note: '95.2% usable' },
  { label: 'fastText (in-domain)', value: 26.8, color: '#0F4C81', note: '100% usable, via n-grams' },
]
const wsd = [
  { n: 45, pct: 63, name: 'No overlap', text: 'Gloss and context share nothing, so no decision', color: '#D97706' },
  { n: 12, pct: 17, name: 'Monosemous', text: 'One sense only, nothing to disambiguate', color: '#0F4C81' },
  { n: 10, pct: 14, name: 'Unknown', text: 'Not in WordNet at all (biomedical terms)', color: '#64748b' },
  { n: 4, pct: 6, name: 'Lesk resolved', text: 'Disambiguation actually picked a sense', color: '#0D9488' },
]

// 6 · label stage on train
const labelRows = [
  { label: 'Semantic feature groups (baseline 0.469)', header: true },
  { label: '+ LSA scores', est: 0.01, lo: -0.011, hi: 0.032, verdict: 'none', text: '+0.010 [−0.011, +0.032]' },
  { label: '+ GloVe scores', est: 0.004, lo: -0.02, hi: 0.027, verdict: 'none', text: '+0.004 [−0.020, +0.027]' },
  { label: '+ word2vec scores', est: -0.008, lo: -0.03, hi: 0.015, verdict: 'none', text: '−0.008 [−0.030, +0.015]' },
  { label: '+ fastText scores', est: 0.01, lo: -0.015, hi: 0.035, verdict: 'none', text: '+0.010 [−0.015, +0.035]' },
  { label: '+ WordNet clues', est: 0.006, lo: -0.015, hi: 0.026, verdict: 'none', text: '+0.006 [−0.015, +0.026]' },
  { label: '+ gate signals', est: 0, lo: -0.018, hi: 0.019, verdict: 'none', text: '+0.000 [−0.018, +0.019]' },
  { label: 'Decision architecture (three-way 0.472)', header: true },
  { label: 'Three-way, class-weighted', est: 0.003, lo: -0.027, hi: 0.033, verdict: 'none', text: '+0.003 [−0.027, +0.033]' },
  { label: 'Two-stage gate', est: 0.002, lo: -0.035, hi: 0.041, verdict: 'none', text: '+0.002 [−0.035, +0.041]' },
  { label: 'Two-stage gate, class-weighted', est: 0.042, lo: 0.002, hi: 0.081, verdict: 'keep', text: '+0.042 [+0.002, +0.081]' },
]

// 7 · dev retrieval
const retrievalRows = [
  { label: 'Abstracts · train', est: 0.0087, lo: 0.0005, hi: 0.0174, verdict: 'keep', text: '+0.0087 [+0.0005, +0.0174]' },
  { label: 'Abstracts · dev', est: 0.019, lo: 0.006, hi: 0.032, verdict: 'keep', text: '+0.019 [+0.006, +0.032]' },
  { label: 'Sentences · train', est: 0.0632, lo: 0.0395, hi: 0.0867, verdict: 'keep', text: '+0.0632 [+0.0395, +0.0867]' },
  { label: 'Sentences · dev', est: -0.007, lo: -0.049, hi: 0.033, verdict: 'none', text: '−0.007 [−0.049, +0.033]' },
]
const gene = [
  { label: 'GloVe (general)', value: 0.175, color: '#D97706', note: 'rest of claims 0.261' },
  { label: 'word2vec', value: 0.562, color: '#0D9488', note: 'rest 0.527' },
  { label: 'fastText', value: 0.569, color: '#0F4C81', note: 'rest 0.531' },
]

// 8 · ladder
const ladderRows = [
  { label: 'S1', est: 0, lo: -0.02, hi: 0.018, verdict: 'none', text: '−0.000 [−0.020, +0.018]' },
  { label: 'S2', est: -0.065, lo: -0.116, hi: -0.022, verdict: 'worse', text: '−0.065 [−0.116, −0.022]' },
  { label: 'S3', est: -0.014, lo: -0.075, hi: 0.044, verdict: 'none', text: '−0.014 [−0.075, +0.044]' },
  { label: 'S4', est: -0.029, lo: -0.1, hi: 0.04, verdict: 'none', text: '−0.029 [−0.100, +0.040]' },
]

// 9 · error accounting S3 to S4 (300 claims)
const accounting = [
  { what: 'Verdict given on a No info claim', a: 71, b: 27, d: '−44', tone: 'good' },
  { what: 'Correct label', a: 161, b: 164, d: '+3', tone: 'good' },
  { what: 'Retrieval error', a: 26, b: 51, d: '+25', tone: 'warn' },
  { what: 'Sentence error', a: 9, b: 12, d: '+3', tone: 'plain' },
  { what: 'Interpretation error', a: 33, b: 46, d: '+13', tone: 'plain' },
]
</script>

<template>
  <div class="stage">
    <Phase3Scene :view="view" />

    <!-- Persistent wordmark -->
    <header class="mark" :class="{ on: view > 0 }">
      <span class="mark-name">VerifAI</span>
      <span class="mark-phase">Phase 3 · semantic layer</span>
      <span class="mark-early">Early stages</span>
    </header>

    <!-- 0 · Hero -->
    <section class="view hero" :class="{ on: view === 0 }" :aria-hidden="view !== 0">
      <p class="tagline r" style="--i: 3">Does semantic analysis help?</p>
      <p class="meta r" style="--i: 4">
        <span>Phase 3 · semantic layer, classical methods</span><i aria-hidden="true" /><span class="early">Early stages</span>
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

    <!-- 1 · Where we stand -->
    <section class="view recap" :class="{ on: view === 1 }" :aria-hidden="view !== 1">
      <div class="col">
        <h2 class="r" style="--i: 0">Syntax gave no gain. Does meaning help?</h2>
        <ol class="layers">
          <li class="r" style="--i: 1; --c: #0F4C81">
            <b>Lexical · Phase 1</b>
            <span>TF-IDF with interpretable clues. Label Macro-F1 0.521; 60 of 112 No info claims still got a verdict.</span>
          </li>
          <li class="r" style="--i: 2; --c: #64748b">
            <b>Syntactic · Phase 2</b>
            <span>No effect on dev: Macro-F1 0.503 → 0.520, +0.017 [−0.020, +0.054], so the pipeline stayed lexical. Genes were tagged inconsistently (233 PROPN, 73 NOUN) and read as organisations; our grammar left 98 of 200 claims unparsed.</span>
          </li>
          <li class="r" style="--i: 3; --c: #0D9488">
            <b>Semantic · Phase 3</b>
            <span>This deck. Classical methods only; transformers are deliberately Phase 4.</span>
          </li>
        </ol>
        <div class="qs">
          <h3 class="r" style="--i: 4">Four questions, written down before looking at dev</h3>
          <ol>
            <li class="r" style="--i: 5"><i>1</i>Does latent semantics help find the right abstract?</li>
            <li class="r" style="--i: 6"><i>2</i>Does dense word-vector similarity help find the evidence sentence?</li>
            <li class="r" style="--i: 7"><i>3</i>Do semantic features and a “not enough evidence” gate improve the label?</li>
            <li class="r" style="--i: 8"><i>4</i>Do vectors trained on scientific text beat general ones on gene-name claims?</li>
          </ol>
        </div>
      </div>
    </section>

    <!-- 2 · Toolbox -->
    <section class="view tools" :class="{ on: view === 2 }" :aria-hidden="view !== 2">
      <div class="col">
        <h2 class="r" style="--i: 0">Six semantic signals, one shared interface</h2>
        <ul class="toolbox">
          <li class="r" style="--i: 1"><b>LSA</b><span>Truncated SVD of our own TF-IDF matrix, 100 to 500 dimensions. A smoothed lexical space: it adds topic associations and keeps exact-term matching. <em>Deerwester 1990</em></span></li>
          <li class="r" style="--i: 2"><b>WordNet + Lesk</b><span>Senses, synonyms, antonyms, disambiguated by gloss overlap. Meaning-level matching needs word-sense disambiguation first. <em>Lesk 1986; Voorhees 1994</em></span></li>
          <li class="r" style="--i: 3"><b>Static vectors</b><span>GloVe on general web text; word2vec and fastText trained on the 5,183 abstracts. fastText subwords can build vectors for unseen gene names. <em>Mikolov 2013; Pennington 2014; Bojanowski 2017</em></span></li>
          <li class="r" style="--i: 4"><b>Pooling</b><span>Mean, IDF-weighted or SIF. A sentence vector is a weighted average, and the weighting is a real choice. <em>Arora 2017</em></span></li>
          <li class="r" style="--i: 5"><b>Fusion</b><span>Weighted z-score or Reciprocal Rank Fusion. Lexical stays strong on specialised text, so semantics is added, never swapped in. <em>Thakur 2021 (BEIR); Cormack 2009</em></span></li>
          <li class="r" style="--i: 6"><b>Two-stage gate</b><span>“Is there enough evidence?” first, then Support versus Contradict. Phase 1 showed the classifier almost never abstains.</span></li>
        </ul>
        <p class="arch r" style="--i: 7">
          Every signal implements <code>abstract_scores(claims)</code> and <code>sentence_scores(claim, doc)</code>. A hybrid scorer fuses any subset, so adding semantics changes one component and nothing else moves.
        </p>
      </div>
    </section>

    <!-- 3 · Protocol and how to read -->
    <section class="view proto" :class="{ on: view === 3 }" :aria-hidden="view !== 3">
      <div class="wide">
        <h2 class="r" style="--i: 0">Select on train, freeze, score dev once</h2>
        <div class="split2">
          <div class="flow-slot"><PathFlow :steps="protocol" :dy="88" :active="view === 3" /></div>
          <div class="side2">
            <div class="blk r" style="--i: 3; --c: #0F4C81">
              <h3>Two settings, always reported together</h3>
              <p><b>A</b> the correct abstract is handed over, which isolates interpretation. <b>B</b> the system uses its own retrieved abstract, the real pipeline.</p>
            </div>
            <div class="blk r" style="--i: 4; --c: #0D9488">
              <h3>The verdict rule (paired bootstrap)</h3>
              <ul class="rule">
                <li style="--c: #0D9488"><b>Keep</b>interval entirely above 0, a real improvement</li>
                <li style="--c: #64748b"><b>No effect</b>interval crosses 0, not established</li>
                <li style="--c: #D97706"><b>Worse</b>interval entirely below 0, a real degradation</li>
              </ul>
              <p class="note">Top-k: a correct target in the first k. MRR: mean of 1/rank. Macro-F1: unweighted mean of three class F1s. With 188 claims, intervals are about ±0.04 MRR wide.</p>
            </div>
            <div class="blk r" style="--i: 5; --c: #D97706">
              <h3>Foundation check on dev</h3>
              <p class="proof"><span>0.00045</span>largest difference between the rebuilt pipeline and Phase 2 (abstract MRR 0.739 → 0.7394, label Macro-F1 0.520 → 0.5200).</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4 · Audits -->
    <section class="view audits" :class="{ on: view === 4 }" :aria-hidden="view !== 4">
      <div class="wide">
        <h2 class="r" style="--i: 0">Two audits predicted the results before any retrieval ran</h2>
        <div class="two">
          <div class="panel">
            <h3 class="r" style="--i: 1">Audit 1 · What our vectors cannot see</h3>
            <p class="small r" style="--i: 1">Gene-type tokens with no vector, out of 13,748 claim tokens (3,408 distinct types).</p>
            <BarList :items="oov" :max="100" suffix="%" :active="view === 4" />
            <p class="small r" style="--i: 4">GloVe has no vector for pyridostatin, hnf4a, ly6c, ca2+, mda5, rad3, n-cadherin, tissue-resident. Lemmatizing helps ordinary words (6.97% → 5.33% OOV) but not genes (~76%). Three quarters of gene-like tokens are invisible to general vectors.</p>
          </div>
          <div class="panel">
            <h3 class="r" style="--i: 1">Audit 2 · Does WordNet resolve meaning here?</h3>
            <BandBreakdown strong="71" caption="content words from real claims, run through simplified Lesk" :items="wsd" :active="view === 4" />
            <p class="small r" style="--i: 5">Expansion can only fire when a sense is chosen. That happens for 16 of 71 words, and Lesk itself resolves only 4. Voorhees predicted this in 1994.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 5 · Train: signals alone, then mixed -->
    <section class="view train" :class="{ on: view === 5 }" :aria-hidden="view !== 5">
      <div class="wide">
        <h2 class="r" style="--i: 0">Train: the same vectors lose on abstracts and win on sentences</h2>
        <p class="lede r" style="--i: 1">An abstract is about 200 words, a sentence about 22. Pooling dilutes the decisive token in a long unit.</p>
        <div class="chart-slot r" style="--i: 2"><SignalChart :active="view === 5" /></div>
        <div class="fuse">
          <div class="blk r" style="--i: 4; --c: #0F4C81">
            <h3>Mixed, abstracts</h3>
            <p>Lexical 0.7 + LSA 0.3 (z-score): MRR 0.793 vs 0.784, <b>+0.0087 [+0.0005, +0.0174]</b>, keep. Every mix with a dense vector, and WordNet, had no effect.</p>
          </div>
          <div class="blk r" style="--i: 5; --c: #0D9488">
            <h3>Mixed, sentences</h3>
            <p>Lexical 0.3 + fastText 0.7 (RRF): MRR 0.718 vs 0.654, <b>+0.0632 [+0.0395, +0.0867]</b>, keep. Eight mixes beat lexical; in-domain ones dominate.</p>
          </div>
          <div class="blk r" style="--i: 6; --c: #64748b">
            <h3>Also selected</h3>
            <p>LSA at 500 dimensions. Pooling: SIF for GloVe, IDF for both in-domain models. LSA alone is worse, yet mixing it helps: its errors differ from exact-match errors.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 6 · Train: label stage, then freeze -->
    <section class="view labels" :class="{ on: view === 6 }" :aria-hidden="view !== 6">
      <div class="wide">
        <h2 class="r" style="--i: 0">Train: richer features changed nothing; one gate survived, barely</h2>
        <p class="lede r" style="--i: 1">Change in Macro-F1 with the retrieved abstract, with 95% intervals.</p>
        <div class="split3">
          <div class="forest-slot"><ForestPlot :rows="labelRows" :min="-0.05" :max="0.09" :ticks="[-0.04, 0, 0.04, 0.08]" :label-w="250" :plot-w="260" :num-w="270" :active="view === 6" /></div>
          <div class="side3">
            <div class="blk r" style="--i: 4; --c: #0F4C81">
              <h3>Frozen configuration</h3>
              <p>Lexical + LSA for abstracts, lexical + fastText for sentences, C = 0.1, class-weighted, two-stage gate enabled. Features stay: similarity, negation, direction.</p>
            </div>
            <div class="blk r" style="--i: 5; --c: #D97706">
              <h3>Flag it now</h3>
              <p>Nothing semantic was kept: the same outcome as Phase 2. The only keep has a lower bound of +0.002, a fragile margin. C: 0.01 → 0.452, 0.1 → 0.472, 1 → 0.469, 10 → 0.466.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 7 · Dev: retrieval and gene-heavy claims -->
    <section class="view dev" :class="{ on: view === 7 }" :aria-hidden="view !== 7">
      <div class="wide">
        <h2 class="r" style="--i: 0">Dev: the abstract gain held, the sentence gain vanished</h2>
        <div class="split4">
          <div class="left4">
            <p class="small r" style="--i: 1">Change in MRR against lexical, train versus dev (95% intervals).</p>
            <ForestPlot :rows="retrievalRows" :min="-0.06" :max="0.1" :ticks="[-0.05, 0, 0.05, 0.1]" :label-w="150" :plot-w="250" :num-w="270" :row-h="34" :active="view === 7" />
            <table class="tbl r" style="--i: 5">
              <thead><tr><th /><th>Top-1</th><th>Top-3</th><th>Top-10</th><th>MRR</th></tr></thead>
              <tbody>
                <tr><td>Abstracts · lexical (frozen)</td><td>63.3%</td><td>83.0%</td><td>92.6%</td><td>0.739</td></tr>
                <tr class="hl"><td>Abstracts · + LSA</td><td>66.5%</td><td>83.0%</td><td>93.1%</td><td>0.758</td></tr>
                <tr><td>Sentences · lexical (frozen)</td><td>49.8%</td><td>80.4%</td><td>—</td><td>0.670</td></tr>
                <tr class="hl"><td>Sentences · + fastText</td><td>46.9%</td><td>80.4%</td><td>—</td><td>0.663</td></tr>
              </tbody>
            </table>
            <p class="small r" style="--i: 6">Six more claims get the right paper first. The largest train effect of the phase did not replicate: +0.063 became −0.007.</p>
          </div>
          <div class="right4">
            <h3 class="r" style="--i: 2">Gene-heavy claims: the audit held</h3>
            <p class="small r" style="--i: 2">MRR on the 45 claims with gene-like tokens (143 do not).</p>
            <BarList :items="gene" :max="0.7" :decimals="3" :active="view === 7" />
            <p class="small r" style="--i: 5">Versus GloVe: word2vec +0.388 [+0.274, +0.501], fastText +0.394 [+0.282, +0.511]. The in-domain advantage is +0.270 on ordinary claims and +0.394 on gene-heavy ones: amplified where gene-type OOV was 77.5% against 26.8%. A resource finding, not a retrieval win: no dense retriever beat lexical overall.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 8 · Dev: the ladder -->
    <section class="view ladder" :class="{ on: view === 8 }" :aria-hidden="view !== 8">
      <div class="wide">
        <h2 class="r" style="--i: 0">The decisive result: S2 drops even with the right abstract</h2>
        <div class="split5">
          <div class="chart5 r" style="--i: 1"><LadderChart :active="view === 8" /></div>
          <div class="forest5">
            <p class="small r" style="--i: 2">Change in Macro-F1 (B) against S0, with 95% intervals.</p>
            <ForestPlot :rows="ladderRows" :min="-0.13" :max="0.07" :ticks="[-0.1, -0.05, 0, 0.05]" :label-w="36" :plot-w="190" :num-w="270" :row-h="36" :active="view === 8" />
            <table class="tbl r" style="--i: 6">
              <thead><tr><th /><th>S0</th><th>S1</th><th>S2</th><th>S3</th><th>S4</th></tr></thead>
              <tbody>
                <tr><td>Fully correct, of 188</td><td>79</td><td>81</td><td class="bad">72</td><td>71</td><td>58</td></tr>
                <tr><td>Accuracy (B)</td><td>.587</td><td>.590</td><td>.537</td><td>.537</td><td>.547</td></tr>
                <tr><td>Macro-F1 (A)</td><td>.587</td><td>.587</td><td>.533</td><td>.582</td><td>.524</td></tr>
              </tbody>
            </table>
          </div>
        </div>
        <div class="proof2 r" style="--i: 7">
          <p><b>Read the Acc(A) line.</b> S0 and S1 are identical at 0.657, as they must be: changing the retriever cannot change features computed on the gold abstract. S2 falls to 0.623 although retrieval is excluded by construction. The damage is in how the features are built, not in retrieval.</p>
          <p class="legend2">S0 frozen lexical · S1 + semantic abstracts · S2 + semantic sentences · S3 + class weighting and C · S4 + two-stage gate</p>
        </div>
      </div>
    </section>

    <!-- 9 · Where the claims go -->
    <section class="view claims" :class="{ on: view === 9 }" :aria-hidden="view !== 9">
      <div class="wide">
        <h2 class="r" style="--i: 0">Where the claims go: the gate trades lucky guesses for abstention</h2>
        <div class="split6">
          <div class="left6">
            <Funnel :active="view === 9" />
            <table class="tbl r" style="--i: 6">
              <thead><tr><th>Per-class F1, retrieved</th><th>Support*</th><th>Contradict</th><th>No info</th></tr></thead>
              <tbody>
                <tr><td>S0 frozen lexical</td><td>~0.679</td><td>0.313</td><td>0.568</td></tr>
                <tr><td>S3 + class weighting and C</td><td>~0.632</td><td>0.403</td><td>0.482</td></tr>
                <tr class="hl"><td>S4 + two-stage gate</td><td>~0.580</td><td>0.259</td><td>0.634</td></tr>
              </tbody>
            </table>
            <p class="small r" style="--i: 7">*Derived from Macro-F1 minus the two reported classes.</p>
          </div>
          <div class="right6">
            <h3 class="r" style="--i: 2">Error accounting, S3 → S4 (300 claims)</h3>
            <table class="tbl acct r" style="--i: 3">
              <tbody>
                <tr v-for="r in accounting" :key="r.what">
                  <td>{{ r.what }}</td><td>{{ r.a }}</td><td class="arrow">→</td><td>{{ r.b }}</td>
                  <td class="d" :class="r.tone">{{ r.d }}</td>
                </tr>
              </tbody>
            </table>
            <p class="small r" style="--i: 4">Two traps. First, S4’s “retrieval errors” rose while its retrieval is identical: the gate stopped lucky guesses on wrong abstracts and the taxonomy relabels them. Second, the funnel punishes abstention, so 58 versus 79 does not mean the gate verifies worse.</p>
            <p class="small r" style="--i: 5">The gate cuts false verdicts by 62% and gives the best No info score of any system, but pays with Support and Contradict recall. Net effect on Macro-F1: none.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 10 · Why -->
    <section class="view why" :class="{ on: view === 10 }" :aria-hidden="view !== 10">
      <div class="wide">
        <h2 class="r" style="--i: 0">Why: four mechanisms, each with a number</h2>
        <div class="grid4">
          <article class="mech r" style="--i: 1; --c: #0F4C81">
            <h3><i>1</i>Text length against pooling</h3>
            <p>An abstract averages about 200 words, a sentence about 22. Averaging dilutes a rare decisive token (a gene name, a direction verb) over a long unit and keeps it in a short one.</p>
            <p class="meas">Same fastText: abstract MRR 0.578 (lexical 0.784), sentence MRR 0.709 (lexical 0.654). <em>Arora 2017</em></p>
          </article>
          <article class="mech r" style="--i: 2; --c: #0D9488">
            <h3><i>2</i>Same space or different space</h3>
            <p>LSA is an SVD of our own TF-IDF matrix: a smoothed lexical space whose errors are decorrelated from exact-match errors, so fusion adds information. Dense vectors have a different objective; their errors are topical.</p>
            <p class="meas">LSA alone −0.115 MRR, fused +0.019 on dev. <em>Thakur 2021 (BEIR)</em></p>
          </article>
          <article class="mech r" style="--i: 3; --c: #D97706">
            <h3><i>3</i>Selector and feature mismatch</h3>
            <p>Label features are lexical quantities computed on the selected sentences. When a dense ranker changes the selection, those numbers stop meaning “this is the matching sentence”.</p>
            <p class="meas">Proven in setting A: 0.657 → 0.623 with retrieval excluded. <em>MultiVerS 2022 drops this step</em></p>
          </article>
          <article class="mech r" style="--i: 4; --c: #64748b">
            <h3><i>4</i>Word-sense disambiguation</h3>
            <p>63% no overlap and 6% resolved, so expansion almost never fires.</p>
            <p class="meas">Lexical + WordNet reproduced the lexical ranking exactly. <em>Voorhees 1994</em></p>
          </article>
        </div>
        <div class="decouple r" style="--i: 5">
          <h3>The decoupling</h3>
          <p>Two retrievers spanning abstract MRR 0.739 → 0.758 both land Macro-F1 0.520, while 60 of the frozen system’s 124 errors are false verdicts on No info claims. On this dev set Macro-F1 is governed by abstention, which retrieval cannot fix. This refines Phase 1: retrieval was the main error source only among the 188 evidence claims. SciFact claims are written from the cited abstract, so term overlap is high and exact match is strong (Wadden 2020).</p>
        </div>
      </div>
    </section>

    <!-- 11 · Verdict -->
    <section class="view verdict" :class="{ on: view === 11 }" :aria-hidden="view !== 11">
      <div class="col">
        <h2 class="r" style="--i: 0">What Phase 3 established</h2>
        <div class="vb r" style="--i: 1; --c: #0D9488">
          <h3>Confirmed</h3>
          <ul>
            <li>Latent semantics in abstract retrieval: dev MRR 0.739 → 0.758, free downstream (Macro-F1 0.520 → 0.520, fully correct claims 79 → 81).</li>
            <li>In-domain and subword vectors handle gene-heavy claims far better than general ones (+0.39 MRR).</li>
          </ul>
        </div>
        <div class="vb r" style="--i: 2; --c: #D97706">
          <h3>Not confirmed</h3>
          <ul>
            <li>Dense vectors in sentence ranking did not replicate on dev and damaged verification: −0.065 Macro-F1.</li>
            <li>Semantic features added nothing to the interpretable labeler, a second phase in a row.</li>
            <li>The gate gave the best No info quality (0.634) but no gain in overall Macro-F1.</li>
            <li>WordNet expansion was inert (63% disambiguation failure).</li>
          </ul>
        </div>
        <div class="vb r" style="--i: 3; --c: #0F4C81">
          <h3>Recommended configuration</h3>
          <p>Lexical + LSA abstract retrieval, with the Phase 2 sentence ranker and labeler untouched. The frozen lexical pipeline remains our best end-to-end verifier on dev.</p>
        </div>
      </div>
    </section>

    <!-- 12 · Phase 4 -->
    <section class="view next" :class="{ on: view === 12 }" :aria-hidden="view !== 12">
      <div class="wide">
        <h2 class="r" style="--i: 0">Phase 4: transformers aimed at measured failures</h2>
        <div class="map">
          <div class="mrow r" style="--i: 1"><span class="from">Gene-type OOV 77.5%</span><span class="to">Subword, contextual encoder pretrained on scientific text: no OOV, context-aware sense.</span></div>
          <div class="mrow r" style="--i: 2"><span class="from">Selector and feature mismatch, proven in setting A</span><span class="to">Cross-encoder: one model attends over claim and sentence, so score and representation come from the same model.</span></div>
          <div class="mrow r" style="--i: 3"><span class="from">Negation and direction cues added nothing in two phases</span><span class="to">Learned entailment via cross-attention, which is what NLI-style fine-tuning learns.</span></div>
          <div class="mrow r" style="--i: 4"><span class="from">Hard sentence selection loses 9 to 13 labels</span><span class="to">Document-level joint model: score evidence and label together over the whole abstract.</span></div>
          <div class="mrow r" style="--i: 5"><span class="from">Gate objective mismatch: best No info, flat Macro-F1</span><span class="to">Three-class head with calibrated abstention, tuned on the end metric.</span></div>
        </div>
        <div class="plan r" style="--i: 6">
          <p><b>Same protocol.</b> Keep the train-selected lexical (+LSA) anchor, add a cross-encoder reranker, replace the label stage with a fine-tuned domain encoder, keep the frozen pipeline as the baseline. Select with nested cross-validation on train, freeze, score dev once. The field made the same move: VeriSci to MultiVerS, from pipeline to joint, contextual prediction.</p>
          <p><b>Beyond Phase 4: LLMs and RAG, same skeleton.</b> Retrieve, select, decide with an abstention exit. Our retrieval error maps to context recall, sentence error to context precision, interpretation error to faithfulness, a verdict on No info to hallucination on unanswerable queries. Phase 3 is the warning label: better retrieval did not improve the final decision, so we will evaluate grounding and abstention, not retrieval alone.</p>
        </div>
      </div>
    </section>

    <!-- 13 · Limitations -->
    <section class="view limits" :class="{ on: view === 13 }" :aria-hidden="view !== 13">
      <div class="wide">
        <h2 class="r" style="--i: 0">Limitations, stated before questions</h2>
        <ol class="lims">
          <li class="r" style="--i: 1"><b>Naming.</b>No semantic label-feature group was kept, so rung S3 is really “+ class weighting and C”.</li>
          <li class="r" style="--i: 2"><b>Interaction.</b>C was tuned without class weighting, then used with it; the grid spans only 0.452 to 0.472, so C = 0.1 is a noise-level choice.</li>
          <li class="r" style="--i: 3"><b>Fragile selection.</b>The gate’s train gain was +0.042 [+0.002, +0.081]. It did not transfer to dev.</li>
          <li class="r" style="--i: 4"><b>Boundary.</b>LSA at 500 dimensions was the top of the search grid.</li>
          <li class="r" style="--i: 5"><b>Small samples.</b>188 evidence claims, 209 sentence pairs, 45 gene-heavy. Dev intervals are about ±0.04 MRR.</li>
          <li class="r" style="--i: 6"><b>One dev set, used three times.</b>Test labels are hidden, so there is no untouched holdout; Phase 4 must lean on nested cross-validation.</li>
          <li class="r" style="--i: 7"><b>Two metrics, two stories.</b>The funnel punishes abstention; Macro-F1 rewards No info precision. The gate looks more contradictory than it is.</li>
          <li class="r" style="--i: 8"><b>Small audit.</b>The WordNet audit covers 71 words: indicative, not a full-corpus evaluation.</li>
        </ol>
        <p class="refs r" style="--i: 9">
          <b>References.</b> Wadden et al. 2020, SciFact (EMNLP) · Thakur et al. 2021, BEIR (NeurIPS D&amp;B) · Deerwester et al. 1990, LSA (JASIS) · Lesk 1986 (SIGDOC) · Voorhees 1994 (SIGIR) · Mikolov et al. 2013 · Pennington et al. 2014, GloVe (EMNLP) · Bojanowski et al. 2017, fastText (TACL) · Arora et al. 2017 (ICLR) · Cormack et al. 2009, RRF (SIGIR) · Devlin et al. 2019, BERT (NAACL) · Beltagy et al. 2019, SciBERT (EMNLP) · Lee et al. 2020, BioBERT · Cohan et al. 2020, SPECTER (ACL) · Wadden et al. 2022, MultiVerS (Findings of NAACL) · Lewis et al. 2020, RAG (NeurIPS) · Izacard and Grave 2021 (EACL)
        </p>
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
  top: 30px;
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

/* View plumbing: inactive views are fully hidden, never shown through */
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
  font-size: 38px;
  line-height: 1.1;
  font-weight: 650;
  letter-spacing: -0.026em;
}
h3 {
  margin: 0 0 6px;
  font-size: 19px;
  font-weight: 650;
}
.lede {
  margin: 0;
  max-width: 760px;
  font-size: 18px;
  line-height: 1.4;
  color: var(--muted);
}
.small {
  margin: 0;
  font-size: 15px;
  line-height: 1.42;
  color: var(--muted);
}
.small b, p b { color: var(--ink); font-weight: 650; }
em { font-style: normal; color: #5b6b80; font-size: 0.92em; }

/* Layout containers */
.col {
  position: absolute;
  left: 56px;
  top: 88px;
  width: 660px;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.wide {
  position: absolute;
  left: 56px;
  right: 56px;
  top: 84px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.blk { padding-left: 16px; border-left: 3px solid var(--c, #9fb6d0); }
.blk p { margin: 0; font-size: 15px; line-height: 1.42; color: var(--muted); }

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

/* 1 · Where we stand */
.recap .col { width: 700px; top: 92px; gap: 16px; }
.layers { list-style: none; margin: 0; padding: 0; display: grid; gap: 12px; }
.layers li { padding-left: 16px; border-left: 3px solid var(--c); display: grid; gap: 2px; }
.layers b { font-size: 18px; font-weight: 650; color: var(--c); }
.layers span { font-size: 15px; line-height: 1.4; color: var(--muted); }
.qs h3 { margin-bottom: 8px; }
.qs ol { list-style: none; margin: 0; padding: 0; display: grid; gap: 7px; }
.qs li { display: grid; grid-template-columns: 26px 1fr; align-items: baseline; font-size: 16px; line-height: 1.35; color: var(--ink); }
.qs i { font-family: 'Newsreader', Georgia, serif; font-style: normal; font-size: 22px; color: var(--cobalt); }

/* 2 · Toolbox */
.tools .col { width: 680px; gap: 14px; }
.toolbox { list-style: none; margin: 0; padding: 0; display: grid; gap: 0; }
.toolbox li { display: grid; grid-template-columns: 128px 1fr; gap: 14px; padding: 9px 0; border-top: 1px solid #dde4ee; }
.toolbox b { font-size: 16px; font-weight: 650; color: var(--cobalt); }
.toolbox span { font-size: 14.5px; line-height: 1.38; color: var(--muted); }
.arch { margin: 0; font-size: 14.5px; line-height: 1.42; color: var(--muted); }
code { font-family: ui-monospace, 'SF Mono', Menlo, monospace; font-size: 13px; color: var(--cobalt); }

/* 3 · Protocol */
.split2 { display: grid; grid-template-columns: 560px 1fr; gap: 56px; margin-top: 10px; }
.flow-slot { width: 560px; padding-top: 6px; }
.side2 { display: grid; gap: 16px; align-content: start; }
.side2 h3 { margin-bottom: 4px; font-size: 17px; }
.rule { list-style: none; margin: 4px 0 6px; padding: 0; display: grid; gap: 4px; }
.rule li { display: flex; align-items: baseline; gap: 10px; font-size: 14.5px; color: var(--muted); }
.rule li::before { content: ''; flex: none; width: 10px; height: 10px; border-radius: 50%; background: var(--c); transform: translateY(1px); }
.rule b { min-width: 76px; color: var(--ink); font-weight: 650; }
.note { font-size: 13.5px !important; }
.proof { display: grid; gap: 2px; }
.proof span { font-family: 'Newsreader', Georgia, serif; font-size: 40px; line-height: 1; color: var(--amber-ink); font-variant-numeric: tabular-nums; }

/* 4 · Audits */
.two { display: grid; grid-template-columns: 1fr 1fr; gap: 56px; margin-top: 6px; }
.panel { display: grid; gap: 14px; align-content: start; }
.panel h3 { margin: 0; font-size: 20px; }

/* 5 · Train signals */
.train .lede { margin-top: -2px; }
.chart-slot { height: 270px; width: 100%; }
.fuse { display: grid; grid-template-columns: repeat(3, 1fr); gap: 28px; margin-top: 2px; }
.fuse h3 { font-size: 17px; margin-bottom: 4px; }

/* 6 · Label stage */
.labels .lede { margin-top: -2px; }
.split3 { display: grid; grid-template-columns: 780px 1fr; gap: 40px; margin-top: 4px; }
.side3 { display: grid; gap: 20px; align-content: start; }
.side3 h3 { font-size: 17px; margin-bottom: 4px; }

/* 7 · Dev retrieval */
.split4 { display: grid; grid-template-columns: 700px 1fr; gap: 48px; margin-top: 2px; }
.left4 { display: grid; gap: 12px; align-content: start; }
.right4 { display: grid; gap: 12px; align-content: start; }
.right4 h3 { margin: 0; }
.right4 :deep(.bars li) { grid-template-columns: 110px 1fr 70px; }
.right4 :deep(.val) { font-size: 26px; }

/* tables */
.tbl { border-collapse: collapse; width: 100%; font-size: 14.5px; font-variant-numeric: tabular-nums; }
.tbl th { font-weight: 600; color: #5b6b80; text-align: right; padding: 3px 8px; font-size: 13px; }
.tbl th:first-child, .tbl td:first-child { text-align: left; }
.tbl td { padding: 4px 8px; text-align: right; color: var(--ink); border-top: 1px solid #dde4ee; }
.tbl td:first-child { color: var(--muted); }
.tbl .hl td { font-weight: 650; }
.tbl .bad { color: var(--amber-ink); font-weight: 700; }

/* 8 · Ladder */
.split5 { display: grid; grid-template-columns: 640px 1fr; gap: 40px; margin-top: 2px; }
.chart5 { height: 280px; }
.forest5 { display: grid; gap: 8px; align-content: start; }
.proof2 {
  margin-top: 2px;
  padding-left: 16px;
  border-left: 3px solid #d97706;
}
.proof2 p { margin: 0; font-size: 15.5px; line-height: 1.45; color: var(--muted); }
.proof2 .legend2 { margin-top: 6px; font-size: 13px; }

/* 9 · Where the claims go */
.split6 { display: grid; grid-template-columns: 700px 1fr; gap: 44px; margin-top: 4px; }
.left6 { display: grid; gap: 14px; align-content: start; }
.right6 { display: grid; gap: 10px; align-content: start; }
.right6 h3 { margin: 0; }
.acct td { padding: 5px 6px; }
.acct .arrow { color: #9aa9bc; padding: 5px 0; }
.acct .d { font-weight: 700; }
.acct .good { color: var(--teal-ink); }
.acct .warn { color: var(--amber-ink); }

/* 10 · Why */
.grid4 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px 40px; margin-top: 4px; }
.mech { padding-left: 16px; border-left: 3px solid var(--c); }
.mech h3 { display: flex; align-items: baseline; gap: 8px; font-size: 18px; }
.mech h3 i { font-family: 'Newsreader', Georgia, serif; font-style: normal; font-size: 24px; color: var(--c); }
.mech p { margin: 0 0 4px; font-size: 14.5px; line-height: 1.4; color: var(--muted); }
.mech .meas { color: var(--ink); font-weight: 500; }
.decouple { padding: 12px 18px; border-radius: 10px; background: #ffffff; border: 1px solid #dde4ee; }
.decouple h3 { margin-bottom: 4px; font-size: 17px; }
.decouple p { margin: 0; font-size: 14.5px; line-height: 1.42; color: var(--muted); }

/* 11 · Verdict */
.verdict .col { width: 680px; gap: 14px; }
.vb { padding-left: 16px; border-left: 3px solid var(--c); }
.vb h3 { color: var(--c); margin-bottom: 4px; }
.vb ul { margin: 0; padding-left: 18px; display: grid; gap: 4px; }
.vb li, .vb p { margin: 0; font-size: 15.5px; line-height: 1.38; color: var(--muted); }

/* 12 · Phase 4 */
.map { display: grid; gap: 0; margin-top: 4px; }
.mrow { display: grid; grid-template-columns: 330px 1fr; gap: 28px; padding: 9px 0; border-top: 1px solid #dde4ee; align-items: baseline; }
.from { font-size: 15.5px; font-weight: 650; color: var(--amber-ink); }
.to { font-size: 15px; line-height: 1.38; color: var(--muted); }
.plan { display: grid; grid-template-columns: 1fr 1fr; gap: 36px; margin-top: 6px; }
.plan p { margin: 0; font-size: 14px; line-height: 1.42; color: var(--muted); }

/* 13 · Limits */
.lims { list-style: none; margin: 6px 0 0; padding: 0; display: grid; grid-template-columns: 1fr 1fr; gap: 12px 48px; }
.lims li { padding-left: 16px; border-left: 3px solid #d97706; font-size: 15px; line-height: 1.4; color: var(--muted); }
.lims li:nth-child(even) { border-left-color: #0d9488; }
.lims b { display: block; font-size: 16.5px; font-weight: 650; color: var(--ink); }
.refs { margin: 8px 0 0; font-size: 11.5px; line-height: 1.5; color: #5b6b80; }

/* Position rail (vernier ticks) */
.rail {
  position: absolute;
  left: 50%;
  bottom: 14px;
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
