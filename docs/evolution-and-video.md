[Papers](../README.md)

# From fixed retrieval to index evolution and streaming video

Updating may mean reselecting evidence, rewriting current-task memory, changing index keys, training model parameters or adding arriving video. These six methods change different states under different feedback permissions. Version and formal publication records remain separate.

## State, feedback and access

| Work | State changed | Feedback/supervision | Main experiments | Interpretation conditions |
| --- | --- | --- | --- | --- |
| [RAG, Lewis et al.](https://arxiv.org/abs/2005.11401) | Query encoder and BART tuned; index/document encoder frozen | Marginal task-answer likelihood; DPR initialization already has retrieval supervision | Four open QA datasets, generation/FEVER, retriever ablations and index replacement for 82 changed offices | RAG-Token mixes a fixed top-k set rather than searching per token; no task-document labels does not mean no retrieval supervision |
| [SELF-INDEX](https://arxiv.org/abs/2609.19656) | Document retrieval keys rewritten while model/source text stay fixed | Co-retrieval diagnosis, model validation and simulated queries | BRIGHT/table retrieval, search agents, memory applications, validation ablations and offline costs | Held-out evaluation queries do not ensure unbiased simulations or monotonic future-task improvement |
| [SE-Search](https://arxiv.org/abs/2603.03293) | Search-policy RL and current-task memory | Answer F1, memory answer-string CEM, atomic-query and format rewards | Seven QA datasets, matched retrieval, incremental components, search count and scale | Current-task memory is not a cross-task experience database; answer coverage is not evidence sufficiency or marginal causal retrieval credit |
| [CARVE/V-RAGBench](https://arxiv.org/abs/2606.13141) | Per-chunk modality/granularity selection passed to generation | No task-specific training; pretrained embeddings/reranking and model-filtered benchmark | 216 long videos/2,100 questions; retrieval/ranking and answers separate; routing/configuration ablations | Within-video retrieval; four representations, captions and multimodal reranking still cost resources; uniqueness checks have bounded coverage |
| [VTG-RAG](https://arxiv.org/abs/2611.18746) | Query-relevant clips selected before graph construction; memory guides further retrieval | Similarity rules, captions/ASR/extraction and iterative generation | Video-MME/LongVideoBench, matched answer-frame counts and three component controls | Text sources differ; subtitle-free still uses ASR; timestamp filtering alone does not exclude all future information |
| [StreamRAG](https://openaccess.thecvf.com/content/CVPR2026/html/Xie_StreamRAG_Enhancing_Real-Time_Video_Understanding_with_Retrieval_Augmentation_CVPR_2026_paper.html) | Arrived events enter a caption database; query recency selects history | Frame-similarity boundaries, caption-confidence checks and model recency scores | OVO/StreamingBench, SES/KEA/DKI, prefix reuse and latency | Text-prefix reuse differs from old visual-KV reuse; offline full-video and online-prefix access differ; full-response timeliness remains separate |

## Separate model, index and task-memory learning

Original RAG tunes the query encoder/generator by task likelihood. SELF-INDEX diagnoses and validates nonparametric key changes. SE-Search uses GRPO to improve search trajectories. Index keys differ from source evidence, and task memory differs from a persistent skill. A combined system needs explicit cross-query persistence, update timing and error rollback rules.

SELF-INDEX's main setup optimizes with simulated queries and excludes evaluation queries. This tests transfer outside those evaluation queries, not lifelong learning from real user traffic. Its appendix accounts for simulation, diagnosis, rewriting, validation and rejected proposals. Online API cost excludes index optimization, retrieval services and evaluation; deployment should amortize them over query volume.

SE-Search memory rewards check reference-answer strings. Query rewards encourage fewer or additional searches according to final correctness; GRPO uses the combined trajectory score. This provides richer feedback than terminal EM while leaving the effect of deleting a particular retrieval unmeasured. The [process-reward comparison](protocol-comparison.md) uses the same distinction.

## Test video evidence necessity and representation separately

V-RAGBench removes questions answerable without video or from alternative chunks, with independent human spot checks. Version 2 reports 577 QA answerability checks, 10,206 nonevidence-window/query checks and 2,648 same-video query-pair deduplication checks. These are different counting units. The 97.1% unanswerable nonevidence-window result does not establish unique evidence for every question/model. Removing repeated events clarifies retrieval measurement while changing real-world video coverage.

CARVE reranks four representation routes with configuration labels and supplies only the best representation of each chunk to the reader. Gains can come from both which chunk is retrieved and how it is read. Fixed-recalled-chunk query-routing controls help isolate the second factor. Multiroute indexing, visual descriptions, reranking and generation require separate cost accounts.

VTG-RAG truncates timestamped documents only when a query cutoff exists; LongVideoBench uses the complete video. Merged entities or summaries may already encode later information, so document filtering does not guarantee temporal causality throughout the pipeline. Large-model gains at 24 frames are 2.40 and 1.19 points. Systems with different text sources test the complete pipeline, leaving graph-only attribution conditional.

StreamRAG restricts input to arrived frames, but event detection, captions, probability checks and retrieval all add delay. Table 3 trades faster operation at greater prefix reuse for lower accuracy. Those component numbers do not establish sustained-stream backlog, throughput or complete-answer p95 latency.

## Matched experiments that distinguish update mechanisms

Fix the retriever, original text and generator. Compare no index changes, one offline rewrite and iterative-feedback rewrites across real/simulated and stationary/drifting queries. Retain failed/rejected changes and measure old-task regressions, index growth, rollback success and amortized cost. This separates additional generation, simulation fit and accumulating index experience.

For video, independently fix visible frames, preprocessing-accessible frames and answer-input frames, then control ASR, official subtitles and caption sources. Compare fixed versus per-chunk representations on the same evidence, followed by prefix-only tests of graph fusion, event updates and temporal filtering. These controls separate representation gains, extra information and time consistency.

[Papers](../README.md) · [Structured index](../data/papers.json) · [Dynamic benchmarks and privacy](privacy-and-dynamics.md)
