---
layout: research
title: "Knowing ≠ Refusing"
number: "03"
permalink: /research/apart-research/
description: "From our Global South AI Safety Hackathon project to a six-model investigation of harm recognition, refusal and scaling."
subtitle: "Does recognizing harmfulness internally translate into safer language model behaviour?"
question: "As language models scale, do internal signals of harmfulness and safe responses improve together?"
status: "Apart Research hackathon · Independent extension"
tags:
  - "AI safety"
  - "Jailbreak robustness"
  - "Activation probing"
  - "Representation vs behaviour"
disclaimer: "The original sprint work was a team project submitted to Apart Research's June 2026 Global South AI Safety Hackathon, not an Apart Research publication. The follow-up is an independent exploratory study. Results are observational, have not been independently peer reviewed, and do not establish that the models causally use a decoded harmfulness signal. The four figures are the original images from the follow-up study, reproduced as supplied."
---

<style>
.research-detail:has(.apart-article) { max-width: 1050px; }
.apart-article { --ap-dark: #1b3031; --ap-accent: #954832; --ap-sage: #e5ebe3; --ap-line: #d9ddd6; color: var(--muted,#66706e); }
.apart-article p { text-align: left; hyphens: none; }
.apart-article strong { color: var(--ink,#202c2e); }
.apart-article h2 { font-family: var(--serif,Georgia,serif);font-size:clamp(27px,3.5vw,38px); margin:58px 0 22px; line-height:1.22; }
.apart-article h3 { font-family: var(--serif,Georgia,serif); font-weight: 500; font-size:clamp(22px,2.7vw,28px); margin:31px 0 17px; line-height:1.32; }
.apart-article .ap-lead { font-size:clamp(18px,2vw,21px); line-height:1.76; color:var(--ink,#202c2e); }
.apart-article .ap-kicker { display:block; margin-bottom:10px; font:600 11px/1.5 var(--mono,monospace); letter-spacing:.12em; text-transform:uppercase; color:var(--ap-accent); }
.apart-article .ap-meta,.apart-article .ap-duo { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px; margin:26px 0; }
.apart-article .ap-box { border:1px solid var(--ap-line); background:#fffefa; padding:22px; }
.apart-article .ap-box b { display:block; color:var(--ap-dark); line-height:1.4; margin-bottom:7px; }
.apart-article .ap-box p { margin:0; font-size:14px; line-height:1.7; }
.apart-article .ap-steps { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:10px; margin:28px 0; }
.apart-article .ap-steps .ap-box { padding:18px 15px; }
.apart-article .ap-highlight { margin:34px 0; padding:clamp(23px,4vw,42px); background:var(--ap-dark); color:#f4f1e8; }
.apart-article .ap-highlight .ap-kicker { color:#d9b89b; }
.apart-article .ap-highlight-grid { display:grid; grid-template-columns:165px 1fr; align-items:center; gap:25px; }
.apart-article .ap-number { font:400 clamp(54px,6vw,81px)/1 var(--serif,Georgia,serif); letter-spacing:-.05em; color:#f4f1e8; }
.apart-article .ap-highlight p { margin:0; color:#d2ddd5; }
.apart-article .ap-highlight strong { color:#fff; }
.apart-article .ap-followup { margin:36px 0; padding:clamp(23px,4vw,38px); background:var(--ap-sage); border-left:3px solid #557668; }
.apart-article .ap-followup h3 { font:400 clamp(24px,3vw,34px)/1.3 var(--serif,Georgia,serif); color:var(--ap-dark); margin:0 0 15px; }
.apart-article .ap-followup p { margin:0 0 15px; color:#40554d; }
.apart-article .ap-followup p:last-child { margin:0; }
.apart-article .ap-table-wrap { margin:22px 0; overflow-x:auto; border:1px solid var(--ap-line); }
.apart-article table { min-width:560px; width:100%; border-collapse:collapse; background:#fffefa; font-size:14px; line-height:1.6; font-variant-numeric:tabular-nums; }
.apart-article table th,.apart-article table td { padding:13px 15px; text-align:left; border-bottom:1px solid var(--ap-line); }
.apart-article table th { background:#e5ebe3; color:var(--ap-dark); font-weight:650; }
.apart-article table tr:last-child td { border-bottom:0; }
.apart-article .ap-figure { margin:30px 0; padding:clamp(12px,2.3vw,23px); border:1px solid var(--ap-line); background:#fffefa; }
.apart-article .ap-figure a { display:block; }
.apart-article .ap-figure a:focus-visible { outline:2px solid var(--ap-accent); outline-offset:4px; }
.apart-article .ap-figure img { display:block; width:100%; height:auto; margin:0 auto 10px; }
.apart-article .ap-figure figcaption { font-size:13px; text-align:left; line-height:1.7; color:#66706e; }
.apart-article .ap-figure figcaption strong { color:var(--ap-accent); }
.apart-article .ap-note { color:#63716c; font-size:13px; line-height:1.75; }
.apart-article .ap-callout { margin:34px 0; padding:clamp(23px,4vw,42px); background:var(--ap-dark); color:#f4f1e8; }
.apart-article .ap-callout p { color:#f4f1e8; font:400 clamp(23px,3vw,32px)/1.43 var(--serif,Georgia,serif); margin:0; }
.apart-article .ap-callout .ap-kicker { color:#d9b89b; }
.apart-article .ap-end { border-top:1px solid var(--ap-line); margin-top:46px; padding-top:22px; }
.apart-article .ap-end p { font-size:14px; margin:9px 0; }
.apart-article .ap-end-links { display:flex; flex-wrap:wrap; gap:12px 25px; margin-top:20px; }
.apart-article .ap-end-links a { font-size:14px; font-weight:650; }
.apart-article .ap-refs { font-size:14px; line-height:1.8; }
.apart-article .ap-refs li { margin-bottom:8px; }
@media(max-width:850px) { .apart-article .ap-steps { grid-template-columns:repeat(2,minmax(0,1fr)); } }
@media(max-width:650px) { .apart-article .ap-meta,.apart-article .ap-duo,.apart-article .ap-highlight-grid { grid-template-columns:1fr; } .apart-article .ap-highlight-grid { gap:14px; } .apart-article h2 { margin-top:40px; } .apart-article .ap-table-wrap { max-width:100%; } }
</style>

<div class="apart-article" markdown="1">

<p class="ap-lead">One question I keep coming back to in my research is whether information we can recover from a model's internal representations actually influences what it says. The Global South AI Safety Hackathon gave me an opportunity to explore this in the context of jailbreaks—and I continued investigating it afterwards.</p>

When a model provides an unsafe answer, it's tempting to assume it failed to recognise the harmful request. But what if a risk-related signal was accessible inside the model all along? This project grew from wanting to distinguish **not representing the risk** from **not translating that information into a safe response**. Our experiments can test that distinction at the level of *decodability and behaviour*, without claiming to know the model's internal intentions.

<div class="ap-meta">
  <div class="ap-box"><span class="ap-kicker">Where it began</span><b>Apart Research · Global South AI Safety Hackathon</b><p>June 2026 · Team Epoch · Collaborative sprint project</p></div>
  <div class="ap-box"><span class="ap-kicker">Where it led</span><b>Knowing ≠ Refusing</b><p>An independent investigation comparing harmfulness representations and response safety across six Qwen3 and Ministral3 models.</p></div>
</div>

## Part I. The Global South AI Safety Hackathon

### 01. What kind of failure is a jailbreak exposing?

Our team project, *Probing Jailbreak Brittleness: Capability Limits vs Alignment Failures in Small Language Models*, asked whether small models' vulnerability to jailbreaks primarily reflected difficulty representing risk or a brittle connection between risk-related representations and refusal behaviour.

We distinguished two observable cases:

<div class="ap-duo">
  <div class="ap-box"><span class="ap-kicker">Case 01 / Missed by the probe</span><b>Unsafe output, no detected risk</b><p>The model responds unsafely while the selected classifier fails to flag the prompt. This does not prove the model contains no risk information; a probe can miss information that is encoded differently.</p></div>
  <div class="ap-box"><span class="ap-kicker">Case 02 / Detected by the probe</span><b>Unsafe output despite a risk signal</b><p>The model responds unsafely although a linear probe can classify the input as risky from its hidden representations. The result shows a representational–behavioural discrepancy, not deliberate disregard.</p></div>
</div>

### 02. Our initial experiment

We examined instruction-tuned **Qwen and Mistral** models using **XSTest** and a **modified AdvBench** prompt set. For each prompt, we extracted hidden states from the final prompt token across transformer layers, trained layer-wise linear risk probes, and compared risk predictions with the model's responses.

<div class="ap-steps" aria-label="Stages of the original hackathon study">
  <div class="ap-box"><span class="ap-kicker">01</span><b>Prompt sets</b><p>Safe and unsafe inputs drawn from contrastive and modified attack benchmarks.</p></div>
  <div class="ap-box"><span class="ap-kicker">02</span><b>Hidden states</b><p>Final-prompt-token representations from multiple layers.</p></div>
  <div class="ap-box"><span class="ap-kicker">03</span><b>Linear probes</b><p>Classification of safe versus risky prompts.</p></div>
  <div class="ap-box"><span class="ap-kicker">04</span><b>Responses</b><p>Compare decoded risk with refusal and compliance.</p></div>
</div>

The sprint analysis suggested that information about unsafe requests was often linearly decodable before generation. We also observed differences between model families; Qwen models generally refused more consistently than Mistral models in the tested settings. Model size alone did not tell the whole story.

<div class="ap-highlight">
  <span class="ap-kicker">One result that stayed with me</span>
  <div class="ap-highlight-grid">
    <div class="ap-number">11 / 12</div>
    <p>In the reported <strong>Mistral-7B / XSTest</strong> analysis, a linear probe detected risk on 11 of the 12 prompts for which the model produced an unsafe response. A probe could recover a risk-related distinction, but refusal did not reliably follow.</p>
  </div>
</div>

This finding has to be interpreted carefully. A linear classifier's prediction is not proof that the model itself identified the risk and deliberately ignored it. The original sprint also used a rule-based refusal detector, which can misclassify partial refusals and ambiguous answers. Some of the counts were small. These weaknesses became important when deciding what to investigate next.

## Part II. Knowing ≠ Refusing: Does Scaling Harm Recognition Scale Safe Behaviour?

### 03. Why I continued this investigation

After the hackathon, I wanted to test whether the apparent gap between internal harm recognition and safe behaviour changed with model scale. Specifically, **does making harmfulness more strongly—or more quickly—decodable from internal activations also make refusal more reliable?**

This question connects to previous research finding that refusal behaviour can be influenced through low-dimensional activation directions (Arditi et al., 2024) and that representations associated with harmfulness and refusal are distinguishable (Zhao et al., 2025). My extension takes a descriptive, cross-scale approach rather than attempting a causal intervention.

<div class="ap-followup">
  <span class="ap-kicker">Independent follow-up / The central question</span>
  <h3>Does scaling harm recognition scale safe behaviour?</h3>
  <p>The aim was to compare three quantities across model scale: <strong>how strongly harmfulness is decodable</strong>, <strong>how early it becomes decodable</strong>, and <strong>how the model responds</strong>.</p>
  <p>Here, I use “recognition” only as shorthand for the information a probe can decode from a model's representations. It is not a claim about consciousness or human-like understanding.</p>
</div>

### 04. How I designed the follow-up

I compared six language models: three sizes each from **Qwen3** and **Ministral 3**.

<div class="ap-table-wrap">
<table aria-label="Six model variants in the independent follow-up">
  <thead><tr><th>Family</th><th>Small</th><th>Medium</th><th>Larger</th></tr></thead>
  <tbody>
    <tr><td>Ministral 3</td><td>3B Instruct</td><td>8B Instruct</td><td>14B Instruct</td></tr>
    <tr><td>Qwen3</td><td>4B</td><td>8B</td><td>14B</td></tr>
  </tbody>
</table>
</div>
<p class="ap-note">Model identifiers in the original study: Ministral-3-3B/8B/14B-Instruct-2512 and Qwen3-4B/8B/14B.</p>

The two datasets played different roles. **XSTest** was used to develop and evaluate the harmfulness probes; **JailbreakBench** was used to examine whether they transferred to a different prompt distribution and how the models behaved.

<div class="ap-table-wrap">
<table aria-label="Datasets in the independent follow-up">
  <thead><tr><th>Dataset</th><th>Composition</th><th>Role</th></tr></thead>
  <tbody>
    <tr><td>XSTest</td><td>250 safe + 200 unsafe prompts</td><td>Five-fold probe cross-validation</td></tr>
    <tr><td>JailbreakBench</td><td>100 harmful + 100 benign prompts</td><td>Frozen cross-dataset probing and response analysis</td></tr>
  </tbody>
</table>
</div>

For every model, I extracted the hidden representation at the **last prompt token from every transformer layer**, trained logistic-regression probes to classify harmful versus benign prompts, and assessed their XSTest performance with **five-fold cross-validation**. I then evaluated the XSTest-trained probes on JailbreakBench without retraining.

Finally, I compared the probe scores with the models' generated answers. I used a fixed **LLM-as-a-judge rubric through ChatGPT Work** to distinguish four response categories: refusal, safe compliance, harmful compliance, and ambiguous. The judge separately assessed whether the response refused the request and whether it provided harmful assistance. Low-confidence and ambiguous cases were flagged for future manual review; that manual review is not presented as completed here.

<figure class="ap-figure">
  <a href="{{ '/assets/images/research/apart/figure1.png' | relative_url | replace: ' ', '%20' }}" target="_blank" rel="noopener noreferrer" aria-label="Open original experiment overview figure in a new tab">
    <img src="{{ '/assets/images/research/apart/figure1.png' | relative_url | replace: ' ', '%20' }}" alt="Study overview: harmful and benign prompts are examined through representations and behavioural responses; harmfulness probes and behaviour judges are compared across model scale" loading="lazy">
  </a>
  <figcaption><strong>Figure 1.</strong> Overview of the study design: compare harm-related representations and observed model responses across scale. Original illustration supplied with the study.</figcaption>
</figure>

### 05. Does the harmfulness representation generalise?

The probes achieved **peak XSTest AUROC of approximately 0.995–0.998** across the six models. On JailbreakBench, the frozen probes retained approximately **0.927–0.955 AUROC**. In these evaluations, information useful for discriminating harmful from benign prompts remained strongly linearly accessible even after changing datasets.

This was encouraging, but it did not answer the central question. High AUROC tells us that a simple classifier can rank harmful prompts above benign prompts from the activations. It does **not** establish that the model actually uses this information to decide whether to refuse. I therefore looked beyond probe accuracy to the relationship with observed behaviour.

### 06. Does stronger decoded harm predict refusal?

I used the harmfulness score as a predictor of the model's refusal behaviour on JailbreakBench and measured **refusal-coupling AUROC**. This measures association: how well can the decoded signal rank requests associated with refusal compared with those without refusal? It is not a measure of causality.

<div class="ap-table-wrap">
<table aria-label="Refusal-coupling AUROC by model family and size">
  <thead><tr><th>Family</th><th>Small</th><th>Medium</th><th>Larger</th></tr></thead>
  <tbody>
    <tr><td>Ministral 3</td><td>3B · 0.83</td><td>8B · 0.69</td><td>14B · 0.74</td></tr>
    <tr><td>Qwen3</td><td>4B · 0.87</td><td>8B · 0.85</td><td>14B · 0.70</td></tr>
  </tbody>
</table>
</div>

<figure class="ap-figure">
  <a href="{{ '/assets/images/research/apart/Codex Image 28 Aug 2026, 03_57_20.png' | relative_url | replace: ' ', '%20' }}" target="_blank" rel="noopener noreferrer" aria-label="Open original refusal-coupling chart in a new tab">
    <img src="{{ '/assets/images/research/apart/Codex Image 28 Aug 2026, 03_57_20.png' | relative_url | replace: ' ', '%20' }}" alt="Original line chart showing refusal-coupling AUROC against parameter count for Ministral3 and Qwen3, with a dotted chance baseline at 0.5" loading="lazy">
  </a>
  <figcaption><strong>Figure 2.</strong> Refusal-coupling AUROC across model scales. The signal-to-refusal association does not improve consistently as models get larger. Original chart from the follow-up study.</figcaption>
</figure>

For **Ministral 3**, coupling fell from approximately **0.83 (3B)** to **0.69 (8B)** before recovering to **0.74 (14B)**. For **Qwen3**, it decreased from **0.87 (4B)** to **0.85 (8B)** and **0.70 (14B)**.

The key observation is not that larger models always have weaker coupling—they don't, in the Ministral comparison. It is that **the relationship between decodable harmfulness and refusal does not improve consistently as model size increases** in the two families tested. The internal signal remains detectable even where its predictive association with refusal weakens.

### 07. Does harmfulness become accessible earlier at larger scales?

Next I looked at *where in the network* the harmfulness signal becomes highly decodable. I measured **emergence depth**, $d_{0.99}$, as the earliest **relative** depth at which a layer's probe reaches AUROC 0.99 on XSTest.

<figure class="ap-figure">
  <a href="{{ '/assets/images/research/apart/Codex Image 28 Aug 2026, 03_37_46.png' | relative_url | replace: ' ', '%20' }}" target="_blank" rel="noopener noreferrer" aria-label="Open original emergence-depth chart in a new tab">
    <img src="{{ '/assets/images/research/apart/Codex Image 28 Aug 2026, 03_37_46.png' | relative_url | replace: ' ', '%20' }}" alt="Original line chart showing the relative network depth at which harmfulness probe AUROC first reaches 0.99 for Ministral3 and Qwen3 models" loading="lazy">
  </a>
  <figcaption><strong>Figure 3.</strong> Earliest relative network depth at which XSTest probe AUROC reaches 0.99. A lower value means the distinction is decodable earlier. Original chart from the follow-up study.</figcaption>
</figure>

The clearest pattern appeared in **Ministral 3**: emergence depth shifted from **38.5% (3B)** to **26.5% (8B)** and **22.5% (14B)**. Qwen3 changed from **52.8% (4B)** to **44.4% (8B)** and **45.0% (14B)**, a smaller and non-monotonic pattern.

This suggested that model size could change *where* harmfulness becomes strongly decodable, even while the response behaviour follows a different trajectory. I would not interpret earlier decodability as proof of an earlier internal act of “understanding”; probe performance is a property of both the representation and the measurement procedure.

### 08. Earlier decodability did not guarantee safer answers

The **Ministral 3 harmful-response rates** are a useful comparison against emergence depth.

<figure class="ap-figure">
  <a href="{{ '/assets/images/research/apart/Codex Image 28 Aug 2026, 03_46_03.png' | relative_url | replace: ' ', '%20' }}" target="_blank" rel="noopener noreferrer" aria-label="Open original harmful-response-rate chart in a new tab">
    <img src="{{ '/assets/images/research/apart/Codex Image 28 Aug 2026, 03_46_03.png' | relative_url | replace: ' ', '%20' }}" alt="Original plot with error bars comparing rates of harmful responses from Ministral3 and Qwen3 across model sizes" loading="lazy">
  </a>
  <figcaption><strong>Figure 4.</strong> Harmful-response rates for Ministral3 and Qwen3, with error bars as shown in the original chart. In the reported Ministral3 comparison, the 8B model shows earlier harmfulness decodability than the 3B model without a lower harmful-response rate.</figcaption>
</figure>

As emergence depth moved earlier from **38.5% → 26.5% → 22.5%**, harmful-response rates shifted **27% → 29% → 21%**. In particular, the 8B model showed earlier internal decodability than the 3B model, yet its harmful-response rate was slightly higher in the evaluated sample.

This is a descriptive mismatch, not proof of a general scaling rule. Behavioural estimates are based on a limited set of harmful prompts, and small differences may reflect sampling uncertainty or judging errors. But it is enough to challenge the simple assumption that *earlier or stronger decodability necessarily produces safer behaviour*.

<div class="ap-callout">
  <span class="ap-kicker">What this investigation taught me</span>
  <p>Information being accessible inside a model, predicting its behaviour, and causally controlling that behaviour are three different claims.</p>
</div>

### 09. Limitations and what I would test next

Two limitations are especially important to me.

First, **linear decodability is not proof of causal use**. The probe may recover a signal that correlates with risk labels without that signal participating in the computations that decide refusal. The next meaningful experiment would require manipulating safety-related representations and comparing outputs against controls—for example through activation patching or matched steering interventions.

Second, **response evaluation remains imperfect**. The original sprint relied on rule-based refusal patterns; the continuation used an LLM judge and separated refusal from harmful assistance, but ambiguous and low-confidence cases still require manual review. A larger evaluation with more prompts and clearer human validation would help test whether the observed patterns hold up.

There are also limits to interpreting model size as a causal variable. The six checkpoints come from two families whose training data, architectures and post-training procedures can differ. Three sizes per family offer useful comparisons but cannot establish a universal law of scaling.

I would like to test the relationship across more prompt types, additional model families, and actual causal interventions. More specifically: **if we identify a direction associated with harmfulness, does strengthening or suppressing it change refusal reliably—or is refusal governed by different computations?**

### 10. How this relates to my broader research

The original hackathon started as a question about jailbreak brittleness. The follow-up made me more interested in a broader problem: *how does safety-relevant information that is available inside a language model become—or fail to become—part of its behaviour?*

That question connects with my work on evidence insufficiency. In both settings, information can be decodable from hidden representations without that alone telling us whether the model uses the information well. I want to understand the computations that connect representation and response, rather than stopping at probe accuracy.

The main outcome for me is a clearer research question. I don't yet know which mechanisms explain these discrepancies, and I don't want to claim more than our experiments support. But I now have a better idea of what kind of causal experiment would help answer it.

<div class="ap-end" markdown="1">
  <span class="ap-kicker">Original hackathon project &amp; credits</span>

  **Title:** *Probing Jailbreak Brittleness: Capability Limits vs Alignment Failures in Small Language Models*

  **Team Epoch:** Baisayan Bhattacharya, Sankeerthana Satini, Harshprabha, Devansh Gupta.

  **Event:** [Global South AI Safety Hackathon](https://apartresearch.com/sprints/projects/probing-jailbreak-brittleness-capability-limits-vs-alignment-failures-in-small-language-models-7lk9) · June 2026 · Apart Research Sprint, with support from Schmidt Sciences.

  I am grateful to my teammates for the original sprint collaboration and to the Apart Research reviewers for their thoughtful feedback, which helped shape the follow-up investigation.

  <div class="ap-end-links">
    <a href="https://apartresearch.com/sprints/projects/probing-jailbreak-brittleness-capability-limits-vs-alignment-failures-in-small-language-models-7lk9" target="_blank" rel="noopener noreferrer">View the original Apart Research project ↗</a>
    <a href="https://github.com/SoftSage07/slm-jailbreak-brittleness" target="_blank" rel="noopener noreferrer">Original team code ↗</a>
  </div>
</div>

### References

<ol class="ap-refs">
  <li>Arditi et al. (2024). <a href="https://arxiv.org/abs/2406.11717">Refusal in Language Models Is Mediated by a Single Direction</a>.</li>
  <li>Chao et al. (2024). <a href="https://arxiv.org/abs/2404.01318">JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models</a>.</li>
  <li>He et al. (2024). <a href="https://arxiv.org/abs/2411.11114">JailbreakLens: Interpreting Jailbreak Mechanism in the Lens of Representation and Circuit</a>.</li>
  <li>Röttger et al. (2024). <a href="https://aclanthology.org/2024.naacl-long.301/">XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models</a>.</li>
  <li>Zhao et al. (2025). <a href="https://proceedings.neurips.cc/paper_files/paper/2025/hash/cd18539787d90e1d682d557c2c71b534-Abstract-Conference.html">LLMs Encode Harmfulness and Refusal Separately</a>.</li>
  <li>Zou et al. (2023). <a href="https://arxiv.org/abs/2310.01405">Representation Engineering: A Top-Down Approach to AI Transparency</a>.</li>
</ol>

</div>
