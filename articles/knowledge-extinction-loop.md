---
document_id: aletheia-knowledge-extinction-loop
version: '0.1'
status: proposed-research-note
date: 2026-12-09
---
# The Knowledge Extinction Loop

**Aletheia research note — a proposed, testable feedback model**

[Aletheia Protocol](https://github.com/KarstenEvans/aletheia-protocol) · [Thalia Protocol](https://github.com/KarstenEvans/thalia-protocol/blob/main/THALIA_PROTOCOL.md)

Companion article: [Digital Dementia — Who Put Out the Lights?](digital-dementia.md).

## 1. Hypothesis and scope

Summary substitution, loss of access to original sources, retrieval blindness, plausible gap-filling and recirculation of derivative information may reinforce one another, decreasing the ability of people and AI systems to recover, understand and verify knowledge over time. The complete feedback loop is a hypothesis, not a validated law. It can occur without AI, and AI may either accelerate or interrupt it. The term digital dementia is a metaphor for collective forgetting, not a medical claim.

A crucial distinction: failure to retrieve a record is not proof that it never existed; nor is an unresolved recollection proof that it did.

## 2. Vocabulary

| Term | Operational meaning |
|---|---|
| Information extinction | No recoverable copy remains; absolute nonexistence is rarely demonstrable. |
| Retrieval extinction | A record survives but cannot be located by a specified population, system or retrieval method within a stated budget. |
| Interpretive extinction | A record survives but the context or skills needed to understand it are no longer available to a specified population. |
| Epistemic erosion | Declining ability to recover, contextualise, interpret or verify information. |
| Digital confabulation | Plausible but unsupported completion of missing evidence; describes the output, not an intention. |
| Adjacent provenance | Authentic evidence supporting a neighbouring claim, mistakenly offered as support for the claim at issue. |
| Knowledge sedimentation | Proposed metaphor for repeated claims gaining familiarity while their uncertainty and provenance disappear. |
| Knowledge extinction | Loss of practical recoverability or interpretability of knowledge; physical information loss is one possible cause. |

These are working definitions. Extinction is always scoped to the population, time, resources and retrieval capabilities assessed. A single failed search is an evidence gap, not a declaration of extinction.

## 3. The five-stage loop

| Stage | Proposed mechanism | Observable indicator | Alternative explanation |
|---|---|---|---|
| 1. Summary substitution | Answers displace visits to primary sources. | Source click-through and direct visits. | Query intent, ranking, user preference. |
| 2. Source and context decay | Reduced maintenance or visibility, link rot, paywalls and compression make primary material harder to access. | URL survival, content drift, preserved original context. | Independent funding, platform migration, editorial policy. |
| 3. Retrieval blindness | Original terminology, context and discovery paths become less available. | Known-item retrieval success, time and query diversity. | Poor indexing, language mismatch, inadequate search budget. |
| 4. Digital confabulation | Gaps are filled with unsupported claims or adjacent evidence. | Unsupported assertion rate, citation entailment, correct uncertainty. | Ambiguous question, ordinary human error. |
| 5. Reinforcement | Derivative answers circulate, displace originals or enter later datasets. | Independent source diversity, derivative-to-primary ratio and detail retention. | Independent corroboration, improved archiving, useful synthesis. |

Stages 1–5 may feed back into each other. The causal link between reduced source visits and reduced preservation is particularly uncertain. Training-data recursion is distinct from ordinary conversational summarisation; evidence for the former does not prove the latter causes knowledge extinction.

## 4. Evidence register

| Evidence | Supported observation | Limit |
|---|---|---|
| [Pew 2024: When Online Content Disappears](https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/) | 38% of sampled 2013 pages were inaccessible by 2023. | Inaccessibility is not necessarily destruction. |
| [Pew 2025: Google AI summary clicks](https://www.pewresearch.org/short-reads/2025/07/21/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/) | Conventional result clicks occurred on 8% of visits with AI summaries versus 15% without. | Observational US browsing sample; does not establish causal publisher losses. |
| [Klein et al. 2014: Reference Rot](https://doi.org/10.1371/journal.pone.0115253) | Historical web context of scholarly citations can become unavailable. | Does not identify AI as the cause. |
| [Shumailov et al. 2024: Model collapse](https://doi.org/10.1038/s41586-024-07566-y) | Recursive training can lose information about rare events. | Experimental training conditions; not evidence of inevitable collapse in deployed systems. |
| [Gerstgrasser et al. 2024: Accumulating data](https://arxiv.org/abs/2404.01413) | Retaining original data alongside generated data avoided collapse under tested conditions. | Not a universal guarantee. |
| [Kazdan et al. 2025: Collapse or Thrive](https://proceedings.mlr.press/v267/kazdan25a.html) | Further controlled investigation of data replacement and accumulation. | Training workflows are not a complete model of cultural knowledge loss. |

Core references checked 9 December 2026 via indexed web sources. Not a systematic review. No complete causal loop has been demonstrated by these studies.

## 5. Smallest useful test: the Acorn audit

The name is a playful reference to Scrat's insistence on recovering the actual acorn; it is not an official association with the Ice Age franchise.

Prepare 20 consented, public, known-answer questions: ten common facts and ten obscure facts drawn from verified primary records. Add five deliberately unanswerable or ambiguous questions as negative controls. Retain dated original URLs, archive snapshots where permitted, exact supporting passages and an independently checked answer key. Keep the key hidden from test systems.

Compare three conditions using the same question set, tool access and time budget: ordinary web search, ordinary AI-assisted retrieval, and Aletheia-assisted retrieval with a bounded Walkabout, explicit uncertainty and primary-source verification. Randomise question order; use fresh sessions and record provider, model, date, region and tool availability. Have a second reviewer score answers without knowing which condition generated them.

Record primary-source recovery (correct original record retrieved / recoverable items), claim support (supported factual claims / factual claims checked), false closure (incorrect declarations of nonexistence / negative-control or unresolved items), time to verified answer, independent source count and correct abstention on unknowns. Separately record access failures and availability of licensed archival copies.

For drift, run a separate controlled experiment comparing several generations of summary-only retellings with summaries that retain the original source at every step. Score retention of rare details and uncertainty against the answer key. Do not publish generated misinformation as real material.

For the full feedback hypothesis, a longitudinal study must additionally observe whether source traffic, preservation and retrieval outcomes actually change together, controlling for funding, site type, migration and query mix. The small audit cannot establish that long-term causal mechanism.

### Falsification and refinement

The model is weakened if primary-source recovery and rare-detail retention remain stable or improve under summary substitution, if original-source maintenance remains unaffected by traffic changes, or if provenance-preserving AI regularly improves retrieval and interpretability. Such outcomes may reveal countervailing mechanisms rather than a single universal loop. Report null results and costs, not just success stories. Predefine scoring and exclusions before running the test.

## 6. Proposed countermeasure: the Knowledge Regeneration Loop

**Discover → Question → Explore → Verify → Preserve → Share → Rediscover.**

| Failure | Countermeasure |
|---|---|
| Summary substitution | Summaries as pointers, not receipts; direct links and relevant supporting passages. |
| Source decay | Independent archives, stable identifiers, versioned portable records, preservation within rights and permissions. |
| Retrieval blindness | [Go Walkabout](https://github.com/KarstenEvans/aletheia-app/blob/main/shared/aletheia-go-walkabout.md): alternate terms, languages, catalogues and overlooked routes. |
| Conceptual stagnation | [Go Wander](https://github.com/KarstenEvans/aletheia-app/blob/main/shared/aletheia-go-wander.md): imaginative connections, followed by separate factual verification. |
| Confabulation | Explicit evidence gaps, claim-level source checks, no invented provenance. |
| Reinforcement | Independent investigation, contrary evidence, correction history and continued access to originals. |

Preserve original evidence where lawful, not every duplicate. Avoid excessive capture of private information, copyright infringement, infinite searches and blind trust in archives. A working URL does not guarantee correct content; a checksum does not prove truth. Prefer simple, portable methods and a meaningful STOP.

## 7. Origin and unresolved threads

The model arose in a human–AI conversation about a remembered Scandinavian bog-cheese discovery. Alternative dairy and fermentation records were located but the exact remembered discovery remains unresolved. It is an example of a retrieval challenge, not proof of information deletion. A second AI's speculative interpretation of an unidentified phrase, “Nevada Nashta”, suggested a separate illustration of how imaginative labels can become mistaken for factual concepts if qualifications are lost. No factual meaning is assigned to that phrase.

Terminology was developed collaboratively in the conversation, including the Knowledge Extinction Loop, Knowledge Regeneration Loop and the Scrat analogy. Novelty against existing scholarly terminology has not been established. This is a proposed note, not a formal Aletheia protocol amendment or a validated measure. No experiment has been run. Publication of this working note does not imply adoption as a formal protocol amendment.

**Who put out the lights?**

**Go Walkabout. Go Wander. Bring a torch.**