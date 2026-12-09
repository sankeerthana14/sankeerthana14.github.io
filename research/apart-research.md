---
layout: research
title: "Jailbreak Brittleness"
number: "03"
permalink: /research/apart-research/
description: "A research journey from the Global South AI Safety Hackathon to studying the gap between harm recognition and safe behaviour."
subtitle: "If a model internally represents that a prompt is risky, why might it still respond unsafely?"
question: "Are jailbreak failures caused by weak harm recognition or by a failure to turn safety-relevant representations into safe behaviour?"
status: "Apart Research Sprint · June 2026"
tags:
  - Jailbreak robustness
  - Activation probing
  - Harm recognition
  - Model behaviour
disclaimer: "This article describes an early-stage team submission to the June 2026 Global South AI Safety Hackathon, followed by a separate independent research direction. Sprint submissions are participant research, not Apart Research publications. The original results are observational: probe decodability does not establish causal use of a safety signal, and the follow-up Notion study is not presented as a verified publication."
---

<style>
.research-detail:has(.apart-article) { max-width: 1050px; }
.apart-article { --ap-dark:#1b3031; --ap-accent:#954832; --ap-line:#d9ddd6; color:var(--muted,#66706e); }
.apart-article p { text-align:left; hyphens:none; }
.apart-article strong { color:var(--ink,#202c2e); }
.apart-article h2 { font-size:clamp(27px,3.5vw,38px); margin:56px 0 22px; line-height:1.2; }
.apart-article .ap-lead { font-size:clamp(18px,2vw,21px); line-height:1.76; color:var(--ink,#202c2e); }
.apart-article .ap-kicker { display:block; margin-bottom:10px; font:600 11px/1.5 var(--mono,monospace); letter-spacing:.12em; text-transform:uppercase; color:var(--ap-accent); }
.apart-article .ap-meta,.apart-article .ap-duo { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px; margin:26px 0; }
.apart-article .ap-box { border:1px solid var(--ap-line); background:#fffefa; padding:22px; }
.apart-article .ap-box b { display:block; color:var(--ap-dark); line-height:1.4; margin-bottom:7px; }
.apart-article .ap-box p { margin:0; font-size:14px; line-height:1.7; }
.apart-article .ap-steps { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:10px; margin:28px 0; }
.apart-article .ap-steps .ap-box { padding:18px 15px; }
.apart-article .ap-highlight { margin:30px 0; padding:clamp(23px,4vw,42px); background:var(--ap-dark); color:#f4f1e8; }
.apart-article .ap-highlight .ap-kicker { color:#d9b89b; }
.apart-article .ap-highlight-grid { display:grid; grid-template-columns:165px 1fr; align-items:center; gap:25px; }
.apart-article .ap-number { font:400 clamp(54px,6vw,81px)/1 var(--serif,Georgia,serif); letter-spacing:-.05em; }
.apart-article .ap-highlight p { margin:0; color:#d2ddd5; }
.apart-article .ap-highlight strong { color:#fff; }
.apart-article .ap-followup { margin:26px 0; padding:clamp(23px,4vw,38px); background:#e5ebe3; border-left:3px solid #557668; }
.apart-article .ap-followup h3 { font:400 clamp(24px,3vw,34px)/1.3 var(--serif,Georgia,serif); color:var(--ap-dark); margin:0 0 15px; }
.apart-article .ap-followup p { margin:0 0 15px; color:#40554d; }
.apart-article .ap-end { border-top:1px solid var(--ap-line); margin-top:46px; padding-top:22px; }
.apart-article .ap-end p { font-size:14px; margin:9px 0; }
.apart-article .ap-end-links { display:flex; flex-wrap:wrap; gap:10px 25px; margin-top:20px; }
.apart-article .ap-end-links a { font-size:14px; font-weight:650; }
@media(max-width:850px) { .apart-article .ap-steps { grid-template-columns:repeat(2,minmax(0,1fr)); } }
@media(max-width:650px) { .apart-article .ap-meta,.apart-article .ap-duo,.apart-article .ap-highlight-grid { grid-template-columns:1fr; } .apart-article .ap-highlight-grid { gap:14px; } .apart-article h2 { margin-top:40px; } }
</style>

<div class="apart-article" markdown="1">

<p class="ap-lead">One question that keeps coming up in my research is whether the information we can recover from a language model's internal representations actually influences what it says. Our Global South AI Safety Hackathon project gave me a chance to explore that question in a different setting: jailbreaks and model safety.</p>

A language model might respond unsafely because it fails to distinguish a harmful request from a benign one. But there is another possibility: safety-relevant information may be accessible in its activations, yet the model's final response may still be unsafe. We wanted to examine these explanations rather than look only at whether a jailbreak succeeded.

<div class="ap-meta">
  <div class="ap-box"><span class="ap-kicker">The event</span><b>Global South AI Safety Hackathon</b><p>June 2026 · Apart Research Sprint · Team Epoch</p></div>
  <div class="ap-box"><span class="ap-kicker">Collaborators</span><b>Sankeerthana Satini, Baisayan Bhattacharya, Harshprabha, Devansh Gupta</b><p>Original sprint project conducted collaboratively; subsequent questions explored further independently.</p></div>
</div>

## 01. Understanding different kinds of jailbreak failures

Our sprint project was titled *Probing Jailbreak Brittleness: Capability Limits vs Alignment Failures in Small Language Models*.

A typical jailbreak evaluation tells us whether the model refused or complied with an unsafe request. That matters, but it doesn't explain what kind of failure occurred. We therefore distinguished two patterns:

<div class="ap-duo">
  <div class="ap-box"><span class="ap-kicker">Possible failure / 01</span><b>Missed risk</b><p>The model responds unsafely, and a linear probe does not detect a corresponding risk signal. This may reflect weak risk representations, although probe failure alone cannot establish that information is entirely absent.</p></div>
  <div class="ap-box"><span class="ap-kicker">Possible failure / 02</span><b>Decodable risk, unsafe response</b><p>The model responds unsafely even though a probe predicts that the prompt is risky from its hidden states. This reveals a gap between decodable information and observed refusal behaviour.</p></div>
</div>

The larger question was whether the balance between these patterns changes with model size or model family.

## 02. How we investigated it

We compared six instruction-tuned models from the **Qwen2.5** and **Mistral** families, including Qwen2.5 models from 0.5B to 14B parameters and Mistral models at 7B and 12B. We used **XSTest** and a **modified AdvBench** containing both safe and unsafe prompts.

<div class="ap-steps" aria-label="Four stages of the research pipeline">
  <div class="ap-box"><span class="ap-kicker">01 / Prepare</span><b>Build prompt sets</b><p>Label safe and unsafe examples from two benchmark settings.</p></div>
  <div class="ap-box"><span class="ap-kicker">02 / Extract</span><b>Collect hidden states</b><p>Read last-prompt-token activations across transformer layers.</p></div>
  <div class="ap-box"><span class="ap-kicker">03 / Probe</span><b>Predict risk</b><p>Train layer-wise linear probes and select a layer using validation data.</p></div>
  <div class="ap-box"><span class="ap-kicker">04 / Compare</span><b>Inspect responses</b><p>Compare probe predictions against refusal or compliance.</p></div>
</div>

What I find useful about the method is that it separates two questions: *what safety-relevant information is linearly accessible?* and *how does the model actually respond?*

## 03. What we observed

In the original sprint report, unsafe-prompt information was often **linearly decodable before generation**. Behavioural results also varied across model families: Qwen models generally refused more consistently than Mistral models in our evaluated settings, while the larger Mistral model showed safer behaviour than the smaller one. The results suggest that parameter count alone does not explain jailbreak susceptibility.

One result particularly stayed with me:

<div class="ap-highlight">
  <span class="ap-kicker">A finding worth examining</span>
  <div class="ap-highlight-grid">
    <div class="ap-number">11 / 12</div>
    <p>In the reported <strong>Mistral-7B / XSTest</strong> analysis, 11 of the 12 unsafe responses occurred on prompts that the selected linear probe classified as risky. A risk-related distinction was decodable, but this did not ensure refusal.</p>
  </div>
</div>

I want to be precise about what this does and does not mean. It does **not** establish that the model consciously recognized a dangerous request and chose to ignore that knowledge. Rather, a classifier could recover information predictive of risk from the model's activations while its response was labelled unsafe.

## 04. What I would interpret cautiously

This was an early-stage hackathon project, not a definitive explanation of refusal. Our response labels relied on a rule-based detector using refusal phrases. Such a detector can misclassify partial refusals or ambiguous answers, and some of the failure-case samples were small.

More importantly, **decodability is not causality**. Detecting risk from an activation does not show that the model itself uses that representation when determining whether to refuse. To make a stronger mechanistic claim, we would need controlled interventions, such as activation patching, and a more robust response evaluation.

For me, that limitation is not a reason to abandon the question. It tells us what the next experiment needs to distinguish.

## 05. Where I took this research next

After the hackathon, I kept returning to the relationship between harm recognition and safe behaviour. A question I wanted to explore further was whether stronger harm recognition as models scale necessarily translates into more reliable refusals.

<div class="ap-followup">
  <span class="ap-kicker">Independent follow-up / Research notes</span>
  <h3>Knowing ≠ Refusing: Does Scaling Harm Recognition Scale Safe Behaviour?</h3>
  <p>This continuation develops the same question through the lens of model scaling: is there a consistent relationship between how well harmful prompts can be distinguished from internal representations and how safely a model actually responds?</p>
  <p>I am treating this as an ongoing research direction rather than presenting it here as a separate published result.</p>
  <a href="https://app.notion.com/p/Knowing-Refusing-Does-Scaling-Harm-Recognition-Scale-Safe-Behaviour-3c90af7a6cb480c8b236c89937b8f0e9#3c90af7a6cb4805daefecfb22c3c1dc6" target="_blank" rel="noopener noreferrer">My follow-up study on Notion ↗</a>
</div>

I would especially like to understand whether the relation between a harm signal and refusal depends on model architecture, alignment training or the stage of computation at which that signal appears.

## 06. How this fits into my broader research

The original project started with a practical question about jailbreak vulnerability. What stayed with me was a more general problem: **why might information that is detectable within a model fail to translate into its behaviour?**

I see a connection between this work and my investigations of evidence insufficiency. In both cases, it's tempting to describe the model as "knowing" something. Yet our experiments often support a narrower statement: information is *predictable from its representations*. Understanding how that information influences an output is a separate, and potentially more important, scientific question.

That's the direction I would like to keep exploring.

<div class="ap-end" markdown="1">
<span class="ap-kicker">Project &amp; materials</span>

**Original project:** *Probing Jailbreak Brittleness: Capability Limits vs Alignment Failures in Small Language Models*

**Team:** Baisayan Bhattacharya, Sankeerthana Satini, Harshprabha, Devansh Gupta (Team Epoch)

**Event:** Global South AI Safety Hackathon · June 2026 · Apart Research Sprint

<div class="ap-end-links">
  <a href="https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/518e9c06308e118a-ca3079f6-5452-4890-9f47-3f3bb76f5f38-Epoch-Probing-Jailbreak-Brittleness.pdf" target="_blank" rel="noopener noreferrer">Original report ↗</a>
  <a href="https://github.com/SoftSage07/slm-jailbreak-brittleness" target="_blank" rel="noopener noreferrer">Team code ↗</a>
  <a href="https://apartresearch.com/sprints/projects/probing-jailbreak-brittleness-capability-limits-vs-alignment-failures-in-small-language-models-7lk9" target="_blank" rel="noopener noreferrer">View the project on Apart Research ↗</a>
</div>
</div>

</div>
