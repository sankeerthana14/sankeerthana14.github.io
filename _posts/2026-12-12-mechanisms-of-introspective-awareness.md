---
layout: post
title: "Mechanisms of Introspective Awareness: From Internal Representations to Self-Reports"
description: "Exploring the mechanisms underlying introspection, the distinction between accessing and reporting internal information, and the questions this raises about model behaviour."
date: 2026-12-12
author: "Sankeerthana Satini"
category: paper-reflections
read_time: 10

paper_authors:
  - "Uzay Macar"
  - "Li Yang"
  - "Atticus Wang"
  - "Peter Wallich"
  - "Emmanuel Ameisen"
  - "Jack Lindsey"
paper_published: 2026-03-22
paper_url: "https://arxiv.org/abs/2603.21396v5"

permalink: /writing/mechanisms-of-introspective-awareness/
---

<style>
/* Keep typography consistent with my other paper reflections. */

.article-body {
  font-size: 17px;
  line-height: 1.85;
  color: #213331;
}

.article-body p {
  margin: 0 0 1.25em;
}

.article-body h2 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(27px, 3vw, 34px);
  font-weight: 400;
  line-height: 1.3;
  letter-spacing: -0.025em;
  margin: 45px 0 22px;
}

.article-body h3 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(22px, 2.5vw, 27px);
  font-weight: 400;
  line-height: 1.4;
  margin: 32px 0 16px;
}

.article-body blockquote {
  margin: 25px 0;
  padding: 15px 23px;
  border-left: 3px solid #a14a30;
  background: #edf0e9;
  color: #31443d;
  font-style: normal;
}

.article-body .reflection-author-note {
  color: #62716a;
  font-size: 13px;
  font-style: italic;
  line-height: 1.8;
  border-top: 1px solid #d5dad1;
  padding-top: 20px;
  margin-top: 30px;
}

.article-body .mechanism-figure {
  background: #f0f1eb;
  border: 1px solid #d5dad1;
  border-radius: 8px;
  padding: clamp(16px, 4vw, 32px);
  margin: 32px 0;
}

.article-body .mechanism-figure-label {
  font-family: monospace;
  font-size: 11px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #a14a30;
  margin-bottom: 24px;
}

.article-body .mechanism-figure svg {
  display: block;
  width: 100%;
  max-width: 620px;
  height: auto;
  margin: 0 auto;
}

.article-body .mechanism-figure figcaption {
  font-size: 13px;
  color: #62716a;
  line-height: 1.7;
  margin-top: 20px;
}

.article-body .reflection-table {
  width: 100%;
  overflow-x: auto;
  margin: 25px 0;
}

.article-body .reflection-table table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.article-body .reflection-table th {
  background: #e3e7dc;
  color: #213331;
  text-align: left;
  padding: 13px;
  border-bottom: 1px solid #a8b3a6;
}

.article-body .reflection-table td {
  padding: 13px;
  vertical-align: top;
  border-bottom: 1px solid #d5dad1;
}

@media (max-width: 640px) {
  .article-body {
    font-size: 16px;
    line-height: 1.8;
  }

  .article-body .reflection-table table {
    font-size: 12px;
  }

  .article-body .reflection-table td,
  .article-body .reflection-table th {
    padding: 9px;
  }
}
</style>

## Why I Picked Up This Paper

In my [previous reflection on emergent introspective awareness]({{ '/writing/when-a-model-says-i-noticed-a-thought/' | relative_url }}), I explored Jack Lindsey's work investigating whether language models can recognise and report changes made to their own internal representations.

While reading that work, I found myself becoming increasingly interested in what actually happens inside the model when it produces an introspective report.

It is one thing for a model to correctly report that a concept has been injected into its residual stream. It is another thing to understand the computations that enable it to produce such a response.

What happens between the introduction of an internal representation and the model's verbal expression of that representation?

This question is particularly relevant to a broader research interest that I have been trying to explore:

> How do internal representations translate into model behaviour?

I came across Macar et al.'s *Mechanisms of Introspective Awareness* while looking for literature that could help me understand this relationship from a mechanistic perspective.

Rather than focusing solely on whether models exhibit introspective capabilities, the authors investigate when this capability emerges, what mechanisms underlie it, and whether it can be elicited more effectively.

In this reflection, I wanted to consolidate some of the methodological details I found interesting, particularly from Sections 5 and 6, as well as the questions that emerged while reading the paper.

---

## What Is the Paper Investigating?

The authors build upon the concept injection experiment introduced by Lindsey (2025).

A steering vector associated with a particular concept, such as bread, justice or orchids, is injected into the residual stream of a language model. The model is subsequently asked whether it notices an injection and, if so, what the injected concept is.

What I find particularly interesting about this experimental setup is that it separates introspection into two components.

**Detection:** Can the model recognise that something unusual has occurred within its internal representations?

**Identification:** Can the model correctly identify the concept associated with that change?

Initially, I was inclined to think of these as two successive stages of the same process.

The model first notices an anomaly and subsequently identifies what that anomaly is about.

However, one of the main findings of this paper is that the mechanisms responsible for these two capabilities appear to be largely distinct, although there is some overlap.

This distinction becomes particularly important in the later sections of the paper.

---

## A Few Methodological Details I Found Interesting

### 1. Separating Detection From Identification

The authors introduce four metrics to evaluate introspective behaviour.

<div class="reflection-table">
  <table>
    <thead>
      <tr>
        <th>Metric</th>
        <th>What is being measured?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Detection rate (TPR)</td>
        <td>How often the model reports detecting an injection when an injection has actually occurred.</td>
      </tr>
      <tr>
        <td>False positive rate (FPR)</td>
        <td>How often the model reports detecting an injection when no injection has occurred.</td>
      </tr>
      <tr>
        <td>Introspection rate</td>
        <td>How often the model both detects the injection and correctly identifies the injected concept.</td>
      </tr>
      <tr>
        <td>Forced identification rate</td>
        <td>How often the model correctly identifies the injected concept when an affirmative detection report is provided as a prefill.</td>
      </tr>
    </tbody>
  </table>
</div>

The inclusion of forced identification is a methodological decision that I particularly liked.

Suppose a model reports that it has not detected an injected concept.

Does this necessarily mean that it has no access to information about the injected concept?

Not necessarily.

By prefilling the beginning of the model's response with an affirmative detection statement, the authors can investigate whether the model is still capable of identifying the concept when the requirement to independently report detection is removed.

This provides a way to study identification without requiring successful detection first.

Of course, the prefill itself changes the model's subsequent computational context. Hence, successful forced identification should not automatically be interpreted as proof that the model had already identified the concept before the prefill was introduced.

Nevertheless, I think this is an interesting way of experimentally separating two capabilities that would otherwise be difficult to distinguish.

### 2. The Importance of Having Both Injected and Control Trials

While looking at Figure 2, I made a note to myself about the importance of having both injected and clean trials.

A high detection rate alone is insufficient evidence of introspective capability.

Consider two hypothetical models:

<div class="reflection-table">
  <table>
    <thead>
      <tr>
        <th>Metric</th>
        <th>Model A</th>
        <th>Model B</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Detection rate</td>
        <td>90%</td>
        <td>40%</td>
      </tr>
      <tr>
        <td>False positive rate</td>
        <td>90%</td>
        <td>0%</td>
      </tr>
    </tbody>
  </table>
</div>

Although Model A has a substantially higher detection rate, it does not appear to distinguish between injected and non-injected trials.

Model B, on the other hand, detects fewer injections but demonstrates an ability to discriminate between the two conditions.

The example above is hypothetical, but it illustrates why both metrics are necessary.

This is something I would like to keep in mind when designing behavioural evaluations of model self-knowledge. Improving the frequency with which a model makes a particular claim is not necessarily equivalent to improving the accuracy or faithfulness of that claim.

### 3. Investigating External and Internal Changes

Two figures that I found particularly interesting were Figures 2 and 10.

In my notes, I described the difference between them as follows:

- Figure 2: Does changing the conversation change what the model reports?
- Figure 10: Does changing an internal component of the model change what it reports?

The former investigates behavioural robustness by varying the prompt while maintaining the injection setup.

The latter investigates the causal contribution of internal model components through interventions.

I think this distinction is useful because changes in introspective reporting could arise from multiple sources.

A model might report its internal state differently because of how the question is framed, because of its learned assistant persona, or because the internal computations supporting that report have been altered.

Observing differences in model responses is therefore only a starting point. Understanding why those differences occur requires a more carefully controlled investigation.

---

## Some Findings That Were Particularly Relevant to My Research Interests

### 1. Introspective Behaviour Is Influenced by Post-Training

One of the results that caught my attention was the difference in introspective performance between models at different training stages.

The authors find that the base and supervised fine-tuned checkpoints they investigate do not reliably discriminate between injection and control trials. However, this discrimination emerges following contrastive preference optimisation, such as Direct Preference Optimisation (DPO).

Interestingly, the effect appears to depend more on the contrastive training objective than on any particular domain of the preference data.

This made me wonder why a training objective that teaches a model to distinguish between preferred and dispreferred responses could also give rise to a capability resembling internal anomaly detection.

Is the model learning more general computations for distinguishing between alternative responses? Could those computations subsequently be useful when evaluating whether an internal representation is consistent with the conversational context?

These are questions rather than conclusions, and the paper does not fully establish the mechanism through which contrastive preference training gives rise to this capability.

Nevertheless, I find it interesting that post-training could influence not only what behaviours a model exhibits, but also the computations through which it evaluates aspects of its own internal state.

### 2. Introspection Is Not Simply the Result of a Single Linear Direction

One concern with concept injection experiments is that certain injected vectors might simply align with a direction that makes affirmative responses more likely.

If that were the case, perhaps the model is not detecting anything unusual. It is merely being pushed towards saying yes.

The authors investigate this possibility in Section 4 by decomposing concept vectors into two components: their projection onto a mean-difference direction separating successful and unsuccessful concepts, and a residual component orthogonal to that direction.

They then independently swap these components between successful and unsuccessful concepts.

Interestingly, swapping either component changes detection performance.

For successful concepts, replacing their projections with those of unsuccessful concepts reduces detection from 66.1% to 39.0%. Replacing their residual components also reduces detection, to 44.4%.

The authors additionally find that perturbations along opposite directions can both produce detection, which is difficult to reconcile with a simple explanation involving a single affirmative-response direction.

Together, these findings suggest that the computation underlying anomaly detection is distributed across multiple directions.

What I find interesting here is the distinction between identifying a direction that is predictive of a behaviour and identifying the complete mechanism responsible for that behaviour.

Even if a particular linear direction explains a substantial amount of behavioural variance, there may be additional information distributed across other directions that is equally important to producing the final response.

This is something I would like to be more conscious of when interpreting the results of linear probing and activation steering experiments.

---

## Understanding the Mechanisms Underlying Introspection

Section 5 was the part of the paper that I was most interested in.

Having established that the observed introspective behaviour cannot be fully explained by simple linear mechanisms, the authors investigate how the model transforms an injected concept representation into a detection report.

### Detection and Identification Appear to Rely on Different Mechanisms

While looking at the results in Figure 2, one of the first questions I wrote down was why the introspection rate was consistently lower than the detection rate.

Part of the explanation follows directly from the definitions of the metrics: successful introspection requires both successful detection and correct identification.

Hence, the introspection rate cannot exceed the detection rate.

However, this led me to a more interesting question.

When a model detects an injection but fails to correctly identify the concept, what is happening internally?

Is the semantic information associated with the injected concept no longer accessible? Or does the model have access to that information but fail to verbalise it correctly?

The findings in Section 5.1 provide an interesting starting point for thinking about this.

Figure 9 shows that detection performs best when concept vectors are injected into intermediate layers, whereas forced identification generally improves with injections into later layers.

The authors interpret this as evidence that detection and identification rely on largely distinct computational mechanisms.

This does not mean that detection necessarily occurs at the exact layer where the detection rate peaks. The experiment varies the injection location, and the injected information continues to be processed by subsequent layers.

Nevertheless, the difference between the two profiles suggests that identifying a concept and recognising its presence as an anomaly involve different computations.

### Localising Causally Relevant Components

The authors subsequently investigate which internal components contribute to introspective detection.

They examine individual attention heads by training linear probes on residual stream activations before and after each head's contribution.

Interestingly, none of the individual attention heads examined substantially improves the probe's ability to distinguish successful from unsuccessful concepts.

Ablating entire attention-layer outputs also produces relatively small changes in detection.

The MLP interventions, however, reveal a different pattern.

In Gemma3-27B, replacing the output of the layer 45 MLP in steered runs with its unsteered mean reduces detection from 39.0% to 24.2% when the concept is injected at layer 37.

Patching steered activations from this MLP into an unsteered run also increases detection.

What I liked about this methodology was the use of interventions in both directions.

The authors investigate not only whether disrupting a component reduces a capability, but also whether introducing its steering-associated activations can partially reproduce that capability.

This provides stronger evidence of causal involvement than simply identifying components whose activations correlate with detection.

The results suggest that detection is substantially dependent on MLP computations in this model, although they do not rule out distributed contributions from attention.

---

## Gate Features and Evidence Carriers

To further investigate what these MLPs are computing, the authors use transcoders from Gemma Scope 2 to identify two classes of features.

### 1. Gate Features

Gate features are concentrated primarily in later layers and contribute towards negative responses.

In the unsteered condition, these features tend to be relatively active. When a detectable perturbation is introduced into the model, their activations are suppressed.

Rather than thinking of detection solely as the activation of a mechanism that promotes an affirmative response, the authors provide evidence that it involves the suppression of a mechanism that otherwise promotes a negative response.

I found this particularly interesting.

It suggests that producing a particular behaviour may sometimes depend less on strengthening a signal associated with that behaviour and more on weakening another signal that prevents it from being expressed.

### 2. Evidence Carrier Features

Evidence carriers are distributed across a much larger number of features, concentrated primarily in earlier post-injection layers.

Different injected concepts activate different combinations of these features. Some are associated with the semantic content of the injected concept, whereas others correspond to more general patterns in language.

Collectively, these features contribute to the suppression of downstream gates.

The authors provide causal evidence for this relationship by showing that removing upstream evidence-carrier contributions increases the activation of the corresponding gate features.

<figure class="mechanism-figure">

  <div class="mechanism-figure-label">
    Figure 01 / From concept injection to detection
  </div>

  <svg viewBox="0 0 600 455"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-label="Conceptual diagram showing injected concepts activating evidence carriers, which suppress gate features and enable detection.">

    <defs>
      <marker id="macar-arrow"
              markerWidth="8"
              markerHeight="8"
              refX="6"
              refY="3"
              orient="auto">
        <path d="M0,0 L6,3 L0,6"
              fill="none"
              stroke="#64736c"
              stroke-width="1.2"/>
      </marker>
    </defs>

    <rect x="155" y="12"
          width="290" height="62" rx="7"
          fill="#dce3d8" stroke="#91a291"/>

    <text x="300" y="35" text-anchor="middle"
          font-family="Georgia" font-size="18"
          fill="#213331">
      Injected concept representation
    </text>

    <text x="300" y="55" text-anchor="middle"
          font-size="13" fill="#62716a">
      Example: bread, orchids, granite
    </text>

    <path d="M300 74 V111"
          stroke="#64736c" stroke-width="1.5"
          marker-end="url(#macar-arrow)"/>

    <rect x="55" y="116"
          width="490" height="110" rx="8"
          fill="#e1e8df" stroke="#91a291"/>

    <text x="300" y="140" text-anchor="middle"
          font-family="Georgia" font-size="19"
          fill="#213331">
      Distributed evidence carriers
    </text>

    <g fill="#779282">
      <circle cx="105" cy="175" r="11"/>
      <circle cx="160" cy="175" r="8" opacity=".6"/>
      <circle cx="215" cy="175" r="13"/>
      <circle cx="270" cy="175" r="7" opacity=".5"/>
      <circle cx="325" cy="175" r="12"/>
      <circle cx="380" cy="175" r="9" opacity=".7"/>
      <circle cx="435" cy="175" r="13"/>
      <circle cx="490" cy="175" r="8" opacity=".6"/>
    </g>

    <text x="300" y="209" text-anchor="middle"
          font-size="13" fill="#62716a">
      Early post-injection layers
    </text>

    <path d="M300 226 V266"
          stroke="#a14a30"
          stroke-width="2"/>

    <path d="M288 266 H312"
          stroke="#a14a30"
          stroke-width="2.5"/>

    <text x="325" y="251"
          font-size="13" fill="#a14a30">
      Suppression
    </text>

    <rect x="105" y="273"
          width="390" height="72" rx="7"
          fill="#eee1d8" stroke="#b98c77"/>

    <text x="300" y="297" text-anchor="middle"
          font-family="Georgia" font-size="19"
          fill="#7d402e">
      Gate features
    </text>

    <text x="300" y="319" text-anchor="middle"
          font-size="13" fill="#7d5948">
      Default negative-response tendency weakened
    </text>

    <text x="300" y="336" text-anchor="middle"
          font-size="12" fill="#7d5948">
      Primarily layers 45–61
    </text>

    <path d="M300 345 V378"
          stroke="#64736c" stroke-width="1.5"
          marker-end="url(#macar-arrow)"/>

    <rect x="125" y="383"
          width="350" height="59" rx="7"
          fill="#dce6d8" stroke="#779282"/>

    <text x="300" y="406" text-anchor="middle"
          font-family="Georgia" font-size="19"
          fill="#213331">
      Detection becomes more likely
    </text>

    <text x="300" y="427" text-anchor="middle"
          font-size="13" fill="#62716a">
      The model reports an internal anomaly
    </text>

  </svg>

  <figcaption>
    A simplified conceptual illustration of the evidence carrier–gate
    mechanism described in Sections 5.3 and 5.4 of Macar et al. (2026).
    Different perturbations activate distributed evidence carriers,
    which contribute to the suppression of downstream gate features.
    This is an explanatory schematic rather than the original
    attribution graph or experimental data.
  </figcaption>

</figure>

Something else that caught my attention was that the gating mechanism is substantially weaker in the base model and remains observable after refusal-direction ablation.

This suggests that the gating mechanism identified in the paper should not simply be equated with learned refusal behaviour.

There may be multiple mechanisms influencing whether a model reports information about its internal state.

Understanding how these mechanisms interact could be important when interpreting a model's introspective responses.

---

## Accessing Internal Information Is Not the Same as Reporting It

Figure 11(c) was arguably the figure that I found most relevant to my current research interests.

The authors progressively restore the activations of gate features in steered runs towards their unsteered values and examine the effect on detection and forced identification.

<div class="reflection-table">
  <table>
    <thead>
      <tr>
        <th>Metric</th>
        <th>Baseline</th>
        <th>After intervention</th>
        <th>Change</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Detection</td>
        <td>39.5%</td>
        <td>10.1%</td>
        <td>−29.4 pp</td>
      </tr>
      <tr>
        <td>Forced identification</td>
        <td>57.7%</td>
        <td>46.2%</td>
        <td>−11.5 pp</td>
      </tr>
    </tbody>
  </table>
</div>

<figure class="mechanism-figure">

  <div class="mechanism-figure-label">
    Figure 02 / Detection versus forced identification
  </div>

  <svg viewBox="0 0 600 270"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-label="Detection falls from 39.5 to 10.1 percent, while forced identification falls from 57.7 to 46.2 percent after gate intervention.">

    <rect x="142" y="10" width="13" height="13"
          rx="2" fill="#779282"/>

    <text x="163" y="21"
          font-size="12" fill="#213331">
      Baseline
    </text>

    <rect x="280" y="10" width="13" height="13"
          rx="2" fill="#b47c64"/>

    <text x="301" y="21"
          font-size="12" fill="#213331">
      After intervention
    </text>

    <text x="20" y="52"
          font-family="Georgia" font-size="18"
          fill="#213331">
      Detection
    </text>

    <rect x="20" y="66" width="316" height="29"
          rx="3" fill="#779282"/>

    <text x="346" y="85"
          font-size="13" fill="#213331">
      39.5%
    </text>

    <rect x="20" y="103" width="80.8" height="29"
          rx="3" fill="#b47c64"/>

    <text x="111" y="122"
          font-size="13" fill="#7d402e">
      10.1%
    </text>

    <line x1="20" y1="151" x2="580" y2="151"
          stroke="#d5dad1"/>

    <text x="20" y="179"
          font-family="Georgia" font-size="18"
          fill="#213331">
      Forced identification
    </text>

    <rect x="20" y="192" width="461.6" height="29"
          rx="3" fill="#779282"/>

    <text x="491" y="211"
          font-size="13" fill="#213331">
      57.7%
    </text>

    <rect x="20" y="229" width="369.6" height="29"
          rx="3" fill="#b47c64"/>

    <text x="400" y="248"
          font-size="13" fill="#7d402e">
      46.2%
    </text>

  </svg>

  <figcaption>
    Comparison of the reported baseline and post-intervention
    values from Figure 11(c) of Macar et al. (2026).
    Restoring gate activations towards their control values
    affects detection substantially more than forced identification.
    Values are taken from the paper; the visualisation is redrawn
    for this reflection.
  </figcaption>

</figure>

What is particularly interesting here is that although the intervention substantially impairs the model's ability to report detection, the model retains a considerable ability to identify the injected concept under the forced identification condition.

In my reading notes, I wrote down the following interpretation:

> We may be able to dissociate the ability to report the presence of internal information from the ability to access that information.

I think this is a particularly interesting distinction to investigate further.

If a model is unable to report the presence of a representation, it does not necessarily follow that the information associated with that representation is no longer available to the model.

However, I am also curious about a third possibility that is not directly addressed by these experiments.

What if the representation remains accessible and continues to influence the model's subsequent behaviour, even though the model fails to accurately report it?

I would like to distinguish between three properties:

- Whether information is represented internally.
- Whether the model can access and verbally report that information.
- Whether that information causally influences the model's behaviour.

These properties may be related, but they need not always coincide.

This connects quite closely to the questions I explored in my reflection on [contextual truth representations]({{ '/writing/language-models-encode-the-contextual-truth-of-propositions/' | relative_url }}).

Rather than asking only whether a particular representation exists, I find myself becoming increasingly interested in the different ways through which that representation can influence what a model says and does.

---

## Something New I Learnt: Transcoders

One of the interpretability techniques that I encountered while reading this paper was transcoders.

This is something relatively new to me, and I would like to spend some time understanding the methodology in greater detail.

My current understanding is that a transcoder is a sparse surrogate model that approximates the computation performed by a transformer's MLP.

While a conventional sparse autoencoder learns to reconstruct an activation vector using a sparse set of features, a transcoder takes the input to an MLP and learns to approximate its output through a sparse intermediate feature representation.

<figure class="mechanism-figure">

  <div class="mechanism-figure-label">
    Figure 03 / A simplified view of a transcoder
  </div>

  <svg viewBox="0 0 600 310"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-label="An original MLP transforms an input into an output. A transcoder approximates the same transformation through a sparse set of intermediate features.">

    <defs>
      <marker id="transcoder-arrow"
              markerWidth="8"
              markerHeight="8"
              refX="6"
              refY="3"
              orient="auto">
        <path d="M0 0 L6 3 L0 6"
              fill="none"
              stroke="#64736c"
              stroke-width="1.2"/>
      </marker>
    </defs>

    <text x="20" y="20"
          font-size="13" fill="#62716a"
          letter-spacing="1">
      ORIGINAL MLP
    </text>

    <rect x="20" y="36"
          width="120" height="62" rx="6"
          fill="#e0e6dc" stroke="#a7b4a6"/>

    <text x="80" y="72"
          text-anchor="middle"
          font-size="15" fill="#213331">
      MLP input
    </text>

    <path d="M140 67 H220"
          stroke="#64736c"
          marker-end="url(#transcoder-arrow)"/>

    <rect x="225" y="36"
          width="150" height="62" rx="6"
          fill="#cbd7c9" stroke="#91a291"/>

    <text x="300" y="63"
          text-anchor="middle"
          font-family="Georgia"
          font-size="20" fill="#213331">
      MLP
    </text>

    <text x="300" y="82"
          text-anchor="middle"
          font-size="12" fill="#62716a">
      Nonlinear computation
    </text>

    <path d="M375 67 H455"
          stroke="#64736c"
          marker-end="url(#transcoder-arrow)"/>

    <rect x="460" y="36"
          width="120" height="62" rx="6"
          fill="#e0e6dc" stroke="#a7b4a6"/>

    <text x="520" y="72"
          text-anchor="middle"
          font-size="15" fill="#213331">
      MLP output
    </text>

    <line x1="20" y1="127" x2="580" y2="127"
          stroke="#d5dad1"/>

    <text x="20" y="150"
          font-size="13" fill="#62716a"
          letter-spacing="1">
      TRANSCODER
    </text>

    <rect x="20" y="187"
          width="120" height="62" rx="6"
          fill="#e0e6dc" stroke="#a7b4a6"/>

    <text x="80" y="222"
          text-anchor="middle"
          font-size="15" fill="#213331">
      Same input
    </text>

    <path d="M140 218 H203"
          stroke="#64736c"
          marker-end="url(#transcoder-arrow)"/>

    <text x="173" y="206"
          text-anchor="middle"
          font-size="11" fill="#62716a">
      Encode
    </text>

    <rect x="208" y="168"
          width="184" height="100" rx="7"
          fill="#e9ebe2" stroke="#a7b4a6"/>

    <g fill="#d0d6cd">
      <circle cx="240" cy="187" r="7"/>
      <circle cx="280" cy="187" r="7"/>
      <circle cx="320" cy="187" r="7"/>
      <circle cx="360" cy="187" r="7"/>
      <circle cx="240" cy="215" r="7"/>
      <circle cx="320" cy="215" r="7"/>
      <circle cx="360" cy="215" r="7"/>
      <circle cx="280" cy="243" r="7"/>
      <circle cx="360" cy="243" r="7"/>
    </g>

    <g fill="#a14a30">
      <circle cx="280" cy="215" r="9"/>
      <circle cx="240" cy="243" r="9"/>
      <circle cx="320" cy="243" r="9"/>
    </g>

    <path d="M392 218 H455"
          stroke="#64736c"
          marker-end="url(#transcoder-arrow)"/>

    <text x="424" y="206"
          text-anchor="middle"
          font-size="11" fill="#62716a">
      Decode
    </text>

    <rect x="460" y="187"
          width="120" height="62" rx="6"
          fill="#e0e6dc" stroke="#a7b4a6"/>

    <text x="520" y="211"
          text-anchor="middle"
          font-size="13" fill="#213331">
      Approximate
    </text>

    <text x="520" y="228"
          text-anchor="middle"
          font-size="13" fill="#213331">
      MLP output
    </text>

    <text x="300" y="288"
          text-anchor="middle"
          font-size="13" fill="#62716a">
      Sparse intermediate features
    </text>

  </svg>

  <figcaption>
    A conceptual illustration of a transcoder. Instead of simply
    reconstructing an activation vector, the transcoder approximates
    an MLP's input-to-output transformation through a sparse
    feature representation. Highlighted circles indicate active
    features. This illustration is not an architectural specification.
  </figcaption>

</figure>

What makes this particularly interesting to me is that transcoders offer a way to investigate not only what information is represented within a model, but also how that information is transformed through its computations.

In Section 5.3, the authors use transcoder features to identify and intervene on individual contributions to the MLP output.

Rather than replacing an entire MLP output, they can modify the contribution associated with a particular feature and investigate how this affects detection.

This allows for a more fine-grained analysis of the computations underlying a behaviour.

I would like to implement a simple transcoder sometime soon, potentially starting with an MLP from a smaller language model.

Some things I would like to understand through a hands-on implementation are:

- How to construct a dataset of MLP inputs and outputs.
- How to balance sparsity and reconstruction accuracy during training.
- How to interpret the resulting features using maximally activating examples.
- How to intervene on individual feature contributions and measure their effects.
- How reconstruction errors influence the reliability of circuit-level analyses.

I would also like to understand the differences between analysing a model using sparse autoencoders and using transcoders, particularly when the objective is to trace how information is transformed across layers.

Reading about these techniques is useful, but I think implementing one myself would help me appreciate their capabilities and limitations much better.

---

## Can Existing Introspective Capabilities Be Elicited More Effectively?

Section 6 investigates whether a model's introspective capabilities can be improved through a learned additive bias vector.

Instead of fine-tuning the entire model, the authors train a single vector that is added to the output of an MLP projection.

The vector is trained using 400 concepts and evaluated on 100 held-out concepts.

When applied at layer 29, the authors report improvements of:

- 74.7 percentage points in detection.
- 21.9 percentage points in forced identification.
- 54.7 percentage points in introspection.

Importantly, the false positive rate remains at 0% on the held-out concepts in this evaluation.

The authors find that the intervention largely preserves the existing localisation pattern of introspective computations, while changing the relative contributions of the features involved.

Their interpretation is that the intervention primarily elicits existing introspective capabilities through a more assertive, conditional reporting style, rather than introducing an entirely new introspective mechanism.

This made me reconsider how we evaluate the capabilities of language models.

When a model performs poorly on an introspective task, are we measuring the absence of a capability, or are we measuring our inability to elicit a capability that already exists?

However, there is an important caveat.

The additional experiments in Appendix S show that this improvement does not generalise to all forms of model self-knowledge.

The learned bias vector produces negligible changes in hallucination detection, while substantially degrading chain-of-thought faithfulness and the ability to identify externally prefilled responses.

Hence, improving a model's ability to detect concept injections does not necessarily make it more faithful when reporting on other aspects of its own behaviour.

From an AI safety perspective, I think this distinction is particularly important.

We need to be careful not to interpret improved performance on a specific introspection benchmark as evidence of a general improvement in self-knowledge or the reliability of model self-reports.

---

## Questions I Was Left With

### 1. What Happens When a Model Incorrectly Identifies an Internal Representation?

One of the questions I wrote down while reading Section 3 was:

If a model correctly detects that something unusual has occurred but incorrectly identifies the injected concept, what happens next?

Suppose a representation associated with bread is injected into a model, but the model reports that the injected concept is related to flowers.

There are now at least two different sources of information that could influence the model's subsequent response.

The first is the internal representation associated with the injected concept. The second is the model's own previously generated verbal identification, which becomes part of its subsequent context.

I wonder to what extent each of these sources influences the model's downstream response.

Would the model continue to exhibit behaviour associated with the injected representation? Would its subsequent response become more consistent with the concept it incorrectly identified? Or would both sources contribute?

I find this particularly interesting because a model's self-report is not merely an output that we observe. In an autoregressive model, generated text can also become part of the input for subsequent computations.

This raises interesting questions about the relationship between self-reporting and subsequent behaviour.

### 2. Can We Localise the Mechanisms Responsible for Identification?

The paper primarily focuses on mechanistically understanding anomaly detection.

However, I was also curious about the components responsible for correctly identifying the semantic content of an injected representation.

The authors provide evidence that detection and identification rely on largely distinct mechanisms, but I would be interested in understanding the identification pathway in greater detail.

How does a concept representation become a verbal description of that concept? What determines whether the description accurately reflects the injected representation?

When identification fails, is the semantic information being transformed in a way that makes it less accessible, or is the model relying on other information when constructing its report?

I think distinguishing between these possibilities could provide a more complete picture of the computations underlying introspective behaviour.

### 3. Do Similar Introspection Mechanisms Exist Across Different Models?

While reading about gate features, another question I wrote down was whether the same components, or similar components at comparable depths, are responsible for introspective detection across different models.

The detailed circuit analysis in this paper is primarily conducted on Gemma3-27B, partly because of the availability of publicly released interpretability tools for this model.

I wonder whether a model from a different family, or one trained using a different post-training recipe, would exhibit a similar evidence carrier–gate mechanism.

Would we find comparable functional roles even if the relevant features are located at different layers?

Or could different models arrive at similar introspective behaviours through substantially different internal computations?

This would be interesting to investigate, particularly if we want to understand whether the mechanisms identified in one model can inform more general approaches to alignment monitoring.

### 4. Does Information That Is Not Accurately Reported Still Influence Behaviour?

This is perhaps the question from the paper that I find myself most interested in.

The authors demonstrate that detection can be substantially impaired while the model retains some ability to identify the concept under a forced identification condition.

What I would like to understand further is what happens to the influence of that internal information beyond the introspective task itself.

Suppose the model does not accurately report an aspect of its internal state.

Does the relevant representation continue to influence its decisions? Or does the same mechanism that limits its verbal expression also reduce its influence on behaviour?

More generally, could the mechanisms through which a model reports its internal representations differ from those through which the representations influence its other behaviours?

I do not think the findings in this paper establish that such a distinction necessarily exists for behavioural dispositions. Nevertheless, they provide an interesting mechanistic motivation for investigating it.

---

## Closing Thoughts

I initially picked up this paper because I wanted to understand what happens inside a language model when it produces an introspective report.

Having explored some of its methodological decisions and findings, I find myself particularly interested in the distinction between the presence of an internal representation, access to that representation, its verbal expression, and its causal influence on behaviour.

These are properties that I think are easy to conflate when evaluating language models.

A model may possess information that it does not report. It may produce a report that is not faithfully grounded in its internal representations. And information that is accessible to the model may not necessarily be influential in a particular decision.

What I find particularly valuable about this paper is its attempt to move beyond behavioural observations and identify the computations responsible for producing a particular form of introspective behaviour.

At the same time, the concept injection experiment remains a relatively controlled and artificial setting. Whether similar mechanisms underlie other forms of model self-knowledge is still an open question.

For my own research, I would like to continue exploring the following question:

> What determines whether an internal representation is translated into a verbal report, a behavioural decision, or both?

I am still learning how to formulate and investigate such questions from a mechanistic perspective.

This paper has given me a few interesting directions to think about, some methodological considerations to keep in mind, and a new interpretability technique that I would like to implement myself.

On to the next paper!

---

## References

Macar, U., Yang, L., Wang, A., Wallich, P., Ameisen, E., & Lindsey, J. (2026). [Mechanisms of Introspective Awareness](https://arxiv.org/abs/2603.21396v5). arXiv preprint, version 5, revised 10 June 2026.

Lindsey, J. (2025). [Emergent Introspective Awareness in Large Language Models](https://transformer-circuits.pub/2025/introspection/index.html). Transformer Circuits Thread.

Dunefsky, J., Chlenski, P., & Nanda, N. (2024). [Transcoders Find Interpretable LLM Feature Circuits](https://arxiv.org/abs/2406.11944). Advances in Neural Information Processing Systems.

Additional resources:

- [Official implementation: Mechanisms of Introspective Awareness](https://github.com/safety-research/introspection-mechanisms)
- [Gemma Scope 2](https://huggingface.co/google/gemma-scope-2)

<p class="reflection-author-note">
  Author's note: This reflection is based on my reading notes,
  handwritten annotations, research interests and questions that
  emerged while exploring the paper. AI tools assisted with
  conceptual clarification, drafting, language refinement and
  the creation of conceptual illustrations.
</p>
