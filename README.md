# Awesome Retrieval-Augmented Generation

A research catalogue of retrieval-augmented generation, author implementations and evaluation resources. The analysis distinguishes evidence selection, search control, representations, serving cost and factual support.

[Methods and protocols](docs/paper-notes.md) · [Method comparison](docs/protocol-comparison.md) · [Datasets and metrics](docs/benchmarks.md) · [Development](docs/development.md) · [Graph structures](docs/graph-navigation-and-composition.md) · [Privacy and dynamics](docs/privacy-and-dynamics.md) · [Compression and credit](docs/compression-routing-and-credit.md) · [Cache and privacy](docs/cache-validity-and-privacy.md) · [Diffusion and joint execution](docs/diffusion-and-joint-execution.md) · [Visual/graph interfaces](docs/structure-and-visual-interfaces.md) · [Selection and credit](docs/selection-and-credit.md) · [Grounding/disclosure](docs/grounding-and-disclosure.md) · [Index/video updates](docs/evolution-and-video.md) · [Evidence and transfer](docs/evidence-context-and-transfer.md) · [Faithfulness/control](docs/faithfulness-and-control.md) · [Data protocols](docs/benchmark-protocols.md) · [Control map](docs/control-map.md) · [Timeline](docs/timeline.md) · [Evidence recovery](docs/evidence-links-and-recovery.md) · [Feedback](docs/feedback-and-evaluation.md) · [Knowledge units](docs/knowledge-units-and-verification.md) · [Comparisons](docs/comparisons.md) · [Research questions](docs/research-questions.md) · [Author implementations](docs/implementation.md) · [Resources](docs/resources.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![Text and compressed vectors enter the answering model together](assets/figures/sara-fig-02.png)](assets/figures/sara-fig-02.png)

**Text and compressed vectors enter the answering model together.** SARA organizes retrieval, compression, evidence reranking and answering around a mixed context: selected text retains detail, while compressed vectors extend evidence coverage.

Figure 2 · Yiqiao Jin et al. · [Paper](https://aclanthology.org/2026.acl-long.661/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Research resources:** [Data and metrics](#data-and-metrics) · [Author code and implementations](#code-and-data) · [Figure credits](docs/figure-credits.md)

## News

- **2026-12-09**: Added revision-specific interfaces for draft retrieval, citation-language probes, boundary filtering, preference memory and conflict retrieval, distinguishing dispatch, scoring and service calls. Added proceedings/body byline variants. [Implementation interfaces](docs/implementation-interfaces.md) · [Authors and versions](docs/authors-and-versions.md).
- **2026-12-09**: Added MoshiRAG full-duplex asynchronous retrieval,distinguishing response-onset/keyword latency,reference/response accuracy,synthetic conversations/hours and pinned inference-wrapper/reference-encoder interfaces. [Asynchronous speech retrieval](docs/asynchronous-speech-retrieval.md).
- **2026-12-09**: Added Binary RAR training-time whole-response contradiction rewards and MA-RAG inference-time conflict retrieval,retaining evidence coverage,reward noise,abstention,candidate agreement and full-pipeline budgets. [Reward verification and conflict retrieval](docs/reward-verification-and-conflict-retrieval.md).
- **2026-12-09**: Added P3A/P2A reranker-aware security evaluation, separating benign reranker training,targeted-answer ASR,malicious-document retrieval F1,character edits and defense response costs. [Reranking and security protocols](docs/reranking-and-security-protocols.md).
- **2026-12-09**: Added ExpWeaver per-step latent-experience retrieval and fixed-query set aggregation, retaining small-task splits, training/bank permissions, gated scaling and token-versus-wall-clock cost boundaries. [Latent experience and retrieval costs](docs/latent-experience-and-retrieval-costs.md).
- **2026-12-09**: Added controlled citation-language probes from Linguistic Nepotism and preference-based storage admission from EPIC. Comparisons preserve query/statement/language units, source-pool versus indexed-chunk scale, and retrieval/generation/device-construction cost boundaries. [Preferences and citation language](docs/preferences-and-citation-language.md).
- **2026-12-09**: Added AV Filter attention-based pruning with minority-corruption/redundancy assumptions and conditional detection denominators. Completed the English specialist essays and73revision-linked source entries. [Attention proxies and robustness](docs/attention-proxies-and-robustness.md).
- **2026-12-09**: Added METEORA rationale selection and RADAR dynamic defense, comparing evidence volume, attack rank, retrieval year and per-document generation cost. Expanded complete English treatments of evidence recovery, feedback evaluation and verifiable knowledge units. [Rationale selection and dynamic defense](docs/rationale-selection-and-dynamic-defense.md).
- **2026-12-09**: Added VideoTrace-R1 index verification, CausalRAG2 inter-module gates and VimRAG multimodal state graphs. Comparisons separate frozen-host/training modes, logical paths/source truth and trajectory rewards/graph masks, alongside expanded protocols and chronology. [Ordered evidence and graph memory](docs/ordered-evidence-and-memory-graphs.md).
- **2026-12-09**: Added MAD-RAG dual-question attention-output mixing with separate oracle-context, real-CLIP-retrieval, regression and per-sample inference-cost comparisons. Expanded bilingual protocols for evidence conversion, retrieval control and classic methods. [Visual grounding and context](docs/visual-grounding-context-control.md).
- **2026-12-09**: Added HGMem online hypergraph memory, BAR-RAG training-time boundary selection and LazyAttention deferred positional encoding. Comparisons distinguish task memory, generator adaptation and cross-request physical-cache reuse. [Memory, training and caching](docs/working-memory-training-and-cache-reuse.md).
- **2026-12-09**: Added CORE-RAG text compression, SeRAG vector hierarchies and ProphetKV query-guided recomputation. Summary retention, indexing tokens and KV recomputation use separate denominators, with quality, construction, retrieval and TTFT compared explicitly. [Interfaces and budgets](docs/efficiency-interface-and-budget.md).
- **2026-12-09**: Added SARDI draft-guided diffusion retrieval and JADE joint planning/execution, with reasoning-SFT, evidence-refresh, team-reward and cost-penalty controls. Expanded comparisons of KV agreement, evidence authorization and DP budgets. [Methods and protocols](docs/diffusion-and-joint-execution.md) · [Cache and privacy](docs/cache-validity-and-privacy.md).
- **2026-12-09**: Added GRIP token-controlled retrieval, CRAFT fixed-evidence auditing, Psi-RAG abstract trees and DeepControl training-time information control. Comparisons separate training gold access, repeated evaluations and independent questions. [Methods](docs/new-methods.md) · [Coverage](docs/coverage.md).
- **2026-12-09**: Added ten mechanism comparisons covering retrieval values, stopping, corpus operations, granularity, caching and attribution, with six explicit experimental-protocol groups.
- **2026-12-09**: Cost comparisons retain FrugalRAG Appendix B.2 tokens/latency/recall and MergePRAG whole-pipeline/component times separately.

## Contents

- [Research Insights](#research-insights)
- [Papers](#papers)
- [Methods and experimental protocols](docs/paper-notes.md)
- [Datasets and metrics](docs/benchmarks.md)
- [Development](docs/development.md)
- [Author resources](docs/resources.md)

## Research Insights

### 1. Retrieval decisions: connect evidence selection, knowledge boundaries and stopping

- **Action values and stopping.** [Q-RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372dee09e0c3c17df69d990b4735adac-Abstract-Conference.html) estimates action value through state–chunk embedding scores; [FrugalRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ede6f43d254731152970009c172d5561-Abstract-Conference.html) learns when to emit FINISH. Holding the corpus, reader and top-k fixed while replacing each component separately exposes whether a gain comes from evidence selection or termination. Supporting-fact recall, final-answer quality and budget curves reveal different parts of this mechanism.

- **Parametric knowledge and external retrieval.** [DeepRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bdff657cb9351656c025da8e1dc538a4-Abstract-Conference.html) separates continuation from the choice between parametric knowledge and external retrieval. Correct low-retrieval synthesized paths supervise calibration. Offline preference learning and online GRPO can be compared through knowledge-boundary metrics, the rule for discarding unsuccessful synthesis and teacher-generation cost, followed by evaluation on unseen questions.

- **Composable primitives and concurrent calls.** [Interact-RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b61f288da3c106f65d57b0d45b470b6b-Abstract-Conference.html) combines exact search, semantic search, entity matching and document inclusion/exclusion under one agent. A round can execute several concurrent primitives and return consolidated context. Recording rounds, underlying calls, returned tokens and index costs makes the action interface measurable; primitive, SFT and RL ablations then isolate its contribution.

- **Tentative information and committed output.** [SARDI](https://proceedings.mlr.press/v306/junger26a.html) uses a low threshold to expose tentative tokens to search and a higher threshold to commit output. A whole-answer draft can surface bridge entities early. Match reasoning SFT, top-k and total documents touched, then report final answers, early evidence recall and question latency together. The HotpotQA static-diffusion control shows why quality and speed must be checked at each operating point.

[![Match search depth to the question and model capability](assets/figures/autosearch-fig-02.png)](assets/figures/autosearch-fig-02.png)

**Match search depth to the question and model capability.** AutoSearch varies fixed search depth on NQ and Bamboogle and compares answer EM and over-searching across model sizes. The four panels connect task complexity, model capability and stopping points to the retrieval-control comparisons above.

Figure 2 · Jingbo Sun et al. · [Paper](https://aclanthology.org/2026.findings-acl.1399/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Granularity and indexes: organize evidence around the task

- **Question-dependent hierarchy selection.** [SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) predicts a chunk-level range for each query and directly builds higher-level embeddings with a compressor. A useful comparison fixes the reader, isolates planner and compressor effects and accounts for training, hierarchy construction and online queries. Figure 3's approximately 2,000-query crossover should be recomputed for the intended models, prices and workload.

- **Representation optimization within a candidate pool.** [GQR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/015d6a156390d23c19d17651d60b3db6-Abstract-Conference.html) refines the primary query embedding using a consensus distribution over the union of two top-K lists. Ranking-level, score-level and representation-level fusion can be compared on the same candidate pool, with pool recall and NDCG reported together. Gradient-step latency and two-index storage complete the trade-off.

- **Summary trees, entity bridges and navigation.** [Ψ-RAG](https://proceedings.mlr.press/v306/zhao26bk.html) combines similarity-driven abstract trees, lexical retrieval and iterative answering. Fact QA, narrative QA and summarization have different protocols; summarization disables iteration and lexical retrieval. Comparisons with [LinearRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ee1955739b91db042e659b6f782a5e79-Abstract-Conference.html) and [Corpus2Skill](https://aclanthology.org/2026.findings-emnlp.172/) can fix source scope, reader, evidence tokens and offline cost to isolate summary coverage, entity bridges and navigation overhead.


[![Connect abstract-tree construction to multi-granular retrieval](assets/figures/hierarchical-abstract-tree-fig-02.png)](assets/figures/hierarchical-abstract-tree-fig-02.png)

**Connect abstract-tree construction to multi-granular retrieval.** The left Ψ-RAG panel builds an abstract tree through similarity-ranked merging/collapse and summative or keyword abstractions. The right panel separates multi-granular agentic QA and document summarization. Compare construction cost, evidence granularity and the retrieval paths enabled for each task.

Figure 2 · Ziwen Zhao et al. · [Paper](https://proceedings.mlr.press/v306/zhao26bk.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. Feedback and joint adaptation: locate the interfaces changed by learning

- **Step checks and task-level credit.** [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) reanswers a search query independently, compares the resulting conclusion with a judge and verifies non-search steps. This supplies parsable behavioral feedback. Comparisons should retain separate search/non-search denominators, detector cost and the matched process-reward ablation. Continuing the same history after masking one retrieval would test an additional task-level credit question.

- **Index rewards and graph-update masks.** [VideoTrace-R1](https://proceedings.mlr.press/v306/cao26m.html) sums four index checks into trajectory GRPO, while [VimRAG](https://proceedings.mlr.press/v306/wang26ip.html) uses answer ancestry and references to choose update masks. Match outcome rewards, evidence-label access and sampling budgets, then remove index rewards or graph masks separately. Measure typed-claim errors, retained useful retrievals, answers and training costs; audit extracted events and graph-ancestor necessity independently.

- **Evidence audits and search trajectories.** [CRAFT](https://aclanthology.org/2026.emnlp-main.1447/) fixes retrieved documents and audits plans, citation boundaries, reasoning and answers. [GRIP](https://aclanthology.org/2026.acl-long.196/) and [DeepControl](https://aclanthology.org/2026.findings-emnlp.52/) instead change retrieval timing, queries or evidence expansion. First fix documents to test generation grounding, then fix the generator to test search trajectories. The gold_docs field is a model declaration; support labels supervise its reward. Repeated evaluations and independent questions retain separate counts.


[![Map reasoning templates to four reward audits](assets/figures/faithful-post-retrieval-fig-02.png)](assets/figures/faithful-post-retrieval-fig-02.png)

**Map reasoning templates to four reward audits.** CRAFT retains trace variants, a structured trace, four rewards and faithfulness checks. Format, supporting-document labels, grounded reasoning and answers supply distinct signals. Hold retrieved documents fixed when comparing template and reward components.

Figure 2 · Yu Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1447/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Planners, selectors and executors.** [JADE](https://proceedings.mlr.press/v306/chen26gh.html) changes two-dataset mean F1 from 41.74 to 41.13 when a selector is added to a frozen backbone, and from 57.10 to 58.24 after joint training. Fixing the planner while replacing executors, or fixing the reader while changing search, isolates interface adaptation. Team F1 propagated through GAE provides shared feedback; marginal retrieval credit requires additional intervention. Workflow collapse under joint penalties motivates measuring answers, turns, calls and actual expense together.


[![Train dynamic planning together with executor feedback](assets/figures/jade-fig-02.png)](assets/figures/jade-fig-02.png)

**Train dynamic planning together with executor feedback.** JADE unfolds multi-turn planner/executor workflows on the left and aggregates transition triplets for shared-policy updates on the right. With reader, trajectories and sampling budgets fixed, compare the interfaces changed by workflow selection, executor adaptation and joint updates.

Figure 2 · Yiqun Chen et al. · [Paper](https://proceedings.mlr.press/v306/chen26gh.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. Robustness: connect filtering mechanisms to attacks and answers

- **Rationale filtering and consistency graphs.** [METEORA](https://proceedings.mlr.press/v306/saxena26a.html) selects and filters chunks with explicit rationales; [RADAR](https://proceedings.mlr.press/v306/chen26cw.html) selects a coherent cluster of atomic answers. Fix candidate pools, attack ranks and answer models. Report benign recall/answers, detection F1 and attack success separately, including rationale, atomic-answer and verification costs. For temporal updates, audit question/event/entity/year labels and test sparse new evidence and false majorities separately.


[![Carry explicit rationales through evidence selection and verification](assets/figures/meteora-fig-02.png)](assets/figures/meteora-fig-02.png)

**Carry explicit rationales through evidence selection and verification.** METEORA organizes evidence selection and DPO-tuned rationale generation above an inference sequence of rationale generation, chunk selection, verification and answering. Compare benign evidence retention, answer quality and rationale/verification call costs together.

Figure 2 · Yash Saxena et al. · [Paper](https://proceedings.mlr.press/v306/saxena26a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Attention anomalies and contamination.** [AV Filter](https://proceedings.mlr.press/v306/choudhary26b.html) measures response-to-passage attention anomalies. Match corruption, evidence redundancy, queries and backbone; track clean removal, target attack success, other wrong answers and answer recall. Report paired-set discrimination, detection conditional on successful Vanilla attacks and operational single-set filtering separately, including iterative generation and auxiliary models.

- **Verification rewards and conflict-driven evidence.** [Binary RAR](https://proceedings.mlr.press/v306/chen26a.html) uses retrieval verification for training rewards. Fix cache, verifier and reference policy, then compare verifier-assessed consistency, claim support, abstention and correct detail counts. Its exact KL optimum preserves relative probabilities inside each reward class; noisy verification and finite GRPO require utility curves. [MA-RAG](https://proceedings.mlr.press/v306/wu26ba.html) uses inference-time candidate conflict to locate missing evidence. Fix eight documents per round while varying query count, and match generation budgets when comparing stopping/history ranking. Evaluate agreement under shared errors separately from answer correctness.

- **Reranking attacks and targeted answer manipulation.** [P3A/P2A](https://proceedings.mlr.press/v306/yang26ap.html) separates reranking filters from targeted-answer manipulation. Fix J/K, insertion budget and white-box access; align benign reranker fine-tuning and question-appending normalization before comparing malicious-document retrieval F1 and first-sentence target ASR. Report clean answers, edits, construction and defense wall-clock costs separately. P2A has higher ASR in some HotpotQA/larger-K settings, so method choice depends on retrieval competition and access.

### 5. Evidence representations and attribution: trace information into answers

- **Sentence-removal attribution and factual support.** [ARC-JSD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ed67dff7cb96e7e86c4d91c0d5db49bb-Abstract-Conference.html) locates influential sentences through distribution changes for a fixed response and studies internal components through ablations. Applications can jointly report sentence attribution, joint multi-hop evidence and factual answer quality. The 200-example gating demonstration requires its selection rule and hallucination denominator; the 13.4% to 8.2% change accompanies factual F1 moving from 76.1 to 75.9.

- **Visual cues and context placement.** [MAD-RAG](https://proceedings.mlr.press/v306/zhao26g.html) places the same question before and after retrieved text, then mixes per-layer question outputs to preserve visual cues. Fix candidates and model while comparing [I, Q, C], [I, C, Q], [I, QI, C, QC] and added mixing to separate position, repetition and internal intervention. Report oracle and real-CLIP retrieval separately, stratify previously correct/incorrect samples, and retain both LLaVA-7B OK accuracy 65.46 to 70.22 and the stated inference time 0.30 to 0.34 seconds.

- **Source language, preferences and selection.** [Linguistic Nepotism](https://proceedings.mlr.press/v306/ki26a.html) probes language effects through single-token citation IDs after supplied statements; [EPIC](https://proceedings.mlr.press/v306/lee26u.html) uses available preferences for storage admission. Fix queries, preferences, candidate support and compute, then measure source choice, retained evidence, preference following and factual answers separately. Cluster multiple statements by query and separate million-scale source pools from sampled indexes, construction and retrieval costs.

- **Parametric memory and explicit text.** [MergePRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f7bf351cd45a377901780e90a4bc0897-Abstract-Conference.html) injects passage KV memory at a critical FFN layer and distinguishes within-hop from across-hop merging; the plus variant also reads explicit text. Comparing pure memory with the plus variant tests their complementarity. Table 11 reports 0.712, 6.389 and 2.517 seconds for RAG, RAG-CoT and MergePRAG+, respectively, with component timing kept separate.

  [ExpWeaver](https://proceedings.mlr.press/v306/feng26i.html) encodes summaries as final-layer vectors and retrieves per step. Fix the experience bank and budget, then freeze selected sets, learned query u, gates and LoRA separately. Measure selection, norm drift, answers and ranking benefit. Separate training success/failure summaries from test-write permissions, including old-key re-encoding and per-step retrieval costs.

### 6. Quality and cost: report construction, online execution and useful output

- **Cache reuse and progressive reading.** [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) reuses KV states through different prefix matches and recomputation ratios, then processes context incrementally after one top-k retrieval. Cache warmth, request reuse and thresholds should be controlled while measuring EM, TTFT and complete answer latency. Its final-token signal from the last four layers controls prefill depth and benefits from calibration on independent questions.


[![Select context tokens for recomputation through query attention](assets/figures/prophetkv-fig-05.png)](assets/figures/prophetkv-fig-05.png)

**Select context tokens for recomputation through query attention.** ProphetKV retains precomputed KV, query–key scoring, layer-information fusion, Top-K selection and partial recomputation. Record recomputation ratio, query processing and full prefill time separately, then select cache-reuse operating points alongside answer quality.

Figure 5 · Shihao Wang et al. · [Paper](https://proceedings.mlr.press/v306/wang26y.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Intermediate metrics in a common task.** [Q-RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372dee09e0c3c17df69d990b4735adac-Abstract-Conference.html) separates fact and answer EM/F1; [FrugalRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ede6f43d254731152970009c172d5561-Abstract-Conference.html) implements both answer-hit and title recall; [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) measures TTFT; [GQR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/015d6a156390d23c19d17651d60b3db6-Abstract-Conference.html) measures visual-document ranking. A shared task can retain these intermediate quantities while adding final-answer quality, training/index cost, complete latency and domain transfer to locate where improvements arise.

- **The computation components affected by compression.** [CORE-RAG](https://proceedings.mlr.press/v306/cui26i.html) reduces evidence text seen by the large reader, [SeRAG](https://proceedings.mlr.press/v306/wei26ae.html) removes textual community summaries, and [ProphetKV](https://proceedings.mlr.press/v306/wang26y.html) reduces recomputed KV tokens. A matched corpus/reader/question comparison can itemize compressor input/output, index updates, query expansion, recomputation and complete-answer time. CORE transfer can fall below full context, SeRAG retrieval is slower than RAPTOR, and EPIC has lower TTFT than ProphetKV in the cited cells. Named operating points expose these trade-offs.


[![Retain task-specific F1 under a fixed token budget](assets/figures/sara-fig-03.png)](assets/figures/sara-fig-03.png)

**Retain task-specific F1 under a fixed token budget.** The SARA radar compares compression methods across five tasks under a512-token budget with a Mistral-7B reader. Each axis retains its original F1 scale. Preserve task-specific scales and read the plot alongside natural-language evidence and compression-vector configurations.

Figure 3 · Yiqiao Jin et al. · [Paper](https://aclanthology.org/2026.acl-long.661/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Speech onset and factual delivery.** [MoshiRAG](https://proceedings.mlr.press/v306/chien26b.html) separates reference arrival from informative speech onset. Fix backend/reference length, then measure first audio, keywords and retrieval tail latency. Replace ASR transcripts, reference content and encoding/injection in stages to locate information loss. Preserve the preferred metric directions for pauses, turn taking and interruptions; early speech onset and timely correct information are distinct endpoints.

## Data and metrics

[Tasks and metrics](docs/benchmarks.md) · [Data protocols](docs/benchmark-protocols.md) · [Methods and protocols](docs/protocol-comparison.md) · [Per-paper experiments](docs/paper-notes.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

Read comparisons by task, inputs and outputs, splits, metrics and budget; record retrieval calls, tokens and elapsed time separately alongside answer quality.

[![Track search time, actions, depth and tokens together](assets/figures/autosearch-fig-06.png)](assets/figures/autosearch-fig-06.png)

**Track search time, actions, depth and tokens together.** AutoSearch training curves show search time, valid-action ratio, search depth and token length together. Compare these dimensions under the same task and training settings to examine how policy updates change online retrieval behavior and resource use.

Figure 6 · Jingbo Sun et al. · [Paper](https://aclanthology.org/2026.findings-acl.1399/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Code and data

[Author implementations](docs/implementation.md) · [Implementation interfaces](docs/implementation-interfaces.md) · [Resource entry points](docs/resources.md)

## Papers

Technical sections use descending stated dates; classics are chronological. First submission, read version and formal proceedings dates remain separate.

### Classics and earlier representatives

- **[2020-04-10 · first submission][DPR] Dense Passage Retrieval for Open-Domain Question Answering** [EMNLP 2020] [Paper](https://aclanthology.org/2020.emnlp-main.550/) · [PDF](https://aclanthology.org/2020.emnlp-main.550.pdf) · [Code](https://github.com/facebookresearch/DPR)
  DPR learns inner-product retrieval with separate BERT query/passage encoders, in-batch negatives and BM25 hard negatives, enabling an offline passage index.

- **[2020-05-22 · first submission][RAG] Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** [NeurIPS 2020] [Paper](https://proceedings.neurips.cc/paper/2020/hash/6b493230-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf) · [Code](https://github.com/huggingface/transformers)
  RAG treats DPR-retrieved documents as latent variables and marginalizes their BART generation probabilities at sequence or token level.

- **[2023-10-17 · first submission][Self-RAG] Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection** [ICLR 2024] [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf) · [Code](https://github.com/AkariAsai/self-rag)
  Self-RAG learns reflection tokens for retrieval decisions and evidence/answer self-evaluation, allowing decoding-time preference control.

- **[2024-01-31 · first submission][RAPTOR] RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval** [ICLR 2024] [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8a2acd174940dbca361a6398a4f9df91-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/8a2acd174940dbca361a6398a4f9df91-Paper-Conference.pdf) · [Code](https://github.com/parthsarthi03/raptor)
  RAPTOR builds a multi-level semantic tree through recursive clustering and summarization, retrieving original chunks and summaries at several granularities.

- **[2024-10-14 · first submission][VisRAG] VisRAG: Vision-based Retrieval-augmented Generation on Multi-modality Documents** [ICLR 2025] [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3640a1997a4c9571cea9db2c82e1fc35-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/3640a1997a4c9571cea9db2c82e1fc35-Paper-Conference.pdf) · [Code](https://github.com/OpenBMB/VisRAG)
  VisRAG retrieves and answers from entire page images using VLM page embeddings, preserving visual information through the retrieval interface.

- **[2025-01-10 · first submission][VideoRAG] VideoRAG: Retrieval-Augmented Generation over Video Corpus** [Findings of ACL 2025] [Paper](https://aclanthology.org/2025.findings-acl.1096/) · [Code](https://github.com/starsuzi/VideoRAG)
  VideoRAG retrieves videos from a query and feeds selected frames together with transcripts to an LVLM, learning separate frame-subset scores for retrieval and generation.

- **[2025-02-03 · first submission][VideoRAG] VideoRAG: Retrieval-Augmented Generation with Extreme Long-Context Videos** [arXiv] [Paper](https://arxiv.org/abs/2502.01549) · [Code](https://github.com/HKUDS/VideoRAG)
  VideoRAG combines a textual entity graph with visual segment embeddings for long-video collections, then re-describes retrieved segments before LLM answering.

- **[2025-05-28 · first submission][VRAG-RL] VRAG-RL: Empower Vision-Perception-Based RAG for Visually Rich Information Understanding via Iterative Reasoning with Reinforcement Learning** [NeurIPS 2025] [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/529b876b5d87f997e98ed925a3ce9f01-Abstract-Conference.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/529b876b5d87f997e98ed925a3ce9f01-Paper-Conference.pdf) · [Code](https://github.com/Alibaba-NLP/VRAG)
  VRAG-RL adds region cropping, zooming and re-encoding to search actions and trains visual evidence acquisition and multi-turn reasoning with GRPO.

### Multi-step retrieval and budget control

- **[2026-11-01 · first submission][EAGR] EAGR: Evidence-Guided Adaptive Graph Retrieval** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.01910) · [PDF](https://arxiv.org/pdf/2611.01910v1)
  EAGR explores an implicit graph frontier using accumulated evidence and VectorDB metadata descriptors, keeping the graph unmaterialized.

- **[2026-10 · publication month][DeepControl] Adaptive Information Control for Search-Augmented LLM Reasoning** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.52/) · [PDF](https://aclanthology.org/2026.findings-emnlp.52.pdf) · [Code](https://github.com/xiongsiheng/DeepControl)
  DeepControl monitors novelty and task utility to control both search continuation and evidence granularity, then anneals away external intervention.


[![Connect information utility to search resolution and continuation](assets/figures/deepcontrol-fig-03.png)](assets/figures/deepcontrol-fig-03.png)

**Connect information utility to search resolution and continuation.** DeepControl combines novelty and effectiveness into information utility, guiding evidence-expansion resolution and search continuation/stopping. The timeline retains intervention positions. Track controller messages, search/expand actions, evidence tokens and answer gains separately.

Figure 3 · Siheng Xiong et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.52/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-29 · proceedings publication][SARDI] Self-Augmenting Retrieval for Diffusion Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/junger26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/junger26a/junger26a.pdf) · [Code](https://github.com/pauljngr/SARDI)
  SARDI turns partially denoised answer drafts into retrieval queries, allowing speculative bridge entities to obtain evidence before their output tokens are committed.


[![Compare accuracy and throughput in the same plot](assets/figures/sardi-fig-04.png)](assets/figures/sardi-fig-04.png)

**Compare accuracy and throughput in the same plot.** Both SARDI panels retain2WikiMultiHopQA and CofCA, tracing operating points by varying commit thresholdτc. Questions per second and answer EM remain separate axes; compare static, fixed-step and adaptive retrieval through both quality and speed.

Figure 4 · Paul Jünger et al. · [Paper](https://proceedings.mlr.press/v306/junger26a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-14 · first submission][CWM] CWM: Controllable White-Box Meta-Prompting for Adaptive Retrieval-Augmented Generation and Reasoning Ability** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.56/) · [PDF](https://aclanthology.org/2026.findings-emnlp.56.pdf) · [Code](https://github.com/JeongEunhye00/CWM)
  CWM steers retrieval-module selection by perturbing retrieval-keyword embeddings according to question self-perplexity.

- **[2026-07 · publication month][GRIP] Retrieval as Generation: A Unified Framework with Self-Triggered Information Planning** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.196/) · [PDF](https://aclanthology.org/2026.acl-long.196.pdf) · [Code](https://github.com/WisdomShell/GRIP)
  GRIP expresses retrieval triggering, query reformulation and termination through four control tokens within generation, learned with structured SFT followed by DAPO.


[![Express retrieval control within a unified decoding trajectory](assets/figures/grip-fig-01.png)](assets/figures/grip-fig-01.png)

**Express retrieval control within a unified decoding trajectory.** GRIP uses four behavior types for supervised fine-tuning followed by reinforcement learning. Control tokens then trigger retrieval, new queries or termination within one decoding trajectory. Retain control actions, evidence and answers together when comparing supervision and search policies.

Figure 1 · Bo Li et al. · [Paper](https://aclanthology.org/2026.acl-long.196/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-06-08 · read version][MA-RAG] From Conflict to Consensus: Boosting Medical Reasoning via Multi-Round Agentic RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26ba.html) · [PDF](https://arxiv.org/pdf/2603.03292) · [Code](https://github.com/NJU-RL/MA-RAG)
  MA-RAG turns semantic conflict among candidate reasoning paths into retrieval queries,then scores/ranks previous-round candidates. It alternates medical evidence updates with history-context organization for test-time reasoning.

- **[2026-05-29 · first submission][Retriever Portfolios] Retriever Portfolios: A Principled Approach to Adaptive RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/stouras26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/stouras26a/stouras26a.pdf)
  Retriever portfolios select a small complementary set of retrieval configurations and route each query to a subset.

- **[2026-04-22 · first submission][R³AG] R^3AG: Retriever Routing for Retrieval-Augmented Generation** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.939/) · [PDF](https://aclanthology.org/2026.acl-long.939.pdf)
  R3AG routes queries across heterogeneous retrievers using dedicated learned retriever tokens.

- **[2026-04-19 · first submission][AutoSearch] AutoSearch: Adaptive Search Depth for Efficient Agentic RAG via Reinforcement Learning** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.1399/) · [PDF](https://aclanthology.org/2026.findings-acl.1399.pdf) · [Code](https://github.com/bofusun/AutoSearch)
  AutoSearch shapes intermediate rewards to reduce unnecessary multi-step retrieval.

- **[2026 · year only][SE-Search] SE-Search: Self-Evolving Search Agent via Memory and Dense Reward** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.03293) · [PDF](https://arxiv.org/pdf/2603.03293v1)
  SE-Search combines Think–Search–Memorize trajectories with atomic-query constraints and trains search agents using answer, memory and formatting/search rewards.

- **[2025-11-10 · first submission][Q-RAG] Q-RAG: Long Context Multi-Step Retrieval via Value-Based Embedder Training** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372dee09e0c3c17df69d990b4735adac-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/372dee09e0c3c17df69d990b4735adac-Paper-Conference.pdf) · [Code](https://github.com/griver/Q-RAG)
  Q-RAG trains state and candidate-chunk embedders to estimate retrieval action values through an inner product while keeping the answer generator separate.

- **[2025-10-31 · first submission][Interact-RAG] Interact-RAG: Reason and Interact with the Corpus, Beyond Black-Box Retrieval** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b61f288da3c106f65d57b0d45b470b6b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b61f288da3c106f65d57b0d45b470b6b-Paper-Conference.pdf)
  Interact-RAG exposes semantic search, exact search, entity matching and context-shaping primitives so an agent can control how it interacts with a corpus.

- **[2025-10-21 · first submission][WebSeer] WebSeer: Training Deeper Search Agents through Reinforcement Learning with Self-Reflection** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ad922aa85d4027ff3502e8e5f406e828-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ad922aa85d4027ff3502e8e5f406e828-Paper-Conference.pdf) · [Code](https://github.com/99hgz/WebSeer)
  WebSeer trains search agents with correction-guided cold-start traces and repeated answer attempts during RL, then evaluates single final submissions.

- **[2025-10-09 · first submission][HiPRAG] HiPRAG: Hierarchical Process Rewards for Efficient Agentic Retrieval Augmented Generation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/85255cf8f2d2318cc7cffd0b1bc66625-Paper-Conference.pdf) · [Code](https://github.com/qualidea1217/HiPRAG)
  HiPRAG represents trajectories as parsable search and non-search steps and adds hierarchical process rewards to encourage useful retrieval decisions.

- **[2025-09-08 · first submission][RGS] Beyond Sequential Reranking: Reranker-Guided Search Improves Reasoning Intensive Retrieval** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8c194e385f1d116710e24c30315dd2f-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b8c194e385f1d116710e24c30315dd2f-Paper-Conference.pdf) · [Code](https://github.com/xuhaike/Reranker-Guided-Search)
  Reranker-Guided Search allows a reranker to explore a document-neighbor graph beyond an initially fixed dense candidate list.

- **[2025-08-26 · first submission][HybridDeepSearcher] Hybrid Deep Searcher: Scalable Parallel and Sequential Search Reasoning** [arXiv] [Paper](https://arxiv.org/abs/2508.19113) · [PDF](https://arxiv.org/pdf/2508.19113) · [Code](https://github.com/dayoon-ko/HybridDeepSearcher)
  Hybrid Deep Searcher combines parallel query exploration with sequential reasoning through supervised hybrid search trajectories.

- **[2025-07-10 · first submission][FrugalRAG] FrugalRAG: Less is More in RL Finetuning for Multi-hop Question Answering** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ede6f43d254731152970009c172d5561-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ede6f43d254731152970009c172d5561-Paper-Conference.pdf) · [Code](https://github.com/microsoft/FrugalRAG)
  FrugalRAG first builds an exploratory query policy with supervised fine-tuning, then uses GRPO to learn a FINISH action conditioned on accumulated evidence.

- **[2025-06-08 · first submission][CONFRAG / CONFQA] CONFRAG: Confidence-Guided Retrieval-Augmented Generation** [EMNLP Industry 2026] [Paper](https://aclanthology.org/2026.emnlp-industry.171/) · [PDF](https://aclanthology.org/2026.emnlp-industry.171.pdf)
  CONFRAG runs a confidence-tuned answer/abstain model alongside retrieval and cancels later processing for confident static answers.

- **[2025-02-03 · first submission][DeepRAG] DeepRAG: Thinking to Retrieve Step by Step for Large Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bdff657cb9351656c025da8e1dc538a4-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/bdff657cb9351656c025da8e1dc538a4-Paper-Conference.pdf) · [Code](https://github.com/icip-cas/DeepRAG)
  DeepRAG separates whether to continue reasoning from whether each subquery should use parametric knowledge or external retrieval.

### Parameterized evidence and knowledge injection

- **[2026-08-03 · first submission][RING] RING: Retrieval-Internalized Generation for Continual Large-Scale Knowledge Injection** [Findings EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.1940/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1940.pdf)
  RING stores a corpus in a knowledge-specialist feed-forward branch and generates a short retrieval text before answering.

- **[2026 · year only][MergePRAG] MergePRAG: Orthogonal Merging of Passage-experts for Multi-hop Parametric RAG** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f7bf351cd45a377901780e90a4bc0897-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f7bf351cd45a377901780e90a4bc0897-Paper-Conference.pdf) · [Code](https://github.com/Liu-Xuebing/MhQA_hypernetwork)
  MergePRAG encodes retrieved passages into key–value memory experts inserted at a critical feed-forward layer and continually merges their representations across hops.

### Granularity, compression and caching

- **[2026-11 · publication month][SAFE-KV] SAFE-KV: Causal Suffix Repair for Behavior-Preserving Non-Prefix KV Cache Reuse in RAG** [Findings of IJCNLP-AACL 2026] [Paper](https://aclanthology.org/2026.findings-aacl.155/) · [PDF](https://aclanthology.org/2026.findings-aacl.155.pdf) · [Code](https://github.com/XingjianZhang-dev/safe-kv)
  SAFE-KV repairs the causal suffix affected when independently cached documents are composed outside an exact prefix match.

- **[2026-10 · publication month][SSC] Safe and Sufficient Caching: Validated Evidence Reuse for Production Retrieval-Augmented Generation** [EMNLP 2026 Industry] [Paper](https://aclanthology.org/2026.emnlp-industry.75/) · [PDF](https://aclanthology.org/2026.emnlp-industry.75.pdf)
  SSC caches evidence chunks with document identity, version hashes, access-control metadata and trust scores.

- **[2026-09-29 · proceedings publication][CORE-RAG] Less Is More: Elevating RAG via Performance-Driven Context Compression** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cui26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cui26i/cui26i.pdf) · [Code](https://github.com/ziqiangcui/CORE-RAG-ICML26)
  CORE-RAG learns a query-conditioned textual compressor using downstream frozen-reader answer quality.

- **[2026-09-29 · proceedings publication][ProphetKV] ProphetKV: User-Query-Driven Selective Recomputation for Efficient KV Cache Reuse in Retrieval-Augmented Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26y.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26y/wang26y.pdf)
  ProphetKV uses query-to-context attention across layers to prioritize selective recomputation of independently cached document KV states.

- **[2026-09-15 · first submission][ORDER] ORDER: Task-Conditioned Routing for Retrieval-Augmented Generation** [Findings EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.2026/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2026.pdf) · [Code](https://github.com/atomegoyan/ORDER_EMNLP2026)
  ORDER learns query-cluster-specific chunking and a source-selection policy for historical-document QA.

- **[2026-07 · publication month][ConvX] ConvX: A Lightweight Converter to Bridge Indexed Dense Representations and Large Language Models for Retrieval-Augmented Generation** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.1823/) · [PDF](https://aclanthology.org/2026.findings-acl.1823.pdf) · [Code](https://github.com/NLPlab-skku/ConvX)
  ConvX converts stored retrieval embeddings into memory slots for a generation model.

- **[2026-06-03 · first submission][LazyAttention] LazyAttention: Efficient Retrieval-Augmented Generation with Deferred Positional Encoding** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xia26f.html) · [PDF](https://arxiv.org/pdf/2606.04302) · [Code](https://github.com/illinoisdata/lazy-attention)
  LazyAttention defers positional adjustment into attention kernels so one physical document KV copy can serve different logical offsets.

- **[2026-05-18 · first submission][EPIC] From Volume to Value: Preference-Aligned Memory Construction for On-Device RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lee26u.html) · [PDF](https://arxiv.org/pdf/2605.18271) · [Code](https://github.com/UbiquitousAILab/EPIC)
  EPIC moves user preferences into storage admission: coarse filtering, language-model verification and instruction indexing select retained content, then queries shift toward the closest preference.

- **[2026-04-10 · first submission][M²R] Micro-Macro Retrieval: Reducing Long-Form Hallucination in Large Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fef3866b639fd798066e38d2bc6dbbee-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/fef3866b639fd798066e38d2bc6dbbee-Paper-Conference.pdf)
  Micro-Macro Retrieval saves evidence as key/value memory during reasoning and accesses it near the answer-generation step.

- **[2026-03-10 · first submission][EnComp] EnComp: Lightweight Encoder-Only Context Compression for Retrieval-Augmented Question Answering** [IJCNLP-AACL 2026] [Paper](https://aclanthology.org/2026.aacl-long.39/) · [PDF](https://aclanthology.org/2026.aacl-long.39.pdf)
  EnComp selects original sentences with query-aware scores from one encoder pass per passage.

- **[2026-01-23 · first submission][DF-RAG] DF-RAG: Query-Aware Diversity for Retrieval-Augmented Generation** [Findings EACL 2026] [Paper](https://aclanthology.org/2026.findings-eacl.150/) · [PDF](https://aclanthology.org/2026.findings-eacl.150.pdf)
  DF-RAG selects query-specific diversity parameters from planned evidence support instead of assigning every query the same MMR weight.

- **[2026 · year only][SmartChunk] SmartChunk Retrieval: Query-Aware Chunk Compression with Planning for Efficient Document RAG** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/5c1ff00b27ba052039bb41531236baac-Paper-Conference.pdf)
  SmartChunk predicts query-specific minimum and maximum chunk levels and directly constructs higher-level embeddings with a compression encoder.

- **[2026 · year only][AdaCache] AdaCache: Adaptive Caching and Context Augmentation for Efficient LLM Serving** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0c0d84e06a860e20ccd2907bff2b6339-Paper-Conference.pdf)
  AdaCache combines hard-prefix, soft-prefix and independent KV caches with progressive processing of retrieved chunks during prefill.

- **[2025-11-13 · first submission][A³] A3: Attention-Aware Accurate KV Cache Fusion for Fast Large Language Model Serving** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.113/) · [PDF](https://aclanthology.org/2026.emnlp-main.113.pdf) · [Code](https://github.com/yczhounlp/ragkv)
  A3 fuses independently cached document KV states and selectively recomputes tokens guided by query attention.

- **[2025-10-26 · first submission][Tool-REX] Tools are under-documented: Simple Document Expansion Boosts Tool Retrieval** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e54a9889f1048526365ed8fb56c8c8cd-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e54a9889f1048526365ed8fb56c8c8cd-Paper-Conference.pdf) · [Code](https://github.com/EIT-NLP/Tool-REX)
  Tool-REX expands tool documentation with query-independent structured descriptions for retrieval.

- **[2025-09-26 · first submission][LDAR] Beyond RAG vs. Long-Context: Learning Distraction-Aware Retrieval for Efficient Knowledge Grounding** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c7201deff8d507a8fe2e86d34094e154-Paper-Conference.pdf) · [Code](https://github.com/ku-dmlab/LDAR)
  LDAR learns a continuous quantile interval over query–passage similarities to balance information coverage and distraction.

- **[2025-07-08 · first submission][SARA] SARA: Selective and Adaptive Retrieval-augmented Generation with Context Compression** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.661/) · [PDF](https://aclanthology.org/2026.acl-long.661.pdf) · [Code](https://github.com/Ahren09/SARA)
  SARA combines a small number of raw passages with compressed soft representations to retain exact details under a reader-token budget.

[![Fix the context count to examine text–compression allocation](assets/figures/sara-fig-05.png)](assets/figures/sara-fig-05.png)

**Fix the context count to examine text–compression allocation.** SARA fixes the total context count at N=10 on QASPER, varies the number k retained as text, and reports F1 and ROUGE-L. The two metrics and compression toggle expose the effect of mixed-evidence allocation.

Figure 5 · Yiqiao Jin et al. · [Paper](https://aclanthology.org/2026.acl-long.661/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2025 · year only][OSCAR] OSCAR: Online Soft Compression for RAG** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/064aae662bdd38d031e33596b215d50c-Paper-Conference.pdf) · [Code](https://github.com/naver/pisco)
  OSCAR maps query-conditioned documents to soft tokens and uses the same forward pass to support reranking.

### Graph structure and evidence organization

- **[2026-10-20 · first submission][RANGER] RANGER: Retrieval Agent for Navigating Graphs with Semantic Evaluation Rewards** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.28010) · [PDF](https://arxiv.org/pdf/2610.28010v1)
  RANGER trains a small graph-navigation policy with target edges masked and terminal-path semantic rewards for retrieval.

- **[2026-10 · publication month][HEAR-RAG] HEAR-RAG: A Hypergraph-Based Evidence-Aware Retrieval-Augmented Generation Framework for Multi-Hop Question Answering** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2210/) · [PDF](https://aclanthology.org/2026.emnlp-main.2210.pdf)
  HEAR-RAG groups source-sentence evidence into factual hyperedges while retaining entity aliases and provenance for multi-hop paths.

- **[2026-09-29 · proceedings publication][SeRAG] Token-Free Hierarchical Indexing for RAG beyond LLM-based Summarization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wei26ae.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wei26ae/wei26ae.pdf) · [Code](https://github.com/weiyifan1023/SeRAG)
  SeRAG replaces recursive textual community summaries with structural-entropy hierarchy and weighted vector aggregation.

- **[2026-09-29 · proceedings publication][HGMem] HGMem: Hypergraph-based Working Memory to Improve Multi-step RAG for Long-Context Complex Relational Modeling** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhou26bk.html) · [PDF](https://iris-backend.cuhk.edu.hk/ws/portalfiles/portal/718615224/icml2026_camera-ready.pdf) · [Code](https://github.com/Encyclomen/HGMem)
  HGMem maintains query-specific hypergraph working memory whose descriptions and entity sets evolve across retrieval steps.

- **[2026-09 · publication month][Ψ-RAG] Hierarchical Abstract Tree for Cross-Document Retrieval Augmented Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26bk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26bk/zhao26bk.pdf)
  Psi-RAG builds abstract trees by similarity-ranked merging/collapse and combines tree retrieval, BM25 and an iterative answering agent for cross-document evidence.

- **[2026-08-31 · first submission][EvLink] EvLink: Source-Grounded Evidence Linking for Graph RAG** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.29695) · [PDF](https://arxiv.org/pdf/2609.29695v2)
  EvLink keeps passages as evidence units and exposes bridge passages through source-supported relation links before selecting complementary evidence.

- **[2026-08-30 · first submission][PAGE-RAG] PAGE-RAG: Provenance-Aware Graph Evidence Promotion for Fixed-Budget Multi-hop Retrieval-Augmented Generation** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.29753) · [PDF](https://arxiv.org/pdf/2608.29753v1)
  PAGE-RAG uses a local graph over an expanded candidate pool for evidence selection, distinguishing graph reachability from answer support.

- **[2026-08-26 · first submission][PonsRAG] PonsRAG: A Pons-Inspired RAG Bridging Cognitive Islands for Coordinated Long Narrative Reasoning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2299/) · [PDF](https://aclanthology.org/2026.emnlp-main.2299.pdf)
  PonsRAG bridges character and event indexes, then uses cross-layer propagation, sparse matching and temporal filtering for narrative evidence.

- **[2026-07 · publication month][Momoka-RAG] Momoka-RAG: MCTS-Organized Mapping of Knowledge Associations for Long-Document Retrieval Augmented Generation** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.183/) · [PDF](https://aclanthology.org/2026.findings-acl.183.pdf)
  Momoka-RAG builds within-document semantic-completion paths through offline MCTS and expands retrieved candidates online.

- **[2026-06-29 · first submission][TIGRAG] Efficient Retrieval-Augmented Generation via Token Co-occurrence Graphs** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.30093) · [PDF](https://arxiv.org/pdf/2606.30093v1)
  TIGRAG replaces LLM relation extraction with a sliding-window token co-occurrence graph, PPR expansion, candidate filtering and entity-driven multi-hop retrieval.

- **[2026-04-16 · first submission][Corpus2Skill] Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.172/) · [PDF](https://aclanthology.org/2026.findings-emnlp.172.pdf) · [Code](https://github.com/dukesun99/Corpus2Skill)
  Corpus2Skill compiles enterprise documents into a navigable hierarchy that an agent browses before reading original sources.


[![Measure offline corpus compilation and online navigation separately](assets/figures/corpus2skill-fig-02.png)](assets/figures/corpus2skill-fig-02.png)

**Measure offline corpus compilation and online navigation separately.** Corpus2Skill compiles document embeddings, hierarchical clusters and level-wise summaries into navigable skills. At serving time, an agent uses file navigation and document lookup to reach source evidence. Measure offline compilation, online tool calls and final answers separately.

Figure 2 · Yiqun Sun et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.172/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-02-22 · first submission][TopoRAG] Topology of Reasoning: Retrieved Cell Complex-Augmented Generation for Textual Graph Question Answering** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/283066055b0256ca8e3e0c8c96019357-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/283066055b0256ca8e3e0c8c96019357-Paper-Conference.pdf)
  TopoRAG lifts fundamental text-graph cycles into two-dimensional cells and retrieves a connected subcomplex for QA.

- **[2026-02-04 · first submission][CausalRAG2] CausalRAG2: Hierarchical Causal Knowledge Graph Design for RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26ea.html) · [PDF](https://arxiv.org/pdf/2602.05143) · [Code](https://github.com/Pwnb/CausalRAG2)
  CausalRAG2 connects hierarchical modules through model-judged textual dependencies, expands across modules and filters the online evidence subgraph.

- **[2026 · year only][CFT-RAG] CFT-RAG: An Entity Tree Based Retrieval Augmented Generation Algorithm With Cuckoo Filter** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/823e0a705f4661a8901ec0dd95429eba-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/823e0a705f4661a8901ec0dd95429eba-Paper-Conference.pdf) · [Code](https://github.com/TUPYP7180/CFT-RAG-2025)
  CFT-RAG accelerates entity-tree node lookup with a cuckoo filter, access-frequency ordering and occurrence-address chains, then supplies related nodes as generation context.

- **[2025-10-11 · first submission][LinearRAG] LinearRAG: Linear Graph Retrieval Augmented Generation on Large-scale Corpora** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ee1955739b91db042e659b6f782a5e79-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ee1955739b91db042e659b6f782a5e79-Paper-Conference.pdf) · [Code](https://github.com/DEEP-PolyU/LinearRAG)
  LinearRAG links entities, sentences and passages without explicitly extracting entity relations, activates bridge entities semantically and retrieves passages with personalized PageRank.

- **[2025-09-29 · first submission][G-reasoner] G-reasoner: Foundation Models for Unified Reasoning over Graph-structured Knowledge** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/67e2da8af2476c7441c881fc253042a6-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/67e2da8af2476c7441c881fc253042a6-Paper-Conference.pdf) · [Code](https://github.com/RManLuo/gfm-rag)
  G-reasoner uses a unified four-level graph and a 34M query-conditioned model to predict retrieval relevance across node types.

- **[2025-08-27 · first submission][Youtu-GraphRAG] Youtu-GraphRAG: Vertically Unified Agents for Graph Retrieval-Augmented Complex Reasoning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e8618f2038b0209705e4d5e3cd496e1d-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e8618f2038b0209705e4d5e3cd496e1d-Paper-Conference.pdf) · [Code](https://github.com/TencentCloudADP/Youtu-GraphRAG)
  Youtu-GraphRAG unifies schema-constrained extraction, a four-level knowledge tree and multi-route retrieval/reflection through a shared schema.

- **[2025-05-20 · first submission][SPLIT-RAG] Divide by Question, Conquer by Agent: SPLIT-RAG with Question-driven graph partitioning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2110/) · [PDF](https://aclanthology.org/2026.emnlp-main.2110.pdf) · [Code](https://github.com/cruiseresearchgroup/SPLIT-RAG)
  SPLIT-RAG partitions a knowledge graph by question type, activates subgraph agents and filters conflicting evidence.

- **[2025-02-16 · first submission][RAS] RAS: Retrieval-And-Structuring for Knowledge-Intensive LLM Generation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2341b14df6b4f684a30eb4e99807bea6-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/2341b14df6b4f684a30eb4e99807bea6-Paper-Conference.pdf) · [Code](https://github.com/pat-jj/RAS)
  RAS alternates retrieval planning with triple extraction, builds a query-specific graph and combines graph representations with the retrieval history for generation.

- **[2024-10-22 · first submission][Distill-SynthKG] Scaling Knowledge Graph Construction through Synthetic Data Generation and Distillation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b144c7c9d0c0e050a0d83b7b8c8734e8-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b144c7c9d0c0e050a0d83b7b8c8734e8-Paper-Conference.pdf)
  Distill-SynthKG trains an 8B model to produce decontextualized proposition/entity graphs for multi-hop retrieval.

### Evaluation, benchmarks and evidence quality

- **[2026-11 · publication month][Visual Position Bias] An Empirical Study of Position Bias in Visualized Text Retrieval** [IJCNLP-AACL 2026] [Paper](https://aclanthology.org/2026.aacl-long.259/) · [PDF](https://aclanthology.org/2026.aacl-long.259.pdf)
  Visual Position Bias compares evidence placement in text and rendered-image retrieval under common position bins.

- **[2026-10-07 · first submission][TopoGraphRAG-Bench] TopoGraphRAG-Bench: Evaluating Multimodal GraphRAG on Layout-Grounded Evidence Reasoning** [arXiv] [Paper](https://arxiv.org/abs/2610.09360) · [Code](https://github.com/RichardLRC/TopoGraphRAG-Bench)
  TopoGraphRAG-Bench constructs single-hop, bridge and multi-source synthesis questions from layout evidence units, using necessity probes to inspect evidence topology and step coverage.

- **[2026-08-25 · first submission][Agent to Blame] Who is the Agent to Blame? Localizing Faithfulness and Citation Mistakes in Agentic Deep Research** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1681/) · [PDF](https://aclanthology.org/2026.emnlp-main.1681.pdf) · [Code](https://github.com/eranhirs/who-is-the-agent-to-blame)
  Agent to Blame localizes faithfulness and citation errors in each agent’s input/output and traces final-report errors backward through logs.

- **[2026-03-01 · first submission][MC-Search] MC-Search: Evaluating and Enhancing Multimodal Agentic Search with Structured Long Reasoning Chains** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0d46e6f166d05ce51bad7fa42ad9cdd5-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0d46e6f166d05ce51bad7fa42ad9cdd5-Paper-Conference.pdf) · [Code](https://github.com/YennNing/MC-Search)
  MC-Search constructs five multimodal search-chain topologies to evaluate answers, gold-evidence coverage and step-count deviation.

- **[2025-10-28 · first submission][SynthWorlds] SynthWorlds: Controlled Parallel Worlds for Disentangling Reasoning and Knowledge in Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b213d870740582dd6af77bbdaed900c9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b213d870740582dd6af77bbdaed900c9-Paper-Conference.pdf) · [Code](https://github.com/behavioral-data/synthworlds)
  SynthWorlds creates real-name and synthetic-name parallel corpora from the same fact graph to measure familiarity-related knowledge advantages.

- **[2025-08-12 · first submission][SciRerankBench] SciRerankBench: Benchmarking Rerankers Towards Scientific Retrieval-Augmented Generation with LLMs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2613/) · [PDF](https://aclanthology.org/2026.emnlp-main.2613.pdf)
  SciRerankBench evaluates scientific candidate ranking and downstream answering separately under random, similar-unanswerable and counterfactual distractions.

- **[2025-07-02 · first submission][CompactDS] Frustratingly Simple Retrieval Improves Challenging, Reasoning-Intensive Benchmarks** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/114273bb8d7969c60ab2a97adad609e1-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/114273bb8d7969c60ab2a97adad609e1-Paper-Conference.pdf) · [Code](https://github.com/Alrope123/compactds-retrieval)
  CompactDS tests simple RAG on reasoning-intensive benchmarks using a diverse large datastore and approximate retrieval followed by stronger exact reranking.

- **[2025-06-06 · first submission][GraphRAG-Bench] When to use Graphs in RAG: A Comprehensive Analysis for Graph Retrieval-Augmented Generation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6c9e01d6cefbbf4cdd265032550e767f-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6c9e01d6cefbbf4cdd265032550e767f-Paper-Conference.pdf) · [Code](https://github.com/GraphRAG-Bench/GraphRAG-Benchmark)
  GraphRAG-Bench separates factual queries, complex reasoning, summarization and creative tasks across fiction and medical corpora to study when graph retrieval helps.

### Knowledge conflicts, clarification and faithfulness

- **[2026-11-26 · first submission][ReCon] ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.35803) · [PDF](https://arxiv.org/pdf/2611.35803v1)
  ReCon balances inter-context and context–memory conflict learning by triggering failure-trajectory branch sampling from conflict-specific absolute-advantage signals.

- **[2026-11 · publication month][CoMMA] CoMMA: Conflict-Aware Read-Time Control for Conversational Memory QA** [IJCNLP-AACL 2026] [Paper](https://aclanthology.org/2026.aacl-long.88/) · [PDF](https://aclanthology.org/2026.aacl-long.88.pdf)
  CoMMA preserves conflicting memory versions at read time and selects an answer, qualification, clarification or abstention according to intent.

- **[2026-09 · publication month][Critic–Reasoner] From Extraction to Deduction: Resolving Functional Misalignment in RAG via a Collaborative Critic-Reasoner Framework** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26et.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26et/chen26et.pdf) · [Code](https://github.com/Attention-1999/From-Extraction-to-Deduction)
  Critic–Reasoner uses a shared LLM to filter irrelevant background, mask erroneous answer spans and reason over retained evidence or parametric knowledge.

- **[2026-05-13 · first submission][RAG Attribution Graph] Why Retrieval-Augmented Generation Fails: A Graph Perspective** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.14192) · [PDF](https://arxiv.org/pdf/2605.14192v1)
  RAG-Circuit diagnoses evidence routing through internal attribution graphs and tests layer-specific attention reweighting on mixed-evidence QA.

- **[2026-04-02 · first submission][NeuRIT] Where Does Robustness Live? Neuron-Guided Adaptation for Retrieval-Augmented Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2083/) · [PDF](https://aclanthology.org/2026.emnlp-main.2083.pdf) · [Code](https://github.com/HYU-ARK-Lab/NeuRIT)
  NeuRIT uses context-relevance neuron probes to select adaptation layers and train evidence extraction.

- **[2026 · year only][GPS] GPS: Graph-guided Proactive Information Seeking in Large Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1f49b7fbd7c7afc52c1db0d4ed1a338d-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/1f49b7fbd7c7afc52c1db0d4ed1a338d-Paper-Conference.pdf) · [Code](https://github.com/lrq111/GPS)
  GPS builds a conditional reasoning DAG from rule documents and follows it to ask users for missing conditions.

- **[2025-12-09 · first submission][RAGLens] Toward Faithful Retrieval-Augmented Generation with Sparse Autoencoders** [arXiv] [Paper](https://arxiv.org/abs/2512.08892) · [PDF](https://arxiv.org/pdf/2512.08892) · [Code](https://github.com/Teddy-XiongGZ/RAGLens)
  RAGLens pools SAE features over tokens, selects features using label mutual information and fits an additive detector for unfaithful responses.

- **[2025-10-20 · first submission][Binary RAR] Train for Truth, Keep the Skills: Binary Retrieval-Augmented Reward Mitigates Hallucinations** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26a/chen26a.pdf)
  Binary RAR retrieves evidence during training and supplies binary whole-response contradiction rewards to KL-regularized online GRPO. Evaluation generation uses model parameters; retrieval belongs to the reward-verification pipeline.

- **[2025-09-26 · first submission][LUMINA] LUMINA: Detecting Hallucinations in RAG System with Context–Knowledge Signals** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f5846131aa6a72d1df3bd6d43a4a960b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f5846131aa6a72d1df3bd6d43a4a960b-Paper-Conference.pdf) · [Code](https://github.com/deeplearning-wisc/LUMINA)
  LUMINA combines sensitivity to document replacement with cross-layer prediction-convergence signals to score hallucination risk without supervised detector fitting.

- **[2025-09-17 · first submission][Linguistic Nepotism] Linguistic Nepotism: Trading-off Quality for Language Preference in Multilingual RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ki26a.html) · [PDF](https://arxiv.org/pdf/2509.13930) · [Code](https://github.com/dayeonki/lang_preference)
  Linguistic Nepotism varies a cited passage’s language under parallel evidence and a fixed statement, using citation-ID prediction to separate language, relevance and position effects on source selection.

- **[2025-06-05 · first submission][Knowledgeable-R1] Resisting Contextual Interference in RAG via Parametric-Knowledge Reinforcement** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4dbcd4ba82866fdefc7ea0d15e9a72f2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/4dbcd4ba82866fdefc7ea0d15e9a72f2-Paper-Conference.pdf) · [Code](https://github.com/lcy80366872/knowledgeable-R1)
  Parametric-Knowledge Reinforcement jointly trains query-only answers, context-conditioned answers and the retention of parametric-answer trajectories under context.

- **[2025-05-22 · first submission][ARC-JSD] Attributing Response to Context: A Jensen–Shannon Divergence Driven Mechanistic Study of Context Attribution in Retrieval-Augmented Generation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ed67dff7cb96e7e86c4d91c0d5db49bb-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ed67dff7cb96e7e86c4d91c0d5db49bb-Paper-Conference.pdf) · [Code](https://github.com/ruizheliUOA/ARC_JSD)
  ARC-JSD attributes a fixed generated response to context sentences by measuring output-distribution changes after sentence deletion.

- **[2025-04-04 · first submission][CrossRAG] Multilingual Retrieval-Augmented Generation for Knowledge-Intensive Question Answering Task** [Findings EACL 2026] [Paper](https://aclanthology.org/2026.findings-eacl.35/) · [PDF](https://aclanthology.org/2026.findings-eacl.35.pdf)
  CrossRAG retrieves across languages and translates the resulting evidence into English before answering in the query language.

- **[2025-03-20 · first submission][CK-PLUG] Parameters vs. Context: Fine-Grained Control of Knowledge Reliance in Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae82a60c5ce50b5c4d18cfe3214eb684-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae82a60c5ce50b5c4d18cfe3214eb684-Paper-Conference.pdf) · [Code](https://github.com/byronBBL/CK-PLUG)
  CK-PLUG uses entropy changes with and without retrieved context to detect knowledge conflict and control reliance on parametric versus contextual knowledge during decoding.

### Multimodal retrieval and generation

- **[2026-08-07 · first submission][ECF] Does More Retrieved Evidence Help Visual Retrieval-Augmented Generation with Diffusion Language Models?** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.07006) · [PDF](https://arxiv.org/pdf/2608.07006v1) · [Code](https://github.com/wjkuser/ECF)
  ECF uses geometry-matched blank-image controls to select additional visual evidence before a multimodal diffusion language model generates its answer.

- **[2026-06 · publication month][MR-RAG] MR-RAG: Multimodal Relevance-Aware Retrieval-Augmented Generation for Medical Visual Question Answering** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MR-RAG_Multimodal_Relevance-Aware_Retrieval-Augmented_Generation_for_Medical_Visual_Question_Answering_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_MR-RAG_Multimodal_Relevance-Aware_Retrieval-Augmented_Generation_for_Medical_Visual_Question_Answering_CVPR_2026_paper.pdf)
  MR-RAG learns to fuse image/report, image/image and question/text relevance, then biases report-to-question attention.

- **[2026-05-13 · first submission][Utility-MRAG] Utility-Oriented Visual Evidence Selection for Multimodal Retrieval-Augmented Generation** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1620/) · [PDF](https://aclanthology.org/2026.acl-long.1620.pdf) · [Code](https://github.com/Hcnaeg/utility-mrag)
  Utility-MRAG scores helpful visual evidence with a small vision model before one final generation by the main model.

- **[2026-02-25 · first submission][RobustVisRAG] RobustVisRAG: Causality-Aware Vision-Based Retrieval-Augmented Generation under Visual Degradations** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_RobustVisRAG_Causality-Aware_Vision-Based_Retrieval-Augmented_Generation_under_Visual_Degradations_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_RobustVisRAG_Causality-Aware_Vision-Based_Retrieval-Augmented_Generation_under_Visual_Degradations_CVPR_2026_paper.pdf)
  RobustVisRAG trains degradation-aware visual representations for retrieval and QA on damaged documents.

- **[2026-02-13 · first submission][VimRAG] Navigating Massive Visual Context in Retrieval-Augmented Generation via Multimodal Memory Graph** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26ip.html) · [PDF](https://arxiv.org/pdf/2602.12735) · [Code](https://github.com/Alibaba-NLP/VRAG)
  VimRAG stores subqueries, parents, summaries and visual memory in a dynamic DAG, allocates resolution by graph energy and masks selected policy updates through pruning.

- **[2026-01-30 · first submission][MAD-RAG] When RAG Hurts: Diagnosing and Mitigating Attention Distraction in Retrieval-Augmented LVLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26g.html) · [PDF](https://arxiv.org/pdf/2602.00344) · [Code](https://github.com/ubc-tea/MAD-RAG)
  MAD-RAG places the question both after the image and after retrieved text, then mixes per-layer question attention outputs to preserve visual grounding when relevant context still degrades visual QA.

- **[2026 · year only][RAG4DMC] RAG4DMC: Retrieval-Augmented Generation for Data-Level Modality Completion** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d1b4076ae067dd23bad5ac2693547a01-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/d1b4076ae067dd23bad5ac2693547a01-Paper-Conference.pdf)
  RAG4DMC aligns internal and external multimodal databases and retrieves examples to generate raw missing modalities for downstream training.

- **[2025-10-06 · first submission][GQR] Guided Query Refinement: Multimodal Hybrid Retrieval with Test-Time Optimization** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/015d6a156390d23c19d17651d60b3db6-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/015d6a156390d23c19d17651d60b3db6-Paper-Conference.pdf) · [Code](https://github.com/IBM/test-time-hybrid-retrieval)
  Guided Query Refinement uses a complementary retriever's scores to optimize the primary retriever's query representation at test time.

- **[2025-09-28 · first submission][DualFlow] Unified Multi-Modal Interactive and Reactive 3D Motion Generation via Rectified Flow** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a783b0bba6aaa9dec34aca6500d853cd-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a783b0bba6aaa9dec34aca6500d853cd-Paper-Conference.pdf)
  DualFlow retrieves motion examples using spatial, bodily and rhythmic cues and combines them with rectified flow for paired interaction and reaction generation.

- **[2025-05-20 · first submission][RAVENEA] RAVENEA: A Benchmark for Multimodal Retrieval-Augmented Visual Culture Understanding** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1f2dbafda518a76a57381548453f337a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/1f2dbafda518a76a57381548453f337a-Paper-Conference.pdf) · [Code](https://github.com/yfyuan01/RAVENEA)
  RAVENEA uses human-labelled culturally relevant image–document pairs to train multimodal retrieval and separately evaluate cultural QA and captioning.

- **[2025-05-20 · first submission][SCAN] SCAN: Semantic Document Layout Analysis for Textual and Visual Retrieval-Augmented Generation** [Findings EACL 2026] [Paper](https://aclanthology.org/2026.findings-eacl.82/) · [PDF](https://aclanthology.org/2026.findings-eacl.82.pdf)
  SCAN preserves table/figure/text relationships in coarse semantically complete image blocks, supporting both OCR-text and visual RAG.

- **[2025-04-29 · first submission][UniversalRAG] UniversalRAG: Retrieval-Augmented Generation over Corpora of Diverse Modalities and Granularities** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.177/) · [PDF](https://aclanthology.org/2026.acl-long.177.pdf) · [Code](https://github.com/wgcyeo/UniversalRAG)
  UniversalRAG routes queries to appropriate modality/granularity-specific retrieval spaces.

- **[2025-02-13 · first submission][ImageRAG] ImageRAG: Dynamic Image Retrieval for Reference-Guided Image Generation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/136729ae4b0fee25a0d28077442506da-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/136729ae4b0fee25a0d28077442506da-Paper-Conference.pdf) · [Code](https://github.com/rotem-shalev/ImageRAG)
  ImageRAG diagnoses concepts missing from an initial generated image and retrieves references to guide a second generation.

### Privacy, safety and generation constraints

- **[2026-10 · publication month][SAFER-RAG] Towards Robust Retrieval-Augmented Generation via Reliability-Aware Adaptive Evidence Selection** [Findings EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.2302/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2302.pdf)
  SAFER-RAG estimates evidence reliability from ranking behavior across query rewrites, answering from a safe set before conditional fallback.

- **[2026-09-29 · proceedings publication][AV Filter (Stealth Lens)] Through the Stealth Lens: Attention-Aware Defenses Against Poisoning in RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/choudhary26b.html) · [PDF](https://arxiv.org/pdf/2506.04390) · [Code](https://github.com/sarthak-choudhary/Stealthy_Attacks_Against_RAG)
  AV Filter uses response-to-passage normalized attention to identify unusually influential passages, iteratively removing and rescoring them within a corruption budget.

- **[2026-09-29 · proceedings publication][P3A / P2A] Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26ap.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ap/yang26ap.pdf) · [Code](https://github.com/YyyxKun/P3A)
  P3A examines the filtering effect of benign in-domain reranker training in RAG poisoning, combining rule-guided misleading passages with small character edits. It separates malicious-context retrieval from targeted incorrect-answer success. P2A retains the black-box prompt stage.

- **[2026-09-23 · first submission][SparsePay-RAG] Only Pay What You Must Spend: On-Demand Privacy Budget Payment for Differentially Private RAG** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1990/) · [PDF](https://aclanthology.org/2026.emnlp-main.1990.pdf) · [Code](https://github.com/szzhh/SparsePay-RAG)
  SparsePay-RAG spends a bounded private-generation budget only when a public-model gate requests private information.

- **[2026-08-28 · first submission][CamoDocs] CamoDocs: A Poisoning Attack Against Retrieval-Augmented Language Models Using Camouflaged Documents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.477/) · [PDF](https://aclanthology.org/2026.emnlp-main.477.pdf) · [Code](https://github.com/jaewonalive/CamoDocs)
  CamoDocs studies how camouflaged inserted documents evade RAG filtering and how evidence removal harms utility.

- **[2026-07 · publication month][HoG-GRAG] Defense Against Knowledge Poisoning Attack on GraphRAG** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-short.47/) · [PDF](https://aclanthology.org/2026.acl-short.47.pdf) · [Code](https://github.com/CyberScienceLab/HoG-GRAG)
  HoG-GRAG detects missing/ambiguous hop evidence and repairs a graph through backtracking and minimal support insertion.

- **[2026-05-21 · first submission][RADAR] RADAR: Defending RAG Dynamically against Retrieval Corruption** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26cw.html) · [PDF](https://arxiv.org/pdf/2605.22041) · [Code](https://github.com/Etherealllllll/RADAR_code)
  RADAR selects retrieved evidence with an NLI consistency graph and minimum cut, carrying a previous-answer memory node across retrieval times.

- **[2026-02-04 · first submission][SDAG] Addressing Corpus Knowledge Poisoning Attacks on RAG Using Sparse Attention** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1399/) · [PDF](https://aclanthology.org/2026.emnlp-main.1399.pdf) · [Code](https://github.com/sagie-dekel/Sparse-Document-Attention-RAG)
  SDAG blocks document-to-document attention while allowing the question and generation to read all documents.

- **[2026 · year only][Pisces] Pisces: Cryptography-based Private Retrieval-Augmented Generation with Dual-Path Retrieval** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6529ad2d7e2cf7bbc76785684b794d57-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6529ad2d7e2cf7bbc76785684b794d57-Paper-Conference.pdf) · [Code](https://github.com/liang-xiaojian/Pisces)
  Pisces combines private semantic and BM25 retrieval under a two-party semi-honest protocol.

- **[2026 · year only][FHE-Coder] FHE-Coder: Benchmarking Secure Agentic Code Generation for Fully Homomorphic Encryption** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/837bc5db12f3d394d220815a7687340c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/837bc5db12f3d394d220815a7687340c-Paper-Conference.pdf)
  FHE-Coder combines security-parameter estimation, API retrieval and compilation/function/security feedback to constrain fully homomorphic encryption code generation.

- **[2025-12-01 · first submission][EPD] Ensemble Privacy Defense for Knowledge-Intensive LLMs against Membership Inference Attacks** [Findings of EACL 2026] [Paper](https://aclanthology.org/2026.findings-eacl.145/) · [PDF](https://aclanthology.org/2026.findings-eacl.145.pdf) · [Code](https://github.com/RageFu2004/Ensemble-Privacy-Defense)
  EPD combines target-model and base-model evidence through an external judge to reduce membership-inference success against knowledge-intensive models.

- **[2025-10-21 · first submission][RESCUE] RESCUE: Retrieval Augmented Secure Code Generation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7eb9349690db0925a9fb09dbe2ee7cf0-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7eb9349690db0925a9fb09dbe2ee7cf0-Paper-Conference.pdf) · [Code](https://github.com/steven1518/RESCUE)
  RESCUE retrieves security guidance and sliced secure-code examples to guide code generation and repair.

- **[2025-10-08 · first submission][DP-SynRAG] Differentially Private Synthetic Text Generation for Retrieval-Augmented Generation (RAG)** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.62/) · [PDF](https://aclanthology.org/2026.findings-acl.62.pdf)
  DP-SynRAG releases a differentially private synthetic corpus that can support repeated retrieval and answering.

- **[2025-09-29 · first submission][TTS] Incentive-Aligned Multi-Source LLM Summaries** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cba5f2c37ed6599fb9338e470a05e05a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/cba5f2c37ed6599fb9338e470a05e05a-Paper-Conference.pdf) · [Code](https://github.com/jeffjiang1204/incentive-aligned-multi-source-LLM-summaries)
  TTS excludes each source from its own scoring-claim construction, then filters sources by agreement beyond chance before summarizing.

- **[2025-08-24 · first submission][GraphRAG Privacy] Exposing Privacy Risks in Graph Retrieval-Augmented Generation** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.899/) · [PDF](https://aclanthology.org/2026.findings-acl.899.pdf) · [Code](https://github.com/liule66/ACL26-GraphRAG-Privacy)
  Graph-based RAG exposes graph entities, relations and descriptions as additional objects of black-box knowledge extraction.

- **[2025-08-08 · first submission][ABack] Adaptive Backtracking for Privacy Protection in Large Language Models** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.1857/) · [PDF](https://aclanthology.org/2026.findings-acl.1857.pdf)
  ABack detects emerging private-content disclosure during generation and rewrites a short preceding span.

- **[2025-07-31 · first submission][Knowledge Asymmetry] Fine-Grained Privacy Extraction from Retrieval-Augmented Generation Systems by Exploiting Knowledge Asymmetry** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/dc0397f6e6269018ebb8d5b56595ad90-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/dc0397f6e6269018ebb8d5b56595ad90-Paper-Conference.pdf)
  Knowledge-asymmetry extraction contrasts sentence-level answers from a RAG target and a base LLM to identify response segments originating in the private knowledge base.

- **[2025-05-21 · first submission][IKEA / Silent Leaks] Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2974844555dc383ea16c5f35833c7a57-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/2974844555dc383ea16c5f35833c7a57-Paper-Conference.pdf)
  Silent Leaks explores a RAG knowledge base through ordinary-looking questions and semantic anchors.

### Dynamic knowledge and continual evaluation

- **[2026-11-17 · first submission][BRIDGE] RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn’t** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.22179) · [PDF](https://arxiv.org/pdf/2611.22179) · [Code](https://github.com/Jingyu6/rag-in-a-trenchcoat)
  BRIDGE establishes a minimal baseline with sequential observation notes, sparse/dense retrieval and chronological presentation to test the gap between recalling information and applying it.

- **[2026-09-20 · first submission][Q-TIE] Q-TIE: A Lightweight and Generalizable Re-ranking Framework for Temporal Information Retrieval** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2611/) · [PDF](https://aclanthology.org/2026.emnlp-main.2611.pdf)
  Q-TIE extracts query time windows with a 0.6B model and fuses temporal proximity with semantic retrieval scores through a product of experts.

- **[2026-09-17 · first submission][SELF-INDEX] Self-Evolving Search Index** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.19656) · [PDF](https://arxiv.org/pdf/2609.19656v1) · [Code](https://github.com/augustinLib/Self-Index)
  SELF-INDEX keeps the retriever and source text fixed while diagnosing co-retrieved keys and iteratively rewriting and validating index keys.

- **[2026-09-10 · first submission][VikingRAG] VikingRAG: Accurate and Token-efficient Retrieval-augmented Generation over Structured Documents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.11390) · [PDF](https://arxiv.org/pdf/2609.11390v2) · [Code](https://github.com/rucdatascience/VikingRAG)
  VikingRAG navigates structured documents through URI hierarchies and converts historical multi-turn retrieval traces into query-activated experience edges.

- **[2026-08-26 · first submission][Evidence Utility] Assessing the Downstream Utility of Evidence-Aware Retrieval in RAG** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.26379) · [PDF](https://arxiv.org/pdf/2608.26379v1)
  Evidence Utility uses random controls, cross-retriever selection and fixed-length evidence interventions to test whether evidence-aware retrieval metrics predict downstream answers.

- **[2026-08-03 · first submission][CoEvo-Mem] CoEvo-Mem: Co-Evolving Retrieval Policy and Memory Bank for LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.01739) · [PDF](https://arxiv.org/pdf/2608.01739)
  CoEvo-Mem freezes the answer LLM while alternating sparse/dense routing and utility-valued relational-memory updates to connect reading and writing feedback.

- **[2026-05-31 · first submission][ExpWeaver] ExpWeaver: LLM Agents Learn from Experience via Latent RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf)
  ExpWeaver encodes experience summaries as final-layer LLM vectors, retrieves at each decoding step and fuses the selected set through aggregation and gated residuals for generation and ranking.

- **[2026-04-06 · first submission][Chronos] RAG or Learning? Understanding the Limits of LLM Adaptation under Continuous Knowledge Drift in the Real World** [Findings ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.546/) · [PDF](https://aclanthology.org/2026.findings-acl.546.pdf) · [Code](https://github.com/hbing-l/chronos)
  Chronos organizes timestamped quadruples into evolving event graphs, reconstructing history and entity trajectories for temporal QA.

- **[2026 · year only][ChronoPlay] ChronoPlay: A Framework for Modeling Dual Dynamics and Authenticity in Game RAG Benchmarks** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/78abb5f1206ca54c375084223de9c2ef-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/78abb5f1206ca54c375084223de9c2ef-Paper-Conference.pdf) · [Code](https://github.com/hly1998/ChronoPlay)
  ChronoPlay maintains RAG benchmark slices that track changing game knowledge and shifting player interests.

- **[2025-05-21 · first submission][METEORA] Ranking Free RAG: Replacing Re-ranking with Selection in RAG for Sensitive Domains** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/saxena26a.html) · [PDF](https://arxiv.org/pdf/2505.16014) · [Code](https://github.com/YashSaxena21/METEORA)
  METEORA learns query-specific retrieval rationales, selects evidence through rationale embeddings and an adaptive elbow, then filters chunks with the same rationales.

### Video, speech and streaming evidence

- **[2026-11-11 · first submission][VTG-RAG] VTG-RAG: Long-Video Reasoning via Query-Adaptive Coarse-to-Fine Sampling and Temporal Graph Retrieval** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.18746) · [PDF](https://arxiv.org/pdf/2611.18746v1)
  VTG-RAG first selects query-relevant video segments, builds a temporal multimodal graph, retrieves across frames/text/graph and compresses evidence into working memory for a second retrieval round.

- **[2026-09-29 · proceedings publication][VideoTrace-R1] VideoTrace-R1: Long Video-based Retrieval-Augmented Generation via Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cao26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26m/cao26m.pdf)
  VideoTrace-R1 indexes ordered video-event chains as TRT primitives, using them separately for training rewards and retrieved context for frozen models.

- **[2026-06-11 · first submission][CARVE / V-RAGBench] Rethinking RAG in Long Videos: What to Retrieve and How to Use It?** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.13141) · [PDF](https://arxiv.org/pdf/2606.13141v2)
  CARVE chooses visual/textual and frame/segment representations for each video chunk, then carries the winning configuration into generation. V-RAGBench separates retrieval from answering using long-video evidence checks.

- **[2026-04-14 · first submission][MoshiRAG] MoshiRAG: Asynchronous Knowledge Retrieval for Full-Duplex Speech Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chien26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chien26b/chien26b.pdf) · [Code](https://github.com/kyutai-labs/moshi-rag)
  MoshiRAG predicts retrieval triggers during full-duplex speech generation,asynchronously obtains reference text and streams it into model inputs. It uses the interval between response onset and informative keywords to incorporate external knowledge.

- **[2026-04-06 · first submission][G2F-RAG] Graph-to-Frame RAG: Visual-Space Knowledge Fusion for Training-Free and Auditable Video Reasoning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.pdf)
  G2F-RAG renders a compact retrieved video-knowledge subgraph as one visual frame and routes difficult questions to that augmented input.

- **[2026-03-28 · first submission][SceneBench / Scene-RAG] Seeing the Scene Matters: Revealing Forgetting in Video Understanding Models with a Scene-Aware Long-Video Benchmark** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.pdf)
  SceneBench tests scene-level long-range video understanding, while Scene-RAG adds aligned visual/audio scene memory.

- **[2026-01-20 · first submission][Hierarchical Long Video Understanding with Audiovisual Entity Cohesion and Agentic Search] Hierarchical Long Video Understanding with Audiovisual Entity Cohesion and Agentic Search** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yin_Hierarchical_Long_Video_Understanding_with_Audiovisual_Entity_Cohesion_and_Agentic_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yin_Hierarchical_Long_Video_Understanding_with_Audiovisual_Entity_Cohesion_and_Agentic_CVPR_2026_paper.pdf)
  Hierarchical audiovisual retrieval consolidates cross-clip entities through speakers and indexes global, scene, clip and entity information.

- **[2026 · year only][StreamRAG] StreamRAG: Enhancing Real-Time Video Understanding with Retrieval Augmentation** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xie_StreamRAG_Enhancing_Real-Time_Video_Understanding_with_Retrieval_Augmentation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xie_StreamRAG_Enhancing_Real-Time_Video_Understanding_with_Retrieval_Augmentation_CVPR_2026_paper.pdf)
  StreamRAG detects event boundaries in arrived video, validates and reuses previous caption prefixes, and chooses historical knowledge injection according to query recency.

- **[2025-10-02 · first submission][Stream RAG] Stream RAG: Instant and Accurate Spoken Dialogue Systems with Streaming Tool Usage** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/arora26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/arora26a/arora26a.pdf)
  Stream RAG predicts and schedules retrieval before a user finishes speaking, overlapping tool delay with speech.

### Domain-specific knowledge units

- **[2026 · year only][Reaction-Thinker] Towards Knowledge‑and‑Data‑Driven Organic Reaction Prediction: RAG‑Enhanced and Reasoning‑Powered Hybrid System with LLMs** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/788eacd23404e97282e465be89cf7a99-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/788eacd23404e97282e465be89cf7a99-Paper-Conference.pdf) · [Code](https://github.com/GuliGuli-Boom/Reaction-Thinker)
  Reaction-Thinker routes organic-reaction inputs to a retrieval-based predictor or an SFT/GRPO reasoning predictor according to the availability of similar examples.

- **[2025-10-12 · first submission][PRISM] PRISM: Enhancing PRotein Inverse Folding through Fine- Grained Retrieval on Structure-Sequence Multimodal Representations** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fb3e5143caec480036c43b063e1a55a1-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/fb3e5143caec480036c43b063e1a55a1-Paper-Conference.pdf)
  PRISM retrieves residue-neighborhood structure/sequence representations to improve protein inverse folding through mixed self- and cross-attention.

- **[2025-10-06 · first submission][Aria] Aria: an Agent for Retrieval and Iterative Auto-Formalization via Dependency Graph** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/13d08d8dee96cacff8ccac07d512bf2e-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/13d08d8dee96cacff8ccac07d512bf2e-Paper-Conference.pdf)
  Aria decomposes concepts through Mathlib retrieval and dependency graphs, synthesizes Lean statements bottom-up and retrieves term definitions for semantic checking.

### Process supervision and retrieval credit

- **[2026-10-29 · first submission][On-policy State Training] Retrieving from Your Own Mistakes: On-Policy Training of Embedding Models for Multi-Hop Retrieval-Augmented Generation** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.40409) · [PDF](https://arxiv.org/pdf/2610.40409v1) · [Code](https://github.com/yausankit/on-policy-state-training)
  On-policy retriever training exposes the query encoder to states reached after its own errors, closing part of the gap between gold evidence histories and deployment.

- **[2026-10 · publication month][CRAFT] Does Faithfulness-Guided Alignment Hurt Accuracy? Unlocking Accurate and Faithful Post-Retrieval Reasoning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1447/) · [PDF](https://aclanthology.org/2026.emnlp-main.1447.pdf)
  CRAFT structures post-retrieval responses into plan, gold_docs, reason and answer fields and trains them with format, citation, answer and semantic-audit rewards.


[![Track total reward and individual audit components separately](assets/figures/faithful-post-retrieval-fig-03.png)](assets/figures/faithful-post-retrieval-fig-03.png)

**Track total reward and individual audit components separately.** CRAFT Figure3 retains four training panels for0.5B,1.5B,3B and7B models. The left axis reports total reward and the right axis its format,support-document,faithfulness and answer components. With the CRAFTv1 template fixed, compare component dynamics across model scales.

Figure 3 · Yu Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1447/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-29 · first submission][BRIDGE] BRIDGE: Bilevel Retrieval-Credit-Aware Agentic Reinforcement Learning** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.36505) · [PDF](https://arxiv.org/pdf/2609.36505)
  BRIDGE couples retrieval and search-agent learning through bilevel optimization, adapting retrieval before policy updates and combining answer likelihood with outcome rewards.

- **[2026-07 · publication month][Eval-RAR] Eval-RAR: Evaluation-Driven Retrieval-Augmented Reasoning via Reinforcement Learning** [Findings ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.189/) · [PDF](https://aclanthology.org/2026.findings-acl.189.pdf)
  Eval-RAR adds an explicit evaluation after each search and supplies answer-hit feedback when the final answer is wrong.

- **[2025-08-31 · first submission][EviNoteRAG] EviNoteRAG: Enhancing RAG Models via Quality-Augmented Evidence Notes** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2108/) · [PDF](https://aclanthology.org/2026.emnlp-main.2108.pdf)
  EviNoteRAG inserts evidence notes into a retrieval trajectory and rewards their support for the reference answer.

- **[2025-05-27 · first submission][RioRAG] Reinforced Informativeness Optimization for Long-Form Retrieval-Augmented Generation** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.612/) · [PDF](https://aclanthology.org/2026.acl-long.612.pdf) · [Code](https://github.com/RUCAIBox/RioRAG)
  RIO-RAG uses information-nugget coverage from live web evidence to train concise, information-rich long-form answers.

### Retriever training and alignment

- **[2026-10-26 · first submission][ACARe] ACARE: Agent-Context-Aware Reranker for Iterative Search** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.35840) · [PDF](https://arxiv.org/pdf/2610.35840v1)
  ACARe gives a reranker the original goal and current search reasoning, restoring intent omitted from a subquery.

- **[2026-04-29 · first submission][RRK] Efficient Listwise Reranking with Compressed Document Representations** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1336/) · [PDF](https://aclanthology.org/2026.emnlp-main.1336.pdf)
  RRK performs listwise reranking directly over compressed document representations.

- **[2026-02-21 · first submission][CoRAG] Rethinking Retrieval-Augmented Generation as a Cooperative Decision-Making Problem** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.2157/) · [PDF](https://aclanthology.org/2026.findings-acl.2157.pdf) · [Code](https://github.com/CoderrrSong/CoRAG)
  CoRAG jointly adapts reranking and reading through a shared answer reward.

- **[2026-02-03 · first submission][BAR-RAG] Rethinking the Reranker: Boundary-Aware Evidence Selection for Robust Retrieval-Augmented Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/sun26p.html) · [PDF](https://arxiv.org/pdf/2602.03689) · [Code](https://github.com/GasolSun36/BAR-RAG)
  BAR-RAG trains a selector to construct challenging evidence for generator training, then discards that selector for ordinary retrieval-time inference.

- **[2026-01-17 · first submission][Agentic-R] Agentic-R: Learning to Retrieve for Agentic Search** [Findings ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.785/) · [PDF](https://aclanthology.org/2026.findings-acl.785.pdf) · [Code](https://github.com/8421BCD/Agentic-R)
  Agentic-R alternates retriever and search-agent training using relevance and continuation success after evidence replacement.

- **[2025-11-20 · first submission][ARK] ARK: Answer-Centric Retriever Tuning via KG-augmented Curriculum Learning** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.371/) · [PDF](https://aclanthology.org/2026.acl-long.371.pdf) · [Code](https://github.com/valleysprings/ARK)
  ARK selects answer-aligned retrieval positives and trains a retriever through a knowledge-graph curriculum.

- **[2025-05-16 · first submission][DRAGON] DRAGON: Domain-specific Robust Automatic Data Generation for RAG Optimization** [Findings EACL 2026] [Paper](https://aclanthology.org/2026.findings-eacl.56/) · [PDF](https://aclanthology.org/2026.findings-eacl.56.pdf)
  DRAGON synthesizes domain retrieval training data across logical complexity and evidence completeness using question/answer/clue/source-sentence mappings.

### Process rewards and retrieval credit

- **[2026-01-29 · first submission][JADE] JADE: Bridging the Strategic-Operational Gap in Dynamic Agentic RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26gh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gh/chen26gh.pdf) · [Code](https://github.com/chenyiqun/JADE)
  JADE jointly trains a workflow planner and role-conditioned executors on one shared LLM for dynamic retrieval-augmented QA.

