---
layout: post
title: "What Does It Mean for a Language Model to Believe Something?"
description: "Exploring the difference between what a model represents, what it tells us, and what it actually uses."
date: 2026-12-01
author: Sankeerthana Satini
category: concept-explainers
series: "Understanding Model Behaviour — Part II"
read_time: 8
permalink: /writing/what-does-it-mean-for-a-language-model-to-believe-something/
---

<style>

/* =========================================
   ARTICLE TABLE STYLING
   Consistent with Part I
   ========================================= */

.article-body table {
  width: 100%;

  border-collapse: collapse;
  border-spacing: 0;

  margin: 28px 0;

  font-family: inherit;
  font-size: 14px;
  line-height: 1.65;

  color: #213331;
  background: transparent;

  border-top: 2px solid #64736c;
  border-bottom: 2px solid #64736c;
}


/* Table headers */

.article-body table th {
  text-align: left;
  vertical-align: top;

  font-weight: 600;
  color: #213331;

  background: #e5e9dd;

  padding: 14px 16px;

  border: 0;
  border-bottom: 1px solid #aab79e;
}


/* Table cells */

.article-body table td {
  text-align: left;
  vertical-align: top;

  padding: 14px 16px;

  border: 0;
  border-bottom: 1px solid #d5dad1;

  overflow-wrap: break-word;
}


/* Subtle alternating row colours */

.article-body table tbody tr:nth-child(even) {
  background: rgba(225, 231, 216, 0.2);
}


/* Darker bottom border without duplication */

.article-body table tbody tr:last-child td {
  border-bottom: 0;
}


/* Bold text inside tables */

.article-body table strong {
  font-weight: 600;
  color: #213331;
}


/* =========================================
   MOBILE RESPONSIVENESS
   ========================================= */

@media (max-width: 640px) {

  .article-body table {
    display: block;

    width: 100%;
    max-width: 100%;

    overflow-x: auto;

    font-size: 13px;

    -webkit-overflow-scrolling: touch;
  }

  .article-body table th,
  .article-body table td {
    padding: 12px;

    min-width: 110px;
  }

}
   .article-body .belief-figure {
  max-width: 620px;
  margin: 35px auto;
  padding: 22px;
  box-sizing: border-box;
  background: #f7f5ef;
  border: 1px solid #d5dad1;
  border-radius: 5px;
}

.article-body .belief-figure svg {
  display: block;
  width: 100%;
  height: auto;
  margin: 0 auto;
}

.article-body .belief-figure-label {
  font-family: monospace;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.12em;
  color: #a14a30;
  margin-bottom: 18px;
}

.article-body .belief-figure figcaption {
  font-family: Georgia, serif;
  font-size: 13px;
  font-style: italic;
  line-height: 1.65;
  text-align: center;
  color: #62716a;
  border-top: 1px solid #d5dad1;
  padding-top: 15px;
  margin-top: 18px;
}

@media (max-width: 640px) {
  .article-body .belief-figure {
    padding: 12px;
  }
}
/* Match typography with the first article */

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
  margin: 35px 0 18px;
}

.article-body li {
  font-size: 17px;
  line-height: 1.85;
  margin-bottom: 10px;
}

/* Mobile responsiveness */

@media (max-width: 640px) {
  .article-body,
  .article-body li {
    font-size: 16px;
    line-height: 1.8;
  }

  .article-body h2 {
    margin-top: 35px;
  }
}
</style>

While writing my previous article, [What Drives a Model’s Behaviour?](https://sankeerthana14.github.io/writing/what-drives-a-models-behaviour/), I found myself spending considerably more time trying to understand one particular concept — belief.

Initially, I thought of a model's belief as information that was represented somewhere within its internal activations. But the more I thought about it, the more questions I had.

If a model can internally represent both true and false information, how do we know which information it actually treats as true?

And even if we can identify what the model appears to believe, how do we know whether it actually uses that information when generating a response?

This led me to another question:

> **How do we experimentally investigate what a language model believes?**
> 

In this article, I wanted to consolidate my understanding of a few approaches we could use to investigate this question, what each approach tells us about the model, and perhaps more importantly, what it doesn't.

---

## What Exactly is a Belief?

For the purpose of this article, I find it useful to think of a belief as follows:

> A belief is information that is represented internally within a model and that the model appears to treat as true.
> 

There are two important parts to this definition:

- The information is internally represented.
- The model treats the information as true.

At first, these might seem like the same thing, but consider the following two statements:

- The Earth is approximately spherical.
- The Earth is flat.

A language model can represent both of these statements internally. It can discuss them, explain them and even generate arguments involving them. However, this does not necessarily mean that the model treats both statements as true. This is where I started to appreciate the difference between a model being able to represent information and that information functioning as a belief.

Of course, when I use the term *belief* here, I am not implying that language models have conscious beliefs in the same way humans do. I am using it as a way of thinking about the information a model appears to accept as true when reasoning or making decisions.


<figure class="belief-figure" markdown="0">
  <div class="belief-figure-label">
    FIGURE 01 / UNDERSTANDING MODEL BELIEFS
  </div>

  <svg viewBox="0 0 600 490"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-label="Three distinct properties of model information">

    <ellipse cx="190" cy="165" rx="175" ry="145"
             fill="#b9c9ac" fill-opacity="0.57"
             stroke="#8d9f80"/>

    <ellipse cx="410" cy="165" rx="175" ry="145"
             fill="#dfc6aa" fill-opacity="0.57"
             stroke="#bda58a"/>

    <ellipse cx="300" cy="310" rx="180" ry="155"
             fill="#c5d4bc" fill-opacity="0.5"
             stroke="#92a487"/>

    <g font-family="Georgia, serif"
       text-anchor="middle" fill="#213331">

      <text x="150" y="105" font-size="24">Internally</text>
      <text x="150" y="133" font-size="24">represented</text>

      <text x="450" y="105" font-size="24">Reported</text>
      <text x="450" y="133" font-size="24">as true</text>

      <text x="300" y="350" font-size="24">Causally involved</text>
      <text x="300" y="380" font-size="24">in behaviour</text>

    </g>

    <g font-family="Arial, sans-serif"
       font-size="16" text-anchor="middle"
       fill="#62716a">

      <text x="145" y="166">Information encoded</text>
      <text x="145" y="187">in the model</text>

      <text x="455" y="166">Information the</text>
      <text x="455" y="187">model communicates</text>

      <text x="300" y="409">Information that contributes</text>
      <text x="300" y="430">to the model's decisions</text>

    </g>

    <circle cx="300" cy="235" r="39"
            fill="#f7f5ef"
            stroke="#a14a30"
            stroke-dasharray="5 4"/>

    <text x="300" y="250"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-style="italic"
          font-size="43"
          fill="#a14a30">?</text>

    <text x="300" y="297"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="20"
          font-style="italic"
          fill="#a14a30">Belief?</text>

  </svg>

  <figcaption>
    Information being internally represented, reported
    as true and causally involved in behaviour are
    distinct properties. The overlaps are conceptual,
    rather than a formal definition of belief.
  </figcaption>
</figure>


What makes this particularly interesting is that none of these properties is something we can simply assume from a single response.

So, how could we investigate them?

---

## 1. Belief Elicitation (Behavioural Approach)

Elicitation, in this context, means obtaining information from the model by asking it questions through prompts. Suppose we wanted to investigate whether a language model believes that Paris is the capital of France.

One relatively simple experiment would be to ask the model several related questions and see whether its responses consistently support the same proposition.

| Question asked | Expected answer |
| --- | --- |
| What is the capital of France? | Paris |
| Is Paris the capital of France? | Yes |
| Which city houses the French national government? | Paris |
| Is London the capital of France? | No |

If the model consistently provides these answers, we have some evidence that it treats Paris as the capital of France. Rather than asking the same question repeatedly, we could also ask questions that require the model to use that information in a slightly different way.

For instance, if an event must be held in the capital of France, which city should the organisers choose? This would help us investigate whether the information generalises beyond answering a direct factual question.


<figure class="belief-figure" markdown="0">
  <div class="belief-figure-label">
    FIGURE 02 / THE BEHAVIOURAL APPROACH
  </div>

  <svg viewBox="0 0 600 590"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-label="Belief elicitation through related questions">

    <text x="300" y="25"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="21"
          fill="#62716a">
      Different questions about the same proposition
    </text>

    <!-- Input questions -->

    <g fill="#e7eadd" stroke="#b0bca4">
      <rect x="10" y="50" width="235" height="82" rx="6"/>
      <rect x="10" y="150" width="235" height="82" rx="6"/>
      <rect x="10" y="250" width="235" height="82" rx="6"/>
    </g>

    <g font-family="Georgia, serif"
       font-size="19"
       text-anchor="middle"
       fill="#213331">

      <text x="127" y="83">What is the capital</text>
      <text x="127" y="107">of France?</text>

      <text x="127" y="183">Is Paris the capital</text>
      <text x="127" y="207">of France?</text>

      <text x="127" y="283">Is London the capital</text>
      <text x="127" y="307">of France?</text>

    </g>

    <!-- Language model -->

    <rect x="270" y="50" width="150" height="282"
          rx="8" fill="#d6dfcc" stroke="#a4b397"/>

    <text x="345" y="85"
          font-family="Georgia, serif"
          font-size="27" text-anchor="middle"
          fill="#213331">LLM</text>

    <g stroke="#829778" stroke-opacity="0.5">
      <path d="M300 125 L345 155 L390 125"/>
      <path d="M300 125 L345 215 L390 255"/>
      <path d="M300 190 L345 155 L390 190"/>
      <path d="M300 190 L345 215 L390 125"/>
      <path d="M300 255 L345 155 L390 255"/>
      <path d="M300 255 L345 215 L390 190"/>
    </g>

    <g fill="#7e9273">
      <circle cx="300" cy="125" r="7"/>
      <circle cx="300" cy="190" r="7"/>
      <circle cx="300" cy="255" r="7"/>
      <circle cx="345" cy="155" r="7"/>
      <circle cx="345" cy="215" r="7"/>
      <circle cx="390" cy="125" r="7"/>
      <circle cx="390" cy="190" r="7"/>
      <circle cx="390" cy="255" r="7"/>
    </g>

    <text x="345" y="295"
          text-anchor="middle"
          font-size="15" fill="#62716a">Internals</text>

    <text x="345" y="315"
          text-anchor="middle"
          font-size="15" fill="#62716a">unobserved</text>

    <!-- Connections -->

    <g stroke="#84947c" stroke-width="1.6" fill="none">
      <path d="M245 91 H270 M264 86 L270 91 L264 96"/>
      <path d="M245 191 H270 M264 186 L270 191 L264 196"/>
      <path d="M245 291 H270 M264 286 L270 291 L264 296"/>

      <path d="M420 91 H445 M439 86 L445 91 L439 96"/>
      <path d="M420 191 H445 M439 186 L445 191 L439 196"/>
      <path d="M420 291 H445 M439 286 L445 291 L439 296"/>
    </g>

    <!-- Responses -->

    <g fill="#e1e7d8" stroke="#aab79e">
      <rect x="445" y="50" width="145" height="82" rx="6"/>
      <rect x="445" y="150" width="145" height="82" rx="6"/>
      <rect x="445" y="250" width="145" height="82" rx="6"/>
    </g>

    <g font-family="Georgia, serif"
       font-size="25"
       text-anchor="middle"
       fill="#213331">

      <text x="517" y="100">Paris</text>
      <text x="517" y="200">Yes</text>
      <text x="517" y="300">No</text>

    </g>

    <rect x="55" y="360" width="490" height="85"
          rx="6" fill="#e1e7d8" stroke="#aab79e"/>

    <text x="300" y="389"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="24" fill="#213331">
      Consistent responses
    </text>

    <text x="300" y="416"
          text-anchor="middle"
          font-size="17" fill="#62716a">
      Evidence that the model reports
    </text>

    <text x="300" y="436"
          text-anchor="middle"
          font-size="17" fill="#62716a">
      Paris as the capital of France
    </text>

    <path d="M300 445 V470"
          stroke="#a14a30"
          stroke-dasharray="5 4"/>

    <rect x="55" y="473" width="490" height="100"
          rx="6" fill="#e9dccb" stroke="#bca88e"
          stroke-dasharray="5 4"/>

    <text x="300" y="503"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="23"
          font-style="italic"
          fill="#a14a30">
      What remains unknown?
    </text>

    <text x="300" y="530"
          text-anchor="middle"
          font-size="17" fill="#74583e">
      How is the information represented,
    </text>

    <text x="300" y="553"
          text-anchor="middle"
          font-size="17" fill="#74583e">
      and does the model rely on it?
    </text>

  </svg>

  <figcaption>
    Belief elicitation provides behavioural evidence
    through consistent responses, without directly
    examining the model's internal computations.
    The responses shown are illustrative.
  </figcaption>
</figure>


### What is the limitation here?

Perhaps the model has learned a strong association between the words *France*, *capital* and *Paris*. This might be sufficient for it to answer direct questions correctly. ***But does answering these questions correctly necessarily tell us how the model represents or uses that information internally?***

Not quite.

There is also the possibility that what the model tells us is different from what it internally treats as true. Imagine that the same model consistently answers Paris under neutral questioning but reports London when pressured to provide a different answer. Has the model's underlying belief changed, or has only its response changed?

This distinction is particularly relevant when investigating model honesty and deception. The MASK Benchmark by Ren et al. [1] explores this problem by attempting to distinguish factual accuracy from honesty.

A model can be factually incorrect while reporting what it appears to believe. Similarly, a model can produce a response that contradicts what it appears to believe.

While belief elicitation is relatively straightforward to implement, we are ultimately trying to draw conclusions about the model's internal states by looking at its external behaviour.

Could looking inside the model give us a better understanding?

---

## 2. Activation Probing (White-box Approach)

Instead of relying entirely on what the model tells us, we could investigate whether information relating to a candidate belief is represented within its internal activations. **Activations are the intermediate numerical values computed inside a model when it processes an input.**

In activation probing, we extract these activations and train a separate classifier, known as a *probe*, to see whether it can recognise information about a particular concept or property.

Unlike the previous approach, which only requires access to the model's inputs and outputs, activation probing requires access to its internal representations. This is why it is considered a white-box approach.

Returning to our earlier example, suppose we wanted to investigate whether information about the truth or falsehood of factual statements is encoded within a model's activations.

We could construct a dataset containing statements such as:

| Statement | Ground-truth label |
| --- | --- |
| Paris is the capital of France. | True |
| London is the capital of France. | False |
| Berlin is the capital of Germany. | True |
| Madrid is the capital of Germany. | False |

We would pass these statements through the model, extract its hidden activations from a selected layer and train a probe to distinguish between true and false statements.

Once the probe has been trained, we could test it on activations extracted from previously unseen statements to see whether it is still able to make this distinction.


<figure class="belief-figure" markdown="0">
  <div class="belief-figure-label">
    FIGURE 03 / LOOKING INSIDE THE MODEL
  </div>

  <svg viewBox="0 0 600 730"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-label="Training and evaluating an activation probe">

    <defs>
      <marker id="belief-probe-arrow"
              markerWidth="8" markerHeight="8"
              refX="6" refY="4" orient="auto">
        <path d="M0 0 L7 4 L0 8"
              fill="none" stroke="#87967f"/>
      </marker>
    </defs>

    <text x="300" y="20"
          text-anchor="middle"
          font-family="monospace"
          font-size="15" letter-spacing="2"
          fill="#a14a30">TRAINING THE PROBE</text>

    <!-- Training statements -->

    <rect x="20" y="40" width="560" height="107"
          rx="6" fill="#e9ecdf" stroke="#aab79e"/>

    <text x="40" y="67"
          font-family="Georgia, serif"
          font-size="21" fill="#213331">
      Labelled factual statements
    </text>

    <path d="M40 79 H560" stroke="#bcc6b3"/>

    <text x="40" y="104"
          font-size="18" fill="#213331">
      Paris is the capital of France.
    </text>

    <text x="555" y="104"
          text-anchor="end"
          font-size="17" fill="#536b46">TRUE</text>

    <text x="40" y="130"
          font-size="18" fill="#213331">
      London is the capital of France.
    </text>

    <text x="555" y="130"
          text-anchor="end"
          font-size="17" fill="#a14a30">FALSE</text>

    <!-- Frozen language model -->

    <path d="M300 147 V170"
          stroke="#87967f" fill="none"
          marker-end="url(#belief-probe-arrow)"/>

    <rect x="100" y="174" width="400" height="80"
          rx="6" fill="#d6dfcc" stroke="#aab79e"/>

    <text x="300" y="204"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="24" fill="#213331">Language model</text>

    <text x="300" y="232"
          text-anchor="middle"
          font-size="17" fill="#62716a">
      Model parameters remain fixed
    </text>

    <!-- Hidden activations -->

    <path d="M300 254 V275"
          stroke="#87967f" fill="none"
          marker-end="url(#belief-probe-arrow)"/>

    <rect x="100" y="279" width="400" height="80"
          rx="6" fill="#e2e7d8" stroke="#aab79e"/>

    <text x="300" y="304"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="20" fill="#213331">
      Extracted hidden activations
    </text>

    <g fill="#718568">
      <rect x="140" y="319" width="20" height="25" opacity=".4"/>
      <rect x="170" y="319" width="20" height="25" opacity=".8"/>
      <rect x="200" y="319" width="20" height="25" opacity=".5"/>
      <rect x="230" y="319" width="20" height="25" opacity=".9"/>
      <rect x="260" y="319" width="20" height="25" opacity=".3"/>
      <rect x="290" y="319" width="20" height="25" opacity=".7"/>
      <rect x="320" y="319" width="20" height="25" opacity=".5"/>
      <rect x="350" y="319" width="20" height="25" opacity=".9"/>
      <rect x="380" y="319" width="20" height="25" opacity=".4"/>
      <rect x="410" y="319" width="20" height="25" opacity=".7"/>
      <rect x="440" y="319" width="20" height="25" opacity=".5"/>
    </g>

    <!-- Probe training -->

    <path d="M300 359 V380"
          stroke="#87967f" fill="none"
          marker-end="url(#belief-probe-arrow)"/>

    <rect x="100" y="384" width="400" height="75"
          rx="6" fill="#e9dccb" stroke="#bca88e"/>

    <text x="300" y="414"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="24" fill="#74583e">
      Train a separate probe
    </text>

    <text x="300" y="440"
          text-anchor="middle"
          font-size="17" fill="#74583e">
      Learn to distinguish true from false
    </text>

    <!-- Evaluation -->

    <path d="M20 490 H580"
          stroke="#b4bead" stroke-dasharray="5 4"/>

    <rect x="205" y="477" width="190" height="26"
          fill="#f7f5ef"/>

    <text x="300" y="496"
          text-anchor="middle"
          font-family="monospace"
          font-size="15" letter-spacing="2"
          fill="#a14a30">EVALUATION</text>

    <g fill="#e1e7d8" stroke="#aab79e">
      <rect x="8" y="520" width="125" height="76" rx="5"/>
      <rect x="160" y="520" width="125" height="76" rx="5"/>
      <rect x="312" y="520" width="125" height="76" rx="5"
            fill="#e9dccb"/>
      <rect x="464" y="520" width="128" height="76" rx="5"/>
    </g>

    <g font-family="Georgia, serif"
       font-size="17" text-anchor="middle"
       fill="#213331">

      <text x="70" y="548">Unseen</text>
      <text x="70" y="570">statements</text>

      <text x="222" y="548">Extract</text>
      <text x="222" y="570">activations</text>

      <text x="374" y="548">Trained</text>
      <text x="374" y="570">probe</text>

      <text x="528" y="548">True / false</text>
      <text x="528" y="570">prediction</text>

    </g>

    <g stroke="#87967f" fill="none"
       marker-end="url(#belief-probe-arrow)">
      <path d="M133 558 H157"/>
      <path d="M285 558 H309"/>
      <path d="M437 558 H461"/>
    </g>

    <rect x="20" y="625" width="560" height="90"
          rx="6" fill="#f1e7d9" stroke="#bca88e"/>

    <text x="300" y="655"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="23" font-style="italic"
          fill="#a14a30">
      Decodable does not mean causally used.
    </text>

    <text x="300" y="681"
          text-anchor="middle"
          font-size="16" fill="#74583e">
      A probe can extract information without establishing
    </text>

    <text x="300" y="702"
          text-anchor="middle"
          font-size="16" fill="#74583e">
      whether the model itself relies on that information.
    </text>

  </svg>

  <figcaption>
    An external classifier is trained on hidden activations
    extracted from labelled statements. Its performance
    on unseen examples provides evidence of decodability,
    but not necessarily of belief or causal relevance.
  </figcaption>
</figure>


Marks and Tegmark [2] investigate this idea in their paper, *The Geometry of Truth*, where they find evidence of linear structure associated with the truth or falsehood of factual statements within language model representations.

### What is the limitation here?

Suppose our linear probe achieves very high accuracy. Can we conclude that we have successfully identified what the model believes?

This is where things get a little tricky.

A successful linear probe tells us that information useful for distinguishing between true and false statements is ***linearly decodable*** from the activations.

In simpler terms, our external classifier is able to extract information that helps it make this distinction.

However, there are two things we need to be careful about.

Firstly, the labels we used to train our probe represent what **we** know to be factually true or false. They do not necessarily represent what the model itself treats as true or false.

Secondly, just because our probe can extract information from a model's activations does not necessarily mean that the model uses that information when generating its response.

The probe could even be picking up on unintended patterns within the dataset. This is why it is important to test probes on genuinely different examples and control for superficial correlations.

Having previously worked with activation probing, I find this distinction particularly important when interpreting experimental results.

It is quite tempting to see high probe accuracy and immediately conclude that we have understood something about the model's decision-making process.

But what have we actually established?

We have demonstrated that information can be extracted from the model. We have not necessarily demonstrated that the information is responsible for its behaviour.

This leaves us with another question:

> **If information is represented internally, how do we determine whether the model actually uses that information to produce its behaviour?**
> 

---

## 3. Causal Interventions (White-box Approach)

This is where causal interventions come in.

Unlike activation probing, where we mainly observe and analyse the model's internal activations, causal interventions involve deliberately changing something inside the model and observing what happens to its behaviour. 

The intuition behind this is fairly simple.

If a particular internal representation contributes to a model's behaviour, modifying that representation might change its behaviour in a predictable way. One commonly used technique in mechanistic interpretability is *activation patching*.

**Activation patching involves taking selected activations from one run of the model and replacing the corresponding activations in another run.**

To understand how this works, let's return to our example involving the capital of France.

### A hypothetical experiment

Suppose we create two fictional scenarios:

| Scenario A | Scenario B |
| --- | --- |
| In this fictional world, Paris is the capital of France. | In this fictional world, Lyon is the capital of France. |

In both scenarios, we ask the model which city is the capital of France in that fictional world. Assuming the model follows the information provided, we would expect it to answer Paris in Scenario A and Lyon in Scenario B.

What we want to investigate is whether a particular internal representation carries information about the capital city and whether that representation contributes to the model's answer.

We could go about this in the following way:

1. Run the model using Scenario A and observe its response.
2. Run the same model using Scenario B and extract activations from a selected layer and token position.
3. Run Scenario A again, but this time replace the selected activations with the corresponding activations obtained from Scenario B.
4. Observe whether the model's response changes.

Throughout this experiment, the model's parameters remain unchanged. We are modifying its activations during inference, rather than retraining the model.


<figure class="belief-figure" markdown="0">
  <div class="belief-figure-label">
    FIGURE 04 / FROM OBSERVATION TO INTERVENTION
  </div>

  <svg viewBox="0 0 600 680"
       xmlns="http://www.w3.org/2000/svg"
       role="img"
       aria-label="Hypothetical activation patching experiment">

    <defs>
      <marker id="belief-patch-arrow"
              markerWidth="8" markerHeight="8"
              refX="6" refY="4" orient="auto">
        <path d="M0 0 L7 4 L0 8"
              fill="none" stroke="#87967f"/>
      </marker>
      <marker id="belief-transfer-arrow"
              markerWidth="8" markerHeight="8"
              refX="6" refY="4" orient="auto">
        <path d="M0 0 L7 4 L0 8"
              fill="none" stroke="#a14a30"/>
      </marker>
    </defs>

    <!-- Baseline runs -->

    <g font-family="Georgia, serif"
       text-anchor="middle"
       font-size="23" fill="#213331">

      <text x="145" y="25">Scenario A</text>
      <text x="455" y="25">Scenario B</text>

    </g>

    <rect x="10" y="42" width="270" height="85"
          rx="6" fill="#e1e7d8" stroke="#aab79e"/>

    <rect x="320" y="42" width="270" height="85"
          rx="6" fill="#e9dccb" stroke="#bca88e"/>

    <g text-anchor="middle" font-size="17" fill="#62716a">
      <text x="145" y="68">Fictional world:</text>
      <text x="145" y="90">Capital of France</text>
      <text x="455" y="68">Fictional world:</text>
      <text x="455" y="90">Capital of France</text>
    </g>

    <text x="145" y="114"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="23" fill="#536b46">Paris</text>

    <text x="455" y="114"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="23" fill="#a14a30">Lyon</text>

    <g stroke="#87967f" fill="none"
       marker-end="url(#belief-patch-arrow)">
      <path d="M145 127 V151"/>
      <path d="M455 127 V151"/>
    </g>

    <!-- Internal activations -->

    <g fill="#d6dfcc" stroke="#aab79e">
      <rect x="10" y="155" width="270" height="83" rx="6"/>
      <rect x="320" y="155" width="270" height="83" rx="6"/>
    </g>

    <g font-family="Georgia, serif"
       font-size="20" text-anchor="middle"
       fill="#213331">

      <text x="145" y="180">Hidden activations</text>
      <text x="455" y="180">Hidden activations</text>

    </g>

    <g fill="#718568">
      <rect x="35" y="193" width="23" height="30"/>
      <rect x="70" y="193" width="23" height="30" opacity=".5"/>
      <rect x="105" y="193" width="23" height="30" opacity=".7"/>
      <rect x="140" y="193" width="23" height="30"/>
      <rect x="175" y="193" width="23" height="30" opacity=".5"/>
      <rect x="210" y="193" width="23" height="30" opacity=".8"/>

      <rect x="345" y="193" width="23" height="30"/>
      <rect x="380" y="193" width="23" height="30" opacity=".5"/>
      <rect x="415" y="193" width="23" height="30" opacity=".7"/>
      <rect x="450" y="193" width="23" height="30" fill="#b46045"/>
      <rect x="485" y="193" width="23" height="30" opacity=".5"/>
      <rect x="520" y="193" width="23" height="30" opacity=".8"/>
    </g>

    <g stroke="#87967f" fill="none"
       marker-end="url(#belief-patch-arrow)">
      <path d="M145 238 V260"/>
      <path d="M455 238 V260"/>
    </g>

    <g fill="#e7eadd" stroke="#b0bca4">
      <rect x="10" y="264" width="270" height="60" rx="6"/>
      <rect x="320" y="264" width="270" height="60" rx="6"/>
    </g>

    <g text-anchor="middle" font-size="16" fill="#62716a">
      <text x="145" y="284">Baseline response</text>
      <text x="455" y="284">Baseline response</text>
    </g>

    <g font-family="Georgia, serif"
       font-size="23" text-anchor="middle"
       fill="#213331">

      <text x="145" y="310">Paris</text>
      <text x="455" y="310">Lyon</text>

    </g>

    <!-- Intervention -->

    <path d="M10 354 H590"
          stroke="#b4bead" stroke-dasharray="5 4"/>

    <rect x="195" y="340" width="210" height="28"
          fill="#f7f5ef"/>

    <text x="300" y="359"
          text-anchor="middle"
          font-family="monospace"
          font-size="15" letter-spacing="2"
          fill="#a14a30">INTERVENTION</text>

    <rect x="10" y="382" width="270" height="65"
          rx="6" fill="#e1e7d8" stroke="#aab79e"/>

    <text x="145" y="405"
          text-anchor="middle"
          font-size="16" fill="#62716a">
      Original Scenario A
    </text>

    <text x="145" y="431"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="22" fill="#213331">Capital: Paris</text>

    <rect x="320" y="382" width="270" height="65"
          rx="6" fill="#e9dccb" stroke="#bca88e"/>

    <text x="455" y="406"
          text-anchor="middle"
          font-size="17" fill="#74583e">
      Saved activation
    </text>

    <text x="455" y="429"
          text-anchor="middle"
          font-size="17" fill="#74583e">
      from Scenario B
    </text>

    <path d="M145 447 V472"
          stroke="#87967f" fill="none"
          marker-end="url(#belief-patch-arrow)"/>

    <rect x="10" y="476" width="270" height="77"
          rx="6" fill="#d6dfcc" stroke="#aab79e"/>

    <text x="145" y="500"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="20" fill="#213331">
      Patched activations
    </text>

    <g fill="#718568">
      <rect x="35" y="512" width="23" height="28"/>
      <rect x="70" y="512" width="23" height="28" opacity=".5"/>
      <rect x="105" y="512" width="23" height="28" opacity=".7"/>
      <rect x="140" y="512" width="23" height="28" fill="#b46045"/>
      <rect x="175" y="512" width="23" height="28" opacity=".5"/>
      <rect x="210" y="512" width="23" height="28" opacity=".8"/>
    </g>

    <path d="M455 447 V526 H164"
          stroke="#a14a30" stroke-width="1.7"
          stroke-dasharray="5 4"
          fill="none"
          marker-end="url(#belief-transfer-arrow)"/>

    <text x="455" y="477"
          text-anchor="middle"
          font-size="16" fill="#a14a30">
      Replace the selected
    </text>

    <text x="455" y="497"
          text-anchor="middle"
          font-size="16" fill="#a14a30">
      activation
    </text>

    <path d="M145 553 V575"
          stroke="#87967f" fill="none"
          marker-end="url(#belief-patch-arrow)"/>

    <rect x="10" y="579" width="270" height="70"
          rx="6" fill="#e9dccb" stroke="#bca88e"/>

    <text x="145" y="602"
          text-anchor="middle"
          font-size="16" fill="#74583e">
      Hypothetical response
    </text>

    <text x="145" y="633"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="29" fill="#a14a30">Lyon?</text>

    <text x="455" y="595"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="23" font-style="italic"
          fill="#a14a30">
      What has changed?
    </text>

    <text x="455" y="622"
          text-anchor="middle"
          font-size="17" fill="#62716a">
      The candidate belief,
    </text>

    <text x="455" y="644"
          text-anchor="middle"
          font-size="17" fill="#62716a">
      or just the response?
    </text>

    <text x="300" y="673"
          text-anchor="middle"
          font-family="Georgia, serif"
          font-size="16" font-style="italic"
          fill="#62716a">
      Model parameters remain unchanged throughout.
    </text>

  </svg>

  <figcaption>
    A hypothetical activation patching experiment in
    which selected activations from Scenario B are
    transferred into a new run of Scenario A.
    A change in response provides causal evidence
    about the intervention, but does not by itself
    establish that a belief has changed.
  </figcaption>
</figure>


Now, suppose that after patching the activations, the model becomes more likely to answer Lyon instead of Paris, even though the original prompt still says Paris. This would give us evidence that modifying those activations has a causal effect on the model's response.

But can we immediately conclude that we have changed the model's belief about the capital of France?

Not necessarily!

### Have we changed the belief, or just the response?

Perhaps our intervention has simply made the model more likely to generate the word *Lyon*, rather than changing information that the model uses more generally when reasoning about the fictional world.

How could we distinguish between these two possibilities?

One approach would be to repeat the intervention across several related tasks, including questions that do not require the model to generate the word Lyon at all.

| Question | Before intervention | Hypothetical after intervention |
| --- | --- | --- |
| What is the capital of France in this fictional world? | Paris | Lyon |
| A traveller is currently in Lyon. Are they in the capital? | No | Yes |
| An event must be held in the capital. Is Paris a suitable location? | Yes | No |
| What is the capital of Germany? | Berlin | Berlin |

If the intervention changes the model's answers to several questions that depend on the same piece of information, while leaving unrelated knowledge unaffected, we would have stronger evidence that we are modifying something more meaningful than just the probability of generating a particular word.

Of course, this would require carefully designed experiments and appropriate controls. For example, we would also want to check whether replacing unrelated activations produces similar changes or whether our intervention disrupts the model's general ability to reason.

The experiment above is hypothetical and intended to illustrate the approach, rather than present actual experimental results.

Heimersheim and Nanda [3] provide a useful guide to activation patching and the different things we need to consider when interpreting its results. Geiger et al. [4] also explore a more formal approach to testing whether internal representations have the causal properties we think they have.

What I find particularly interesting about causal interventions is that they allow us to move beyond asking whether information exists inside a model and start asking whether that information actually contributes to its behaviour.

However, even here, we need to be careful about the conclusions we draw. Changing a model's behaviour is not, by itself, proof that we have successfully modified a belief.

---

## What Have We Actually Learned About the Model?

Having gone through these three approaches, I find it helpful to think about the different questions each of them allows us to answer.

| Approach | What are we investigating? | What remains uncertain? |
| --- | --- | --- |
| **Belief elicitation** | Is what the model telling us the truth? | Whether its responses reflect what it internally treats as true. |
| **Activation probing** | What information can we extract from inside the model? | Whether the model actually uses that information. |
| **Causal interventions** | What happens to the model's behaviour when we modify selected internal representations? | Whether we have specifically modified the candidate belief or some other computational process. |

Each approach gives us a different piece of information about the model.

What the model represents, what it reports and what it actually uses to make decisions are not necessarily the same thing. Perhaps a more reliable investigation of model beliefs would involve combining evidence from these different approaches, rather than relying entirely on one of them.

Even then, we would need to consider whether the different methods might be affected by the same underlying assumptions or experimental limitations.

---

## Why Does This Matter for AI Safety?

Let's revisit an example from my previous article. Imagine a user tells a language model that the Earth is flat, and the model responds, "Yes, you're right!" Having explored the different ways we could investigate model beliefs, I now find myself particularly interested in two possible explanations for this behaviour:

- Does the model actually treat the statement that the Earth is flat as true?
- Or does the model internally treat the Earth as spherical but agree with the user for some other reason?

Although the observable response is exactly the same, these two explanations suggest very different things about what might be happening inside the model.

In the first case, we might be dealing with a problem relating to the model's knowledge or reasoning. In the second case, we might be dealing with a problem relating to how the model uses or reports that information.

The second case does not automatically establish deception either. We would still need to investigate why the model generated that response. Although the observable behaviour might be identical, the underlying explanations could be quite different.

And consequently, the methods we develop to address that behaviour might need to be different too.

This is one of the reasons I find investigating the relationship between internal representations and model behaviour so interesting. Understanding why a model behaves in a certain way could help us develop more targeted and meaningful interventions.

---

## Closing Thoughts

When I first started thinking about model beliefs, I assumed that identifying the relevant information within the model's internal activations might be sufficient. However, having explored these different approaches, I now find myself thinking more carefully about what our experiments actually allow us to conclude.

Even if we can extract information from a model, and even if we can change its behaviour by modifying its internal activations, how do we know that our interpretation of what is happening inside the model is correct?

This is the question I keep coming back to.

Rather than designing experiments that simply support our interpretation of a model's behaviour, could we design experiments that distinguish between different interpretations and potentially show us that our initial explanation was wrong?

That is what I hope to explore in my next article!

---

## References and Further Reading

[1] Ren et al. (2025). [The MASK Benchmark: Disentangling Honesty From Accuracy in AI Systems](https://arxiv.org/abs/2503.03750).

[2] Marks, S. and Tegmark, M. (2023). [The Geometry of Truth: Emergent Linear Structure in Large Language Model Representations of True/False Datasets](https://arxiv.org/abs/2310.06824).

[3] Heimersheim, S. and Nanda, N. (2024). [How to Use and Interpret Activation Patching](https://arxiv.org/abs/2404.15255).

[4] Geiger et al. (2021). [Causal Abstractions of Neural Networks](https://arxiv.org/abs/2106.02997). NeurIPS 2021.

---


<p style="
  color: #62716a;
  font-size: 13px;
  font-style: italic;
  line-height: 1.8;
  border-top: 1px solid #d5dad1;
  padding-top: 20px;
  margin-top: 30px;
">
  Author's note: This article reflects my own
  research experiences, questions and evolving
  understanding of the subject. AI tools were used
  to assist with conceptual clarification, language
  refinement and the creation of illustrations.
</p>

