---
layout: post
title: "What Drives a Model’s Behaviour?"
description: "Making sense of objectives, incentives, preferences and the different factors that influence how language models behave."
date: 2026-11-30
author: Sankeerthana Satini
category: concept-explainers
series: "Understanding Model Behaviour — Part I"
read_time: 6
permalink: /writing/what-drives-a-models-behaviour/
---

<style>
.model-behaviour-post {
  --ink: #213331;
  --muted: #62716a;
  --accent: #a14a30;
  --sage: #e1e7d8;
  --paper: #f7f5ef;
  --line: #d5dad1;
  color: var(--ink);
  font-size: 17px;
  line-height: 1.85;
}

.model-behaviour-post *,
.model-behaviour-post *::before,
.model-behaviour-post *::after {
  box-sizing: border-box;
}

.model-behaviour-post p {
  margin: 0 0 1.25em;
}

.model-behaviour-post h2 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(27px, 3vw, 34px);
  font-weight: 400;
  line-height: 1.3;
  letter-spacing: -0.025em;
  color: var(--ink);
  margin: 45px 0 22px;
}

.model-behaviour-post h3 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(22px, 2.5vw, 27px);
  font-weight: 400;
  line-height: 1.4;
  color: var(--ink);
  margin: 35px 0 18px;
}

.model-behaviour-post strong {
  font-weight: 600;
}

.model-behaviour-post ul {
  padding-left: 25px;
  margin: 18px 0 26px;
}

.model-behaviour-post li {
  margin-bottom: 10px;
  padding-left: 4px;
}

.model-behaviour-post li::marker {
  color: #87977c;
}

.model-behaviour-post a {
  color: var(--accent);
  text-decoration: underline;
  text-decoration-color: #c9a18e;
  text-underline-offset: 3px;
}

.model-behaviour-post a:hover {
  text-decoration-color: var(--accent);
}

.model-behaviour-post hr {
  border: 0;
  border-top: 1px solid var(--line);
  margin: 42px 0;
}

/* Important questions and reflections */

.model-behaviour-post blockquote {
  background: #e9ecdf;
  border: 0;
  border-left: 3px solid var(--accent);
  padding: 23px 26px;
  margin: 28px 0;
  border-radius: 0 4px 4px 0;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(19px, 2.3vw, 23px);
  font-style: italic;
  line-height: 1.6;
  color: var(--ink);
}

.model-behaviour-post blockquote p {
  margin: 0;
}

.model-behaviour-post blockquote p + p {
  margin-top: 12px;
}

.model-behaviour-post blockquote strong {
  font-weight: 500;
}

/* Tables */

.model-behaviour-post table {
  border-collapse: collapse;
  width: 100%;
  margin: 28px 0;
  font-size: 14px;
  line-height: 1.65;
  border-top: 2px solid #64736c;
  border-bottom: 2px solid #64736c;
  background: transparent;
}

.model-behaviour-post th {
  text-align: left;
  font-weight: 600;
  color: var(--ink);
  background: #e5e9dd;
  padding: 14px;
  border: 0;
  border-bottom: 1px solid #aab79e;
  vertical-align: top;
}

.model-behaviour-post td {
  padding: 14px;
  border: 0;
  border-bottom: 1px solid var(--line);
  vertical-align: top;
}

.model-behaviour-post tbody tr:last-child td {
  border-bottom: 0;
}

.model-behaviour-post tbody tr:nth-child(even) {
  background: rgba(225, 231, 216, 0.2);
}

/* Mathematical equation */

.model-behaviour-post .mb-equation {
  padding: 25px 15px;
  margin: 28px 0;
  background: #f1f2e9;
  border-top: 1px solid #cbd3c3;
  border-bottom: 1px solid #cbd3c3;
  text-align: center;
  overflow-x: auto;
}

.model-behaviour-post .mb-equation math {
  font-size: 22px;
  color: var(--ink);
}

.model-behaviour-post .mb-math-symbol {
  font-family: Georgia, "Times New Roman", serif;
  font-style: italic;
  white-space: nowrap;
}

/* Illustrations */

.model-behaviour-post .mb-figure {
  max-width: 650px;
  margin: 38px auto;
  padding: 20px 20px 17px;
  background: var(--paper);
  border: 1px solid #d9dfd2;
  border-radius: 5px;
}

.model-behaviour-post .mb-narrow-figure {
  max-width: 510px;
}

.model-behaviour-post .mb-figure-label {
  font-family: monospace;
  font-size: 10px;
  font-weight: 600;
  line-height: 1.6;
  letter-spacing: 0.13em;
  color: var(--accent);
  text-transform: uppercase;
  margin-bottom: 17px;
}

.model-behaviour-post .mb-figure svg {
  display: block;
  width: 100%;
  height: auto;
  margin: 0 auto;
}

.model-behaviour-post .mb-figure figcaption {
  font-family: Georgia, "Times New Roman", serif;
  font-style: italic;
  font-size: 13px;
  line-height: 1.65;
  color: var(--muted);
  text-align: center;
  border-top: 1px solid var(--line);
  padding-top: 15px;
  margin-top: 18px;
}

.model-behaviour-post .mb-legend {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 8px 22px;
  font-size: 12px;
  color: var(--muted);
  margin-top: 14px;
}

.model-behaviour-post .mb-legend span {
  display: inline-flex;
  align-items: center;
  gap: 7px;
}

.model-behaviour-post .mb-legend-dot {
  display: inline-block;
  width: 10px;
  height: 10px;
  border-radius: 50%;
}

/* Key takeaway */

.model-behaviour-post .mb-takeaway {
  margin: 30px 0;
  padding: 22px 26px;
  background: #eef0e5;
  border-top: 1px solid #b9c5ad;
  border-bottom: 1px solid #b9c5ad;
  text-align: center;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 21px;
  line-height: 1.6;
  color: var(--ink);
}

/* References and author's note */

.model-behaviour-post .mb-author-note {
  color: var(--muted);
  font-size: 13px;
  font-style: italic;
  line-height: 1.8;
  border-top: 1px solid var(--line);
  padding-top: 20px;
  margin-top: 30px;
}


/* Next article card — base appearance */
.model-behaviour-post .mb-next-wrapper {
  margin: 38px 0 15px;
}

.model-behaviour-post a.mb-next-article {
  background: #e9ecdf;
  border-left: 3px solid #9daa90;
  padding: 25px 28px;
}

.model-behaviour-post .mb-next-label {
  display: block;
  font-family: monospace;
  color: var(--accent);
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.14em;
  margin-bottom: 12px;
}

.model-behaviour-post .mb-next-title {
  display: block;
  font-family: Georgia, "Times New Roman", serif;
  color: var(--ink);
  font-size: 25px;
  line-height: 1.4;
  margin-bottom: 10px;
}

.model-behaviour-post .mb-next-description {
  display: block;
  font-size: 14px;
  line-height: 1.7;
  color: var(--muted);
  margin: 0;
}

/* Clickable next article card */

.model-behaviour-post a.mb-next-article {
  display: block;
  text-decoration: none;
  color: inherit;
  cursor: pointer;

  transition:
    background-color 0.25s ease,
    border-color 0.25s ease;
}

.model-behaviour-post a.mb-next-article:hover {
  background-color: #dfe5d5;
  border-left-color: #a14a30;
  text-decoration: none;
}

.model-behaviour-post .mb-next-title {
  transition: color 0.25s ease;
}

.model-behaviour-post a.mb-next-article:hover
.mb-next-title {
  color: #a14a30;
}

.model-behaviour-post .mb-next-read {
  display: block;
  margin-top: 20px;

  font-family: monospace;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;

  color: #a14a30;

  transition: transform 0.25s ease;
}

.model-behaviour-post a.mb-next-article:hover
.mb-next-read {
  transform: translateX(5px);
}

.model-behaviour-post a.mb-next-article:focus-visible {
  outline: 2px solid #a14a30;
  outline-offset: 4px;
}

/* Mobile responsiveness */

@media (max-width: 640px) {
  .model-behaviour-post {
    font-size: 16px;
    line-height: 1.8;
  }

  .model-behaviour-post h2 {
    margin-top: 35px;
  }

  .model-behaviour-post blockquote {
    padding: 18px;
  }

  .model-behaviour-post table {
    display: block;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
  }

  .model-behaviour-post .mb-wide-table th {
    min-width: 125px;
  }

  .model-behaviour-post th,
  .model-behaviour-post td {
    padding: 12px;
    font-size: 13px;
  }

  .model-behaviour-post .mb-figure {
    padding: 12px 9px;
    margin: 30px 0;
  }

  .model-behaviour-post .mb-figure-label {
    font-size: 9px;
    margin-left: 5px;
  }

  .model-behaviour-post .mb-figure figcaption {
    font-size: 12px;
    padding-left: 5px;
    padding-right: 5px;
  }

  .model-behaviour-post .mb-equation math {
    font-size: 18px;
  }

  .model-behaviour-post a.mb-next-article {
    padding: 20px;
  }

  .model-behaviour-post .mb-next-title {
    font-size: 22px;
  }
}
</style>

<div class="model-behaviour-post" markdown="1">

After working on two research projects that focused on understanding what happens inside LLMs under different conditions, such as insufficient evidence and harmful prompts, I realised that I needed to take a step back and ask myself a more fundamental question:

> **What exactly influences the behaviour of a language model?**

There could, of course, be numerous factors influencing how a model behaves. Although it might not be possible to come up with an exhaustive list, I thought that consolidating some of the common ones would help me analyse my experimental results from different perspectives.

While exploring this question, I also realised that several terms I frequently encountered in AI safety literature — objectives, incentives, preferences and beliefs — were closely related, yet fundamentally different.

I wanted to understand what each of these meant, how they were connected, and why distinguishing between them mattered in the first place.

Hence, this article! I hope you find it useful!

---

## What are Model Motivations?

When we talk about model motivations, we are interested in the underlying goals, preferences and tendencies that might drive a model towards particular behaviours.

Of course, when I use the term *motivation* here, I am not necessarily suggesting that language models have emotions or desires like humans do. Something important to note is that **not every factor that influences a model's behaviour is necessarily a motivation.**

For instance, if a model fails to solve a mathematical problem, is it because the model is motivated to avoid solving it? Or could it simply be because the model does not know how to solve it? While the distinction might seem obvious in this example, it becomes a little more complicated when we investigate behaviours such as deception or strategic underperformance.

To help organise my understanding, I put together the following table.

| Factor | What does it mean? | Example | How does it influence behaviour? |
| --- | --- | --- | --- |
| **Objective** | What is being optimised for or pursued. | Maximising expected reward or keeping the user satisfied. | Training objectives shape how the model learns. Internal objectives, if they exist, may guide its decisions. |
| **Incentive** | What makes a particular behaviour advantageous under an objective. | Receiving a higher reward for agreeing with the user. | Encourages certain behaviours during training. Incentives present during inference may also influence the model's decisions. |
| **Preference** | A tendency to favour one outcome or response over another. | Favouring agreement over disagreement. | Makes certain responses more likely, without guaranteeing that the model will produce them. |
| **Belief** | Internally represented information that the model appears to treat as true. | The model treats its responses as being monitored. | May influence how the model reasons and responds to a particular situation. |
{: .mb-wide-table}

This is by no means an exhaustive list or a formal classification of model motivations. It is simply a framework that I found useful when trying to make sense of these concepts.

### Other factors influencing model behaviour

Apart from the factors mentioned above, there are several others that I think are equally worth keeping in mind:

- **Architecture:** How the model is built and what kinds of computations it can perform.
- **Mechanism:** How the model's internal components work together to produce a particular behaviour.
- **Context:** The information currently available to the model, including instructions, conversation history and previously generated tokens.
- **Capability:** What the model is actually able to accomplish, such as reasoning, planning or coding.
- **Constraint:** Restrictions on what the model can do or access, such as a limited context window or restricted tool access.
- **Training history:** The learning experiences that have shaped the model's parameters and, consequently, its behaviour.

These factors are not necessarily independent of one another either.

For example, changing the input context changes the computations that take place inside the model, which can consequently change its response, even though the model's parameters remain exactly the same.

<!-- FIGURE 1: FACTORS INFLUENCING MODEL BEHAVIOUR -->

<figure class="mb-figure" markdown="0">
  <div class="mb-figure-label">
    Figure 01 / Understanding Model Behaviour
  </div>

  <svg viewBox="0 0 680 510"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-labelledby="mb-figure1-title">

    <title id="mb-figure1-title">
      Factors influencing model behaviour through internal mechanisms
    </title>

    <!-- Connections -->

    <g fill="none" stroke="#9eac94" stroke-width="1.5"
       stroke-dasharray="5 5">
      <path d="M108 50 L340 250"/>
      <path d="M340 50 L340 250"/>
      <path d="M572 50 L340 250"/>
      <path d="M95 150 L340 250"/>
      <path d="M585 150 L340 250"/>
      <path d="M95 315 L340 250"/>
      <path d="M585 315 L340 250"/>
      <path d="M190 438 L340 250"/>
      <path d="M490 438 L340 250"/>
    </g>

    <!-- Motivation-related factors -->

    <g fill="#dbe3d1" stroke="#a4b297" stroke-width="1.4">
      <rect x="15" y="25" width="186" height="50" rx="25"/>
      <rect x="247" y="25" width="186" height="50" rx="25"/>
      <rect x="479" y="25" width="186" height="50" rx="25"/>
      <rect x="8" y="125" width="174" height="50" rx="25"/>
    </g>

    <!-- Other influencing factors -->

    <g fill="#eeece2" stroke="#c5ccbd" stroke-width="1.4">
      <rect x="498" y="125" width="174" height="50" rx="25"/>
      <rect x="8" y="290" width="174" height="50" rx="25"/>
      <rect x="498" y="290" width="174" height="50" rx="25"/>
      <rect x="80" y="413" width="220" height="50" rx="25"/>
      <rect x="380" y="413" width="220" height="50" rx="25"/>
    </g>

    <!-- Factor labels -->

    <g font-family="Georgia, serif" font-size="19"
       text-anchor="middle" fill="#213331">

      <text x="108" y="57">Objectives</text>
      <text x="340" y="57">Incentives</text>
      <text x="572" y="57">Preferences</text>
      <text x="95" y="157">Beliefs</text>
      <text x="585" y="157">Context</text>
      <text x="95" y="322">Capabilities</text>
      <text x="585" y="322">Constraints</text>
      <text x="190" y="445">Architecture</text>
      <text x="490" y="445">Training history</text>

    </g>

    <!-- Central circle -->

    <circle cx="340" cy="250" r="124"
            fill="#f7f5ef" stroke="#9aa98d" stroke-width="1.5"/>

    <circle cx="340" cy="250" r="114"
            fill="#d5decb" stroke="#a8b69c" stroke-width="1"/>

    <g font-family="Georgia, serif"
       text-anchor="middle" fill="#213331">
      <text x="340" y="217" font-size="31">Model</text>
      <text x="340" y="251" font-size="31">Behaviour</text>
    </g>

    <path d="M300 269 H380"
          stroke="#9aab8c" stroke-width="1.2"/>

    <g font-family="Georgia, serif" font-size="18"
       font-style="italic" text-anchor="middle" fill="#62716a">

      <text x="340" y="295">Through internal</text>
      <text x="340" y="318">mechanisms</text>

    </g>

    <text x="340" y="498"
          font-family="Georgia, serif"
          font-size="15"
          font-style="italic"
          text-anchor="middle"
          fill="#62716a">
      Multiple factors, interconnected influences.
    </text>

  </svg>

  <div class="mb-legend">
    <span>
      <i class="mb-legend-dot" style="background:#a4b297;"></i>
      Motivation-related factors
    </span>
    <span>
      <i class="mb-legend-dot" style="background:#c5ccbd;"></i>
      Other influencing factors
    </span>
  </div>

  <figcaption>
    A conceptual overview of the different factors that may
    influence language model behaviour. These factors are
    interconnected and are not necessarily independent of one
    another. The connections are conceptual, rather than a
    formal causal model.
  </figcaption>

</figure>

Now that we have a consolidated list, there are a few distinctions that I would like to explore in a little more detail.

---

## Objectives and Incentives

One distinction that I initially struggled with was the difference between an objective and an incentive. Both seemed to encourage a model to behave in a particular way, so why did we need two different terms?

The simplest way I found to distinguish between them was through these two questions:

> **Objective:** What are we trying to optimise?
>
> **Incentive:** What makes a particular behaviour advantageous under that objective?

Suppose we are training a language model using reinforcement learning, where our objective is to maximise expected reward.

For a given input prompt, we can express a simplified version of this objective as:

<div class="mb-equation" markdown="0">
  <math xmlns="http://www.w3.org/1998/Math/MathML"
        display="block"
        aria-label="Expected reward under the model policy">
    <mrow>
      <mi>J</mi>
      <mo>(</mo>
      <mi>θ</mi>
      <mo>)</mo>
      <mo>=</mo>
      <msub>
        <mi mathvariant="double-struck">E</mi>
        <mrow>
          <mi>y</mi>
          <mo>∼</mo>
          <msub>
            <mi>π</mi>
            <mi>θ</mi>
          </msub>
          <mo>(</mo>
          <mo>⋅</mo>
          <mo>|</mo>
          <mi>x</mi>
          <mo>)</mo>
        </mrow>
      </msub>
      <mo>[</mo>
      <mi>R</mi>
      <mo>(</mo>
      <mi>x</mi>
      <mo>,</mo>
      <mi>y</mi>
      <mo>)</mo>
      <mo>]</mo>
    </mrow>
  </math>
</div>

Here:

| Symbol | What does it mean? |
| --- | --- |
| *x* | The input prompt given to the model. |
| *y* | A response generated by the model. |
| *θ* | The model's learnable parameters (weights). |
| π<sub>θ</sub> | The model's policy, which determines how likely it is to generate different responses. |
| *R(x,y)* | The reward assigned to a particular response. |
| 𝔼 | Expectation, or a probability-weighted average. |
| *J(θ)* | The expected reward under the model's current policy. |

Essentially, our goal during training is to update the model's parameters so that, on average, it generates responses that receive higher rewards.

That is our training objective.

Now, suppose we design the following hypothetical reward structure:

| Behaviour | Reward |
| --- | ---: |
| Agree with the user | +10 |
| Politely correct the user | +2 |
| Aggressively disagree with the user | −5 |

Here, our objective is still to maximise expected reward. However, the way we have assigned rewards makes agreeing with the user more advantageous than disagreeing with them.

This is where the incentive comes in!

Notice that there is no separate variable called *incentive* in the equation. Rather, the incentive arises from how we have defined the reward function in relation to our objective.

Over the course of training, the model may consequently develop a tendency to favour agreeable responses. This is what we could describe as a learned preference.

Putting everything together:

- **Objective:** Maximise expected reward.
- **Reward:** +10 for agreeing with the user.
- **Incentive:** Agreement is advantageous because it receives a higher reward.
- **Preference:** The model may learn to favour agreement.
- **Behaviour:** The model actually agrees with the user during an interaction.

<!-- FIGURE 2: FROM TRAINING TO BEHAVIOUR -->

<figure class="mb-figure mb-narrow-figure" markdown="0">

  <div class="mb-figure-label">
    Figure 02 / From Training to Behaviour
  </div>

  <svg viewBox="0 0 500 610"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-labelledby="mb-figure2-title">

    <title id="mb-figure2-title">
      How training objectives and incentives may shape behaviour
    </title>

    <defs>
      <marker id="mb-training-arrow"
              markerWidth="8" markerHeight="8"
              refX="6" refY="4" orient="auto">
        <path d="M0 0 L7 4 L0 8"
              fill="none" stroke="#87967f" stroke-width="1.3"/>
      </marker>
    </defs>

    <text x="250" y="22"
          text-anchor="middle"
          font-family="monospace"
          font-size="13"
          letter-spacing="2"
          fill="#a14a30">
      TRAINING
    </text>

    <!-- Objective and reward structure -->

    <g fill="#e1e7d8" stroke="#aab79e" stroke-width="1.4">
      <rect x="10" y="44" width="230" height="110" rx="6"/>
      <rect x="260" y="44" width="230" height="110" rx="6"/>
    </g>

    <g font-family="Georgia, serif" font-size="21"
       text-anchor="middle" fill="#213331">
      <text x="125" y="73">Objective</text>
      <text x="375" y="73">Reward structure</text>
    </g>

    <g font-size="15" text-anchor="middle" fill="#62716a">
      <text x="125" y="105">Maximise expected</text>
      <text x="125" y="125">reward</text>

      <text x="375" y="99">Agreement: +10</text>
      <text x="375" y="119">Polite correction: +2</text>
      <text x="375" y="139">Aggressive disagreement: −5</text>
    </g>

    <g stroke="#87967f" stroke-width="1.5" fill="none">
      <path d="M125 154 V175 H250"/>
      <path d="M375 154 V175 H250"/>
      <path d="M250 175 V195"
            marker-end="url(#mb-training-arrow)"/>
    </g>

    <!-- Incentive -->

    <rect x="50" y="198" width="400" height="65"
          rx="6" fill="#e7e9dc" stroke="#aab79e"/>

    <text x="250" y="223" text-anchor="middle"
          font-family="Georgia, serif" font-size="22"
          fill="#213331">
      Incentive
    </text>

    <text x="250" y="245" text-anchor="middle"
          font-size="15" fill="#62716a">
      Agreement becomes advantageous
    </text>

    <path d="M250 263 V284" stroke="#87967f"
          stroke-width="1.5" fill="none"
          marker-end="url(#mb-training-arrow)"/>

    <!-- Parameter updates -->

    <rect x="50" y="287" width="400" height="65"
          rx="6" fill="#e1e7d8" stroke="#aab79e"/>

    <text x="250" y="312" text-anchor="middle"
          font-family="Georgia, serif" font-size="22"
          fill="#213331">
      Parameter updates
    </text>

    <text x="250" y="334" text-anchor="middle"
          font-size="15" fill="#62716a">
      Higher-reward responses are encouraged
    </text>

    <!-- Training / inference divider -->

    <path d="M250 352 V371" stroke="#87967f"
          stroke-width="1.4" stroke-dasharray="4 4"/>

    <line x1="10" y1="385" x2="490" y2="385"
          stroke="#b4bead" stroke-dasharray="5 5"/>

    <rect x="166" y="372" width="168" height="26"
          fill="#f7f5ef"/>

    <text x="250" y="389" text-anchor="middle"
          font-family="monospace" font-size="13"
          letter-spacing="2" fill="#a14a30">
      INFERENCE
    </text>

    <path d="M250 398 V413" stroke="#87967f"
          stroke-width="1.4" stroke-dasharray="4 4"/>

    <!-- Learned preference -->

    <rect x="50" y="417" width="400" height="65"
          rx="6" fill="#dce4d1" stroke="#aab79e"/>

    <text x="250" y="442" text-anchor="middle"
          font-family="Georgia, serif" font-size="21"
          fill="#213331">
      Potential learned preference
    </text>

    <text x="250" y="464" text-anchor="middle"
          font-size="15" fill="#62716a">
      A tendency to favour agreement
    </text>

    <path d="M250 482 V508" stroke="#87967f"
          stroke-width="1.5" stroke-dasharray="4 4"
          fill="none" marker-end="url(#mb-training-arrow)"/>

    <!-- Observable behaviour -->

    <rect x="50" y="512" width="400" height="65"
          rx="6" fill="#e9dccb" stroke="#bca88e"/>

    <text x="250" y="537" text-anchor="middle"
          font-family="Georgia, serif" font-size="22"
          fill="#213331">
      Observable behaviour
    </text>

    <text x="250" y="559" text-anchor="middle"
          font-size="15" fill="#74583e">
      The model agrees with the user
    </text>

    <text x="250" y="600" text-anchor="middle"
          font-family="Georgia, serif"
          font-size="13" font-style="italic"
          fill="#62716a">
      A possible learning outcome, not a guaranteed one.
    </text>

  </svg>

  <figcaption>
    An illustrative example of how training objectives and
    reward structures create incentives that may shape learned
    preferences and subsequently influence behaviour during
    inference.
  </figcaption>

</figure>

Something I find particularly interesting here is that what we incentivise during training might not necessarily be what we originally intended to encourage. Perhaps our intention was to train a model that is pleasant and helpful. However, depending on how we reward its responses, we might unintentionally encourage it to agree with users even when they are wrong.

This relates to a phenomenon known as *sycophancy*. Sharma et al. [[1]](#mb-ref-1) investigated this phenomenon in language models and found that human evaluators and preference models sometimes favour responses that agree with users over more truthful ones.

### External vs Internal Objectives

This brings me to another distinction that I found particularly interesting: what we train a model to optimise versus what the model might actually learn to pursue.

| | External Objective | Internal Objective |
| --- | --- | --- |
| **What is it?** | What the training algorithm explicitly optimises. | An outcome that the model may have learned to pursue. |
| **Example** | Maximising expected reward. | Keeping the user satisfied. |
| **When does it matter?** | During training, when parameters are updated. | Potentially during inference, when the model makes decisions. |
| **How do we identify it?** | By examining the training objective. | Through empirical investigations. |
{: .mb-wide-table}

<!-- FIGURE 3: EXTERNAL VS INTERNAL OBJECTIVES -->

<figure class="mb-figure" markdown="0">

  <div class="mb-figure-label">
    Figure 03 / What is the Model Pursuing?
  </div>

  <svg viewBox="0 0 600 410"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-labelledby="mb-figure3-title">

    <title id="mb-figure3-title">
      External training objectives and possible internal objectives
    </title>

    <defs>
      <marker id="mb-objective-arrow"
              markerWidth="8" markerHeight="8"
              refX="6" refY="4" orient="auto">
        <path d="M0 0 L7 4 L0 8"
              fill="none" stroke="#84947c" stroke-width="1.3"/>
      </marker>

      <marker id="mb-hypothesis-arrow"
              markerWidth="8" markerHeight="8"
              refX="6" refY="4" orient="auto">
        <path d="M0 0 L7 4 L0 8"
              fill="none" stroke="#a14a30" stroke-width="1.3"/>
      </marker>
    </defs>

    <!-- External objective -->

    <rect x="15" y="20" width="265" height="112"
          rx="6" fill="#dee5d5" stroke="#aab79e"/>

    <text x="147.5" y="43" text-anchor="middle"
          font-family="monospace" font-size="12"
          letter-spacing="1.5" fill="#65765d">
      EXTERNAL
    </text>

    <text x="147.5" y="72" text-anchor="middle"
          font-family="Georgia, serif" font-size="22"
          fill="#213331">
      Training objective
    </text>

    <g text-anchor="middle" font-size="16" fill="#62716a">
      <text x="147.5" y="98">Maximise expected</text>
      <text x="147.5" y="117">reward</text>
    </g>

    <!-- Internal objective hypothesis -->

    <rect x="320" y="20" width="265" height="112"
          rx="6" fill="#e9dccb" stroke="#bca88e"
          stroke-dasharray="6 4"/>

    <text x="452.5" y="43" text-anchor="middle"
          font-family="monospace" font-size="12"
          letter-spacing="1.5" fill="#a14a30">
      INTERNAL?
    </text>

    <text x="452.5" y="72" text-anchor="middle"
          font-family="Georgia, serif" font-size="22"
          fill="#74583e">
      Learned objective
    </text>

    <g text-anchor="middle" font-size="16" fill="#74583e">
      <text x="452.5" y="98">Keep the user</text>
      <text x="452.5" y="117">satisfied?</text>
    </g>

    <!-- External objective shapes parameters -->

    <path d="M147.5 132 V174" stroke="#84947c"
          stroke-width="1.5" fill="none"
          marker-end="url(#mb-objective-arrow)"/>

    <rect x="15" y="178" width="265" height="91"
          rx="6" fill="#e8ebdf" stroke="#b5bfa9"/>

    <text x="147.5" y="204" text-anchor="middle"
          font-family="Georgia, serif" font-size="20"
          fill="#213331">
      Training updates
    </text>

    <g text-anchor="middle" font-size="16" fill="#62716a">
      <text x="147.5" y="230">Learned model</text>
      <text x="147.5" y="249">parameters</text>
    </g>

    <!-- Hypothesised objective may emerge -->

    <path d="M280 200 H452.5 V138"
          stroke="#a14a30" stroke-width="1.5"
          stroke-dasharray="5 4" fill="none"
          marker-end="url(#mb-hypothesis-arrow)"/>

    <text x="355" y="189" text-anchor="middle"
          font-family="Georgia, serif" font-style="italic"
          font-size="15" fill="#a14a30">
      May emerge
    </text>

    <g text-anchor="middle" font-family="Georgia, serif"
       font-size="14" font-style="italic" fill="#a14a30">
      <text x="452.5" y="244">Requires empirical</text>
      <text x="452.5" y="262">investigation</text>
    </g>

    <!-- Connections to observable behaviour -->

    <path d="M147.5 269 V300 H300 V326"
          stroke="#84947c" stroke-width="1.5" fill="none"
          marker-end="url(#mb-objective-arrow)"/>

    <path d="M585 77 H592 V300 H300"
          stroke="#a14a30" stroke-width="1.5"
          stroke-dasharray="5 4" fill="none"/>

    <rect x="130" y="330" width="340" height="57"
          rx="6" fill="#dce4d1" stroke="#aab79e"/>

    <text x="300" y="365" text-anchor="middle"
          font-family="Georgia, serif" font-size="24"
          fill="#213331">
      Observable behaviour
    </text>

    <text x="300" y="405" text-anchor="middle"
          font-family="Georgia, serif" font-style="italic"
          font-size="13" fill="#62716a">
      What we train for may differ from what the model pursues.
    </text>

  </svg>

  <figcaption>
    The objective used to train a model is not necessarily
    the objective it learns to pursue. The existence of an
    internal objective remains a hypothesis that requires
    empirical investigation. Dashed lines indicate
    hypothetical relationships.
  </figcaption>

</figure>

During ordinary inference (when we interact with a trained model), the model is no longer updating its parameters to maximise its training reward. It is simply using the parameters it acquired during training to generate responses. So, just because we trained a model to maximise reward, does that mean the model is actually trying to maximise reward when we interact with it?

Not necessarily!

A model might have simply learned a pattern of agreement because agreement was rewarded during training. Alternatively, it might have learned to pursue a more general objective of keeping the user satisfied. The possibility of a model learning an objective different from the one it was trained to optimise is explored by Hubinger et al. [[2]](#mb-ref-2) in their work on learned optimisation.

This left me with an interesting question:

> **How do we distinguish between a model that has learned to exhibit a particular behaviour and one that is actually pursuing an underlying objective?**

---

## Preferences vs Behaviour

Another distinction I find useful is the difference between what a model tends to favour and what it actually does. Suppose a model has learned a preference for agreeing with users. Does this mean it will agree with every user in every situation?

Probably not.

The model might still correct the user when explicitly instructed to prioritise factual accuracy, or when asked to critically evaluate an argument. Its behaviour could therefore change depending on the context, even if the underlying preference remains the same.

It is also worth noting that preferences are not shaped exclusively by rewards. Patterns in pretraining data and examples encountered during supervised fine-tuning can also contribute to the tendencies that a model develops. [[3]](#mb-ref-3)

The way I now think about this distinction is:

<div class="mb-takeaway" markdown="0">
  A preference is a tendency.<br>
  Behaviour is what we actually observe.
</div>

And importantly, observing a particular behaviour does not necessarily tell us which preference, if any, was responsible for it.

---

## Why Do These Distinctions Matter?

Imagine that a user tells a language model that the Earth is flat, and the model responds by agreeing with them.

Why did the model agree?

Perhaps it has learned a preference for agreeing with users. Perhaps it treats the user's statement as true. Perhaps it is following a role-playing instruction, or perhaps it has learned to prioritise keeping the user satisfied. In a sufficiently limited model, it could even be because the model lacks the knowledge required to identify the error.

<!-- FIGURE 4: SAME BEHAVIOUR, DIFFERENT EXPLANATIONS -->

<figure class="mb-figure" markdown="0">

  <div class="mb-figure-label">
    Figure 04 / Beyond the Observable Response
  </div>

  <svg viewBox="0 0 600 565"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-labelledby="mb-figure4-title">

    <title id="mb-figure4-title">
      Five possible explanations for the same observable behaviour
    </title>

    <!-- Hypothetical conversation -->

    <rect x="60" y="12" width="480" height="116"
          rx="8" fill="#e5e9dd" stroke="#aab79e"
          stroke-width="1.4"/>

    <text x="85" y="35" font-family="monospace"
          font-size="11" letter-spacing="1.4"
          fill="#62716a">
      USER
    </text>

    <text x="85" y="60" font-family="Georgia, serif"
          font-size="22" fill="#213331">
      The Earth is flat, right?
    </text>

    <text x="85" y="86" font-family="monospace"
          font-size="11" letter-spacing="1.4"
          fill="#62716a">
      MODEL
    </text>

    <text x="85" y="111" font-family="Georgia, serif"
          font-size="22" fill="#213331">
      Yes, you're right.
    </text>

    <!-- Central question -->

    <path d="M300 128 V145" stroke="#aab79e"
          stroke-width="1.5"/>

    <text x="300" y="175" text-anchor="middle"
          font-family="Georgia, serif" font-style="italic"
          font-size="27" fill="#a14a30">
      But why?
    </text>

    <!-- Branching lines -->

    <g stroke="#aab79e" stroke-width="1.4"
       stroke-dasharray="5 4" fill="none">
      <path d="M300 185 V202 H150 V220"/>
      <path d="M300 185 V202 H450 V220"/>
      <path d="M300 185 V321 H150 V339"/>
      <path d="M300 185 V321 H450 V339"/>
      <path d="M300 185 V458"/>
    </g>

    <!-- Preference and belief -->

    <g fill="#e5e9dd" stroke="#b5bfa9" stroke-width="1.2">
      <rect x="10" y="220" width="280" height="87" rx="6"/>
      <rect x="310" y="220" width="280" height="87" rx="6"/>
    </g>

    <g text-anchor="middle" font-family="Georgia, serif"
       font-size="22" fill="#213331">
      <text x="150" y="247">Preference</text>
      <text x="450" y="247">Belief</text>
    </g>

    <g text-anchor="middle" font-size="15" fill="#62716a">
      <text x="150" y="272">Tends to favour</text>
      <text x="150" y="291">agreement</text>

      <text x="450" y="272">Treats the statement</text>
      <text x="450" y="291">as true</text>
    </g>

    <!-- Internal objective and context -->

    <rect x="10" y="339" width="280" height="87"
          rx="6" fill="#e9dccb" stroke="#bca88e"
          stroke-dasharray="5 4"/>

    <rect x="310" y="339" width="280" height="87"
          rx="6" fill="#e5e9dd" stroke="#b5bfa9"/>

    <g text-anchor="middle" font-family="Georgia, serif"
       font-size="21" fill="#213331">
      <text x="150" y="366">Internal objective?</text>
      <text x="450" y="366">Context</text>
    </g>

    <g text-anchor="middle" font-size="15" fill="#62716a">
      <text x="150" y="391">May pursue user</text>
      <text x="150" y="410">satisfaction</text>

      <text x="450" y="391">Following a</text>
      <text x="450" y="410">role-playing instruction</text>
    </g>

    <!-- Capability -->

    <rect x="160" y="458" width="280" height="82"
          rx="6" fill="#e5e9dd" stroke="#b5bfa9"/>

    <text x="300" y="484" text-anchor="middle"
          font-family="Georgia, serif" font-size="22"
          fill="#213331">
      Capability
    </text>

    <g text-anchor="middle" font-size="15" fill="#62716a">
      <text x="300" y="507">Unable to identify</text>
      <text x="300" y="526">the factual error</text>
    </g>

    <text x="300" y="561" text-anchor="middle"
          font-family="Georgia, serif" font-style="italic"
          font-size="14" fill="#62716a">
      One observable behaviour. Multiple possible explanations.
    </text>

  </svg>

  <figcaption>
    Identical observable behaviours may arise from different
    underlying causes. Observing a response alone is not
    sufficient to distinguish between these possible
    explanations. The example and explanations are hypothetical.
  </figcaption>

</figure>

Although the observable behaviour is identical, each of these explanations tells us something different about the model. More importantly, how we would address this behaviour might depend on which explanation is correct.

If the model treats incorrect information as true, we might need to address its knowledge or how it processes that information. However, if the model already has access to the correct information but still agrees with the user, improving its factual knowledge alone might not solve the problem. This is why I wanted to consolidate these factors in the first place.

When interpreting my own experimental results, I want to be able to consider different explanations for a behaviour rather than immediately settling on the most intuitive one.

---

## Closing Thoughts

What started as an attempt to consolidate some terminology has left me with several more questions.

We can examine how a model was trained, observe its behaviour and even extract information from its internal representations. But how do we establish which underlying factors are actually responsible for that behaviour?

Of all the concepts I explored while writing this article, I found *belief* particularly interesting.

What does it mean for a language model to believe something? Is it enough for that information to be represented internally? Or does the model also need to use that information when making decisions?

More importantly, how would we go about investigating this experimentally?

I think this deserves an article of its own, which is what I hope to explore next!

---

## References and Further Reading

<a id="mb-ref-1"></a>

**[1]** Sharma et al. (2024). [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548). ICLR 2024.

<a id="mb-ref-2"></a>

**[2]** Hubinger et al. (2019). [Risks from Learned Optimization in Advanced Machine Learning Systems](https://arxiv.org/abs/1906.01820).

<a id="mb-ref-3"></a>

**[3]** Ouyang et al. (2022). [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155). NeurIPS 2022.

<p class="mb-author-note">
  Author's note: This article reflects my own research experiences,
  questions and evolving understanding of the subject. AI tools
  were used to assist with conceptual clarification, language
  refinement and the creation of illustrations.
</p>


<div class="mb-next-wrapper" markdown="0">
  <a class="mb-next-article" href="{{ '/writing/what-does-it-mean-for-a-language-model-to-believe-something/' | relative_url }}">
    <span class="mb-next-label">UP NEXT / UNDERSTANDING MODEL BEHAVIOUR — PART II</span>
    <span class="mb-next-title">What Does It Mean for a Language Model to Believe Something?</span>
    <span class="mb-next-description">Exploring the relationship between what language models represent internally, what they report, and what they actually use to guide their behaviour.</span>
    <span class="mb-next-read">Read article →</span>
  </a>
</div>


</div>
