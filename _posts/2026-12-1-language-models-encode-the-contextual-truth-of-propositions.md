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
   Consistent with Concept Explainers
   ========================================= */

.article-body {
  font-size: 17px;
  line-height: 1.85;
  color: #213331;
}

.article-body p {
  margin: 0 0 1.25em;
}


/* Section headings */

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


/* Lists */

.article-body li {
  font-size: 17px;
  line-height: 1.85;
  margin-bottom: 10px;
}

.article-body strong {
  font-weight: 600;
}


/* Questions and reflections */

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


/* Tables */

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


/* Section dividers */

.article-body hr {
  border: 0;
  border-top: 1px solid #d5dad1;
  margin: 42px 0;
}


/* Figure captions */

.article-body figcaption {
  font-family: Georgia, "Times New Roman", serif;
  font-size: 13px;
  font-style: italic;
  line-height: 1.65;
  color: #62716a;
  text-align: center;
}


/* Author's note */

.article-body .reflection-author-note {
  font-size: 13px;
  font-style: italic;
  line-height: 1.8;
  color: #62716a;

  border-top: 1px solid #d5dad1;
  padding-top: 20px;
  margin-top: 30px;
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

}

</style>

## Why I Picked Up This Paper

I've recently been spending some time trying to formulate a research question around the relationship between internal representations and language model behaviour.

One particular question that I keep coming back to is:

> **Why do language models sometimes behave in a manner that is inconsistent with the information they represent internally?**
> 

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

$$

\theta_A = \mu_A^+ - \mu_A^-

$$

Here, $\mu_A^+$ and $\mu_A^-$ represent the mean activation vectors obtained from true and false propositions respectively, under a particular task $A$.

Subtracting the two gives us a direction in activation space that points from the mean representation of false propositions towards that of true propositions.

We can then project a new activation vector onto this direction:

$$

p(x) = \theta_A^T x

$$

The resulting value gives us a score that can be used to classify the proposition using a predefined threshold.

![Screenshot 2026-12-01 at 7.44.34 PM.png](Language%20Models%20Encode%20the%20Contextual%20Truth%20of%20Pro/Screenshot_2026-12-01_at_7.44.34_PM.png)

What I found interesting about this approach was its simplicity. Unlike training a classifier through gradient descent, we can obtain the probe directly from the mean representations of the two classes.

Of course, successfully identifying such a direction does not necessarily establish that we have found a representation of truth that the model actually relies on when generating a response.

This is a distinction I explored in my previous article, [What Does It Mean for a Language Model to Believe Something?](https://sankeerthana14.github.io/writing/what-does-it-mean-for-a-language-model-to-believe-something/).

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

This made me think about the distinction between information being represented internally and information being necessary for a particular behaviour. A model may represent much more information than it needs to perform the task at hand. But how does the model determine which of this information is actually relevant to producing its response? And what happens when information that *should* be relevant is not reflected in the response?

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

|  | Performative sycophancy | Representational sycophancy |
| --- | --- | --- |
| Internal truth classification | Remains false | Shifts from false to true |
| Observable behaviour | Accepts the false claim | Accepts the false claim |

![Screenshot 2026-12-01 at 7.50.07 PM.png](Language%20Models%20Encode%20the%20Contextual%20Truth%20of%20Pro/Screenshot_2026-12-01_at_7.50.07_PM.png)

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

Figure 1 illustrates how the representation associated with a particular proposition changes as a story progresses.

This made me wonder about extending this approach to more complex settings.

In a realistic conversation, there could be numerous propositions whose truth values need to be maintained or updated simultaneously. Some might describe the actual state of the world, while others might concern what another participant believes.

Could increasing the number of propositions introduce interference between their representations? And if we wanted to use these representations for monitoring a model's behaviour, how would we determine which propositions are relevant to its upcoming decision?

---

## Closing Thoughts

I initially picked up this paper because I wanted to understand whether models could behave inconsistently with the information they represent internally. Having explored its methodology and some of its findings, I find myself becoming more interested in a slightly different question:

> **What determines whether internally represented information is actually translated into model behaviour?**
> 

Perhaps the presence of a representation is only one part of the story. Understanding how that representation interacts with other information and computations within the model might be equally important.

I'm still in the process of narrowing down a research question, and I don't yet know how extensively some of the possible extensions I've discussed have been investigated in other work.

Nevertheless, this paper has given me a few interesting directions to explore further, as well as some methodological considerations to keep in mind when designing my own experiments.

On to the next paper!

---

## Reference

Sarkar, R., Ramu, P., & Rudinger, R. (2026). [Language Models Encode the Contextual Truth of Propositions](https://arxiv.org/abs/2608.03035). arXiv preprint.

*Author's note: This reflection is based on my research interests, questions and reading notes. AI tools assisted with conceptual clarification and illustration planning.*
