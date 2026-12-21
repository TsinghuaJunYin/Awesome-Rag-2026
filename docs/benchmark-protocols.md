[Papers](../README.md) · [Control interfaces](control-map.md)

# Data and experimental protocols

These six protocol groups can each involve several datasets. Every scale field retains its counting unit.

## Multi-hop QA and stopping

| Field | Protocol |
| --- | --- |
| Task and input/output | A question and searchable text corpus produce evidence sets, search trajectories and final answers. |
| Scale and units | HotpotQA, 2Wiki, MuSiQue and BrowseCompPlus are separate datasets. Search calls are counted per question. FrugalRAG stability uses three independent Stage 2 training runs; runs remain distinct from questions. |
| Sources and labels | HotpotQA supplies supporting facts. FrugalRAG stopping rewards use gold evidence; Q-RAG's reported experiments use supporting-fact signals. |
| Train/validation/test | Q-RAG trains on HotpotQA and transfers to MuSiQue. DeepRAG/Interact-RAG domain splits are specified in their detailed entries. |
| Generalization/leakage | Fix question splits, corpus snapshots and feedback permissions. Separate training gold access from deployment inputs; cross-dataset results also depend on reader/corpus coverage. |
| Metrics | Answer EM/F1, fact EM/F1, answer hits, title recall, MBE and search count retain separate definitions. |
| Baselines/budget | Match reader, top-k and maximum searches; include tokens, FLOPs, training/indexing and full latency. FrugalRAG Table 10 timings belong to that configuration. |
| Versions/dates | Read formal ICLR 2026 Q-RAG, FrugalRAG, DeepRAG and Interact-RAG bodies. First-submission and formal-publication dates remain separate; unknown months stay unspecified. |
| Official entry | [HotpotQA](https://hotpotqa.github.io/) |
| License/access | The HotpotQA official page specifies CC BY-SA 4.0; other datasets retain their own terms. Links provide access routes. |

## Synthetic long context and temporal facts

| Field | Protocol |
| --- | --- |
| Task and input/output | Long distractor contexts and questions produce needle values or answers requiring multiple facts. |
| Scale and units | Q-RAG RULER training uses 4K tokens and Table 1 extends to 1M. BabiLong separately reports 1–10M tokens. Context length and independent query counts remain separate. |
| Sources and labels | RULER synthesizes needles/key–value targets by task rules. BabiLong tests fact composition in long distractor contexts. |
| Train/validation/test | RULER NIAH training and HotpotQA training followed by transfer to multi-hop RULER are two protocols. |
| Generalization/leakage | Evaluate length, task and domain extrapolation separately, retaining templates, corpora and position sampling. |
| Metrics | NIAH task accuracy, single-/multi-hop QA and fact/answer quality remain separate. |
| Baselines/budget | Distinguish reproduced/quoted baselines and oracle hop access; count reader, embedding, retrieval steps and long-corpus construction. |
| Versions/dates | Q-RAG ICLR 2026 Table 1/section 4; resource entry updated 2026-12-09 without inferring a latest benchmark release number. |
| Official entry | [RULER](https://github.com/NVIDIA/RULER) |
| License/access | RULER/BabiLong repositories and underlying corpora have separate terms; this protocol grants no redistribution rights. |

## Adaptive granularity and compression

| Field | Protocol |
| --- | --- |
| Task and input/output | Query, documents and metadata produce chunk-level ranges, retrieved sets and answers. |
| Scale and units | SmartChunk Table 1 lists five datasets: NarrativeQA, QASPER, QuALITY, NQ and NewsQA. Figure 3's roughly 2,000 is an amortization query count. |
| Sources and labels | Successful answers create chunk-range pseudo-labels; hard cases may use hints/multi-model traces. The compressor targets summary embeddings. |
| Train/validation/test | Tables specify four in-domain datasets plus NewsQA OOD; the abstract separately says five plus one. |
| Generalization/leakage | Check query/document/teacher-trace isolation together. Usable-range pseudo-labels leave global granularity optimality open. |
| Metrics | GPT-4o-judged answers, answer-span Recall@5, appendix ROUGE/F1 and costs/latency. |
| Baselines/budget | Fix reader and separately remove planner/compressor. Include teacher/planner training and hierarchy construction when computing amortization. |
| Versions/dates | SmartChunk ICLR 2026 sections 4–5, Tables 1–3 and Figure 3; unknown first-submission date stays blank. |
| Official entry | [SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) |
| License/access | Open paper access and each QA dataset's license are separate. No author implementation link is verified in the current catalogue. |

## Caching and serving prefill

| Field | Protocol |
| --- | --- |
| Task and input/output | A query, once-retrieved top-k chunks and existing KV state produce progressive context processing and an answer. |
| Scale and units | AdaCache tests six datasets/three models; top-six and 512-token chunks specify retrieval limit and block length. |
| Sources and labels | Standard QA/knowledge tasks supply answers. Prefixes define cache keys; validation optimizes confidence thresholds. |
| Train/validation/test | Threshold optimization is separate from final tests. Cache temperature and cross-request reuse describe serving workloads. |
| Generalization/leakage | Fix request order, document versions and cache states; exclude test answers from threshold calibration. |
| Metrics | EM, TTFT, complete generation latency, cache hits and recomputation ratios remain separate. |
| Baselines/budget | RTX 6000 Ada 48GB, e5-base-v2 and stated models; Full Recomputation, Prefix Caching and CacheBlend controls. |
| Versions/dates | AdaCache ICLR 2026 sections 3–4, Algorithm 1 and Figures 5–8; unknown first date remains unspecified. |
| Official entry | [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) |
| License/access | Paper access is verified; an author code entry is unverified. Models/datasets retain their own terms. |

## Hybrid visual-document retrieval

| Field | Protocol |
| --- | --- |
| Task and input/output | A textual question and page corpus containing charts/tables produce ranked pages. |
| Scale and units | ViDoRe 1/2/3 are versions/task collections. The union of two top-K lists contains at most 2K unique pages. |
| Sources and labels | ViDoRe query/document relevance labels; text/visual retrievers construct separate indexes. |
| Train/validation/test | ViDoRe 1/2 tuning is distinct from transferring ViDoRe 2 settings to ViDoRe 3. |
| Generalization/leakage | Compare fusion on a matched pool and measure its recall ceiling separately; fix versions/document splits. |
| Metrics | NDCG@5, Recall@5, online retrieval latency and index storage; downstream answer correctness needs separate evaluation. |
| Baselines/budget | GQR versus RRF, score fusion and reweighted variants; A100, two indexes, Adam steps and learning rates recorded. |
| Versions/dates | GQR ICLR 2026 sections 2–4, Tables 1–3 and Appendix F; resource entry updated 2026-12-09. |
| Official entry | [ViDoRe](https://github.com/illuin-tech/vidore-benchmark) |
| License/access | Benchmark tools and document subsets have separate licenses. Repository access leaves document redistribution rights separate. |

## Sentence attribution and internal intervention

| Field | Protocol |
| --- | --- |
| Task and input/output | Context and a fixed generated response produce sentence-influence rankings, with separate attention-head/MLP interventions. |
| Scale and units | ARC-JSD v5 attribution samples 440 TyDi English, 1,000 HotpotQA and 1,000 MuSiQue development examples. Gating separately discusses 200 examples. |
| Sources and labels | Gold sentence-support labels evaluate top-one overlap; component interventions use activation/random controls. |
| Train/validation/test | Four 1.5B–9B instruction models are evaluated at inference; the 200-example Qwen2-7B selection text and Table 4 conditions remain distinct. |
| Generalization/leakage | Retain gold-context and sample-selection conditions; multi-hop joint evidence and single-sentence top-one evaluate different objects. |
| Metrics | Attribution hits, theoretical FLOPs, component-ablation JSD, conditional hallucination rate and factual F1. |
| Baselines/budget | ContextCite, gradient attribution and random gating; include every sentence-deletion forward and internal model access. |
| Versions/dates | Scientific analysis uses arXiv2505.16415v5; formal identity is ICLR 2026. The read v5 day/month has not been reconfirmed. |
| Official entry | [ARC-JSD v5](https://arxiv.org/html/2505.16415v5) |
| License/access | Native open body and author code are separate entries; code licensing follows the fixed-commit resource record. |
