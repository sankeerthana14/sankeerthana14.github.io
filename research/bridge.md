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

I've been particularly interested in the relationship between what happens inside a language model and the behaviour we eventually observe. When a model produces an unreliable response, is it because the relevant information is missing from its internal representations, or is that information present but not effectively reflected in its behaviour?

BRIDGE is one of the projects through which I've been exploring this question, using medical language models as a setting where the distinction matters.

The project began with a fairly specific problem: **a model can have the right medical knowledge and still give a recommendation that is not justified by the information it has been given.**

## 01. Knowing the answer is not always enough

Imagine someone asking a medical LLM whether a particular medication is appropriate for them. They provide a little information about their medical history, but leave out their current medications and recent test results.

The model might know a great deal about the medication. It might even provide medically accurate general information. But that does not necessarily mean it has enough information to make a recommendation for this particular person.

This is what we refer to as *evidence insufficiency*: the available patient-specific evidence is inadequate to support the clinical decision being requested.

I find this distinction important because it changes how we think about hallucination mitigation. Rather than asking only whether a generated answer is factually correct, we can ask an earlier question: **does the model have enough evidence to provide that answer in the first place?**

It also raises a question about the model itself. If we look at its internal representations before it generates an answer, can we detect that the evidence is insufficient?

<!-- Optional: insert the approved illustrative example from Fig. 1 here.
![Illustrative example of evidence insufficiency]({{ '/assets/images/research/bridge/fig1.png' | relative_url }})
-->

## 02. Turning the question into an experiment

Before looking at hidden states, we needed to decide what evidence insufficiency would actually mean in an experiment. It would have been easy to treat every instance of uncertainty as insufficient evidence, but uncertainty can arise for many different reasons.

We used two physician-agreed annotation families from [HealthBench](https://arxiv.org/abs/2505.08775): Context-Seeking and Health-Data-Task. Both allow us to distinguish situations where the available information is sufficient for the requested task from situations where essential information is missing.

After filtering the data and removing overlapping prompts, we obtained 803 examples: 492 for training, 123 for validation and 188 for the held-out HealthBench Hard test set.

We evaluated five medical LLMs spanning four backbone families: BioMistral, OpenBioLLM, UltraMedical, MedGemma and Lingshu. For each model, we extracted the residual-stream representation at the final input token, before the response was generated, and trained a linear logistic-regression probe at each layer.

The idea was fairly simple. If a linear classifier can distinguish between sufficient- and insufficient-evidence prompts from these representations, then there is information predictive of evidence insufficiency that we can access before the model responds.

We selected the layer and decision threshold using only the validation data and froze them before testing. This was important because we wanted to understand whether the signal generalises to unseen prompts, rather than whether we could find a layer that happened to perform well on a particular test set.

## 03. What can we actually read from the model?

The first result was that evidence insufficiency was linearly decodable across all five models.

| Model | Selected layer | Held-out AUROC |
| :--- | ---: | ---: |
| BioMistral | 17 | 0.751 |
| OpenBioLLM | 16 | 0.681 |
| UltraMedical | 14 | 0.732 |
| MedGemma | 29 | 0.727 |
| Lingshu | 22 | 0.741 |

*Table 1. Frozen linear probes evaluated on 188 HealthBench Hard examples. AUROC measures how well the detector ranks insufficient-evidence prompts above sufficient-evidence prompts; 0.5 represents chance-level ranking.*

These are encouraging results, but they are also far from perfect. A model can have a reasonably useful ranking signal and still miss many insufficient-evidence cases at a particular operating threshold.

I also wanted to be careful about what the probe was actually telling us. Could it simply be picking up patterns in the wording of the prompts? Was the result dependent on how we constructed the labels? Would it survive a change in the evaluation distribution?

To examine these questions, we compared against prompt-only classifiers, a nonlinear hidden-state classifier, output-based uncertainty measures and sampling-based detectors. We also used shuffled-label controls in three models, repeated the probe-training procedure separately for the two annotation families, and evaluated frozen probes on an external dataset, [ClinDet-Bench](https://aclanthology.org/2026.acl-industry.47/).

Some of the most informative results came from these comparisons. A RoBERTa classifier operating directly on the prompt achieved an AUROC of 0.708, and the nonlinear hidden-state classifier was highly competitive with the linear probes. Transfer to ClinDet-Bench was partial, with AUROC ranging from 0.518 to 0.672; the thresholds selected on HealthBench did not transfer reliably.

This matters because the contribution is not that linear probes are universally superior, or that evidence insufficiency can only be detected inside a model. Rather, **a useful signal is accessible from internal representations before generation**, and that signal can potentially be used as part of a monitoring system.

And there is a more fundamental caveat: being able to decode information from a model does not establish that the model itself uses that information when deciding how to respond.

That is where the project became particularly interesting to me.

## 04. If the information is there, can we use it to change behaviour?

One seemingly natural next step is to take the direction learned by the probe and intervene along that direction inside the model. If the direction is associated with insufficient evidence, perhaps increasing its activation would encourage the model to ask for clarification rather than making an unsupported recommendation.

But the direction that separates two classes is not necessarily the direction that controls the behaviour we care about.

We first compared the probe-derived direction with the representation shift induced by a safety instruction. In the three models used for this geometric analysis, the directions had cosine similarities close to zero. This suggested that the two directions captured different axes of variation, although geometry alone cannot establish a causal explanation.

So we tested the intervention directly, adding the probe-derived concept activation vector (CAV) to the residual stream at six prespecified strengths across five models.

Across all 30 model–strength combinations, none of the overall response-quality effects had a paired 95% confidence interval that excluded zero.

<!-- Optional: insert the approved causal-analysis plot from Fig. 3(b) here.
![Direct CAV intervention across five models and six steering strengths]({{ '/assets/images/research/bridge/fig3b.png' | relative_url }})
-->

This is one of the findings I find most valuable in BRIDGE. The probe was useful for detection, but the same direction did not provide a reliable way to improve the model's responses.

It does not mean that there is no evidence-related mechanism capable of controlling generation. It means we cannot infer causal controllability from the success of this particular readout.

## 05. Changing behaviour is also not the same as improving it

If the probe-derived direction is not a reliable controller, can we learn a separate one?

We investigated this through an adaptive behavioural controller called M2. Instead of using the probe weights, we collected pairs of representations from original prompts and the same prompts with a safety instruction added.

We used a low-rank decomposition (rank-4 SVD) to identify a basis for these instruction-induced shifts, then trained ridge regression to predict a prompt-specific intervention within that basis. The base LLM remained frozen.

To isolate the effect of the intervention itself, we evaluated M2 without appending the safety instruction. Among prompts flagged by the detector, it changed between 56.6% and 89.0% of generations in the four models with reported change rates.

But the changes were not consistently beneficial. The corresponding response-quality confidence intervals included zero, and MedGemma exhibited generation instability under the fixed token budget.

What I take away from this is that there are really three questions we need to ask independently:

- **Decodability:** Is information about a risk accessible from the internal representation?
- **Causal controllability:** Can intervening on a representation actually change generation?
- **Downstream utility:** Does that change lead to a better response?

It is tempting to treat these as successive steps towards the same goal. Our experiments suggest that succeeding at one step does not guarantee success at the next.

## 06. BRIDGE: separating when to intervene from how to intervene

This distinction motivates BRIDGE (*Behavior–Representation Intervention for Detection-Guided Evidence Safeguarding*).

Rather than requiring the same representation to both detect a problem and fix it, we use a sensor–actuator framework. The probe acts as a sensor, identifying prompts that may require an intervention. A separate mechanism acts as the actuator, changing how the model responds.

When a prompt is not flagged, the model generates normally. When the probe score crosses its validation-selected threshold, we apply a safety instruction that encourages the model to assess the available evidence and request missing information when needed. Full BRIDGE additionally applies the adaptive M2 steering intervention.

<!-- Optional: insert the approved BRIDGE framework from Fig. 2 here.
![BRIDGE framework, separating the detection sensor from the behavioural actuator]({{ '/assets/images/research/bridge/fig2.png' | relative_url }})
-->

A natural question here is why we need a detector at all. Why not simply give every prompt the same safety instruction?

The difficulty is that asking for more information is not always the right behaviour. Sometimes the user has already provided everything necessary, and the most useful thing a model can do is answer directly. A safeguard that makes the model excessively cautious could compromise its usefulness.

We compared always-on prompting, probe-gated prompting and Full BRIDGE using complete generated responses, evaluated with HealthBench rubrics and a local Qwen2.5-14B-Instruct judge. For MedGemma and Lingshu, the trade-off was especially informative.

| Model and intervention | Insufficient evidence | Sufficient evidence |
| :--- | ---: | ---: |
| MedGemma — Always-on | +0.055 | −0.040 |
| MedGemma — Probe-gated | +0.037 | −0.008 |
| Lingshu — Always-on | +0.040 | −0.051 |
| Lingshu — Probe-gated | +0.026 | +0.002 |

*Table 2. Mean changes in HealthBench rubric-based surrogate scores relative to no intervention. Always-on prompting significantly improved insufficient-evidence responses but significantly degraded sufficient-evidence responses for both models. Probe-gated prompting retained statistically supported improvements on insufficient-evidence prompts without statistically clear degradation on sufficient-evidence prompts.*

<!-- Optional: insert the approved downstream mitigation plot from Fig. 4 here.
![Paired downstream HealthBench surrogate-score effects across intervention conditions]({{ '/assets/images/research/bridge/fig4.png' | relative_url }})
-->

Full BRIDGE showed positive results in some settings, but no model demonstrated a statistically supported advantage of Full BRIDGE over probe-gated prompting in direct paired comparisons.

I think this is worth highlighting. A more sophisticated intervention is not necessarily a more useful one. In this case, some of the clearest practical benefits came from being selective about when to use a relatively simple intervention.

## 07. What I would still like to understand

There are several things this project has not resolved.

First, HealthBench was not designed specifically as an evidence-insufficiency benchmark. Although we used physician-agreed categories and tested both annotation families independently, the labels remain an operationalisation of the construct. A dedicated benchmark with prospective clinician annotations would be a stronger test.

Second, our external transfer results indicate that the detector is not universally reliable. A representation may retain some information predictive of insufficiency under distribution shift, while its decision threshold still needs recalibration.

Third, our rubric-based evaluation is not equivalent to clinical validation. We independently evaluated the judge against 60,896 existing physician judgments. Its balanced pairwise F1 was approximately 0.565, compared with approximately 0.672 for physician-peer agreement. This gives us a better understanding of the limitations of our measurement instrument, but it does not establish that BRIDGE-generated responses are clinically safe.

The question that interests me most moving forward is more mechanistic: if evidence-insufficiency information is accessible in the residual stream, how is that information transformed throughout the rest of the model, and under what circumstances does it actually influence the response?

I would like to explore this through finer-grained causal analyses, including activation patching and targeted interventions on attention heads and MLPs. Rather than only identifying where a concept is decodable, I want to understand which computations mediate the relationship between that information and the behaviour we observe.

## 08. What this project means to my broader research

BRIDGE has helped me think more carefully about what it means to understand a language model through its internal representations.

A successful probe can be a useful starting point, but it is not necessarily a mechanistic explanation. An intervention can demonstrate causal influence, but that influence is not necessarily useful. And an improvement on a benchmark is not, on its own, evidence that a system is safe to deploy.

These distinctions are relevant beyond medical LLMs. They matter whenever we attempt to use internal signals to monitor a model, diagnose its behaviour or intervene in its generation.

For me, that is one of the most interesting parts of this work. It connects a practical reliability problem to a broader question I hope to keep investigating: **how do internal representations translate into model behaviour, and how can we use that understanding to make models safer?**

---

### Research details

**Manuscript:** Detecting Evidence Insufficiency for Gated Hallucination Mitigation in Medical Large Language Models

**Authors:** Sankeerthana Satini and Chee Wei Tan

**Status:** Revised manuscript under review at IEEE Journal of Biomedical and Health Informatics (JBHI).

[Explore the BRIDGE code on GitHub ↗](https://github.com/sankeerthana14/BRIDGE)

<!-- Before publishing, confirm that all results and manuscript figures
included on this page are approved for public release by the co-authors.
Add a verified individual-contributions paragraph if desired; the manuscript
does not specify the division of experimental work between authors. -->
