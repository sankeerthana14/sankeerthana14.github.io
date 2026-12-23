---
layout: research
title: PROVE-RAG
number: "02"
permalink: /research/prove-rag/
description: "Exploring provenance-aware evidence assessment and reliable decision-making in agentic retrieval-augmented generation."
subtitle: "When should an AI agent answer, retrieve more information, or question its evidence?"
status: "Manuscript under review"
tags:
  - Agentic RAG
  - Evidence-state assessment
  - Data provenance
  - Trustworthy AI
  - Agentic decision-making
disclaimer: "This article provides a technical overview of ongoing collaborative research. The manuscript is currently under review. The findings are preliminary, and the controlled agentic evaluation measures action selection and document usage rather than real-world answer accuracy or deployed-agent reliability."
---

<style>
.research-detail:has(.prove-article) { max-width: 1050px; }
.prove-article {
  --pr-dark: #1b3031;
  --pr-accent: #954832;
  --pr-sage: #e5ebe3;
  --pr-line: #d9ddd6;
  --pr-paper: #fffefa;
  color: var(--muted, #66706e);
}
.prove-article p { text-align: left; hyphens: none; }
.prove-article h2 {
  font-size: clamp(27px, 3.5vw, 38px);
  margin: 52px 0 20px;
  line-height: 1.2;
}
.prove-article strong { color: var(--ink, #202c2e); }
.prove-article .pr-lead {
  font-size: clamp(18px, 2vw, 21px);
  line-height: 1.75;
  color: var(--ink, #202c2e);
}
.prove-article .pr-kicker {
  display: block;
  font: 600 11px/1.5 var(--mono, monospace);
  letter-spacing: .12em;
  text-transform: uppercase;
  color: var(--pr-accent);
  margin-bottom: 12px;
}

/* A brief paper overview for readers arriving at the project page. */
.prove-article .pr-overview {
  padding: clamp(20px, 3.2vw, 32px);
  margin: 30px 0 12px;
  border: 1px solid var(--pr-line);
  border-left: 3px solid var(--pr-accent);
  background: var(--pr-paper);
}
.prove-article .pr-overview h2 {
  margin: 0 0 12px;
  font-family: var(--serif, Georgia, serif);
  font-size: clamp(25px, 2.8vw, 34px);
  font-weight: 400;
  color: var(--pr-dark);
}
.prove-article .pr-overview p {
  line-height: 1.75;
  margin: 0 0 11px;
}
.prove-article .pr-overview p:last-child { margin-bottom: 0; }

/* Simplified conceptual illustration; no manuscript figures or assets. */
.prove-article .pr-concept {
  display: block;
  margin: 30px 0;
  padding: clamp(18px, 3.5vw, 32px);
  border: 1px solid var(--pr-line);
  background: var(--pr-paper);
}
.prove-article .pr-concept-head {
  font-family: var(--serif, Georgia, serif);
  font-size: 23px;
  line-height: 1.4;
  font-weight: 400;
  color: var(--pr-dark);
  margin: 0 0 22px;
}
.prove-article .pr-flow {
  max-width: 620px;
  margin: 0 auto;
}
.prove-article .pr-flow-node {
  max-width: 350px;
  margin: 0 auto;
  padding: 15px 18px;
  border: 1px solid var(--pr-line);
  background: var(--pr-paper);
  text-align: center;
  box-sizing: border-box;
}
.prove-article .pr-flow-node strong {
  display: block;
  color: var(--pr-dark);
  font-size: 15px;
  font-weight: 600;
  line-height: 1.5;
}
.prove-article .pr-flow-node p {
  color: #52635c;
  font-size: 13px;
  line-height: 1.55;
  text-align: center;
  margin: 6px 0 0;
}
.prove-article .pr-flow-assess {
  background: var(--pr-sage);
  border-color: #bfcdbf;
}
.prove-article .pr-flow-arrow {
  display: block;
  color: #658071;
  font-size: 21px;
  line-height: 1.4;
  text-align: center;
  height: 30px;
}
.prove-article .pr-state-grid {
  display: grid;
  grid-template-columns: repeat(2,minmax(0,1fr));
  gap: 12px;
}
.prove-article .pr-state {
  min-width: 0;
  border: 1px solid var(--pr-line);
  background: var(--pr-paper);
  padding: 18px;
}
.prove-article .pr-state-sufficient {
  border-color: #bfcdbf;
  background: var(--pr-sage);
}
.prove-article .pr-state-issue {
  border-color: #d8c5b7;
  background: #f8f0e9;
}
.prove-article .pr-state strong {
  display: block;
  font-size: 16px;
  line-height: 1.4;
  color: var(--pr-dark);
}
.prove-article .pr-state p {
  font-size: 13px;
  line-height: 1.55;
  color: #52635c;
  margin: 7px 0 12px;
}
.prove-article .pr-action {
  display: block;
  padding-top: 9px;
  border-top: 1px solid var(--pr-line);
  font: 600 12px/1.5 var(--mono, monospace);
  color: var(--pr-accent);
}
.prove-article .pr-state-sufficient .pr-action { color: #365e50; }
.prove-article .pr-concept figcaption {
  font-size: 13px;
  line-height: 1.6;
  color: #66706e;
  margin-top: 20px;
  text-align: left;
}

.prove-article .pr-steps {
  display: grid;
  grid-template-columns: repeat(3,minmax(0,1fr));
  gap: 12px;
  margin: 25px 0;
}
.prove-article .pr-step {
  border: 1px solid var(--pr-line);
  background: var(--pr-paper);
  padding: 20px;
}
.prove-article .pr-step b {
  display: block;
  color: var(--pr-dark);
  margin-bottom: 7px;
}
.prove-article .pr-step p {
  font-size: 14px;
  line-height: 1.6;
  margin: 0;
}
.prove-article .pr-callout {
  background: var(--pr-dark);
  color: #e0e8df;
  padding: clamp(24px,4vw,42px);
  margin: 30px 0;
}
.prove-article .pr-callout .pr-kicker { color: #d9b89b; }
.prove-article .pr-callout p {
  color: #f4f1e8;
  font: 400 clamp(23px,3vw,33px)/1.45 var(--serif, Georgia, serif);
  margin: 0;
}
.prove-article .pr-end {
  border-top: 1px solid var(--pr-line);
  margin-top: 42px;
  padding-top: 23px;
}
.prove-article .pr-end p { font-size: 14px; margin: 9px 0; }

@media (max-width: 700px) {
  .prove-article .pr-steps { grid-template-columns: 1fr; }
  .prove-article h2 { margin-top: 38px; }
  .prove-article .pr-flow-node { padding: 13px 10px; }
}
@media (max-width: 420px) {
  .prove-article .pr-state-grid { grid-template-columns: 1fr; }
  .prove-article .pr-state { padding: 14px; }
}
</style>

<div class="prove-article" markdown="1">

<p class="pr-lead">Something I keep coming back to in my research is the difference between having information and being in a position to act on it. Giving a language model access to external knowledge seems like a natural way to make its responses more reliable. But what happens when the information it retrieves is itself incomplete, conflicting or outdated?</p>

In [BRIDGE]({{ '/research/bridge/' | relative_url }}), we investigated whether medical language models contain an internal signal of insufficient patient-specific evidence. With PROVE-RAG, I wanted to explore a related question in a different setting: how an agent can assess the information it retrieves and decide what to do next.

<aside class="pr-overview" aria-labelledby="prove-paper-overview" markdown="0">
  <h2 id="prove-paper-overview">Paper overview</h2>
  <p>Retrieval-augmented generation (RAG) gives language models access to external evidence, but finding relevant information does not establish that the evidence is complete, consistent or current.</p>
  <p>PROVE-RAG investigates <strong>evidence reliability as a pre-generation assessment problem</strong>. It introduces an explicit representation of the retrieved evidence and its available provenance, distinguishes different evidence limitations, and connects them to appropriate agentic actions.</p>
  <p>We examine whether structural and provenance-related evidence features help a detector distinguish evidence conditions, how well those predictions generalise, and whether more specific evidence-state information can support targeted agentic decisions instead of indiscriminate additional retrieval.</p>
</aside>

## 01. Finding relevant information is not always enough

Imagine asking an AI assistant about the current eligibility requirements for a scholarship. The agent retrieves two documents that describe different minimum GPA requirements. Both documents are relevant, but their relevance does not tell us which one to rely on.

Perhaps they apply to different categories of applicants. Perhaps one officially replaces the other. Or perhaps the sources genuinely disagree. Searching for more passages is not necessarily the right response to every one of these situations.

This motivates a question that is particularly important in agentic RAG: **what condition is the available evidence in, and what should the agent do next?**

A binary sufficient-versus-insufficient decision is useful, but it does not tell us why the evidence is problematic. We instead distinguish between missing support, unresolved contradiction and supersession, alongside sufficient evidence.

## 02. Representing evidence and its provenance

Some evidence limitations cannot reliably be inferred from text alone. Consider showing a classifier the same policy document in two scenarios. In one scenario the policy is still valid; in the other, an authoritative revision establishes that it has been withdrawn. If the text is identical and the classifier cannot observe the relevant source history, it has no information with which to distinguish these scenarios.

This motivates the provenance-aware aspect of PROVE-RAG. We represent the question, the retrieved passages and available information about their sources within a unified evidence schema. Source identifiers, document versions, timestamps and documented update relationships can be represented when they are available. Missing metadata is treated as unknown rather than filled in by assumption.

An important distinction is that **structural evidence features are not the same as verified provenance**. Passage counts, duplication and source diversity describe an evidence set, but they cannot independently establish that a document has been officially replaced. Likewise, a newer timestamp does not by itself invalidate an earlier document.

The schema also distinguishes model-visible information from supervision used during training and evaluation. Annotated evidence states, target actions and reference answers are not supplied as detector inputs at inference time.

<div class="pr-callout" markdown="0"><span class="pr-kicker">The broader research question</span><p>Retrieving relevant information, understanding what that information supports, and deciding what to do with it are three different problems.</p></div>

## 03. How we investigate evidence-state assessment

To study the problem experimentally, we construct a mixed-source four-state benchmark drawing on multi-hop question answering, conflicting references and snapshot-based factual updates. The construction uses examples derived from HotpotQA, MuSiQue, ConfRAG and WikiFactDiff.

**Constructing evidence views.** We organise retrieved evidence according to its support, conflict and temporal conditions. For multi-hop questions, paired evidence views help investigate what happens when answer-supporting information is altered while other aspects of the example remain controlled.

**Training and comparing detectors.** We compare a text-only language encoder with a model that combines textual representations with structural evidence descriptors. We also evaluate adapted context-quality baselines and controls to examine whether the observed performance reflects the evidence itself or patterns introduced by benchmark construction.

**Testing generalisation.** Related examples are grouped when creating data partitions, and content overlap is audited. We additionally examine source-specific behaviour, external conflict detection and sensitivity to temporal metadata rather than relying on a single aggregate classification score.

<div class="pr-steps" markdown="0">
  <div class="pr-step"><span class="pr-kicker">Construct</span><b>Evidence views</b><p>Represent sufficient, incomplete, conflicting and snapshot-update conditions.</p></div>
  <div class="pr-step"><span class="pr-kicker">Compare</span><b>Detector variants</b><p>Test text-only models, structural feature fusion and alternative assessment baselines.</p></div>
  <div class="pr-step"><span class="pr-kicker">Evaluate</span><b>Robustness checks</b><p>Examine data overlap, source-specific cues, external conflicts and temporal sensitivity.</p></div>
</div>

The constructed annotations are treated as silver labels rather than independently adjudicated ground truth. For example, editing an answer-bearing passage does not guarantee that all necessary support has disappeared elsewhere in the evidence. This is a meaningful evaluation limitation, not merely a data-preprocessing detail.

## 04. The PROVE-RAG framework

PROVE-RAG introduces an evidence-state assessment layer between retrieval and generation. The detector estimates the condition of the available evidence. The controller uses that assessment to decide whether generation is warranted or whether another operation is more appropriate.

Rather than sending every problematic evidence set through the same corrective retrieval operation, the framework associates each condition with a distinct nominal action.

<figure class="pr-concept" markdown="0">
  <h3 class="pr-concept-head">How PROVE-RAG works</h3>
  <div class="pr-flow" aria-label="Conceptual flow: a query and retrieved evidence are assessed, before the agent takes one of four evidence-state-based actions">
    <div class="pr-flow-node">
      <strong>Query + retrieved evidence</strong>
      <p>Passages and available source information</p>
    </div>
    <span class="pr-flow-arrow" aria-hidden="true">↓</span>
    <div class="pr-flow-node pr-flow-assess">
      <strong>Evidence-state assessment</strong>
      <p>Assess support, consistency and currency using the information available to the detector.</p>
    </div>
    <span class="pr-flow-arrow" aria-hidden="true">↓</span>
    <div class="pr-state-grid">
      <div class="pr-state pr-state-sufficient">
        <strong>Sufficient</strong>
        <p>Evidence supports the requested answer without a known unresolved conflict or currency issue.</p>
        <span class="pr-action">Answer</span>
      </div>
      <div class="pr-state pr-state-issue">
        <strong>Insufficient</strong>
        <p>Relevant information is present, but some required support is missing.</p>
        <span class="pr-action">Retrieve more</span>
      </div>
      <div class="pr-state pr-state-issue">
        <strong>Contradicted</strong>
        <p>Claims concerning the same subject, scope and time are incompatible.</p>
        <span class="pr-action">Flag conflict</span>
      </div>
      <div class="pr-state pr-state-issue">
        <strong>Superseded</strong>
        <p>A trustworthy update relationship establishes that earlier evidence has been replaced or invalidated.</p>
        <span class="pr-action">Verify currency</span>
      </div>
    </div>
  </div>
  <figcaption>A simplified conceptual view of evidence-state-guided action selection, not the complete manuscript architecture. The action depends on the estimated state; additional retrieval or verification may be required before an answer is generated.</figcaption>
</figure>

This four-state framework is a practical single-label control interface. In naturally retrieved evidence, several issues can coexist; an unresolved or uncertain state may require further investigation or abstention. The controlled experiment evaluates the four nominal actions rather than a calibrated multi-round abstention policy.

## 05. What the experiments tell us

### Evidence-state classification

The preliminary results suggest that combining textual representations with structural evidence features can provide a small improvement over text-only classification, but the aggregate difference is uncertain. This motivates a more careful question: whether a feature is merely predictive on a constructed benchmark or whether it contains information genuinely relevant to evidence reliability.

The distinction becomes particularly clear in conflict detection. Strong recognition of contradictions in a constructed benchmark does not necessarily transfer to independent, naturally presented evidence. We examine this through external conflict evaluations and comparisons with a separate semantic verifier. The transfer gap suggests that a dedicated, calibrated conflict-verification component may be useful, although it has not been integrated into the evaluated agentic controller.

We also isolate temporal cues in controlled scenarios by varying available date information while holding the fact texts fixed. These experiments illustrate that access to relevant metadata can change evidence-state predictions, but they do not demonstrate that a detector can authenticate real-world source-update relationships. This remains an important open problem.

### Evidence-state-guided action selection

The other part of the work evaluates what happens when state predictions are used to select an agent's next operation. In a controlled retrieval environment, we compare direct proceeding, binary sufficiency gating, four-state routing and a reference policy with known evidence states. The policies use a common candidate-ranking procedure, allowing the experiment to focus on differences in action selection and document usage.

The preliminary controlled findings suggest that a more specific evidence-state interface can help direct the agent toward the intended operation while avoiding some unnecessary retrieval. For example, uncertainty caused by a source conflict does not automatically call for the same general search operation as a case of missing support.

The scenarios are deliberately structured and rule-solvable, and the four-state policy uses a separately trained controlled-scenario detector. Consequently, this study demonstrates the value of the state-to-action interface under the specified conditions; it does not establish improved real-world answer accuracy or reliable multi-round agent behaviour.

## 06. Where I would like to take this next

One direction I am particularly interested in is combining a general evidence-state detector with more specialised verification mechanisms: semantic conflict verification, source-update validation and calibrated uncertainty, especially when source histories are missing or several evidence limitations coexist.

A second direction is to investigate how imperfect risk assessments affect an agent over multiple steps. A policy that makes the intended decision when the evidence state is known can still behave unreliably if its detector is wrong or if later retrieval changes the evidence.

In BRIDGE, I explored the distinction between reading an internal signal and using it to improve behaviour. In PROVE-RAG, a related distinction emerges between retrieving information, assessing its reliability and acting on that assessment. These projects connect through a broader interest in AI systems that recognise the conditions under which they may produce unreliable responses, and use that understanding to guide what they do next.

<div class="pr-end" markdown="1">
<span class="pr-kicker">Research status</span>

This is ongoing collaborative research. The manuscript is under review; full publication details, authorship, implementation details and numerical experimental results will be added upon publication.

Related research: [BRIDGE — detecting evidence insufficiency in medical language models]({{ '/research/bridge/' | relative_url }}).
</div>

</div>
