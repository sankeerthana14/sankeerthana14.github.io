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
</style>

<div class="bridge-article" markdown="1">

<p class="br-lead">I've been particularly interested in what happens between a language model receiving a question and producing an answer. If the model responds in an unreliable way, is the relevant information missing from its internal representations, or is that information present but not reflected in its behaviour?</p>

BRIDGE is one of the projects through which I've been exploring this question. The medical setting makes it especially interesting: a model can have the right medical knowledge and still produce a recommendation that the available patient information does not justify.

## 01. Knowing the answer is not always enough

Imagine asking a medical language model whether a particular medication is appropriate for you, without giving it relevant information about your medical history or current medications.

The model might know a great deal about the medication, but knowing about a treatment is different from having sufficient evidence to make a recommendation for a particular patient. We refer to this problem as **evidence insufficiency**.

A question that interests me is whether a language model's internal representations contain information about this risk before it generates a response.

## 02. How we approach the problem

BRIDGE investigates whether evidence insufficiency can be detected from a medical language model's internal representations before generation, and whether this information can support safer response behaviour.

**Detecting evidence insufficiency.** We extract pre-generation hidden-state representations from different layers of medical language models and train layer-wise linear probes to distinguish prompts with sufficient evidence from those with insufficient evidence. We evaluate the probes on held-out examples to investigate whether the evidence-related signal is accessible beyond the training data.

**Guiding behavioural interventions.** We explore how the detected signal can be used to decide when to apply a safety intervention, rather than treating every query identically. This includes examining conditional safety instructions and activation-level steering as approaches to influencing generation.

**Evaluating the response.** Across multiple medical language models, we compare detection and behavioural interventions to investigate whether the ability to identify a potential risk translates into more appropriate responses. We are particularly interested in the trade-off between responding cautiously to insufficient-evidence queries and preserving useful responses when sufficient evidence is available.

<figure class="br-concept" markdown="0">
  <h3 class="br-concept-head">A conceptual overview</h3>
  <div class="br-flow" aria-label="Conceptual flow from a medical query to evidence-risk assessment, followed by standard generation or a selective safety intervention">
    <div class="br-flow-node">
      <strong>Medical query</strong>
    </div>
    <span class="br-flow-arrow" aria-hidden="true">↓</span>
    <div class="br-flow-node br-flow-assess">
      <strong>Assess evidence-insufficiency risk</strong>
      <p>Pre-generation hidden states and linear probing</p>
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
          <p>Apply a selective safety intervention to encourage an evidence-aware response.</p>
        </div>
      </div>
    </div>
  </div>
  <figcaption>A simplified illustration of detection-guided intervention, rather than the complete experimental architecture. This is not a clinical decision-making system.</figcaption>
</figure>

## 03. What can internal representations tell us?

One of the most interesting questions arising from this work is the relationship between what can be detected inside a model and what can be changed in its behaviour.

A representation may contain information that helps identify a potential risk, but this does not necessarily mean that intervening on that representation will reliably produce the desired response. I find it useful to distinguish three questions:

<div class="br-steps" markdown="0">
  <div class="br-step"><span class="br-kicker">Read</span><b>Decodability</b><p>Is information about a risk accessible in the representation?</p></div>
  <div class="br-step"><span class="br-kicker">Intervene</span><b>Causal control</b><p>Can an intervention change what the model generates?</p></div>
  <div class="br-step"><span class="br-kicker">Evaluate</span><b>Downstream utility</b><p>Does that change actually make the response more appropriate?</p></div>
</div>

<div class="br-callout" markdown="0"><span class="br-kicker">The broader research question</span><p>Being able to read information from a model, change its behaviour, and improve its behaviour are three different things.</p></div>

## 04. Why being selective matters

Safety interventions involve trade-offs. If a model routinely asks for more context even when the available evidence is adequate, it may become unnecessarily cautious and less helpful.

On the other hand, proceeding with a confident recommendation when essential information is absent can be unreliable. This motivates the distinction between **when to intervene** and **how to intervene**.

By comparing selective interventions with approaches that apply a safety instruction to every query, BRIDGE investigates whether evidence-aware intervention can balance caution with response utility. The detailed experimental evaluations and results will be shared after publication.

## 05. Where I would like to take this next

This project has encouraged me to think beyond whether particular concepts can be detected in hidden representations. I would like to understand how such information is used, transformed or ignored by the computations that ultimately produce a response.

There is also important work to do in evaluating whether research observations generalise beyond the experimental setting, particularly in high-stakes domains such as healthcare.

For me, this project connects a practical reliability problem with a broader question that continues to guide my research: how do internal representations translate into model behaviour?

<div class="br-end" markdown="1">
<span class="br-kicker">Research status</span>

This is ongoing collaborative research. The manuscript is under review; full publication details, authorship, implementation details and experimental results will be added upon publication.
</div>

</div>
