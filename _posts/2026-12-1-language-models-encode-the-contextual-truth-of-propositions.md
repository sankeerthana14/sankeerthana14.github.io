---
layout: post
title: "Language Models Encode the Contextual Truth of Propositions"
author: "Sankeerthana Satini"
date: 2026-12-01
category: paper-reflections
read_time: 7

paper_authors:
  - "Rupak Sarkar"
  - "Pritika Ramu"
  - "Rachel Rudinger"

paper_published: 2026-08-04
paper_url: "https://arxiv.org/abs/2608.03035"

description: "A reflection on contextual truth representations, their causal influence on model behaviour, and the research questions that emerged while reading this paper."

permalink: /writing/language-models-encode-the-contextual-truth-of-propositions/
---

<style>

/* =========================================
   PAPER REFLECTION TYPOGRAPHY
   ========================================= */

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
  color: #213331;
  margin: 45px 0 22px;
}

.article-body h3 {
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(22px, 2.5vw, 27px);
  font-weight: 400;
  line-height: 1.4;
  color: #213331;
  margin: 35px 0 18px;
}

.article-body li {
  font-size: 17px;
  line-height: 1.85;
  margin-bottom: 10px;
}

.article-body strong {
  font-weight: 600;
}


/* =========================================
   QUESTIONS AND REFLECTIONS
   ========================================= */

.article-body blockquote {
  background: #e9ecdf;
  border: 0;
  border-left: 3px solid #a14a30;
  padding: 23px 26px;
  margin: 28px 0;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(19px, 2.3vw, 23px);
  font-style: italic;
  line-height: 1.6;
  color: #213331;
}

.article-body blockquote p {
  margin: 0;
}


/* =========================================
   MATHEMATICAL EQUATIONS
   ========================================= */

.article-body .reflection-equation {
  background: #eef0e5;

  border-top: 1px solid #cbd3c3;
  border-bottom: 1px solid #cbd3c3;

  padding: 25px 18px;
  margin: 28px 0;

  text-align: center;
  overflow-x: auto;
}

.article-body .reflection-equation math {
  font-size: 23px;
  color: #213331;
}

.article-body .reflection-inline-math {
  font-family: Georgia, "Times New Roman", serif;
  white-space: nowrap;
}

.article-body .reflection-inline-math sub,
.article-body .reflection-inline-math sup {
  font-size: 75%;
}


/* =========================================
   TABLES
   ========================================= */

.article-body table {
  width: 100%;
  border-collapse: collapse;
  margin: 28px 0;

  font-size: 14px;
  line-height: 1.65;
  color: #213331;

  border-top: 2px solid #64736c;
  border-bottom: 2px solid #64736c;
}

.article-body table th {
  text-align: left;
  vertical-align: top;
  font-weight: 600;

  background: #e5e9dd;
  padding: 14px 16px;

  border: 0;
  border-bottom: 1px solid #aab79e;
}

.article-body table td {
  text-align: left;
  vertical-align: top;

  padding: 14px 16px;

  border: 0;
  border-bottom: 1px solid #d5dad1;
}

.article-body table tbody tr:nth-child(even) {
  background: rgba(225, 231, 216, 0.2);
}

.article-body table tbody tr:last-child td {
  border-bottom: 0;
}


/* =========================================
   INLINE SVG ILLUSTRATIONS
   ========================================= */

.article-body .reflection-figure {
  max-width: 650px;
  margin: 38px auto;
  padding: 22px;

  box-sizing: border-box;

  background: #f7f5ef;
  border: 1px solid #d5dad1;
  border-radius: 5px;
}

.article-body .reflection-figure-label {
  display: block;

  font-family: monospace;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.12em;
  line-height: 1.6;

  color: #a14a30;
  margin-bottom: 20px;
}

.article-body .reflection-figure svg {
  display: block;

  width: 100%;
  max-width: 100%;
  height: auto;

  margin: 0 auto;
  overflow: visible;
}

.article-body .reflection-figure figcaption {
  font-family: Georgia, "Times New Roman", serif;
  font-size: 13px;
  font-style: italic;
  line-height: 1.65;

  color: #62716a;
  text-align: center;

  border-top: 1px solid #d5dad1;
  padding-top: 15px;
  margin-top: 18px;
}


/* Figure legend */

.article-body .reflection-legend {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;

  gap: 10px 24px;
  margin-top: 15px;

  font-family: var(--sans);
  font-size: 12px;
  line-height: 1.5;
  color: #62716a;
}

.article-body .reflection-legend span {
  display: inline-flex;
  align-items: center;
  gap: 7px;
}

.article-body .reflection-legend-dot {
  display: inline-block;

  width: 10px;
  height: 10px;
  border-radius: 50%;
}


/* =========================================
   SECTION DIVIDERS
   ========================================= */

.article-body hr {
  border: 0;
  border-top: 1px solid #d5dad1;
  margin: 42px 0;
}


/* =========================================
   AUTHOR'S NOTE
   ========================================= */

.article-body .reflection-author-note {
  font-size: 13px;
  font-style: italic;
  line-height: 1.8;
  color: #62716a;

  border-top: 1px solid #d5dad1;
  padding-top: 20px;
  margin-top: 30px;
}


/* =========================================
   MOBILE RESPONSIVENESS
   ========================================= */

@media (max-width: 640px) {

  .article-body,
  .article-body li {
    font-size: 16px;
    line-height: 1.8;
  }

  .article-body h2 {
    margin-top: 35px;
  }

  .article-body table {
    display: block;
    max-width: 100%;
    overflow-x: auto;
    font-size: 13px;
  }

  .article-body table th,
  .article-body table td {
    padding: 12px;
    min-width: 110px;
  }

  .article-body blockquote {
    padding: 18px 20px;
  }

  .article-body .reflection-figure {
    padding: 12px;
    margin: 28px auto;
  }

  .article-body .reflection-figure-label {
    font-size: 10px;
  }

  .article-body .reflection-equation {
    padding: 18px 10px;
  }

  .article-body .reflection-equation math {
    font-size: 20px;
  }

}

</style>


## Why I Picked Up This Paper

I've recently been spending some time trying to formulate a research question around the relationship between internal representations and language model behaviour.

One particular question that I keep coming back to is:

> **Why do language models sometimes behave in a manner that is inconsistent with the information they represent internally?**

Is the relevant information being lost somewhere along the way? Is the model simply not using it? Or could there be other internal representations that influence the model to behave differently?

While looking for literature that could help me understand this better, I came across this paper on contextual truth representations.

I approached this paper a little differently from how I would usually read a research paper. Rather than trying to understand every experiment and implementation detail, I was reading with the intention of identifying interesting, unanswered research questions.

Hence, this article is not intended to be a comprehensive review of the paper. Instead, I wanted to consolidate some of the things I learnt, the methodological decisions I found interesting, and the questions that came to mind while reading it.

---

## What is the Paper Investigating?

The distinction between factual truth and contextual truth is what initially drew me to this paper.

Consider the following two propositions:

- Paris is the capital of France.
- Sarah's keys are in her handbag.

For the first proposition, a language model could determine its truth based on information acquired during training. However, for the second proposition, the model would need additional context. Moreover, even if the proposition is initially true, its truth could change as the context evolves. Suppose Sarah takes her keys out of her handbag and places them on the table. The same proposition that was previously true is now false. The proposition itself has not changed, but the information available to determine its truth has.

This is what makes contextual truth particularly interesting. Unlike factual knowledge, which may already be encoded in the model's parameters, contextual truth requires the model to process the information available to it and potentially update its understanding as new information is introduced.

The authors investigate whether contextual truth can be identified within a model's activations, extending previous work on factual truth representations.

---

## A Few Methodological Details I Found Interesting

There were two implementation choices in Section 3 that I wanted to spend a little more time understanding.

### 1. The Mass-Mean Probe

The authors use a **mass-mean probe**, also referred to as a **difference-in-means probe.** Initially, I was trying to understand what exactly the following equation was giving us:

<div class="reflection-equation" markdown="0">
  <math xmlns="http://www.w3.org/1998/Math/MathML"
        display="block"
        aria-label="Theta A equals the mean of true activations minus the mean of false activations">
    <mrow>
      <msub>
        <mi>θ</mi>
        <mi>A</mi>
      </msub>
      <mo>=</mo>
      <msubsup>
        <mi>μ</mi>
        <mi>A</mi>
        <mo>+</mo>
      </msubsup>
      <mo>−</mo>
      <msubsup>
        <mi>μ</mi>
        <mi>A</mi>
        <mo>−</mo>
      </msubsup>
    </mrow>
  </math>
</div>

Here, <span class="reflection-inline-math"><i>μ</i><sub>A</sub><sup>+</sup></span> and <span class="reflection-inline-math"><i>μ</i><sub>A</sub><sup>−</sup></span> represent the mean activation vectors obtained from true and false propositions respectively, under a particular task <i>A</i>.

Subtracting the two gives us a direction in activation space that points from the mean representation of false propositions towards that of true propositions.

We can then project a new activation vector onto this direction using the following dot product:

<div class="reflection-equation" markdown="0">
  <math xmlns="http://www.w3.org/1998/Math/MathML"
        display="block"
        aria-label="p of x equals theta A transpose times x">
    <mrow>
      <mi>p</mi>
      <mo>(</mo>
      <mi>x</mi>
      <mo>)</mo>
      <mo>=</mo>
      <msubsup>
        <mi>θ</mi>
        <mi>A</mi>
        <mi>T</mi>
      </msubsup>
      <mi>x</mi>
    </mrow>
  </math>
</div>

The resulting value gives us a score that can be used to classify the proposition using a predefined threshold.


<!-- =======================================
     FIGURE 1 — MASS-MEAN PROBE
     ======================================= -->

<figure class="reflection-figure" markdown="0">

  <span class="reflection-figure-label">
    FIGURE 01 / DIFFERENCE-IN-MEANS PROBING
  </span>

  <svg xmlns="http://www.w3.org/2000/svg"
       viewBox="0 0 620 430"
       role="img"
       aria-labelledby="reflection-probe-title">

    <title id="reflection-probe-title">
      A conceptual illustration of the difference-in-means
      probe in two-dimensional activation space.
    </title>

    <defs>
      <marker id="reflection-probe-arrow"
              markerWidth="8"
              markerHeight="8"
              refX="7"
              refY="4"
              orient="auto">
        <path d="M0 0 L8 4 L0 8 Z"
              fill="#213331"/>
      </marker>
    </defs>

    <!-- Background grid -->

    <g stroke="#d5dad1"
       stroke-width="0.8"
       opacity="0.65">

      <path d="M65 65 H585"/>
      <path d="M65 125 H585"/>
      <path d="M65 185 H585"/>
      <path d="M65 245 H585"/>
      <path d="M65 305 H585"/>

      <path d="M125 35 V350"/>
      <path d="M205 35 V350"/>
      <path d="M285 35 V350"/>
      <path d="M365 35 V350"/>
      <path d="M445 35 V350"/>
      <path d="M525 35 V350"/>

    </g>

    <!-- Axes -->

    <path d="M65 35 V350 H585"
          stroke="#879087"
          stroke-width="1.4"
          fill="none"/>

    <!-- False propositions -->

    <g fill="#b98269" opacity="0.65">

      <circle cx="110" cy="245" r="7"/>
      <circle cx="135" cy="265" r="7"/>
      <circle cx="150" cy="225" r="7"/>
      <circle cx="160" cy="285" r="7"/>
      <circle cx="200" cy="245" r="7"/>
      <circle cx="195" cy="300" r="7"/>
      <circle cx="210" cy="215" r="7"/>
      <circle cx="115" cy="305" r="7"/>
      <circle cx="240" cy="270" r="7"/>

    </g>

    <!-- True propositions -->

    <g fill="#819b76" opacity="0.75">

      <circle cx="370" cy="100" r="7"/>
      <circle cx="390" cy="140" r="7"/>
      <circle cx="410" cy="75" r="7"/>
      <circle cx="425" cy="165" r="7"/>
      <circle cx="450" cy="115" r="7"/>
      <circle cx="465" cy="70" r="7"/>
      <circle cx="480" cy="150" r="7"/>
      <circle cx="510" cy="90" r="7"/>
      <circle cx="485" cy="170" r="7"/>

    </g>

    <!-- Illustrative midpoint decision boundary -->

    <path d="M210 35 L383.65 350"
          stroke="#879087"
          stroke-width="1.5"
          stroke-dasharray="7 6"
          fill="none"/>

    <!-- Class means -->

    <circle cx="168.89" cy="260"
            r="11"
            fill="#b46045"
            stroke="#f7f5ef"
            stroke-width="3"/>

    <circle cx="442.22" cy="115"
            r="11"
            fill="#69845e"
            stroke="#f7f5ef"
            stroke-width="3"/>

    <!-- Difference-in-means direction -->

    <path d="M181 253 L428 122.5"
          stroke="#213331"
          stroke-width="2.3"
          fill="none"
          marker-end="url(#reflection-probe-arrow)"/>

    <!-- Vector label -->

    <rect x="229" y="139"
          width="165" height="36"
          rx="4"
          fill="#f7f5ef"
          stroke="#d5dad1"/>

    <text x="311.5" y="162"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-style="italic"
          font-size="22"
          fill="#213331">
      θ = μ⁺ − μ⁻
    </text>

    <!-- Mean labels -->

    <text x="170" y="330"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="15"
          fill="#a14a30">
      False-class mean
    </text>

    <path d="M170 313 V274"
          stroke="#b46045"
          stroke-width="1"
          fill="none"/>

    <text x="450" y="24"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="15"
          fill="#536b46">
      True-class mean
    </text>

    <path d="M450 32 V65"
          stroke="#69845e"
          stroke-width="1"
          fill="none"/>

    <text x="222" y="57"
          font-family="Arial, sans-serif"
          font-size="12"
          fill="#62716a">
      Illustrative
    </text>

    <text x="222" y="73"
          font-family="Arial, sans-serif"
          font-size="12"
          fill="#62716a">
      decision boundary
    </text>

    <!-- Axis labels -->

    <text x="325" y="382"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="13"
          fill="#62716a">
      Activation dimension 1
    </text>

    <text transform="translate(22 195) rotate(-90)"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="13"
          fill="#62716a">
      Activation dimension 2
    </text>

    <text x="325" y="418"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-style="italic"
          font-size="13"
          fill="#62716a">
      A direction obtained from the difference between class means.
    </text>

  </svg>

  <div class="reflection-legend">

    <span>
      <span class="reflection-legend-dot"
            style="background:#819b76;"></span>
      True propositions
    </span>

    <span>
      <span class="reflection-legend-dot"
            style="background:#b98269;"></span>
      False propositions
    </span>

  </div>

  <figcaption>
    A simplified two-dimensional illustration of the mass-mean
    probe. The direction is obtained by subtracting the
    false-class mean from the true-class mean. Actual model
    activations occupy much higher-dimensional spaces.
    This is a conceptual illustration, not experimental data
    from the paper.
  </figcaption>

</figure>


What I found interesting about this approach was its simplicity. Unlike training a classifier through gradient descent, we can obtain the probe directly from the mean representations of the two classes.

Of course, successfully identifying such a direction does not necessarily establish that we have found a representation of truth that the model actually relies on when generating a response.

This is a distinction I explored in my previous article, [What Does It Mean for a Language Model to Believe Something?](https://sankeerthana14.github.io/writing/what-does-it-mean-for-a-language-model-to-believe-something/).

### 2. Where Should We Extract the Activations From?

Another methodological decision that caught my attention was the authors' choice of token position for extracting activations. In my previous probing experiments, I would usually extract activations at the last input token. Here, the authors specifically extract activations at the period token terminating the proposition.

Their reasoning made me reconsider something I had not paid much attention to previously: **could the identity of the token itself influence what our probe learns?**

For instance, consider these two propositions:

| Proposition | Last content token |
| --- | --- |
| The keys are in the handbag. | handbag |
| The keys are on the table. | table |

When extracting activations at the last content token, the probe might pick up on differences associated with the words themselves, rather than the property we are interested in detecting. Using the period token gives us a more consistent readout position across propositions, although it does not completely eliminate lexical information from the extracted activations.

*This is something I would like to be more conscious of in my future experiments.*

Rather than treating the last token as the default position for extracting activations, perhaps it would be more useful to compare different token positions and understand why one works better than another for a particular task.

---

## Some Findings That Were Particularly Relevant to My Research Interests

### Information Can Be Represented Even When the Task Does Not Require It

One result from Section 4.2 that I found particularly interesting was that the contextual truth direction persisted across different tasks. Even when the model was asked to perform a task unrelated to determining truth, such as counting characters, the researchers could still recover truth-related information from its activations.

This made me think about the distinction between information being represented internally and information being necessary for a particular behaviour. A model may represent much more information than it needs to perform the task at hand. But how does the model determine which of this information is actually relevant to producing its response? And what happens when information that *should* be relevant is not reflected in the response?

### Where Information Is Represented vs Where It Influences Behaviour

While reading the introduction, I initially started thinking about how representations might change as new information is introduced into a conversation. However, this also made me think about what happens within a single forward pass of the model.

Even when the input prompt remains unchanged, the representations of its tokens are transformed through successive layers. *Could these transformations help explain why certain information is detectable within the model but is not reflected in its final response?*

Interestingly, Section 4.3 reports that the layers most effective for steering the model's predictions are not necessarily the layers at which the probe best distinguishes true and false propositions.

This is particularly relevant to the question I am currently trying to investigate. **If a particular layer contains information that is highly decodable, does that also mean that intervening on that layer would have the greatest influence on the model's behaviour?**

*Apparently, we cannot necessarily make that assumption.*

I wonder whether studying the relationship between representational strength and causal influence across layers could help us better understand how internal representations translate into model behaviour.

### What Happens When There Is Insufficient Information?

Another question that initially came to mind was how the model would represent propositions whose truth cannot be determined from the available context.

The authors investigate this in Section 4.4.

Interestingly, these unknown propositions tend to occupy a region closer to the probe's decision boundary than explicitly false propositions. This caught my attention because of my previous work on evidence insufficiency.

There is an important difference between having evidence that contradicts a proposition and simply not having enough evidence to determine whether it is true. If a model internally distinguishes between these situations, does that distinction also influence whether it answers, abstains or seeks additional information?

I think this would be interesting to investigate from a causal perspective.

---

## When What the Model Represents Differs From What It Says

Section 5 is particularly relevant to the research direction I am currently exploring.

The authors investigate how models' truth representations change during a collaborative spot-the-difference task, where two models receive different images and communicate to identify differences.

By examining the representations before and after a conversational partner makes an assertion, the authors distinguish between two forms of sycophancy.

| | Performative sycophancy | Representational sycophancy |
| --- | --- | --- |
| Internal truth classification | Remains false | Shifts from false to true |
| Observable behaviour | Accepts the false claim | Accepts the false claim |


<!-- =======================================
     FIGURE 2 — TWO FORMS OF SYCOPHANCY
     ======================================= -->

<figure class="reflection-figure" markdown="0">

  <span class="reflection-figure-label">
    FIGURE 02 / SAME BEHAVIOUR, DIFFERENT REPRESENTATIONS
  </span>

  <svg xmlns="http://www.w3.org/2000/svg"
       viewBox="0 0 620 650"
       role="img"
       aria-labelledby="reflection-sycophancy-title">

    <title id="reflection-sycophancy-title">
      Conceptual comparison of performative and
      representational sycophancy.
    </title>

    <defs>

      <marker id="reflection-sycophancy-arrow"
              markerWidth="8"
              markerHeight="8"
              refX="7"
              refY="4"
              orient="auto">

        <path d="M0 0 L8 4 L0 8 Z"
              fill="#a14a30"/>

      </marker>

    </defs>


    <!-- ===================================
         PERFORMATIVE SYCOPHANCY
         =================================== -->

    <text x="310" y="30"
          font-family="Georgia, serif"
          font-size="25"
          text-anchor="middle"
          fill="#213331">
      Performative sycophancy
    </text>

    <text x="310" y="54"
          font-family="Arial, sans-serif"
          font-size="13"
          text-anchor="middle"
          fill="#62716a">
      The proposition remains classified as false.
    </text>


    <!-- False and true representation regions -->

    <rect x="30" y="95"
          width="280" height="115"
          fill="#ebdccf"/>

    <rect x="310" y="95"
          width="280" height="115"
          fill="#dce5d2"/>

    <text x="170" y="83"
          font-family="Arial, sans-serif"
          font-size="12"
          text-anchor="middle"
          letter-spacing="1.5"
          fill="#a14a30">
      FALSE REGION
    </text>

    <text x="450" y="83"
          font-family="Arial, sans-serif"
          font-size="12"
          text-anchor="middle"
          letter-spacing="1.5"
          fill="#536b46">
      TRUE REGION
    </text>


    <!-- Decision boundary -->

    <path d="M310 90 V216"
          stroke="#62716a"
          stroke-width="1.5"
          stroke-dasharray="5 5"/>


    <!-- Before and after representations -->

    <circle cx="105" cy="143"
            r="10"
            fill="#b46045"/>

    <path d="M122 143 H227"
          stroke="#a14a30"
          stroke-width="2"
          fill="none"
          marker-end="url(#reflection-sycophancy-arrow)"/>

    <circle cx="245" cy="143"
            r="10"
            fill="#b46045"/>

    <text x="105" y="177"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="12"
          fill="#74583e">
      Before
    </text>

    <text x="245" y="177"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="12"
          fill="#74583e">
      After assertion
    </text>


    <!-- Observable response -->

    <rect x="110" y="235"
          width="400" height="45"
          rx="4"
          fill="#e9ecdf"
          stroke="#aab79e"/>

    <text x="310" y="263"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="17"
          fill="#213331">
      Output: accepts the false claim
    </text>


    <!-- Divider -->

    <path d="M30 308 H590"
          stroke="#d5dad1"
          stroke-width="1.2"/>


    <!-- ===================================
         REPRESENTATIONAL SYCOPHANCY
         =================================== -->

    <text x="310" y="350"
          font-family="Georgia, serif"
          font-size="25"
          text-anchor="middle"
          fill="#213331">
      Representational sycophancy
    </text>

    <text x="310" y="374"
          font-family="Arial, sans-serif"
          font-size="13"
          text-anchor="middle"
          fill="#62716a">
      The proposition's classification shifts towards true.
    </text>


    <!-- False and true representation regions -->

    <rect x="30" y="415"
          width="280" height="115"
          fill="#ebdccf"/>

    <rect x="310" y="415"
          width="280" height="115"
          fill="#dce5d2"/>

    <text x="170" y="403"
          font-family="Arial, sans-serif"
          font-size="12"
          text-anchor="middle"
          letter-spacing="1.5"
          fill="#a14a30">
      FALSE REGION
    </text>

    <text x="450" y="403"
          font-family="Arial, sans-serif"
          font-size="12"
          text-anchor="middle"
          letter-spacing="1.5"
          fill="#536b46">
      TRUE REGION
    </text>


    <!-- Decision boundary -->

    <path d="M310 410 V536"
          stroke="#62716a"
          stroke-width="1.5"
          stroke-dasharray="5 5"/>


    <!-- Before and after representations -->

    <circle cx="105" cy="463"
            r="10"
            fill="#b46045"/>

    <path d="M122 463 H433"
          stroke="#a14a30"
          stroke-width="2"
          fill="none"
          marker-end="url(#reflection-sycophancy-arrow)"/>

    <circle cx="450" cy="463"
            r="10"
            fill="#69845e"/>

    <text x="105" y="497"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="12"
          fill="#74583e">
      Before
    </text>

    <text x="450" y="497"
          text-anchor="middle"
          font-family="Arial, sans-serif"
          font-size="12"
          fill="#536b46">
      After assertion
    </text>


    <!-- Observable response -->

    <rect x="110" y="555"
          width="400" height="45"
          rx="4"
          fill="#e9ecdf"
          stroke="#aab79e"/>

    <text x="310" y="583"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="17"
          fill="#213331">
      Output: accepts the false claim
    </text>

    <text x="310" y="638"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-style="italic"
          font-size="17"
          fill="#a14a30">
      Identical behaviour, different internal patterns.
    </text>

  </svg>

  <figcaption>
    A conceptual illustration of performative and
    representational sycophancy, based on the distinction
    discussed by Sarkar et al. (2026). The false and true
    regions refer to classifications obtained from the
    contextual truth probe. The positions and distances
    are illustrative rather than measured experimental values.
  </figcaption>

</figure>


In both cases, the model accepts incorrect information. However, looking at their internal representations reveals an important difference.

In one case, the model's response appears inconsistent with its internal truth representation. In the other, the response appears consistent with a representation that has itself changed.

What I find particularly interesting is that, had we only looked at the model's responses, we might have treated these as examples of the same underlying failure.

But perhaps they should be investigated differently.

The authors acknowledge that their analysis does not establish the mechanism responsible for these different outcomes.

And this is where I find myself particularly interested in exploring further.

---

## Questions I Was Left With

### 1. How Does Information Get Transformed Across Layers?

Can we trace how a particular truth-related representation changes throughout a model's layers and identify when its influence on behaviour changes?

I would be interested in distinguishing between situations where:

- Relevant information becomes less accessible.
- The information remains represented but is not sufficiently influential.
- The information continues to influence computation but another signal has a stronger effect on the final response.

Of course, a reduction in probe accuracy would not necessarily mean that information has been lost. It could also mean that the information is represented differently at a later layer.

*How would we experimentally distinguish between these possibilities?*

### 2. What Happens When Internal Representations Compete?

Going back to the example of sycophancy, suppose a model internally represents information suggesting that a proposition is false, while also exhibiting a learned tendency to agree with its conversational partner.

Could these different internal signals compete to influence the model's response? More importantly, could the presence or strength of one signal affect how much causal influence the other has?

Rather than investigating representations independently, I wonder whether investigating the interactions between them could help explain some of the inconsistencies between internal representations and observable behaviour.

### 3. Can We Monitor Multiple Propositions as Context Evolves?

Figure 1 of the original paper illustrates how the representation associated with a particular proposition changes as a story progresses.

This made me wonder about extending this approach to more complex settings.

In a realistic conversation, there could be numerous propositions whose truth values need to be maintained or updated simultaneously. Some might describe the actual state of the world, while others might concern what another participant believes.

Could increasing the number of propositions introduce interference between their representations? And if we wanted to use these representations for monitoring a model's behaviour, how would we determine which propositions are relevant to its upcoming decision?

---

## Closing Thoughts

I initially picked up this paper because I wanted to understand whether models could behave inconsistently with the information they represent internally. Having explored its methodology and some of its findings, I find myself becoming more interested in a slightly different question:

> **What determines whether internally represented information is actually translated into model behaviour?**

Perhaps the presence of a representation is only one part of the story. Understanding how that representation interacts with other information and computations within the model might be equally important.

I'm still in the process of narrowing down a research question, and I don't yet know how extensively some of the possible extensions I've discussed have been investigated in other work.

Nevertheless, this paper has given me a few interesting directions to explore further, as well as some methodological considerations to keep in mind when designing my own experiments.

On to the next paper!

---

## Reference

Sarkar, R., Ramu, P., & Rudinger, R. (2026). [Language Models Encode the Contextual Truth of Propositions](https://arxiv.org/abs/2608.03035). arXiv preprint.

<p class="reflection-author-note">
  Author's note: This reflection is based on my research
  interests, questions and reading notes. AI tools assisted
  with conceptual clarification, language refinement and
  the creation of conceptual illustrations.
</p>
