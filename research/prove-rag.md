---
layout: research
title: PROVE-RAG
number: "02"
permalink: /research/prove-rag/
description: "Exploring how evidence reliability, provenance and uncertainty can inform decisions in agentic retrieval-augmented generation."
subtitle: "When should an AI agent answer, retrieve more information, or question its evidence?"
status: "Manuscript under review · IEEE TKDE"
tags:
  - Agentic RAG
  - Evidence reliability
  - Data provenance
  - Agentic decision-making
disclaimer: "This article is based on a revised manuscript currently under review at IEEE Transactions on Knowledge and Data Engineering (TKDE). The findings are preliminary and have not yet been formally accepted for publication. The controlled agentic experiments evaluate action selection and document usage, rather than real-world answer accuracy."
---

<!-- Keep this draft private until review anonymity and co-author approval are confirmed. -->

<style>
.research-detail:has(.prove-article) { max-width: 1050px; }
.prove-article { --pr-dark: #1b3031; --pr-accent: #954832; --pr-sage: #e5ebe3; --pr-line: #d9ddd6; color: var(--muted, #66706e); }
.prove-article p { text-align: left; hyphens: none; }
.prove-article h2 { font-size: clamp(27px, 3.5vw, 38px); margin: 58px 0 22px; line-height: 1.2; }
.prove-article strong { color: var(--ink, #202c2e); }
.prove-article .pr-lead { font-size: clamp(18px, 2vw, 21px); line-height: 1.75; color: var(--ink, #202c2e); }
.prove-article .pr-kicker { display: block; font: 600 11px/1.5 var(--mono, monospace); letter-spacing: .12em; text-transform: uppercase; color: var(--pr-accent); margin-bottom: 12px; }
.prove-article .pr-split { display: grid; grid-template-columns: minmax(0,1fr) minmax(0,1fr); gap: 28px; align-items: center; margin: 28px 0; }
.prove-article .pr-figure { margin: 30px 0; padding: clamp(12px,2vw,22px); border: 1px solid var(--pr-line); background: #fffefa; }
.prove-article .pr-split .pr-figure { margin: 0; }
.prove-article .pr-figure img { width: 100%; height: auto; margin: 0 auto 13px; display: block; }
.prove-article .pr-figure a { display: block; }
.prove-article .pr-figure figcaption { text-align: left; font-size: 13px; line-height: 1.55; color: #66706e; }
.prove-article .pr-figure figcaption strong { color: var(--pr-accent); }
.prove-article .pr-callout { background: var(--pr-dark); color: #e0e8df; padding: clamp(24px,4vw,42px); margin: 32px 0; }
.prove-article .pr-callout .pr-kicker { color: #d9b89b; }
.prove-article .pr-callout p { color: #f4f1e8; font: 400 clamp(23px,3vw,33px)/1.45 var(--serif, Georgia, serif); margin: 0; }
.prove-article .pr-steps { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 12px; margin: 28px 0; }
.prove-article .pr-step { border: 1px solid var(--pr-line); background: #fffefa; padding: 20px; }
.prove-article .pr-step b { display: block; color: var(--pr-dark); margin-bottom: 7px; }
.prove-article .pr-step p { font-size: 14px; line-height: 1.6; margin: 0; }
.prove-article .pr-table-wrap { overflow-x: auto; margin: 25px 0 12px; border: 1px solid var(--pr-line); }
.prove-article table { width: 100%; border-collapse: collapse; background: #fffefa; font-size: 14px; font-variant-numeric: tabular-nums; }
.prove-article th, .prove-article td { padding: 12px 15px; border-bottom: 1px solid var(--pr-line); text-align: left; }
.prove-article th { background: var(--pr-sage); color: var(--pr-dark); font-weight: 600; }
.prove-article td:not(:first-child), .prove-article th:not(:first-child) { text-align: right; white-space: nowrap; }
.prove-article tr:last-child td { border-bottom: 0; }
.prove-article .pr-note { font-size: 13px; line-height: 1.65; }
.prove-article .pr-positive { color: #346952; font-weight: 600; }
.prove-article .pr-negative { color: #954832; }
.prove-article .pr-end { border-top: 1px solid var(--pr-line); margin-top: 42px; padding-top: 23px; }
.prove-article .pr-end p { font-size: 14px; margin: 9px 0; }
@media(max-width:700px) {
  .prove-article .pr-split { grid-template-columns: 1fr; gap: 16px; }
  .prove-article .pr-steps { grid-template-columns: 1fr; }
  .prove-article h2 { margin-top: 40px; }
  .prove-article th, .prove-article td { padding: 10px; }
}

.prove-article .pr-overview img { max-width: 290px; }
.prove-article .pr-states { grid-template-columns: repeat(2,minmax(0,1fr)); }
.prove-article .pr-state-action { display: block; color: var(--pr-accent); font-weight: 600; font-size: 13px; margin-top: 10px; }
@media(max-width:700px) { .prove-article .pr-states { grid-template-columns: 1fr; } }
</style>

<div class="prove-article" markdown="1">

<p class="pr-lead">Something I keep coming back to in my research is the difference between having information and being in a position to act on it. Giving a language model access to external knowledge seems like a natural way to make its responses more reliable. But what happens when the information it retrieves is itself incomplete, conflicting or outdated?</p>

In [BRIDGE]({{ '/research/bridge/' | relative_url }}), we explored whether medical language models carry an internal signal of insufficient patient-specific evidence. With PROVE-RAG, I wanted to look at evidence from the perspective of an agent that can search for information, evaluate it and decide what to do next.

## 01. Finding relevant information is not always enough

<div class="pr-split">
  <div markdown="1">
Imagine asking an AI assistant about the current eligibility requirements for a scholarship. It finds two documents: one says the minimum GPA is 3.5, and the other says it is 3.7. Both are relevant to the question, but which one should the agent rely on?

Perhaps they refer to different scholarship categories. Perhaps one is an official revision of the other. Or perhaps there is a genuine disagreement between the sources. Simply retrieving more documents may not address the particular problem.

This is what interests me about agentic retrieval-augmented generation (RAG). The agent has to decide not just what to say, but whether it is ready to say anything at all.
  </div>
  <figure class="pr-figure pr-overview">
    <a href="{{ '/assets/images/research/prove-rag/fig1.png' | relative_url }}"><img src="{{ '/assets/images/research/prove-rag/fig1.png' | relative_url }}" alt="Compact PROVE-RAG overview connecting evidence assessment to four agentic actions" loading="lazy"></a>
    <figcaption><strong>Figure 1.</strong> The original manuscript overview: assess retrieved evidence before choosing an action.</figcaption>
  </figure>
</div>

Rather than treating evidence as simply adequate or inadequate, we distinguish four conditions, each associated with a different action.

<div class="pr-steps pr-states">
  <div class="pr-step"><span class="pr-kicker">01 / Sufficient</span><b>Enough support</b><p>The evidence supports the requested answer without a known unresolved conflict or currency issue.</p><span class="pr-state-action">Answer →</span></div>
  <div class="pr-step"><span class="pr-kicker">02 / Insufficient</span><b>Missing support</b><p>Information necessary to answer the question is absent.</p><span class="pr-state-action">Retrieve more →</span></div>
  <div class="pr-step"><span class="pr-kicker">03 / Contradicted</span><b>Incompatible claims</b><p>Sources disagree about the same subject, scope and time.</p><span class="pr-state-action">Flag conflict →</span></div>
  <div class="pr-step"><span class="pr-kicker">04 / Superseded</span><b>Replaced information</b><p>A trustworthy update relationship establishes that earlier evidence has been replaced or invalidated.</p><span class="pr-state-action">Verify currency →</span></div>
</div>

## 02. Turning the question into a research problem

One of the things I find interesting about this problem is that some evidence states cannot always be inferred from text alone. Imagine showing a classifier the same policy document twice. In one case the policy remains in force; in the other it has been officially withdrawn. Without access to that source history, the classifier sees exactly the same input.

We formalised this as a conditional non-identifiability result for supersession. A deterministic text-only classifier cannot assign different labels to identical inputs. This gives us a reason to explicitly represent provenance — the origin, history and relationships of information — rather than simply expecting a larger language model to resolve every ambiguity.

We designed an evidence schema that keeps the question, retrieved passages and available source metadata separate from training supervision. It can represent attribution, version and update relationships when observed; unavailable fields remain unknown. Gold answers, labels and target actions are excluded from inference-time inputs.

<figure class="pr-figure">
  <a href="{{ '/assets/images/research/prove-rag/fig2.png' | relative_url }}"><img src="{{ '/assets/images/research/prove-rag/fig2.png' | relative_url }}" alt="PROVE-RAG architecture from retrieval and evidence schema construction through four-state assessment, action selection and generation" loading="lazy"></a>
  <figcaption><strong>Figure 2.</strong> The PROVE-RAG architecture. The evidence-state assessment layer sits between retrieval and generation, guiding the agent toward a state-specific action. The graph-ready schema is an intermediate representation, not a graph neural network.</figcaption>
</figure>

## 03. Building an experiment around evidence states

To evaluate the detector, we constructed a four-state benchmark using HotpotQA and MuSiQue for multi-hop evidence, ConfRAG for conflicting references, and WikiFactDiff for snapshot-based factual updates. For multi-hop questions, we created paired views by editing answer-supporting content while holding the question and number of evidence units fixed.

<div class="pr-steps">
  <div class="pr-step"><span class="pr-kicker">Step 01</span><b>Construct</b><p>Create evidence views with different support, conflict and snapshot conditions.</p></div>
  <div class="pr-step"><span class="pr-kicker">Step 02</span><b>Partition</b><p>Group related records by family before splitting to reduce leakage from related examples.</p></div>
  <div class="pr-step"><span class="pr-kicker">Step 03</span><b>Audit</b><p>Inspect label quality and shared content, and compare models on matched cohorts.</p></div>
</div>

This yielded 11,977 training examples, 963 validation examples and 1,023 reserved test examples. The reported mixed-source classification results are development estimates. We also audited shared content between training and validation, and excluding 24 affected validation families left the main seed-11 results unchanged to four decimal places.

I find benchmark construction particularly important here. Editing an answer-bearing sentence does not guarantee that all support has disappeared; another passage may still contain the answer. Our reviewed, AI-assisted checks exposed this issue, so we treat the constructed labels as silver rather than independently adjudicated ground truth.

## 04. Does adding structural evidence help?

We compared a text-only RoBERTa classifier with a version that also received eight evidence-set descriptors, including source diversity, passage lengths, duplication, overlap and evidence count. The models shared the same encoder, training data and five random seeds, allowing us to isolate the contribution of the added features.

<div class="pr-split">
  <div markdown="1">
<div class="pr-table-wrap">
<table aria-label="Matched validation macro F1"><thead><tr><th>Model</th><th>Macro-F1</th></tr></thead><tbody>
<tr><td>Text-only RoBERTa</td><td>0.7311</td></tr>
<tr><td>Text + eight features</td><td><strong>0.7330</strong></td></tr>
<tr><td>Mean difference</td><td>+0.0019</td></tr>
</tbody></table>
</div>
<p class="pr-note">Five-seed mean macro-F1 on the 963-case silver validation cohort. Macro-F1 weights the four states equally.</p>
The augmented model improved in four of five runs, with insufficient-state F1 rising from 0.6990 to 0.7153 on average. The aggregate gain was small, however, and uncertainty intervals included zero.
  </div>
  <figure class="pr-figure">
    <a href="{{ '/assets/images/research/prove-rag/fig3.png' | relative_url }}"><img src="{{ '/assets/images/research/prove-rag/fig3.png' | relative_url }}" alt="Five paired training seeds comparing text-only and feature-fusion macro-F1, showing a small mean difference" loading="lazy"></a>
    <figcaption><strong>Figure 3.</strong> Matched five-seed results from the manuscript. Structural features provide a modest, uncertain improvement.</figcaption>
  </figure>
</div>

We also compared against supervised context-quality and lexical baselines. On the overlap-filtered development cohort, the RAGAS-inspired context-quality classifier reached 0.7077 macro-F1, against 0.7280 for text-only RoBERTa and 0.7331 for feature fusion.

What I take away from these experiments is that describing how evidence is organised is different from knowing whether it is valid. A count of passages, for example, tells us something about the evidence set, but it cannot establish that a source has been officially replaced.

## 05. Looking beyond the classification score

The result that made me think most carefully about our evaluation was contradiction detection. Both main classifiers recognised all 155 ConfRAG validation contradictions. But a source-only classifier already achieved 0.5833 macro-F1 across the four states, suggesting that the construction of the benchmark itself offered predictive cues.

We tested frozen text-only and metadata-aware detectors on an external dataset, WikiContradict, to examine whether that apparent ability transferred.

<div class="pr-table-wrap">
<table aria-label="Contradiction detection within and outside the benchmark"><thead><tr><th>Evaluation</th><th>Conflicts detected</th></tr></thead><tbody>
<tr><td>ConfRAG validation (text-only / feature fusion)</td><td>155 / 155 each</td></tr>
<tr><td>WikiContradict (text-only / metadata-aware)</td><td>0 / 191 each</td></tr>
<tr><td>WikiContradict (separate pretrained NLI verifier)</td><td>115 / 191</td></tr>
</tbody></table>
</div>
<p class="pr-note">These are recall counts on conflict-labelled examples, not overall accuracy or specificity. The standalone NLI verifier also flagged 35 of 100 sufficient-labelled controls from a separate distribution and was not integrated into the evaluated controller.</p>

The external result gives us a much clearer direction than the perfect within-benchmark score alone. A dedicated semantic verifier recognised 60.2% of the external conflicts, suggesting a possible role for modular verification alongside evidence-state classification.

We also isolated temporal information in controlled scenarios by keeping fact texts fixed and changing only date markers. Text-only and masked-date models scored 0.3333 and 0.3405 macro-F1, respectively, while visible dates enabled perfect classification — as did a deterministic date rule. This demonstrates the value of the available temporal cue in that setting, rather than verification of real-world document histories.

<div class="pr-callout"><span class="pr-kicker">The central insight</span><p>Retrieving relevant information, understanding what that information supports, and deciding what to do with it are three different problems.</p></div>

## 06. From evidence assessment to agentic decisions

The part of PROVE-RAG that I find most promising is what happens after the assessment. If an agent knows only that evidence is inadequate, it may send every problematic case through the same retrieval operation. But missing information and an unresolved conflict do not necessarily require the same response.

We investigated this through a controlled one-pass policy study with 724 scenarios, balanced across the four evidence states. All policies used the same TF–IDF candidate ranking. The four-state policy used a separately trained controlled-scenario detector rather than the mixed-source classifier.

<figure class="pr-figure">
  <a href="{{ '/assets/images/research/prove-rag/fig4.png' | relative_url }}"><img src="{{ '/assets/images/research/prove-rag/fig4.png' | relative_url }}" alt="Two bar charts comparing target action agreement and documents retrieved per case for naive, binary, four-state and oracle policies" loading="lazy"></a>
  <figcaption><strong>Figure 4.</strong> Original controlled routing results. Four-state routing matches the scenario-defined actions and uses fewer retrieved documents than binary gating.</figcaption>
</figure>

The four-state policy retrieved an average of 2.15 documents per case, compared with 3.72 for binary gating — **42.1% fewer documents**. It also achieved 100% agreement with the specified actions, compared with 50% for the binary policy. Instead of indiscriminately retrieving more, it could flag a conflict or perform a date-constrained lookup.

The scenarios were rule-solvable by design, so this experiment isolates the value of the state-to-action interface under controlled conditions. It measures routing and document usage, not generated-answer correctness or the reliability of a deployed multi-round agent.

For me, this is where the framework becomes more than a classification problem. We can evaluate whether the distinctions we make about evidence actually change the way an agent operates.

## 07. Where I would like to take this next

I'd like to investigate a more modular approach to evidence assessment, combining semantic conflict verification with verified source-update relationships and calibrated uncertainty. The next challenge is to test these components on independently validated evidence states and to understand how imperfect predictions affect downstream decisions in a multi-round agent, particularly when evidence issues overlap or provenance is missing.

## 08. What PROVE-RAG means to my broader research

Working on this project has made me think more carefully about how we evaluate the decisions AI systems make. In BRIDGE, we separated the ability to read a signal from the ability to use it to improve behaviour. In PROVE-RAG, a similar distinction emerges between retrieving information, assessing its condition and acting on that assessment.

What connects these projects for me is an interest in identifying the conditions under which an AI system might produce an unreliable response, and using that understanding to guide what it does next. I would like to keep exploring systems that can recognise when they are ready to answer, when they need to investigate further and when the available evidence simply does not justify a conclusion.

<div class="pr-end" markdown="1">
<span class="pr-kicker">Research details</span>

**Manuscript:** PROVE-RAG: Provenance-Aware Evidence-State Assessment for Trustworthy Agentic Retrieval-Augmented Generation

**Status:** Revised manuscript under review at IEEE Transactions on Knowledge and Data Engineering (TKDE).

**Related research:** [BRIDGE — detecting evidence insufficiency in medical language models]({{ '/research/bridge/' | relative_url }}).
</div>

</div>
