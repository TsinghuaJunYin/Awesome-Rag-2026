[Papers](../README.md)

# Reuse, privacy and representations: define what must be preserved

A3 reuses model KV states, SAFE-KV repairs cross-document causal history, SSC reuses authorized and versioned evidence, and SparsePay-RAG budgets private-information release. Visual-position research tests whether evidence remains retrievable after changing its input representation. Each protects or measures a different object.

| Method | Changed or reused object | Preservation target | Experimental configuration and result | Cost and guarantee conditions |
| --- | --- | --- | --- | --- |
| [A3](https://aclanthology.org/2026.emnlp-main.113/) | Independent document KV; query attention selects 15% of tokens for recomputation | LongBench and other task scores, with separate TTFT/TPOT | Llama average 43.18 versus full prefill 44.93; roughly two-fold TTFT acceleration on RTX 3090 | Similar mean quality does not imply per-question answer identity; memory reduction comes from additional eviction |
| [SAFE-KV](https://aclanthology.org/2026.findings-aacl.155/) | Continuous causal suffix of composed non-prefix KV | Normalized answer agreement with the same full prefill | Original K2 actual forwarding preserves 100%/98.4% with 94.8%/92.9% recomputation | None of five latency loads meets both agreement and speed criteria; the stated policy uses full prefill on all |
| [SSC](https://aclanthology.org/2026.emnlp-industry.75/) | Chunks carrying ACL, document ID and version hash | No unauthorized/stale evidence at serving time, with QA quality preserved | Private InternalQA reports latency -22%, retrieval -34%, invalid reuse 0% | Depends on correct metadata and consistent checks; public datasets exhibit almost no reuse |
| [SparsePay-RAG](https://aclanthology.org/2026.emnlp-main.1990/) | Private-cluster accesses and clipped logit-increment releases | DP under specified adjacency/composition assumptions, plus task utility | Epsilon-1 Llama NQ matching 0.83; one MIA AUC 0.503 | At most five accesses per cluster, then public fallback; sustained-traffic utility requires separate evaluation |
| [Visual Position Bias](https://aclanthology.org/2026.aacl-long.259/) | Text rendered as images, with evidence placed spatially | R@1, nDCG and PSI at retrieval | Eight visual models retain position bias; ColPali degrades substantially with increased image height | Pixel budget, font and height interact; final-answer preservation is not evaluated |

## Distinguish behavioral, authorization and distributional guarantees

SAFE-KV preserves the original model's output behavior. Agreement still scores an answer when full prefill itself was wrong. SSC checks whether the current user may access the current evidence version; an authorized document may contain false information. SparsePay-RAG bounds the effect of neighboring private corpora on the release distribution under its stated assumptions. Factual correctness and prompt-injection resistance remain separate properties. A single combined safety-success number would hide these different failure modes.

A3 optimizes local recomputation using task scores, while SAFE-KV selects a suffix to preserve per-example behavior. SAFE-KV does not run full CacheBlend or Cache-Craft systems. Its token-local baseline is a local operational control, so suffix-fidelity results do not establish a measured system-level win over A3.

## Causal cache history and document freshness

In SAFE-KV, stale means a KV state was computed without preceding causal context. It does not refer to the publication age of a document. A single document can have internally correct states while later documents lack its influence. Recomputing selected document slices alone can leave downstream states affected. A suffix starting at the first document equals full prefill; later starting points require empirical agreement checks.

SSC freshness instead means that the source version is unchanged. Hard gates precede utility ranking so relevance cannot override permissions. The published pseudocode always forms R union M; retrieval skipping and cost attribution are not fully expanded. The reported InternalQA reduction remains tied to that workload.

## Actual forwarding, offline diagnosis and complete serving time

SAFE-KV's donor-copy table takes slices directly from full-prefill states and diagnoses behavior offline. Actual forwarding recomputes from the retained composed prefix. The original external inputs also put gold supports first with high scores. Removing these clues substantially reduces high-fidelity behavior.

The Noise64 configuration has a 1.149-fold median speedup while preserving 44% of answers and worsening p95 latency. Other loads recompute enough tokens to become slower. These results provide no operating point that simultaneously meets the stated fidelity and acceleration criteria. Resident-cache, batch-one first-logit timing excludes cache construction, transfer, scheduling and concurrency. A3's controlled loading constant, SSC service latency and SparsePay retrieval/generation timings use different boundaries.

## Privacy-budget and input-representation assumptions

SparsePay-RAG assumes add/remove adjacency, public fixed partitions, independent increments per private record, at most one swap in fixed-K top-k, clipping and reliable access counts. The per-step cost is 2C²/(K²τ²), composed over each cluster's access cap and private-token steps. Gating reads the public model and already released history, with no additional raw-private-data access. The privacy conclusion depends on these conditions; a near-random attack AUC tests one attacker rather than all possible disclosures.

Visual-position research offers another preservation test. Rendering text as images leaves position bias and can reduce usability of very long inputs. PSI's denominator depends on accuracy at the best position. Within-model changes under matched fonts and pixel budgets are easier to interpret. Matched models show no general visual advantage on BEIR. The experiments measure retrieval and leave downstream answer quality and complete service cost for separate evaluation.
