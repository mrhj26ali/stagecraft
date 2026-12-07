---
theme: seriph
title: VerifAI · Phase 3 · Semantic layer
info: |
  VerifAI (early stages). Scientific claim verification on SciFact.
  Phase 3: classical semantics (LSA, WordNet, static word vectors) on top of the lexical baseline.
layout: none
clicks: 13
canvasWidth: 1280
aspectRatio: 16/9
colorSchema: light
transition: none
drawings:
  enabled: false
fonts:
  sans: Hanken Grotesk
  serif: Newsreader
  weights: '400,500,600,700,800'
  italic: true
---

<!--
EDIT THESE TWO PROPS: author and github (shown under the 3D title on the hero view).
One slide, fourteen views. Press → / click to move the camera:
  0 hero · 1 where we stand · 2 toolbox · 3 protocol · 4 audits · 5 train signals ·
  6 train label stage · 7 dev retrieval · 8 dev ladder · 9 where claims go ·
  10 why · 11 verdict · 12 phase 4 · 13 limits and references
-->

<Phase3Stage
  :clicks="$clicks"
  author="Ali Merhej"
  github="github.com/mrhj26ali/verifai"
/>

<!--
Click 0 · Hero. VerifAI is in early stages; this is Phase 3, the semantic layer.
"The project is not 'build a verifier'. It is 'find out which kind of language knowledge
actually helps verification, and prove it with numbers'." Data: 5,183 abstracts, train 809,
dev 300, test 300 (labels hidden). Dev: 188 claims with evidence (124 Support, 64 Contradict) + 112 No info.

Click 1 · Where we stand. Phase 1 lexical: label Macro-F1 0.521 full pipeline; 60 of 112 No info claims got a verdict.
Phase 2 syntax: no effect on train (best +0.011 MRR [-0.007, +0.028]; best +0.016 F1 [-0.008, +0.041]);
on dev 0.503 -> 0.520, +0.017 [-0.020, +0.054]. Parse audit: 233 PROPN, 73 NOUN, 3 INTJ, 2 ADJ for gene-like tokens;
NER labels genes as ORG (TNFAIP3, RhoA); hand-built grammar 98/200 no parse, 84% of the rest ambiguous.
"We are exhausting the non-transformer semantic toolbox first. That is what makes the Phase 4 argument
evidence-based rather than a fashion choice."

Click 2 · Toolbox. Six signals, one interface: abstract_scores(claims) over all 5,183 abstracts and
sentence_scores(claim, doc). Lexical is the anchor (TF-IDF stemmed unigrams for abstracts, plus bigrams for sentences);
lsa, dense_glove, dense_scifact_w2v, dense_scifact_ft, wordnet. HybridScorer = weighted z-score or RRF over any subset.
FeatureBuilder = similarity + negation + direction + semantic scores + WordNet clues + gate signals.
Labelers: three-way logistic regression, or two-stage gate then polarity.
"Adding semantics is a controlled experiment: we change one component and re-measure. Nothing else moves."

Click 3 · Protocol. Select on train (5-fold CV, paired bootstrap), freeze to a write-once file, score dev once, never use test.
Settings A and B always together. Verdict rule: interval entirely above 0 keep, entirely below worse, crossing 0 no effect.
Populations: 505 train / 188 dev claims with evidence; 564 train / 209 dev sentence pairs.
Validity: abstract Top-1 0.633 -> 0.6330, MRR 0.739 -> 0.7394; sentence Top-1 0.498 -> 0.4976, Top-3 0.804 -> 0.8038,
MRR 0.670 -> 0.6704; label accuracy 0.587 -> 0.5867, Macro-F1 0.520 -> 0.5200; largest difference 0.00045.
"Before claiming any semantic effect we proved the rebuild reproduces the previous phase to rounding."

Click 4 · Audits. Audit 1 on 13,748 tokens / 3,408 types. Token OOV: GloVe 6.97%, word2vec and fastText 4.79%.
Type OOV: 18.16% vs 12.94%. Usable tokens: 93.0% / 95.2% / 100.0%. Gene-type OOV: 77.5% / 26.8% / 26.8%.
Lemmatizing: 6.97% -> 5.33% OOV overall, genes still ~76%. "This audit predicts the gene-heavy result before we run it."
Audit 2: 71 words; no_overlap 45 (63%), monosemous 12 (17%), unknown 10 (14%), lesk 4 (6%).
Voorhees predicted this in 1994.

Click 5 · Train signals. Abstracts (505): lexical MRR 0.784; lsa 0.669 (-0.115), word2vec 0.609 (-0.175),
fastText 0.578 (-0.206), GloVe 0.320 (-0.464), wordnet 0.784 (-0.000), all worse except WordNet no effect.
Sentences (564): lexical 0.654; fastText 0.709 (+0.054 keep), word2vec 0.672 (+0.044 keep), lsa 0.663 (+0.009),
GloVe 0.609 (-0.018), wordnet 0.652 (-0.003), no effect. "Semantics is not good or bad: its value depends on
the length of the text unit." Mixing: abstracts lexical 0.7 + lsa 0.3 (z-score) 0.793 vs 0.784 +0.0087 [+0.0005, +0.0174];
sentences lexical 0.3 + fastText 0.7 (RRF) 0.718 vs 0.654 +0.0632 [+0.0395, +0.0867]. Remember its size; we look for it on dev.

Click 6 · Label stage. Baseline 0.469. Feature groups all no effect. C: 0.01 -> 0.452, 0.1 -> 0.472, 1 -> 0.469, 10 -> 0.466.
Architecture: three-way 0.472; class-weighted 0.475; gate 0.474; gate + class-weighted 0.514 (+0.042 [+0.002, +0.081], keep).
"That margin is fragile. Flag it now, because it matters on dev."

Click 7 · Dev retrieval. Abstracts: lexical 63.3 / 83.0 / 92.6 / 0.739; + LSA 66.5 / 83.0 / 93.1 / 0.758, +0.019 [+0.006, +0.032].
Sentences: lexical 49.8 / 80.4 / 0.670; + fastText 46.9 / 80.4 / 0.663, -0.007 [-0.049, +0.033].
"The clearest generalisation failure we have measured, and exactly why selection happens on train and dev is scored once."
Gene-heavy: 45 claims (143 do not). MRR GloVe 0.175 / 0.261, word2vec 0.562 / 0.527, fastText 0.569 / 0.531.
In-domain advantage +0.270 ordinary, +0.394 gene-heavy. "A resource finding, not a retrieval win."

Click 8 · Ladder. S0 frozen lexical; S1 + semantic abstracts; S2 + semantic sentences; S3 + class weighting and C; S4 + two-stage gate.
abs MRR 0.739 / 0.758 x4. Acc(A) 0.657, 0.657, 0.623, 0.617, 0.587. F1(A) 0.587, 0.587, 0.533, 0.582, 0.524.
Acc(B) 0.587, 0.590, 0.537, 0.537, 0.547. F1(B) 0.520, 0.520, 0.455, 0.506, 0.491. Correct 79, 81, 72, 71, 58 of 188.
"S2 is significantly worse, and it is worse in setting A where retrieval is excluded by construction. This is the finding of the phase."

Click 9 · Where claims go. Funnel S0 188-119-99-79; S1 188-125-104-81; S2 188-125-104-72; S4 188-125-104-58.
Per-class F1: S0 ~0.679 / 0.313 / 0.568; S3 ~0.632 / 0.403 / 0.482; S4 ~0.580 / 0.259 / 0.634 (Support derived).
S3 -> S4: false verdicts 71 -> 27, correct 161 -> 164, retrieval error 26 -> 51 (reclassified), sentence 9 -> 12, interpretation 33 -> 46.
"The gate buys the best No info score of any system and cuts false verdicts by 62%, but pays with Support and Contradict recall."

Click 10 · Why. Four mechanisms. Literature predicts it: BEIR (sparse lexical matches or beats many dense retrievers zero-shot on
SciFact), SciFact (claims written from the cited abstract), Voorhees 1994, Arora 2017 (SIF best for general, IDF best for in-domain here),
MultiVerS 2022 (full-document, joint rationale + label). "Our negative results are the published behaviour of these method families."

Click 11 · Verdict. Confirmed, not confirmed, recommended configuration.

Click 12 · Phase 4 and beyond. Each transformer component is aimed at a measured failure. Strong SciFact systems: lexical first stage plus
neural reranker; VeriSci (RoBERTa rationale -> label); MultiVerS (Longformer, joint); SciBERT, BioBERT, PubMedBERT, SPECTER.
Caution: published nDCG@10 on the SciFact test split is not comparable with our MRR. RAG axes: context recall, context precision,
faithfulness, hallucination on unanswerable queries (Lewis 2020; Izacard and Grave 2021).

Click 13 · Limits. State these before Q&A; references are on the slide.
-->
