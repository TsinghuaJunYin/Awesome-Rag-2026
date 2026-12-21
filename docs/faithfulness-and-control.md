[Papers](../README.md)

# Retrieval efficiency and faithfulness control

These seven studies change indexing, ranking, clarification, decoding or post-answer detection. Each can influence RAG quality, but retrieval nDCG, answer accuracy, knowledge-reliance ratios and hallucination AUROC evaluate different objects.

## Locate the intervention

| Work | Operation and training | Direct evaluation | Budget components | Interpretation boundary |
| --- | --- | --- | --- | --- |
| [CFT-RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/823e0a705f4661a8901ec0dd95429eba-Abstract-Conference.html) | Popularity-ordered probabilistic membership filters and entity-tree address chains | Entity/relation tree retrieval latency and model-judged answers | Trees, fingerprints, entity recognition and generation | Stage-specific retrieval speedup needs full-response accounting |
| [LinearRAG](https://arxiv.org/html/2510.10114v1) | NER entity/sentence/passage links, semantic propagation and PPR without explicit relation extraction | Top-five answer Contain/GPT accuracy and evidence recall | NER, embeddings, sparse propagation, PPR and answering | Zero generative-LLM tokens at indexing/retrieval leaves final-answer cost separate |
| [GQR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/015d6a156390d23c19d17651d60b3db6-Abstract-Conference.html) | Optimize the main query representation over two candidate lists' union with model weights frozen | ViDoRe nDCG@5, Recall@5 and retrieval time | Two indexes/searches, query gradients and optimization steps | Candidate reranking is bounded by union recall and requires separate answer tests |
| [GPS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1f49b7fbd7c7afc52c1db0d4ed1a338d-Abstract-Conference.html) | Train a conditional-DAG builder and clarify missing conditions with simulated users | Final SR, clarification-need F1 and WCT | Synthesis, GRPO, graph building and user turns | WCT combines success and interaction length |
| [CK-PLUG](https://arxiv.org/html/2503.15888v1) | Reweight token decoding from entropy changes with/without context; no fine-tuning | Parametric/context hits and MR, plus six generation tasks | Two conditional distributions, conflict detection and reweighting | Context reliance and low entropy need independent factual validation |
| [LUMINA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f5846131aa6a72d1df3bd6d43a4a960b-Abstract-Conference.html) | Relevant/random-document prediction differences and cross-layer information-processing rates | RAGTruth/HalluRAG AUROC, AUPRC and PCC | Two forwards, hidden-state access and MMD approximation | Detection and correction are separate outcomes; testable implications do not uniquely identify knowledge provenance |
| [RAGLens](https://arxiv.org/html/2512.08892v1) | SAE feature pooling, label-mutual-information selection and supervised GAM; explanation prompts for revision | Detection AUC, balanced accuracy and F1; separate revised hallucination rates | Matched SAE, labels, feature selection, GAM fitting and revision | Risk features require causal intervention evidence before being interpreted as error sources |

## Keep three kinds of conclusions separate

**Give acceleration a stage boundary.** CFT-RAG Table 1 reports DART retrieval time falling from 16.03 to 1.81 seconds; its response-time proportion uses a different denominator. Full-response latency must include the remaining stages. LinearRAG Table 2 separates indexing from average retrieval, and its final GPT answers still consume tokens. GQR's roughly fourteenfold comparison uses a lightweight hybrid retriever and a heavier Nemo model; applying GQR itself adds overhead to the main retriever. These speed ratios have different denominators.

**Measure clarification and knowledge preference with their own outcomes.** GPS WCT combines a weighted mean of turns among successes with the failure rate multiplied by the ten-turn cap. Better SR can lower WCT even without the same reduction in successful interaction length. Llama3/ShARC GPS SR is below Clarify-DPO. CK-PLUG MR describes preference between parametric and contextual answer hits. Counterfactual false context makes stronger context reliance harmful to factuality. Hits on either candidate answer help identify output collapse, leaving complete language fluency separate. The six-task adaptive-reweighting table also contains local regressions.

**Require different evidence for signals, causes and useful revision.** LUMINA tests four implications of its utilization interpretation. Observing those implications supports consistency with that account while leaving alternative explanations possible; tests over more than 65k tokens need attention to token dependence. Sentence deletion/mixing controls do not cover malicious fact replacement, and a high aggregate external-utilization score can obscure a locally hallucinated summary claim. RAGLens uses labels for mutual-information selection and GAM fitting. Its 450 revised outputs are predominantly model-judged; human review covers 45 with 78.3% two-person agreement. Local feature-intervention cases and aggregate revision results retain their distinct evidential roles.

## Design comparisons that distinguish explanations

| Question | Controlled experiment | Required observations | Strong interpretation under test |
| --- | --- | --- | --- |
| Does reduced relation extraction improve robustness or primarily reduce cost? | Match corpus, embeddings, reader, top-k and indexing budgets for Tri-Graph/relation graphs; inject entity-alias, relation and negation errors separately | Supporting recall, context precision, answers and build/update costs, stratified by error | Relation-free indexing consistently improves every multi-hop relational task |
| Does query optimization use complementary information or extra computation? | Fix the two-list union; compare GQR, weighted fusion and equal-step main-model query optimization | Union recall ceiling, within-pool ranking, steps, gradients and complete latency | Query adjustments recover evidence absent from both candidate lists |
| Does clarification learn rules or adapt to the simulated user? | Freeze the graph builder; swap simulators and add omissions, contradictions and refusals, then evaluate a small real-user sample | SR, clarification F1, success-conditional turns and complete interaction/compute | Low WCT transfers unconditionally to real users |
| Can knowledge preference adapt to evidence quality? | Cross correct/outdated parametric knowledge with correct/false/insufficient context on shared questions, comparing CK-PLUG and original decoding | Objective factuality, context faithfulness, abstention, MR and dual-branch cost | A fixed knowledge preference wins in all four quadrants |
| Are hallucination features causes or error correlates? | Hold context/prefix fixed; intervene across feature directions and strengths with random-feature controls | Completeness, error/abstention/vagueness, semantic drift and original probabilities | Lower detected risk establishes lower factual error |
| Which detection-guided revisions help? | Compare no prompt, instance prompts, token prompts and length-matched random prompts, with independent human judgments | Preset-threshold precision/recall, revision faithfulness, information deletion and latency | Deleting specific facts establishes better answers whenever hallucination rate falls |

## Connect control to evidence and retrieval

[Retrieval value, stopping and parametric evidence](protocol-comparison.md) covers when to search, how much and how to inject evidence. [Video and graph evidence](multimodal-graphs.md) covers retrieved units and graph-construction stages. This page adds clarification, knowledge preference and output-faithfulness signals. Combined systems still need shared generators, indexes, evidence permissions and budgets; cross-paper comparison tables support experimental design, while combination gains require their own validation.

[Awesome home](../README.md) · [Structured index](../data/papers.json)
