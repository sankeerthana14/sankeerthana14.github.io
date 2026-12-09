---
layout: post
title: "When a Model Says 'I Noticed a Thought': Reflections on Emergent Introspective Awareness"
description: "Thinking through concept injection, model self-reports, and what would count as evidence of introspection."
date: 2026-12-09
author: "Sankeerthana Satini"
category: paper-reflections
read_time: 9

paper_authors:
  - "Jack Lindsey"
paper_published: 2025-10-29
paper_url: "https://transformer-circuits.pub/2025/introspection/"

permalink: /writing/when-a-model-says-i-noticed-a-thought/
---

<style>
/* Keep typography consistent with my other paper reflections. */
.article-body {
  font-size: 17px;
  line-height: 1.85;
  color: #213331;
}
.article-body p { margin: 0 0 1.25em; }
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
@media (max-width: 640px) {
  .article-body { font-size: 16px; line-height: 1.8; }
}
</style>

## Why I Picked Up This Paper

I've been increasingly interested in the idea of introspection in language models. Outside of AI research, I've always found the act of observing our own thoughts quite fascinating. There is something interesting about being able to notice a thought, rather than simply having it and immediately acting on it.

That curiosity naturally led me to a question about language models: **can a model recognize something about its own internal state, or can it only produce convincing descriptions of what it is supposedly thinking?**

The distinction matters to me. Language models are very good at talking *about* things, including themselves. But an articulate response is not necessarily evidence that the model has access to the internal process it is describing.

This is what drew me to Jack Lindsey's *Emergent Introspective Awareness in Large Language Models*. More than the possibility that models might introspect, I was interested in how the paper tries to make such a difficult claim experimentally testable.

This reflection is not meant to cover every experiment. It is a collection of the methodological choices I found interesting and the questions I wrote down while reading.

---

## What Is the Paper Investigating?

The paper asks whether language models can identify and report aspects of their own internal states.

Simply asking a model, "What are you thinking about?" isn't enough to answer that question. A model could give a plausible response based on patterns it learned during training, without checking its own activations at all.

Lindsey approaches the problem by **intervening on the model's internal activations**. The researchers construct vectors associated with particular concepts, inject those vectors into the model's residual stream, and observe what changes when the model is asked about its internal state.

The attraction of this approach is that it gives the researchers something more concrete to compare the model's report against: they know which intervention they applied. The experiment is no longer based only on whether a self-report sounds believable.

But knowing what was injected is not necessarily the same as knowing exactly what the model experienced or computed. I kept coming back to that distinction.

---

## A Methodological Detail That Made Me Pause

Suppose the researchers inject an activation associated with *bread*, and the model responds with something along the lines of:

> I noticed a thought about bread.

At first, this seems like a remarkably introspective response. But when I broke it down, I realised that it contains two different claims.

**The first is about *bread*.** Since the researchers selected the injected concept, they can test whether the model's response correctly identifies it. That gives us a measurable relationship between an intervention and a report.

**The second is about *noticing*.** How do we know the model actually recognized something unusual about its internal state? Perhaps the intervention simply made the concept of bread more likely to appear in its output. And if the prompt already asks whether the model noticed an injected thought, perhaps the language of *noticing* is partly supplied by the question.

This was my biggest hesitation when first reading the method: **how much can we trust an answer elicited by a prompt about the model's own mind?**

To the paper's credit, the authors anticipate this problem. They distinguish cases where the model merely mentions the injected concept from cases where it indicates that something unusual is happening *before* naming the concept. They also compare against trials without injection and test whether injections simply bias models toward answering "yes" to unrelated questions.

Those controls make the evidence more compelling than an isolated transcript. Still, I think they leave an important mechanistic question open: *what computation produces the recognition that something is unusual?*

---

## What Should Count as Introspection?

I spent the most time thinking about the paper's definition of introspective awareness. The authors propose four criteria for a self-report to qualify.

### 1. Accuracy

The report has to correctly describe some aspect of the model's internal state.

My immediate thought was that we need a form of ground truth. Concept injection helps because the researchers know which vector they inserted. But the intended meaning of a vector is still an approximation, and the rest of the model's internal state can vary from run to run.

So I found myself asking: **what exactly is our ground truth here—the injected vector, the concept we think it represents, or the model's internal interpretation of that concept?**

The paper is careful about this limitation. The experiment gives us a controlled intervention, not a complete description of everything going on inside the model.

### 2. Grounding

A correct report should also *causally depend* on the internal state being reported.

I like this criterion because it moves us beyond asking whether the model happened to give the right answer. If we change the relevant activation and the self-report changes accordingly, we have evidence that the report depends on that state.

But one question in my notes was: *is establishing causality the same as establishing introspective grounding?*

Under the paper's definition, causal dependence is what grounding requires. Yet it doesn't, on its own, tell us **how** the information reaches the response. A steering vector could directly bias the model to say a word without the model representing that it has noticed anything about itself.

That is why the remaining criteria matter.

### 3. Internality

The model should not simply work backwards from its own previously generated text.

For example, if a model repeatedly talks about bread and then concludes that it must have been thinking about bread, that might be a reasonable inference. But it is different from identifying the internal representation *before* it becomes visible in the output.

This distinction made me think about how easily we can mistake behavioural evidence for evidence of privileged internal access.

The paper's experiments try to separate these possibilities, including by examining whether models can distinguish externally supplied text from their earlier internal intentions.

### 4. Metacognitive Representation

This was probably the most interesting criterion for me.

There is a difference between an internal representation of **love** and a representation of **"I am having a thought about love."**

The second seems to require the model to represent something *about its own representation*, rather than merely translating the original representation into a word.

I initially wondered how we could establish that such a higher-order representation exists. The paper acknowledges that it does not directly identify these metacognitive representations. Instead, it offers indirect behavioural evidence by designing tasks that seem to require an additional step beyond simply mentioning the injected concept.

I appreciate that distinction. It makes the claim more precise, even if the underlying mechanism remains uncertain.

---

## Two Findings I Found Particularly Interesting

### The Capability Is Real in Some Settings, but Far From Reliable

The researchers report that models sometimes detect and correctly identify injected concepts. Yet even the strongest model in their primary injection experiment succeeds only on a minority of trials under the tested conditions.

I find this more interesting than a clean success story. It suggests that whatever capability is being measured is not something we can assume will operate consistently.

It also means a failed self-report is difficult to interpret. Did the model fail to access the relevant state, fail to recognize it as unusual, or simply fail to express what it recognized?

Those are different failures, but they can look identical if we only examine the final response.

### Post-Training Seems to Matter

One result that caught my attention was that introspective performance differs across models and is sensitive to post-training. Some *helpful-only* variants behaved differently from their production counterparts.

This made me wonder whether post-training changes the underlying ability to monitor internal states, or changes the model's willingness and tendency to report them.

The paper does not cleanly separate those possibilities across all models. For me, that is part of what makes the result interesting. **The absence of an introspective-looking response may not necessarily imply the absence of an introspective capability.**

In my notes, I marked *Mechanisms of Introspective Awareness* as a paper to read next, precisely because I want to understand this connection more deeply.

---

## Questions I Was Left With

### 1. What Mechanism Produces the Sense That Something Is Unusual?

The paper provides evidence that some models can flag an injected concept before naming it. But is there an internal mechanism comparing the current activation pattern with what would normally be expected in that context?

If so, how general is that mechanism? Does it work across many kinds of representations, or only for certain concepts and prompts?

This feels like the most natural mechanistic question to follow up on.

### 2. Can We Distinguish Introspective Ability From the Willingness to Report?

If two models have similar underlying representations but produce very different answers to introspective questions, how can we determine whether the difference is in internal access or in post-training-induced reporting behaviour?

I would be interested in experiments that examine both the internal response to an intervention and the final verbal report.

### 3. What Would Introspection Look Like Without Artificial Concept Injection?

Concept injection is useful because it gives us experimental control. But it also creates a situation that models do not normally encounter.

Could we identify comparable self-monitoring mechanisms during ordinary tasks—for example, when a model encounters conflicting information, recognizes uncertainty, or realizes that a planned answer is inconsistent with what it has computed?

And if a model were able to recognize such a state, would that necessarily make its self-reports more trustworthy?

---

## Closing Thoughts

I started this paper wondering how we could trust an LLM's answer when we ask it about its own internal state. I am still not convinced that a convincing self-report, by itself, tells us very much.

What changed for me was my understanding of **how to ask the question scientifically**.

Rather than treating introspection as something we identify from the language a model uses, Lindsey's work tries to tie self-reports to controlled changes in internal activations. That seems like a much more promising direction.

At the same time, the distinction between *having a representation*, *being influenced by it*, and *recognizing it as one's own internal state* now feels even more important to me.

I don't think I've reached a settled view of what introspection in language models really involves. If anything, this paper has made the question more precise—and has given me better questions to bring to the next paper.

---

## References and Further Reading

**Original paper:** Lindsey, J. (2025). [*Emergent Introspective Awareness in Large Language Models*](https://transformer-circuits.pub/2025/introspection/). Transformer Circuits, Anthropic.

**On my reading list:** Macar, U., et al. (2026). [*Mechanisms of Introspective Awareness*](https://proceedings.mlr.press/v306/macar26a.html). ICML 2026.

<p class="reflection-author-note">
  Author's note: This reflection is based on my personal reading notes,
  questions and developing understanding of the paper. AI tools assisted
  with conceptual clarification, language refinement and editing.
</p>
