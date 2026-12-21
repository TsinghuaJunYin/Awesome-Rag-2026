[Papers](../README.md) · [Method comparison](protocol-comparison.md) · [Datasets and metrics](benchmarks.md) · [Development](development.md) · [Resources](resources.md)

# Datasets, metrics and experimental protocols

The following six groups organize experimental protocols. A group can contain several datasets; each scale has an explicit unit.

## Multi-hop QA and stopping

| Field | Protocol |
| --- | --- |
| Task and input/output | Input a question and searchable text corpus; output evidence, a retrieval trajectory and an answer. |
| Scale and units | HotpotQA, 2Wiki, MuSiQue and BrowseCompPlus are separate datasets. Search counts use calls per question. FrugalRAG's stability experiment comprises three independent Stage 2 runs; runs and QA examples are separate units. |
| Sources and annotation | HotpotQA supplies supporting-fact annotation. FrugalRAG's stopping reward uses gold evidence; all reported Q-RAG experiments use supporting-fact rewards. |
| Training/validation/test | Q-RAG trains on HotpotQA and transfers to MuSiQue. DeepRAG and Interact-RAG use the domain splits described in their individual notes. |
| Generalization and leakage controls | Fix question splits, corpus snapshots and feedback permissions. Record training-only gold supervision separately from deployment input. Reader and corpus coverage also influence cross-dataset transfer. |
| Metrics | Answer EM/F1, fact EM/F1, answer-hit recall, document-title recall, MBE and search count retain separate definitions. |
| Baselines and budget | Fix the reader, top-k and maximum search budget; report tokens, FLOPs, training/index cost and complete latency. FrugalRAG Table 10 timings belong to its stated configuration. |
| Version and date | ICLR 2026 proceedings bodies for Q-RAG, FrugalRAG, DeepRAG and Interact-RAG; submission and publication dates remain separate, with unknown publication months left unspecified. |
| Official entry | [Official resource](https://hotpotqa.github.io/) |
| License and access | HotpotQA's official page specifies CC BY-SA 4.0. Other datasets retain their own release terms. These are resource links. |

## Synthetic long contexts and temporal facts

| Field | Protocol |
| --- | --- |
| Task and input/output | Input a long distractor context and query; output needle values or answers requiring several facts. |
| Scale and units | Q-RAG trains RULER retrieval at 4K tokens and evaluates Table 1 through 1M tokens. BabiLong additionally covers 1–10M tokens. Context length and independent question count are different units. |
| Sources and annotation | RULER synthesizes targets such as needles and key–value relationships. BabiLong tests fact reasoning within long distracting contexts. |
| Training/validation/test | Training on RULER NIAH subtasks differs from training on HotpotQA and transferring to RULER multi-hop QA. |
| Generalization and leakage controls | Evaluate length, task and domain transfer separately while retaining template, corpus and position-sampling conditions. |
| Metrics | Report individual NIAH accuracies, single/multi-hop QA and fact/answer quality separately. |
| Baselines and budget | Separate quoted and reproduced baselines and oracle-hop access; account for the reader, embedding, retrieval steps and long-corpus construction. |
| Version and date | Q-RAG ICLR 2026 Table 1 and section 4. Resource links updated 2026-12-09; no latest benchmark version is inferred. |
| Official entry | [Official resource](https://github.com/NVIDIA/RULER) |
| License and access | RULER, BabiLong and underlying corpora retain their respective terms; this protocol grants no redistribution right to corpus material. |

## Adaptive granularity and compression

| Field | Protocol |
| --- | --- |
| Task and input/output | Input a query, documents and metadata; output chunk-level ranges, selected evidence and an answer. |
| Scale and units | SmartChunk Table 1 lists five datasets: NarrativeQA, QASPER, QuALITY, NQ and NewsQA. Figure 3's approximately 2,000 denotes amortization queries. |
| Sources and annotation | Successful answers yield chunk-range pseudo-labels; hard examples use hints and multi-model traces. The compressor targets summary embeddings. |
| Training/validation/test | The concrete listing has four in-domain datasets and out-of-domain NewsQA; the abstract separately states five plus one. |
| Generalization and leakage controls | Question, document and teacher-trace separation all matter. Successful pseudo-labels supervise usable ranges without proving optimality. |
| Metrics | GPT-4o judged answer quality, answer-span Recall@5, appendix ROUGE/F1 and cost/latency. |
| Baselines and budget | Fix the reader and ablate planner/compressor separately; include teachers, planner training and hierarchy construction when recomputing amortization. |
| Version and date | SmartChunk ICLR 2026 sections 4–5, Tables 1–3 and Figure 3; the unknown first-submission date stays empty. |
| Official entry | [Official resource](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) |
| License and access | The paper is publicly readable. Each QA dataset has separate access and license conditions; the catalogue asserts no verified author implementation. |

## Caching and serving prefill

| Field | Protocol |
| --- | --- |
| Task and input/output | Input a query, one top-k retrieval result and existing KV states; output incremental context processing and an answer. |
| Scale and units | AdaCache evaluates six datasets and three models. Default top-6 is a retrieval cap and 512 tokens is chunk length; neither is a question count. |
| Sources and annotation | QA/knowledge tasks supply answer labels. Prefixes form cache keys; validation data optimize confidence thresholds. |
| Training/validation/test | Separate threshold tuning from final testing. Cache warmth and request duplication characterize serving workloads. |
| Generalization and leakage controls | Fix request order, document versions and cache state; keep test answers outside threshold calibration. |
| Metrics | EM, TTFT, complete answer latency, cache-hit rate and recomputation ratio are distinct outputs. |
| Baselines and budget | RTX 6000 Ada 48GB, e5-base-v2 and each stated model; comparators include Full Recomputation, Prefix Caching and CacheBlend. |
| Version and date | AdaCache ICLR 2026 sections 3–4, Algorithm 1 and Figures 5–8; unknown submission dates stay unspecified. |
| Official entry | [Official resource](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) |
| License and access | The paper is publicly readable; no verified author code entry is asserted. Model and data releases retain separate terms. |

## Hybrid visual-document retrieval

| Field | Protocol |
| --- | --- |
| Task and input/output | Input a text query and pages containing figures/tables; output a page ranking. |
| Scale and units | ViDoRe 1/2/3 identify versions or task collections. The union of two top-K lists has at most 2K pages; overlapping pages count once. |
| Sources and annotation | ViDoRe supplies query–document relevance labels. Textual and visual retrievers maintain separate indices. |
| Training/validation/test | Record tuning on ViDoRe 1/2 separately from transfer of the ViDoRe 2 configuration to ViDoRe 3. |
| Generalization and leakage controls | Compare fusion methods within the same candidate pool, measure pool recall separately and fix versions/document splits. |
| Metrics | NDCG@5, Recall@5, online retrieval latency and index storage. Downstream answer correctness requires an additional evaluation. |
| Baselines and budget | Compare GQR with RRF, score fusion and tuned weighting; retain A100 hardware, both indices, Adam steps and learning rate. |
| Version and date | GQR ICLR 2026 sections 2–4, Tables 1–3 and Appendix F. ViDoRe resource entry updated 2026-12-09. |
| Official entry | [Official resource](https://github.com/illuin-tech/vidore-benchmark) |
| License and access | Check tool and document-subset licenses separately; public repository access does not establish redistribution rights for all documents. |

## Sentence attribution and internal interventions

| Field | Protocol |
| --- | --- |
| Task and input/output | Input context and a fixed generated response; output sentence influence rankings, with additional attention/MLP interventions. |
| Scale and units | ARC-JSD v5 samples 440 TyDi English, 1,000 HotpotQA and 1,000 MuSiQue development examples. A separate 200-example gating description has a different denominator. |
| Sources and annotation | Sentence-level gold evidence supports top-1 overlap. Activation interventions and random controls define component comparisons. |
| Training/validation/test | Inference evaluation uses four instruction-tuned models from 1.5B to 9B. Read the Qwen2-7B sample-selection description separately from Table 4's conditions. |
| Generalization and leakage controls | Retain gold-context conditions and sample selection. Joint multi-hop evidence and top-1 sentence attribution require separate evaluation. |
| Metrics | Attribution accuracy, theoretical FLOPs, intervention JSD, conditional hallucination rate and factual F1. |
| Baselines and budget | Compare ContextCite, gradient attribution and random-component gating; include sentence-deletion forward passes and internal model access. |
| Version and date | Scientific analysis reads arXiv 2505.16415v5; formal identity is separately ICLR 2026. The v5 calendar date is unspecified. |
| Official entry | [Official resource](https://arxiv.org/html/2505.16415v5) |
| License and access | Open native full text and author code are separate resources; code licensing follows the pinned commit record. |

