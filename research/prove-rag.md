---
layout: research
title: PROVE-RAG
number: "02"
permalink: /research/prove-rag/
description: "Exploring how evidence reliability, provenance and uncertainty can inform decisions in agentic retrieval-augmented generation."
subtitle: "When should an AI agent answer, retrieve more information, or question its evidence?"
status: "Manuscript under review · IEEE TKDE"
tags:
  - Agentic RAG
  - Evidence reliability
  - Data provenance
  - Agentic decision-making
disclaimer: "This article is based on a revised manuscript currently under review at IEEE Transactions on Knowledge and Data Engineering (TKDE). The findings are preliminary and have not yet been formally accepted for publication. The controlled agentic experiments evaluate action selection and document usage, rather than real-world answer accuracy."
---

<!-- PRIVATE EDITORIAL NOTE: This draft describes an anonymised manuscript. Before publishing this page or committing it to a public repository, confirm the journal's review anonymity requirements and obtain any required co-author approval. Remove this note only when the article is cleared for release. -->

One of the questions I've been exploring through my PhD is how we can help language models recognise the limitations of the information available to them, rather than simply improving their ability to generate an answer.

In [BRIDGE]({{ '/research/bridge/' | relative_url }}), I looked at this problem in the context of medical language models: what happens when a model has the relevant knowledge but lacks sufficient patient-specific evidence to apply it?

PROVE-RAG explores a related question from a different perspective. If we give a language model access to external information through retrieval, have we necessarily solved the problem of inadequate evidence?

Not quite. A retrieved document can be highly relevant to a question and still be incomplete, inconsistent with another source, or no longer valid. In an agentic system, these distinctions matter because the model has to decide not only what to say, but also what to do next.

## 01. Finding relevant information is not always enough

Imagine asking an AI assistant about the current eligibility requirements for a university scholarship. It retrieves two documents. One says the minimum GPA is 3.5, while another says it is 3.7.

Both documents are relevant. But which one should the agent use?

Perhaps they refer to different scholarship categories. Perhaps the newer document is a revision of the earlier one. Or perhaps there really is an unresolved contradiction between the two sources. Retrieving more documents might help, but it would depend on what is actually missing from the evidence.

This is the part of retrieval-augmented generation (RAG) that interests me. RAG gives models access to external knowledge, but accessing information and knowing whether that information justifies an answer are different problems.

Rather than treating retrieved evidence as simply good or bad, we wanted to represent the particular condition of that evidence and use it to inform the agent's next action.

We considered four evidence states:

| Evidence state | What it means | Proposed action |
| :--- | :--- | :--- |
| Sufficient | The available evidence supports the requested answer, with no known unresolved conflict or currency issue. | Answer |
| Insufficient | Information needed to support the answer is missing. | Retrieve more |
| Contradicted | Claims are incompatible within the same subject, scope and time. | Flag the conflict |
| Superseded | A trustworthy update relationship establishes that earlier evidence has been replaced or invalidated. | Verify currency |

*Table 1. The four evidence states and their corresponding actions. This is a practical single-label interface; in natural retrieval, several evidence problems can coexist.*

The distinction between contradiction and supersession is particularly important. Two documents that disagree are not necessarily contradictory if they describe different points in time. Equally, the newer document is not automatically the correct one.

That led us to a concept from databases: *data provenance*, which concerns where information comes from and how it has been derived or changed over time.

<!-- Optional approved figure: manuscript Fig. 1, page 1.
![Overview of the four evidence states and their associated actions]({{ '/assets/images/research/prove-rag/fig1.png' | relative_url }})
-->

## 02. Turning the question into a research problem

One aspect of this project that I find particularly interesting is that some evidence problems cannot be resolved by reading the retrieved text alone.

Consider a document containing a policy statement. In one situation, the policy is still in force. In another, the very same document has been officially withdrawn. If we show a classifier the same question and document text in both situations, without revealing the withdrawal history, its inputs are identical even though the correct evidence states differ.

No deterministic text-only classifier can correctly distinguish both cases from those identical inputs.

We formalised this as a conditional non-identifiability result for supersession. It is a simple argument, but it clarifies why additional provenance information may be necessary in the first place. It also puts a limit on what we should expect from any text-only model, regardless of its size.

To make the problem experimentally tractable, we developed a unified evidence schema that separates the question, retrieved passages and available source metadata from the information used to train and evaluate the detector. For instance, reference answers, annotated evidence states and target actions are not available to the detector at inference time.

We also developed a graph-ready representation that connects evidence units to their observed sources. It can accommodate verified support, refutation and update relationships when they are available. The implemented classifier, however, is not a graph neural network, and does not assume access to authenticated update histories.

This distinction matters to me because there is a difference between designing a representation capable of storing useful information and actually having that information available in an experiment.

<!-- Optional approved figure: manuscript Fig. 2, page 2.
![PROVE-RAG architecture and the evidence assessment layer]({{ '/assets/images/research/prove-rag/fig2.png' | relative_url }})
-->

## 03. Building a benchmark — and questioning its labels

To investigate evidence-state classification, we constructed a four-state benchmark using several existing datasets: HotpotQA and MuSiQue for multi-hop reasoning, ConfRAG for conflicting references, and WikiFactDiff for factual changes between knowledge-base snapshots.

For the multi-hop questions, we constructed paired evidence views by removing or modifying answer-supporting content while preserving the question and number of evidence units. The intention was to create sufficient and insufficient versions of the same question without allowing the passage count alone to distinguish the two.

We obtained 11,977 training examples, 963 validation examples and a reserved set of 1,023 test examples. Related question variants and source families were grouped to reduce leakage across partitions. The mixed-source classification scores discussed below are validation and sensitivity estimates, not independent confirmatory test results.

There was an important complication, though. Removing an answer-bearing sentence does not necessarily make a question unanswerable. Another passage may still provide the necessary information.

In a separate, author-reviewed AI-assisted screen of 100 HotpotQA pairs, only 44 showed the intended sufficient-versus-insufficient contrast; 42 appeared sufficient in both views, and the remaining cases were uncertain or otherwise ambiguous.

That is a fairly substantial limitation. We therefore describe the labels as *silver* rather than independently verified ground truth.

We also audited normalized questions and passages across training and validation, identifying shared content and near-duplicate candidates associated with ConfRAG. Excluding 24 affected validation families left a 939-case sensitivity cohort. The seed-11 scores of the two main classifiers were unchanged to four decimal places under this exclusion. This is reassuring about the particular overlap we identified, although it does not establish complete document-level independence.

For me, this is one of the most important parts of developing a research benchmark. A dataset is not just a collection of examples on which to report a score. Its construction defines what a model can learn, what shortcuts it might exploit and, ultimately, what conclusions we can draw from the experiments.

## 04. Does adding structural evidence actually help?

Our first empirical question was whether providing the detector with additional evidence-set information would help it distinguish the four states.

We trained a text-only RoBERTa classifier and compared it with a version that also received eight structural and lexical features. These included information about source diversity, evidence lengths, duplication, document and entity overlap, evidence count and text resolution. Some of these fields were only proxies for source information, rather than verified provenance.

To isolate the contribution of the features, we used the same encoder, training data and five random seeds for both models.

| Model | Mean validation macro-F1 |
| :--- | ---: |
| RoBERTa — text only | 0.7311 |
| RoBERTa — text + eight features | 0.7330 |
| Difference | +0.0019 |

*Table 2. Matched five-seed comparison on the 963-example silver validation set. Macro-F1 weights each evidence state equally.*

The feature-augmented model performed better in four of the five runs, but the average improvement was very small. Both the paired family-bootstrap interval for seed 11 and the approximate across-seed interval included zero. We therefore cannot conclude that the structural features provide a reliable overall improvement.

<!-- Optional approved figure: manuscript Fig. 3, page 8.
![Matched five-seed comparison of text-only and feature-fusion models]({{ '/assets/images/research/prove-rag/fig3.png' | relative_url }})
-->

There were some interesting class-specific effects. The mean F1 for insufficient evidence increased from 0.6990 to 0.7153, but superseded-state F1 did not consistently improve. Nor did calibration improve overall.

We also compared our models with a supervised context-quality baseline inspired by RAGAS, simpler lexical classifiers and adapted retrieval-quality critics. A supervised context-quality model achieved 0.7077 macro-F1 on the overlap-filtered development cohort, compared with 0.7280 for text-only RoBERTa and 0.7331 for feature fusion. The adapted critics were not complete implementations of their original RAG pipelines, so these comparisons should not be read as an overall ranking of those systems.

What I take away from this experiment is that adding more features does not necessarily mean adding the information needed to solve the problem. A model can observe how many passages are present, how much their text overlaps and where they appear to come from, without actually knowing whether a claim is valid.

## 05. When a perfect score does not mean the model understands the problem

One of the more revealing findings came from looking beyond aggregate classification performance.

Both main classifiers correctly identified all 155 contradiction-labelled examples in the ConfRAG validation cohort. At first glance, this looks like an excellent result. But ConfRAG supplied only contradiction-labelled examples to that cohort, so the source itself was associated with the target state.

We investigated this further using classifiers trained on source identity or structural features alone. A source-only logistic regression reached 0.5833 macro-F1 across the four states. The eight-feature logistic regression reached 0.6682. These results suggest that dataset construction provides substantial predictive cues.

The same issue appeared with temporal evidence. Both text-only and feature-fusion classifiers assigned all 366 WikiFactDiff validation cases to the superseded class, including the 183 sufficient views.

To find out whether the apparent contradiction recognition transferred beyond the construction setting, we tested frozen text-only and metadata-aware detectors on 191 examples from WikiContradict, an external dataset of real-world knowledge conflicts.

Neither detected a single contradiction, even after aligning the input formatting and retaining both passages within the token budget.

| Evaluation | Result |
| :--- | :--- |
| ConfRAG validation contradictions (text-only / feature fusion) | 155/155 each |
| External WikiContradict conflicts (text-only / metadata-aware) | 0/191 each |
| External WikiContradict conflicts (separate pretrained NLI verifier) | 115/191 |

*Table 3. Within-benchmark label recognition versus external conflict recall. The external set contains only conflict-labelled examples; these numbers do not establish precision or specificity.*

A closer examination of 20 external cases showed that some disagreements depended on scope or time, while other excerpts did not clearly establish a contradiction. However, both detectors also missed all five clearly incompatible pairs identified in that small screen.

We separately evaluated a pretrained DeBERTa natural language inference (NLI) verifier. It flagged 60.2% of the external conflicts without dataset-specific tuning, but also flagged 35 of 100 sufficient-labelled controls drawn from another distribution. It was not integrated into the evaluated PROVE-RAG controller.

I find this contrast particularly useful. Rather than taking a high benchmark score as evidence of generalisable reasoning, the external evaluation tells us where the detector breaks and suggests a more specific research direction: dedicated semantic verification, with appropriate calibration and source-scope checks.

## 06. What does the model do with temporal information?

We also wanted to know whether making temporal metadata visible actually changes evidence-state predictions.

We constructed controlled temporal scenarios in which contradictory and superseded views contain the same fact texts in the same order, with only a date marker changed. This allowed us to examine the model's response to temporal cues without simultaneously changing the underlying claims.

| Controlled validation input | Macro-F1 |
| :--- | ---: |
| Text only | 0.3333 |
| Dates masked | 0.3405 |
| Dates visible | 1.0000 |
| Deterministic date rule | 1.0000 |

*Table 4. Temporal sensitivity on controlled WikiFactDiff scenarios. The labels in this construction can be recovered by a date rule.*

The model can use the available dates in this controlled setting. But I would not interpret perfect performance here as evidence that it understands the validity of real-world documents. A simple rule can solve the constructed task just as well.

In a separate diagnostic on 200 reserved WikiFactDiff transitions, swapping the timestamps changed only 56 predictions from the metadata-aware model. Making information available to a model and establishing that it reliably uses that information are again different things.

This connects back to a theme I explored in BRIDGE. Whether an informative signal is available, whether it is used in a decision, and whether that decision is useful should be investigated separately.

## 07. From assessing evidence to deciding what to do

The part of PROVE-RAG that I find most promising is the connection between evidence assessment and agentic action.

If an agent only knows that evidence is inadequate, it might respond to every problematic case by retrieving more documents. That seems reasonable when information is missing, but it may be unnecessary when the evidence already contains an unresolved conflict or when the real question is which version of a source remains valid.

To investigate this, we evaluated four action-selection policies on 724 constructed temporal scenarios, with 181 examples per evidence state. The policies shared a TF–IDF retriever and the same candidate ranking. The four-state policy used a separately trained controlled-scenario detector, rather than the mixed-source classifier discussed earlier.

| Policy | Agreement with target action | Documents retrieved per case | False-sufficient rate |
| :--- | ---: | ---: | ---: |
| Naive proceed | 25% | 0.00 | 100% |
| Binary gate | 50% | 3.72 | 0% |
| Four-state routing | 100% | 2.15 | 0% |
| Oracle-state routing | 100% | 2.15 | 0% |

*Table 5. Controlled action-selection study. The false-sufficient rate is measured among non-sufficient scenarios; retrieved documents are additional documents used by the policy.*

The four-state policy retrieved **42.1% fewer documents per case** than binary gating. Instead of treating every non-sufficient case as a generic retrieval problem, it could select a conflict-reporting action or a date-constrained version lookup when appropriate.

<!-- Optional approved figure: manuscript Fig. 4, page 11.
![Action agreement and retrieval usage across four agentic policies]({{ '/assets/images/research/prove-rag/fig4.png' | relative_url }})
-->

There is an important boundary to this result. The scenarios were deliberately constructed, the reference fact was already present in three of the four states, and their labels could be recovered by a deterministic rule. We evaluated a one-pass routing experiment, not an autonomous multi-round agent. We measured agreement with the specified actions and document usage, not generated-answer accuracy, latency or authenticated source verification.

What the experiment does show is the value of giving an agent a more informative interface between the assessment of its evidence and the actions it can take. Whether that advantage survives imperfect detection and real-world retrieval is the next question to investigate.

## 08. What I would still like to understand

There are several directions I would like to explore further through this work.

First, I would like to develop evaluation datasets in which evidence states are independently established, rather than closely associated with the conventions of particular source datasets. I would also like to test whether models recognise the same evidence problem when its surface presentation changes.

Second, there is a gap between representing timestamps and actually verifying provenance. Document versions, explicit revision relationships and source authority could provide stronger grounds for assessing whether information remains valid. The challenge is how to use them when metadata is incomplete, unreliable or unavailable.

Third, I would like to understand how imperfect evidence assessment affects downstream agentic decisions. The current routing experiment establishes a benefit in a controlled environment, but a practical agent needs to handle overlapping evidence problems, uncertain predictions, retrieval costs and the possibility that no reliable answer can be established. Calibrated abstention and bounded retries are part of our proposed design, but have not yet been evaluated in a deployed multi-round controller.

A particularly interesting question for me is whether we can combine semantic verification, authenticated source relationships and calibrated evidence-state monitoring in a modular system, rather than expecting a single classifier to solve all three problems.

## 09. What this project means to my broader research

Working on PROVE-RAG has made me think more carefully about the relationship between the information available to an AI system and the decisions it makes from that information.

In BRIDGE, we distinguished detecting a risk from being able to intervene effectively. Here, the distinction is between retrieving information, assessing what that information actually supports, and selecting a useful action in response.

Both projects connect to a broader question that I keep coming back to in my research: how can we identify the conditions under which a model's behaviour is likely to become unreliable, and use that understanding to guide its behaviour without introducing new problems?

For me, a particularly interesting aspect of PROVE-RAG is that its limitations are informative. The small feature-fusion gains and the external conflict failures help narrow down what needs to be investigated next. The controlled policy experiment, in turn, gives us a way to study why a better representation of evidence limitations might matter for an agent's behaviour.

Ultimately, I would like to build AI systems that are better at recognising when they are in a position to answer a question, when they need to investigate further, and when the evidence available to them simply does not justify a conclusion.

---

*Related research:* [BRIDGE — detecting evidence insufficiency in medical language models]({{ '/research/bridge/' | relative_url }}).
