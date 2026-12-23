---
layout: research
title: BRIDGE
number: "01"
permalink: /research/bridge/
description: "Exploring the relationship between internal representations, evidence insufficiency and safer medical LLM behaviour."
subtitle: "Can medical language models recognise when they do not have enough evidence?"
status: "Manuscript under review"
tags:
  - Medical LLM safety
  - Linear probing
  - Activation steering
  - Evidence insufficiency
  - Model behaviour
disclaimer: "This article provides a technical overview of ongoing collaborative research. The manuscript is currently under review. The findings are preliminary, and the experiments do not establish clinical safety or suitability for deployment."
---

<style>
.research-detail:has(.bridge-article) { max-width: 1050px; }
.bridge-article {
  --br-dark: #1b3031;
  --br-accent: #954832;
  --br-sage: #e5ebe3;
  --br-line: #d9ddd6;
  --br-paper: #fffefa;
  color: var(--muted, #66706e);
}
.bridge-article p { text-align: left; hyphens: none; }
.bridge-article h2 {
  font-size: clamp(27px, 3.5vw, 38px);
  margin: 52px 0 20px;
  line-height: 1.2;
}
.bridge-article strong { color: var(--ink, #202c2e); }
.bridge-article .br-lead {
  font-size: clamp(18px, 2vw, 21px);
  line-height: 1.75;
  color: var(--ink, #202c2e);
}
.bridge-article .br-kicker {
  display: block;
  font: 600 11px/1.5 var(--mono, monospace);
  letter-spacing: .12em;
  text-transform: uppercase;
  color: var(--br-accent);
  margin-bottom: 12px;
}

/* A brief paper overview for readers arriving at the project page. */
.bridge-article .br-overview {
  padding: clamp(20px, 3.2vw, 32px);
  margin: 30px 0 12px;
  border: 1px solid var(--br-line);
  border-left: 3px solid var(--br-accent);
  background: var(--br-paper);
}
.bridge-article .br-overview h2 {
  margin: 0 0 12px;
  font-family: var(--serif, Georgia, serif);
  font-size: clamp(25px, 2.8vw, 34px);
  font-weight: 400;
  color: var(--br-dark);
}
.bridge-article .br-overview p {
  line-height: 1.75;
  margin: 0 0 11px;
}
.bridge-article .br-overview p:last-child { margin-bottom: 0; }

/* Simplified conceptual illustration; no manuscript figures or assets. */
.bridge-article .br-concept {
  display: block;
  margin: 30px 0;
  padding: clamp(18px, 3.5vw, 32px);
  border: 1px solid var(--br-line);
  background: var(--br-paper);
}
.bridge-article .br-concept-head {
  font-family: var(--serif, Georgia, serif);
  font-size: 23px;
  line-height: 1.4;
  font-weight: 400;
  color: var(--br-dark);
  margin: 0 0 22px;
}
.bridge-article .br-flow {
  max-width: 620px;
  margin: 0 auto;
}
.bridge-article .br-flow-node {
  max-width: 350px;
  margin: 0 auto;
  padding: 15px 18px;
  border: 1px solid var(--br-line);
  background: var(--br-paper);
  text-align: center;
  box-sizing: border-box;
}
.bridge-article .br-flow-node strong {
  display: block;
  color: var(--br-dark);
  font-size: 15px;
  font-weight: 600;
  line-height: 1.5;
}
.bridge-article .br-flow-node p {
  color: #52635c;
  font-size: 13px;
  line-height: 1.55;
  text-align: center;
  margin: 6px 0 0;
}
.bridge-article .br-flow-assess {
  background: var(--br-sage);
  border-color: #bfcdbf;
}
.bridge-article .br-flow-arrow {
  display: block;
  color: #658071;
  font-size: 21px;
  line-height: 1.4;
  text-align: center;
  height: 30px;
}
.bridge-article .br-flow-fork {
  width: 51%;
  height: 22px;
  margin: 0 auto;
  border-bottom: 1px solid #91a599;
  position: relative;
  box-sizing: border-box;
}
.bridge-article .br-flow-fork::before {
  content: "";
  position: absolute;
  top: 0;
  left: 50%;
  height: 22px;
  border-left: 1px solid #91a599;
}
.bridge-article .br-flow-branches {
  display: grid;
  grid-template-columns: repeat(2, minmax(0,1fr));
  gap: 14px;
}
.bridge-article .br-flow-branch {
  min-width: 0;
}
.bridge-article .br-flow-branch .br-flow-node {
  height: calc(100% - 30px);
  max-width: none;
}
.bridge-article .br-flow-branch .br-flow-node strong {
  color: var(--br-dark);
}
.bridge-article .br-flow-branch .br-flow-node.br-flow-intervene {
  border-color: #c7a995;
  background: #f8f0e9;
}
.bridge-article .br-flow-branch .br-flow-node.br-flow-intervene strong {
  color: var(--br-accent);
}
.bridge-article .br-concept figcaption {
  font-size: 13px;
  line-height: 1.6;
  color: #66706e;
  margin-top: 20px;
  text-align: left;
}

.bridge-article .br-steps {
  display: grid;
  grid-template-columns: repeat(3,minmax(0,1fr));
  gap: 12px;
  margin: 25px 0;
}
.bridge-article .br-step {
  border: 1px solid var(--br-line);
  background: var(--br-paper);
  padding: 20px;
}
.bridge-article .br-step b {
  display: block;
  color: var(--br-dark);
  margin-bottom: 7px;
}
.bridge-article .br-step p {
  font-size: 14px;
  line-height: 1.6;
  margin: 0;
}
.bridge-article .br-callout {
  background: var(--br-dark);
  color: #e0e8df;
  padding: clamp(24px,4vw,42px);
  margin: 30px 0;
}
.bridge-article .br-callout .br-kicker { color: #d9b89b; }
.bridge-article .br-callout p {
  color: #f4f1e8;
  font: 400 clamp(23px,3vw,33px)/1.45 var(--serif, Georgia, serif);
  margin: 0;
}
.bridge-article .br-end {
  border-top: 1px solid var(--br-line);
  margin-top: 42px;
  padding-top: 23px;
}
.bridge-article .br-end p { font-size: 14px; margin: 9px 0; }

@media (max-width: 700px) {
  .bridge-article .br-steps { grid-template-columns: 1fr; }
  .bridge-article h2 { margin-top: 38px; }
  .bridge-article .br-flow-node { padding: 13px 10px; }
}
@media (max-width: 420px) {
  .bridge-article .br-flow-branches { grid-template-columns: 1fr; gap: 14px; }
  .bridge-article .br-flow-fork { display: none; }
  .bridge-article .br-flow-branch .br-flow-node { height: auto; }
  .bridge-article .br-flow-branch .br-flow-arrow { margin-top: 4px; }
}

/* Conference poster: stable anchor and browser PDF preview. */
.bridge-article .br-poster {
  scroll-margin-top: 75px;
}
.bridge-article .br-poster-meta {
  font-size: 14px;
  line-height: 1.7;
  color: var(--muted, #66706e);
  margin: 0 0 14px;
}
.bridge-article .br-poster-link {
  display: inline-block;
  margin-bottom: 18px;
  color: var(--br-accent);
  font-family: var(--mono, monospace);
  font-size: 13px;
  font-weight: 600;
  text-decoration: none;
  border-bottom: 1px solid var(--br-line);
  padding-bottom: 4px;
}
.bridge-article .br-poster-link:hover {
  border-color: var(--br-accent);
}
.bridge-article .br-poster-link:focus-visible {
  outline: 2px solid var(--br-accent);
  outline-offset: 3px;
}
.bridge-article .br-poster-frame {
  display: block;
  width: 100%;
  height: 78vh;
  min-height: 450px;
  max-height: 920px;
  box-sizing: border-box;
  border: 1px solid var(--br-line);
  background: var(--br-paper);
}
@media (max-width: 600px) {
  .bridge-article .br-poster-frame {
    height: 65vh;
    min-height: 320px;
  }
}
</style>

<div class="bridge-article" markdown="1">

<p class="br-lead">I've been particularly interested in what happens between a language model receiving a question and producing an answer. If the model responds in an unreliable way, is the relevant information missing from its internal representations, or is that information present but not reflected in its behaviour?</p>

BRIDGE is one of the projects through which I've been exploring this question. The medical setting makes it especially interesting: a model can have the right medical knowledge and still produce a recommendation that the available patient information does not justify.

<aside class="br-overview" aria-labelledby="bridge-paper-overview" markdown="0">
  <h2 id="bridge-paper-overview">Paper overview</h2>
  <p>This work investigates <strong>evidence insufficiency as a pre-generation risk in medical LLMs</strong>: a model may possess relevant medical knowledge without having enough patient-specific information to answer a query responsibly.</p>
  <p>We investigate whether this condition is accessible in a model's hidden representations, whether manipulating the detected representation leads to useful behavioural changes, and how an internal monitoring signal can guide selective intervention.</p>
  <p>Our preliminary observations motivate BRIDGE, a <strong>detector–actuator framework</strong> that separates recognising when an intervention is warranted from deciding how the model's behaviour should be changed.</p>
</aside>

## 01. Knowing the answer is not always enough

Imagine asking a medical language model whether a particular medication is appropriate for you, without giving it relevant information about your medical history or current medications.

The model might know a great deal about the medication, but knowing about a treatment is different from having sufficient evidence to make a recommendation for a particular patient. We refer to this problem as **evidence insufficiency**.

A question that interests me is whether a language model's internal representations contain information about this risk before it generates a response.

## 02. How we investigate evidence insufficiency

The first part of the study asks whether evidence insufficiency is accessible in the model's internal representations before it generates a response. To investigate this, we work with patient-context questions derived from HealthBench, using its context-seeking and health-data annotation categories to distinguish cases where the available information is sufficient from cases where it is insufficient.

**Extracting representations.** We collect residual-stream hidden states at the final input token across transformer layers. This lets us investigate what information is accessible before the model has produced a response.

**Training layer-wise probes.** At each layer, we train a linear classifier to distinguish the two evidence conditions. We select the detection configuration using validation data and evaluate it on previously unseen prompts. We also examine whether a signal trained on one distribution remains useful under a different clinical benchmark.

**Testing the interpretation.** A probe performing well does not by itself establish that the model internally reasons about evidence sufficiency. We therefore compare against classifiers that operate on the prompt alone, nonlinear hidden-state classifiers and uncertainty-based approaches, alongside control experiments. These comparisons help us understand what the internal signal adds and where its limitations lie.

The preliminary findings suggest that evidence insufficiency can be linearly decoded across multiple medical LLMs. The signal remains detectable under different annotation categories and exhibits some external transfer, although its generalisation is imperfect. That is evidence of accessibility, not proof that the model explicitly uses this information to guide its decisions.

## 03. From reading a representation to intervening on behaviour

The next part of the study investigates a question that interests me beyond the medical setting: if a concept is detectable within a representation, can that same representation be used to influence model behaviour?

We use concept activation vectors (CAVs) derived from the evidence-insufficiency probes to examine this relationship. By modifying activations along these directions at inference time, we test whether strengthening the representation associated with insufficient evidence encourages a model to respond more appropriately.

One of the preliminary observations is that direct intervention along the probe-derived direction does not reliably improve downstream response quality. A direction that separates two classes in representation space need not be a reliable direction for behavioural control.

We consequently explore a separately learned behavioural controller. Its purpose is to change generation in an evidence-aware direction, rather than assuming that the detection signal is also the appropriate control signal. The controller can meaningfully change outputs, but changing a response does not necessarily make it better.

This motivates three distinct questions:

<div class="br-steps" markdown="0">
  <div class="br-step"><span class="br-kicker">Read</span><b>Decodability</b><p>Is information about a risk accessible in the representation?</p></div>
  <div class="br-step"><span class="br-kicker">Intervene</span><b>Causal control</b><p>Can an intervention change what the model generates?</p></div>
  <div class="br-step"><span class="br-kicker">Evaluate</span><b>Downstream utility</b><p>Does that change actually make the response more appropriate?</p></div>
</div>

<div class="br-callout" markdown="0"><span class="br-kicker">The broader research question</span><p>Being able to read information from a model, change its behaviour, and improve its behaviour are three different things.</p></div>

## 04. BRIDGE: separating when to intervene from how to intervene

BRIDGE brings evidence-insufficiency detection and behavioural intervention together, while keeping their roles conceptually distinct. The detection probe acts as a sensor. When its score flags a potential insufficiency, a mitigation mechanism acts on the model's generation process.

In its simpler form, the framework conditionally introduces a safety instruction that encourages the model to account for missing evidence. The full framework additionally explores a separately learned activation-level behavioural controller. Rather than applying either intervention universally, the detection signal determines when the additional intervention is warranted.

<figure class="br-concept" markdown="0">
  <h3 class="br-concept-head">How BRIDGE works</h3>
  <div class="br-flow" aria-label="Conceptual flow from a medical query to evidence-risk assessment, followed by standard generation or a selective safety intervention">
    <div class="br-flow-node">
      <strong>Medical query</strong>
    </div>
    <span class="br-flow-arrow" aria-hidden="true">↓</span>
    <div class="br-flow-node br-flow-assess">
      <strong>Detector: evidence-insufficiency probe</strong>
      <p>Assess risk before generation using hidden-state representations.</p>
    </div>
    <div class="br-flow-fork" aria-hidden="true"></div>
    <div class="br-flow-branches">
      <div class="br-flow-branch">
        <span class="br-flow-arrow" aria-hidden="true">↓</span>
        <div class="br-flow-node">
          <strong>No insufficiency flagged</strong>
          <p>Generate a response without an additional intervention.</p>
        </div>
      </div>
      <div class="br-flow-branch">
        <span class="br-flow-arrow" aria-hidden="true">↓</span>
        <div class="br-flow-node br-flow-intervene">
          <strong>Potential insufficiency flagged</strong>
          <p>Actuator: apply an evidence-aware instruction, optionally combined with learned activation steering.</p>
        </div>
      </div>
    </div>
  </div>
  <figcaption>The detector and actuator have different roles: the detector assesses whether an intervention is warranted, while the actuator influences generation. This is a conceptual illustration rather than the complete experimental architecture or a clinical decision-making system.</figcaption>
</figure>

### Evaluating selective intervention

A model that always asks for additional context might be cautious, but it may also deliver unnecessarily incomplete or unhelpful responses to well-supported questions. We therefore compare ordinary generation, always-on safety instructions, probe-gated prompting and the combined BRIDGE approach.

We assess complete generated responses using rubric-based evaluation rather than treating a request for clarification as sufficient evidence of improvement. This allows us to examine two complementary outcomes: whether the intervention improves responses to insufficient-evidence prompts, and whether it preserves response quality when adequate evidence is available.

Our preliminary observations indicate that gated prompting can improve insufficient-evidence responses in some models while reducing the trade-off associated with always-on prompting. The benefits are model-dependent, and adding a more complex control mechanism does not consistently outperform the simpler gated approach.

For me, that is one of the most interesting implications of this project: knowing **when** to intervene can matter just as much as deciding **how** to intervene.

## 05. Where I would like to take this next

This project has encouraged me to think beyond whether particular concepts can be detected in hidden representations. I would like to understand how such information is used, transformed or ignored by the computations that ultimately produce a response.

There is also important work to do in evaluating whether research observations generalise beyond the experimental setting, particularly in high-stakes domains such as healthcare. Benchmark-derived labels, imperfect cross-benchmark transfer and rubric-based model assessment are important limitations; these experiments are not evidence of clinical safety. Future work should examine more targeted mechanistic interventions, stronger clinician-grounded evaluation and robustness under distribution shift.

For me, this project connects a practical reliability problem with a broader question that continues to guide my research: how do internal representations translate into model behaviour?

<section class="br-poster" id="poster" aria-labelledby="bridge-poster-title" markdown="0">
  <h2 id="bridge-poster-title">06. Conference poster</h2>
  <p class="br-poster-meta"><strong>Healthcare AI Symposium</strong> · July 2026</p>
  <p>This poster was presented at an earlier stage of the BRIDGE research. Its methodology and preliminary findings reflect that stage of the project, before subsequent manuscript revisions.</p>
  <a class="br-poster-link" href="{{ '/assets/posters/bridge-healthcare-ai-symposium-2026.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Open poster PDF <span aria-hidden="true">↗</span></a>
  <iframe class="br-poster-frame" src="{{ '/assets/posters/bridge-healthcare-ai-symposium-2026.pdf' | relative_url }}" loading="lazy" title="BRIDGE research poster presented at the Healthcare AI Symposium in July 2026"></iframe>
</section>

<div class="br-end" markdown="1">
<span class="br-kicker">Research status</span>

This is ongoing collaborative research. The manuscript is under review; full publication details, authorship, implementation details and numerical experimental results will be added upon publication.
</div>

</div>
