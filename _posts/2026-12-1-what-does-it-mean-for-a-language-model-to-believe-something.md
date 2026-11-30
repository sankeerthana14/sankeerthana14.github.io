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

![Screenshot 2026-12-01 at 12.15.55 AM.png](What%20does%20it%20mean%20for%20a%20Language%20Model%20to%20Believe%20/Screenshot_2026-12-01_at_12.15.55_AM.png)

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

![Screenshot 2026-12-01 at 12.18.47 AM.png](What%20does%20it%20mean%20for%20a%20Language%20Model%20to%20Believe%20/Screenshot_2026-12-01_at_12.18.47_AM.png)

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

![Screenshot 2026-12-01 at 12.21.17 AM.png](What%20does%20it%20mean%20for%20a%20Language%20Model%20to%20Believe%20/Screenshot_2026-12-01_at_12.21.17_AM.png)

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

![Screenshot 2026-12-01 at 12.24.54 AM.png](What%20does%20it%20mean%20for%20a%20Language%20Model%20to%20Believe%20/Screenshot_2026-12-01_at_12.24.54_AM.png)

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

