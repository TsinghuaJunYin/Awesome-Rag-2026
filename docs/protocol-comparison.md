[Papers](../README.md) · [Method comparison](protocol-comparison.md) · [Datasets and metrics](benchmarks.md) · [Development](development.md) · [Resources](resources.md)

# Control interfaces and method comparison

Retrieval-augmented generation exposes control over action scoring, stopping, knowledge sources, corpus operations, granularity, cache reuse, query representations, attribution and parameterized memory. A comparison starts with the controlled object, then fixes the task, feedback permissions and total budget.

## Q-RAG

[Q-RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372dee09e0c3c17df69d990b4735adac-Abstract-Conference.html): Q-RAG trains state and candidate-chunk embedders to estimate retrieval action values through an inner product while keeping the answer generator separate.

Soft Q-learning, lambda-returns and a slowly updated target network train the embedder. Relative document positions distinguish temporal relations among narrative facts. All reported experiments use supporting-fact rewards; the proposed answer-only LLM reward is a separate, untested route.

BabiLong and RULER test long-context retrieval; HotpotQA training transfers to MuSiQue. Table 2 uses QwQ-32B as the final reader for Q-RAG and Beam Retriever and separates fact EM/F1 from answer EM/F1. Table 3 reports three-seed ablations.

Supporting-fact labels are a training requirement in the reported setting. Some baselines use oracle hop counts or numbers quoted from other papers. Synthetic long-context performance and a cheaper retriever training stage require separate validation for video evidence and complete system cost.

## FrugalRAG

[FrugalRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ede6f43d254731152970009c172d5561-Abstract-Conference.html): FrugalRAG first builds an exploratory query policy with supervised fine-tuning, then uses GRPO to learn a FINISH action conditioned on accumulated evidence.

The exploratory policy keeps FINISH in its training distribution. Ground-truth evidence identifies the earliest reference-policy hop reaching a recall threshold; the reward penalizes early and late stopping around that hop. A separate reader generates the final answer.

HotpotQA, 2WikiMultiHopQA, MuSiQue and zero-shot BrowseCompPlus; MBE, recall and average searches, with ColBERTv2 and E5 settings separated. Appendix B.2 Tables 10–12 report tokens, FLOPs and latency. The pinned evaluation code distinguishes answer-containing text from gold-title recall.

Search-count savings depend on the comparator. On HotpotQA Table 10, FrugalRAG uses 9,138 tokens and 0.2415 s for 70.40% recall; R1 Searcher uses 4,458 tokens and 0.1335 s for 69.10% recall. Evidence supervision, offline exploration and training compute belong in the cost account.

## MergePRAG

[MergePRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f7bf351cd45a377901780e90a4bc0897-Abstract-Conference.html): MergePRAG encodes retrieved passages into key–value memory experts inserted at a critical feed-forward layer and continually merges their representations across hops.

A hypernetwork generates passage-specific memory. Inner-merging combines passages within a hop; sequence-merging combines successive hops using the proposed orthogonal update. MergePRAG+ also retains explicit passage text. The memory interface requires access to the model internals.

LLaMA3.1-8B and Qwen2.5-7B on HotpotQA, 2WikiMultiHopQA and MuSiQue, with EM/F1. Tables 1–4 distinguish E5/BM25, passage budgets, fine-tuning and merging variants. Appendix E.2 Table 11 measures LLaMA3.1-8B on HotpotQA.

The plus variant combines parameterized memory and explicit text, so its gains should be compared with the pure memory variant. Table 11 reports 0.712 s for RAG, 6.389 s for RAG-CoT and 2.517 s for MergePRAG+; its 0.001 s passage-memory component is only one part of the pipeline.

## HiPRAG

[HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html): HiPRAG represents trajectories as parsable search and non-search steps and adds hierarchical process rewards to encourage useful retrieval decisions.

For a search step, the policy answers its subquery in isolation and an external judge compares that answer with the original step conclusion. A verifier checks non-search reasoning. A process bonus is gated by correct final answers and valid format. Main experiments use PPO; GRPO is tested separately.

NQ, TriviaQA, PopQA, HotpotQA, 2WikiMultiHopQA, MuSiQue and Bamboogle. Cover Exact Match measures answer containment. Over-search rate uses search steps as its denominator; under-search rate uses non-search steps. Table 2 removes process rewards under matched configurations.

Detector labels measure a specified proxy for search quality. A same-history rollout with one retrieval removed would estimate a different quantity. Correct but incomplete local steps are deliberately unpenalized. Judge/verifier cost and selection of the best average-CEM configuration must accompany the reported result.

## DeepRAG

[DeepRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bdff657cb9351656c025da8e1dc538a4-Abstract-Conference.html): DeepRAG separates whether to continue reasoning from whether each subquery should use parametric knowledge or external retrieval.

Binary-tree search synthesizes low-retrieval correct trajectories for imitation learning. Offline calibration uses preference pairs; online calibration uses GRPO with correctness and a bounded retrieval penalty. Samples with no correct synthesized path are discarded.

HotpotQA and 2WikiMultiHopQA are training-domain datasets; PopQA, WebQuestions and MuSiQue assess transfer. Answer EM/F1, retrieval counts and per-question time are separate outputs. Knowledge-boundary tests additionally use balanced accuracy and MCC. Timing is reported on an eight-H20 setup.

Tree construction and the Qwen2.5-72B teacher incur offline costs. RLoff and RLon represent different calibration routes. Formal-version results and early abstract percentage gains require version-specific comparisons. Extreme-policy names in one paragraph are read through their operational definitions.

## Interact-RAG

[Interact-RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b61f288da3c106f65d57b0d45b470b6b-Abstract-Conference.html): Interact-RAG exposes semantic search, exact search, entity matching and context-shaping primitives so an agent can control how it interacts with a corpus.

A planner, adaptive reasoner and executor provide a training-free workflow and synthesize successful traces. The trained agent uses SFT followed by GRPO, masking retrieved text in the loss. The trajectory reward combines valid format with final-answer correctness.

Six QA benchmarks with EM/F1. NQ, HotpotQA and MuSiQue provide training data; PopQA, 2WikiMultiHopQA and Bamboogle test transfer. Tables 2–4 isolate interaction modules, SFT/RL stages and the workflow. Interaction rounds are reported separately from primitive calls.

One round may issue several concurrent primitives and return one consolidated context. Underlying calls, index work and returned tokens determine cost. Some baselines in the 8B comparison use official 7B checkpoints; matched model blocks and ablations better isolate the mechanism.

## SmartChunk

[SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html): SmartChunk predicts query-specific minimum and maximum chunk levels and directly constructs higher-level embeddings with a compression encoder.

STITCH alternates ordinary RL, hinted RL and imitation learning on hard cases. Planner rewards include answer quality, chunk use, reasoning length, format and pseudo-label alignment. The compressor fits embeddings of generated summaries; successful pseudo-labels provide guidance without an optimality guarantee.

Table 1 and section 5.1 enumerate NarrativeQA, QASPER, QuALITY, NQ and out-of-domain NewsQA. Main metrics include GPT-4o judged answer quality and answer-span Recall@5; appendix metrics include ROUGE/F1. Figure 3 includes training and inference amortization.

The abstract describes five QA benchmarks plus one out-of-domain dataset, while the concrete experiment listing has four in-domain datasets plus NewsQA. The approximately 2,000-query cost crossover belongs to Figure 3's models and prices. Training, hierarchy construction and query distributions affect the deployment trade-off.

## AdaCache

[AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html): AdaCache combines hard-prefix, soft-prefix and independent KV caches with progressive processing of retrieved chunks during prefill.

An exact prefix match reuses cached states directly; weaker matches trigger different partial recomputation ratios. Adaptive Context Augmentation tests a normalized KL/entropy confidence score using the final token at the last four layers. The top-k retrieval happens once; the loop processes that fixed result set.

Llama3-8B and Qwen3-4B/8B on six knowledge/QA datasets. The experiment uses RTX 6000 Ada 48GB, 512-token chunks, e5-base-v2 and default top-6 retrieval. EM and TTFT are evaluated jointly; Figure 6 separates caching and context augmentation.

Cross-request reuse, cache warmth, query difficulty and threshold selection affect savings. TTFT measures the interval to the first output token; complete answer latency adds decoding. Hidden-state confidence requires its own correctness calibration, and the mechanism needs internal layer/KV access.

## GQR

[GQR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/015d6a156390d23c19d17651d60b3db6-Abstract-Conference.html): Guided Query Refinement uses a complementary retriever's scores to optimize the primary retriever's query representation at test time.

The union of two top-K lists forms a fixed candidate pool. KL divergence between the consensus and primary distributions guides iterative query updates, implemented with Adam. Model parameters and document embeddings stay frozen; final ranking uses the primary embedding space.

ViDoRe 1/2 support tuning; the ViDoRe 2 configuration transfers to ViDoRe 3. NDCG@5, appendix Recall@5, A100 online latency, index storage and hyperparameter sensitivity are compared with rank fusion, score fusion and tuned weighting.

Both retrievers determine the candidate ceiling. A document absent from their union remains unreachable during refinement. Two indices, query gradients and optimization iterations contribute to cost. The approximately 14-fold latency comparison concerns a specific lightweight combination versus Nemo; answer correctness is a separate evaluation.

## ARC-JSD

[ARC-JSD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ed67dff7cb96e7e86c4d91c0d5db49bb-Abstract-Conference.html): ARC-JSD attributes a fixed generated response to context sentences by measuring output-distribution changes after sentence deletion.

The complete context first produces a response. Each sentence-deleted context is then used to score the same response; token-level Jensen–Shannon divergence is aggregated for sentence ranking. Logit Lens and activation ablations inspect attention heads and MLP layers. Multiple forward passes and internal/logit access are required.

The reviewed arXiv v5 samples 440 TyDi English, 1,000 HotpotQA and 1,000 MuSiQue development examples across four instruction-tuned models from 1.5B to 9B. Top-1 overlap with labelled evidence, theoretical FLOPs and component ablations are separate measurements. A Qwen2-7B gating demonstration uses a described 200-example HotpotQA sample.

Distributional influence and evidence support answer different questions; an influential sentence can be false. Top-1 attribution leaves joint multi-hop evidence incomplete. The 200-example selection description and Table 4's hallucination-rate denominator require alignment before broad extrapolation. The reported 13.4% to 8.2% change is a conditional example with factual F1 76.1 to 75.9.

## Cost comparisons with an explicit comparator

| Reported setting | RAG | RAG-CoT | MergePRAG+ |
| --- | --- | --- | --- |
| LLaMA3.1-8B, HotpotQA, Table 11 average time | 0.712 s | 6.389 s | 2.517 s |

The 0.001 s passage-memory component is reported separately from the full average. FrugalRAG Appendix B.2 Table 10 reports 9,138 tokens, 0.2415 s and 70.40% recall, versus R1 Searcher at 4,458 tokens, 0.1335 s and 69.10% recall. These are different studies and configurations; a common evaluation would fix the reader, retriever, hardware, workload and timing interval.
