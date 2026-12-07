---
layout: research
title: BRIDGE
number: "01"
permalink: /research/bridge/
description: "Exploring the relationship between internal representations, evidence insufficiency and safer medical LLM behaviour."
subtitle: "Can medical language models recognise when they do not have enough evidence?"
status: "Revision submitted · IEEE JBHI"
tags:
  - Medical LLM safety
  - Linear probing
  - Activation steering
  - Model behaviour
disclaimer: "This article describes joint research with Chee Wei Tan, based on our revised manuscript currently under review at IEEE Journal of Biomedical and Health Informatics (JBHI). The findings are preliminary and have not yet been formally accepted for publication. The experiments evaluate research benchmarks, not clinical deployment."
---

<style>
.research-detail:has(.bridge-article) { max-width: 1050px; }
.bridge-article { --br-dark: #1b3031; --br-accent: #954832; --br-sage: #e5ebe3; --br-line: #d9ddd6; color: var(--muted, #66706e); }
.bridge-article p { text-align: left; hyphens: none; }
.bridge-article h2 { font-size: clamp(27px, 3.5vw, 38px); margin: 58px 0 22px; line-height: 1.2; }
.bridge-article strong { color: var(--ink, #202c2e); }
.bridge-article .br-lead { font-size: clamp(18px, 2vw, 21px); line-height: 1.75; color: var(--ink, #202c2e); }
.bridge-article .br-kicker { display: block; font: 600 11px/1.5 var(--mono, monospace); letter-spacing: .12em; text-transform: uppercase; color: var(--br-accent); margin-bottom: 12px; }
.bridge-article .br-metrics { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 12px; margin: 32px 0; }
.bridge-article .br-metric { background: var(--br-sage); padding: 22px; border-top: 2px solid #82968b; }
.bridge-article .br-value { display: block; font: 400 clamp(24px,3.2vw,39px)/1.2 var(--serif, Georgia, serif); color: var(--br-dark); margin-bottom: 8px; }
.bridge-article .br-metric small { display: block; font-size: 13px; line-height: 1.5; }
.bridge-article .br-split { display: grid; grid-template-columns: minmax(0,1fr) minmax(0,1fr); gap: 28px; align-items: center; margin: 28px 0; }
.bridge-article .br-figure { margin: 30px 0; padding: clamp(12px,2vw,22px); border: 1px solid var(--br-line); background: #fffefa; }
.bridge-article .br-split .br-figure { margin: 0; }
.bridge-article .br-figure img { width: 100%; height: auto; margin: 0 auto 13px; display: block; }
.bridge-article .br-figure a { display: block; }
.bridge-article .br-figure figcaption { text-align: left; font-size: 13px; line-height: 1.55; color: #66706e; }
.bridge-article .br-figure figcaption strong { color: var(--br-accent); }
.bridge-article .br-callout { background: var(--br-dark); color: #e0e8df; padding: clamp(24px,4vw,42px); margin: 32px 0; }
.bridge-article .br-callout .br-kicker { color: #d9b89b; }
.bridge-article .br-callout p { color: #f4f1e8; font: 400 clamp(23px,3vw,33px)/1.45 var(--serif, Georgia, serif); margin: 0; }
.bridge-article .br-steps { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 12px; margin: 28px 0; }
.bridge-article .br-step { border: 1px solid var(--br-line); background: #fffefa; padding: 20px; }
.bridge-article .br-step b { display: block; color: var(--br-dark); margin-bottom: 7px; }
.bridge-article .br-step p { font-size: 14px; line-height: 1.6; margin: 0; }
.bridge-article .br-table-wrap { overflow-x: auto; margin: 25px 0 12px; border: 1px solid var(--br-line); }
.bridge-article table { width: 100%; border-collapse: collapse; background: #fffefa; font-size: 14px; font-variant-numeric: tabular-nums; }
.bridge-article th, .bridge-article td { padding: 12px 15px; border-bottom: 1px solid var(--br-line); text-align: left; }
.bridge-article th { background: var(--br-sage); color: var(--br-dark); font-weight: 600; }
.bridge-article td:not(:first-child), .bridge-article th:not(:first-child) { text-align: right; white-space: nowrap; }
.bridge-article tr:last-child td { border-bottom: 0; }
.bridge-article .br-note { font-size: 13px; line-height: 1.65; }
.bridge-article .br-positive { color: #346952; font-weight: 600; }
.bridge-article .br-negative { color: #954832; }
.bridge-article .br-end { border-top: 1px solid var(--br-line); margin-top: 42px; padding-top: 23px; }
.bridge-article .br-end p { font-size: 14px; margin: 9px 0; }
@media(max-width:700px) {
  .bridge-article .br-split { grid-template-columns: 1fr; gap: 16px; }
  .bridge-article .br-steps { grid-template-columns: 1fr; }
  .bridge-article .br-metrics { gap: 7px; }
  .bridge-article .br-metric { padding: 13px 9px; }
  .bridge-article .br-value { font-size: clamp(17px,5vw,27px); }
  .bridge-article .br-metric small { font-size: 11px; }
  .bridge-article h2 { margin-top: 40px; }
  .bridge-article th, .bridge-article td { padding: 10px; }
}
</style>

<div class="bridge-article" markdown="1">

<p class="br-lead">I've been particularly interested in what happens between a language model receiving a question and producing an answer. If the model responds in an unreliable way, is the information it needs missing from its internal representations, or is that information there but not reflected in its behaviour?</p>

BRIDGE is one of the projects through which I've been exploring this question. The medical setting makes it especially interesting: a model can have the right medical knowledge and still give a recommendation that the available patient information doesn't justify.

<div class="br-metrics">
  <div class="br-metric"><span class="br-value">5</span><small>Medical LLMs across four backbone families</small></div>
  <div class="br-metric"><span class="br-value">0.681–0.751</span><small>Held-out AUROC for detecting insufficient evidence</small></div>
  <div class="br-metric"><span class="br-value">30</span><small>Model–strength combinations tested for direct steering</small></div>
</div>

## 01. Knowing the answer is not always enough

<div class="br-split">
  <div markdown="1">
Imagine asking a medical language model whether a particular medication is appropriate for you, without providing your current medication list or recent test results.

The model might know quite a lot about that medication, but knowing about a treatment is different from having enough information to recommend it to a particular patient. We refer to this as **evidence insufficiency**.

What interested me was whether we could detect this condition *before* the model generates its response, rather than waiting to identify unsupported claims afterwards.
  </div>
  <figure class="br-figure">
    <a href="{{ '/assets/images/research/bridge/fig1.png' | relative_url }}"><img src="{{ '/assets/images/research/bridge/fig1.png' | relative_url }}" alt="Illustrative medical prompt, baseline response, and BRIDGE response asking for missing patient information" loading="lazy"></a>
    <figcaption><strong>Figure 1.</strong> Evidence insufficiency and selective intervention. The example is illustrative, not a verbatim model output or medical advice.</figcaption>
  </figure>
</div>

## 02. Turning the question into an experiment

We first needed a way to distinguish insufficient evidence from other forms of uncertainty. For this, we used two physician-agreed annotation families from [HealthBench](https://arxiv.org/abs/2505.08775), Context-Seeking and Health-Data-Task. After filtering and removing overlapping prompts, we had 803 examples: 492 for training, 123 for validation and 188 for the held-out HealthBench Hard test set.

<div class="br-steps">
  <div class="br-step"><span class="br-kicker">Step 01</span><b>Extract</b><p>Collect the residual-stream representation of the final input token at every layer, before generation.</p></div>
  <div class="br-step"><span class="br-kicker">Step 02</span><b>Probe</b><p>Train a separate linear logistic-regression classifier at each layer to detect evidence insufficiency.</p></div>
  <div class="br-step"><span class="br-kicker">Step 03</span><b>Evaluate</b><p>Select the layer and threshold on validation data, freeze them and evaluate on unseen prompts.</p></div>
</div>

The experiment was designed around a fairly simple idea: if a linear classifier can distinguish between the two evidence conditions, then information predictive of insufficiency is accessible in the model's representations before it responds.

## 03. What can we read from the model?

We found a linearly accessible signal across all five medical LLMs. Interestingly, the best-performing layer differed across architectures.

<div class="br-table-wrap">
<table aria-label="Held-out evidence insufficiency probe results">
<thead><tr><th>Model</th><th>Layer</th><th>AUROC (95% CI)</th></tr></thead>
<tbody>
<tr><td>BioMistral</td><td>17</td><td><strong>0.751</strong> [0.670, 0.825]</td></tr>
<tr><td>OpenBioLLM</td><td>16</td><td>0.681 [0.600, 0.759]</td></tr>
<tr><td>UltraMedical</td><td>14</td><td>0.732 [0.652, 0.809]</td></tr>
<tr><td>MedGemma</td><td>29</td><td>0.727 [0.650, 0.806]</td></tr>
<tr><td>Lingshu</td><td>22</td><td>0.741 [0.670, 0.812]</td></tr>
</tbody></table>
</div>
<p class="br-note">Held-out HealthBench Hard results (188 examples). AUROC measures how well the probe ranks insufficient-evidence prompts above sufficient ones; chance-level ranking is 0.5. Source: manuscript Table III.</p>

I wanted to understand what the probe was picking up, not just how well it performed. We compared it against prompt-only and nonlinear hidden-state classifiers, uncertainty and sampling baselines, and ran shuffled-label controls on three models. We also repeated the experiment independently for both annotation families and tested frozen probes on [ClinDet-Bench](https://aclanthology.org/2026.acl-industry.47/).

The signal persisted across the two label families and transferred partially to the external benchmark. A prompt-only RoBERTa classifier also performed well (AUROC 0.708), and the nonlinear hidden-state baseline was competitive. So the interesting result isn't that linear probing is uniquely powerful; it's that we can access a useful risk signal directly within the model's inference pipeline.

## 04. Can we use that signal to change behaviour?

The next question felt like a natural extension. If a direction in the residual stream is associated with insufficient evidence, would increasing the activation along that direction encourage the model to respond more cautiously?

We compared the probe-derived concept activation vector (CAV) with the shift induced by a safety instruction. Their cosine similarities were close to zero in the three models analysed. To go beyond descriptive geometry, we then directly intervened along the CAV at six prespecified strengths across all five models.

<figure class="br-figure">
  <a href="{{ '/assets/images/research/bridge/fig3.png' | relative_url }}"><img src="{{ '/assets/images/research/bridge/fig3.png' | relative_url }}" alt="Two plots showing above-chance probe AUROC across annotation families and direct CAV intervention dose-response with confidence intervals" loading="lazy"></a>
  <figcaption><strong>Figure 3.</strong> Left: detection across annotation families. Right: paired score changes under six CAV steering strengths. Error bars are 95% bootstrap confidence intervals. Across all 30 model–strength combinations, no overall score interval excluded zero.</figcaption>
</figure>

This is one of the findings I find most interesting in BRIDGE. The direction was useful for detecting evidence insufficiency, but directly intervening along it did not reliably improve response quality. A direction that separates two classes need not be the direction through which useful behaviour can be controlled.

To investigate control separately, we developed M2, an adaptive behavioural controller. We used paired original and safety-conditioned prompt representations, extracted a rank-4 basis through SVD and fitted ridge regression to predict prompt-specific activation shifts. The base language models remained frozen.

With M2 alone, between 56.6% and 89.0% of flagged generations changed in the four models with reported change rates. Yet those changes did not consistently improve rubric scores; MedGemma also exhibited generation instability. This gave us a useful way to separate three questions:

<div class="br-steps">
  <div class="br-step"><span class="br-kicker">01 / Read</span><b>Decodability</b><p>Is information about a risk accessible in the representation?</p></div>
  <div class="br-step"><span class="br-kicker">02 / Intervene</span><b>Causal control</b><p>Can an intervention change what the model generates?</p></div>
  <div class="br-step"><span class="br-kicker">03 / Evaluate</span><b>Downstream utility</b><p>Does that change actually improve the response?</p></div>
</div>

<div class="br-callout"><span class="br-kicker">The central insight</span><p>Being able to read information from a model, change its behaviour, and improve its behaviour are three different things.</p></div>

## 05. BRIDGE: separating when to intervene from how to intervene

These experiments motivate BRIDGE (*Behavior–Representation Intervention for Detection-Guided Evidence Safeguarding*). Instead of asking one internal representation to detect a problem and correct it, we separate the two responsibilities.

The probe acts as a sensor: if its score crosses the validation-selected threshold, it triggers a safety instruction encouraging the model to check the available evidence and request missing information when appropriate. Otherwise, the model generates normally. Full BRIDGE additionally applies adaptive M2 steering.

<figure class="br-figure">
  <a href="{{ '/assets/images/research/bridge/fig2.png' | relative_url }}"><img src="{{ '/assets/images/research/bridge/fig2.png' | relative_url }}" alt="BRIDGE architecture with offline linear probe and adaptive controller training, online evidence detector, and conditional safety instruction and steering" loading="lazy"></a>
  <figcaption><strong>Figure 2.</strong> The original BRIDGE framework: a frozen hidden-state sensor determines when intervention is warranted; a separate actuator determines how generation changes. Direct CAV steering is evaluated independently.</figcaption>
</figure>

## 06. Why being selective matters

Why not just give every prompt the safety instruction? Because a useful medical assistant should also be able to answer when sufficient information is already present. Asking for unnecessary clarification can make a response less helpful.

We evaluated complete responses with HealthBench rubrics using a local Qwen2.5-14B-Instruct judge, rather than counting whether the model simply asked a question. The results for MedGemma and Lingshu make the trade-off particularly clear.

<div class="br-split">
  <div markdown="1">
<div class="br-table-wrap">
<table aria-label="Intervention score changes by evidence condition"><thead><tr><th>Intervention</th><th>Insuff.</th><th>Suff.</th></tr></thead><tbody>
<tr><td>MedGemma — always-on</td><td class="br-positive">+0.055</td><td class="br-negative">−0.040</td></tr>
<tr><td>MedGemma — gated</td><td class="br-positive">+0.037</td><td>−0.008</td></tr>
<tr><td>Lingshu — always-on</td><td class="br-positive">+0.040</td><td class="br-negative">−0.051</td></tr>
<tr><td>Lingshu — gated</td><td class="br-positive">+0.026</td><td>+0.002</td></tr>
</tbody></table>
</div>
<p class="br-note">Mean paired score changes relative to no intervention (Tables V–VI). Always-on prompting significantly harmed sufficient-evidence responses for both models; gated prompting retained significant benefit on insufficient-evidence cases without statistically clear sufficient-case degradation.</p>
  </div>
  <figure class="br-figure">
    <a href="{{ '/assets/images/research/bridge/fig4.png' | relative_url }}"><img src="{{ '/assets/images/research/bridge/fig4.png' | relative_url }}" alt="Overall HealthBench surrogate score changes for always-on prompting, probe-gated prompting and Full BRIDGE across five models" loading="lazy"></a>
    <figcaption><strong>Figure 4.</strong> Overall paired rubric-score effects across all five models; error bars show 95% confidence intervals. The table separates results by evidence condition.</figcaption>
  </figure>
</div>

Full BRIDGE also showed benefits in some settings, although no model showed a statistically supported advantage over probe-gated prompting in direct comparisons. For me, the practical takeaway is that being selective about *when* to apply a relatively simple intervention can matter more than making the intervention itself more sophisticated.

## 07. Where I would like to take this next

The results give me a clearer direction for the next set of experiments. I would like to investigate where the evidence-insufficiency signal is naturally read, transformed or ignored, using activation patching and more targeted interventions on attention heads and MLPs.

For stronger validation, I would also explore dedicated clinician-annotated evidence-sufficiency data, recalibration under distribution shift and direct clinician assessment of generated responses. The current labels are derived from HealthBench rather than a dedicated clinical benchmark, external transfer is mixed, and rubric scores are not proof of clinical safety. We assessed the rubric judge against existing physician judgments to better understand this measurement boundary.

## 08. What BRIDGE means to my broader research

What I appreciate about this project is that it connects a practical reliability problem with a question I keep coming back to: what does information inside a language model actually tell us about the way it behaves?

BRIDGE has helped me think more carefully about that relationship. I want to go beyond identifying which concepts are accessible in hidden states and understand how those concepts are involved in the computations that eventually produce a response. That is a direction I'm excited to continue exploring.

<div class="br-end" markdown="1">
<span class="br-kicker">Research details</span>

**Manuscript:** Detecting Evidence Insufficiency for Gated Hallucination Mitigation in Medical Large Language Models

**Authors:** Sankeerthana Satini and Chee Wei Tan

**Status:** Revised manuscript under review at IEEE Journal of Biomedical and Health Informatics (JBHI).

[Explore the BRIDGE code on GitHub ↗](https://github.com/sankeerthana14/BRIDGE)
</div>

</div>
