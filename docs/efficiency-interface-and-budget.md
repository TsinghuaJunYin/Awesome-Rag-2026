[Papers](../README.md)

# Cost interfaces for compression, indexing and KV recomputation

## CORE-RAG

**[Less Is More: Elevating RAG via Performance-Driven Context Compression](https://proceedings.mlr.press/v306/cui26i.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cui26i/cui26i.pdf) · [Code](https://github.com/ziqiangcui/CORE-RAG-ICML26)

Authors: Ziqiang Cui, Yunpeng Weng, Xing Tang, Peiyang Liu, Shiwei Li, Bowei He, Jiamin Chen, Yansen Zhang, Xiuqiang He, Rui Zhang, Chen Ma.

**Mechanism.** CORE-RAG learns a query-conditioned textual compressor using downstream frozen-reader answer quality.

**Training and operation.** DeepSeek-V3 teacher summaries initialize a small compressor. SFT retains summaries improving reader performance and uses empty summaries when a previously correct no-summary answer worsens; other cases are discarded. GRPO then optimizes reader EM plus alpha times token F1, keeping the reader fixed. Main models are Qwen2.5-1.5B compressor and Qwen2.5-14B reader. Greedy inference supplies a short summary before answering.

**Experiments and metrics.** 2018-12-20 Wikipedia is split into nonoverlapping 100-word passages; NQ uses DPR, TriviaQA DPR/BM25 and Hotpot/2Wiki MS-MARCO Contriever. NQ/Trivia use test sets, Hotpot/2Wiki development sets. Training uses five passages and tests five/ten, reader transfer and NQ-to-Hotpot transfer. With ten passages, mean EM gains 3.3125 points while summary tokens total 170 versus 5,855 raw evidence tokens across four dataset averages. SFT and RL each use two epochs; RL uses eight H20s, batch 256, five rollouts and validation-tuned alpha. LongBench and randomized-noise tests are separate.

**Comparison conditions.** Task-score preservation does not mean lossless text or per-example faithfulness. NQ-to-Hotpot transfer EM 32.15 is below full-context 32.99. Random irrelevant passages test distraction, not adaptive poisoning. Evidence-token counts exclude few-shot examples, question and instructions; the compressor also reads and generates tokens. Appendix B explains efficiency but provides no measured inference-latency table. Filtered training counts and independent-seed uncertainty are unspecified. Open-ended reward extensions are proposals.

**Version.** The proceedings PDF and PMLR record list eleven authors. Conference dates are July 6–11; formal volume publication is September 29, 2026. First-submission date is unspecified. The repository also uses the earlier CORE: Lossless Compression for Retrieval-Augmented LLMs via Reinforcement Learning label.

The scientific description follows ICML 2026 proceedings, sections 3–4, PDF pages 3–9, Tables 1–4; Appendices B/C and D.1/D.2, pages 13–14.

## SeRAG

**[Token-Free Hierarchical Indexing for RAG beyond LLM-based Summarization](https://proceedings.mlr.press/v306/wei26ae.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wei26ae/wei26ae.pdf) · [Code](https://github.com/weiyifan1023/SeRAG)

Authors: Yifan Wei, Dan Yuan, Xiaoyan Yu, Angsheng Li.

**Mechanism.** SeRAG replaces recursive textual community summaries with structural-entropy hierarchy and weighted vector aggregation.

**Training and operation.** Semantic k-neighbor, shared-entity and sequential-distance graph layers receive weights 0.45/0.45/0.10. A two-dimensional entropy hierarchy supplies localized structural weights for normalized community embeddings. Online LLM pseudo-document expansion augments the query. Coarse/fine scores combine 0.4/0.6, with entity bonuses, threshold 0.85 and ten candidate communities per level. No community-summary text is generated.

**Experiments and metrics.** Three benchmarks each sample 1,000 validation questions and pool their supporting/distractor passages. all-MiniLM-L6-v2 and GPT-4o-mini are common embedding/reader/judge models; main retrieval budget is three units. Hotpot string/judge accuracy is 63.4/63.9, 2Wiki 64.4/61.5, MuSiQue 29.7/32.1. On 2Wiki, no-self-query gives 63.6/60.3, semantic-only 61.3/59.2 and single-layer 44.9/43.6. Index/retrieval time is 572.17/1.093 seconds versus RAPTOR 1,323.57/0.062; reported prompt/completion use is 0.38M/0.08M. Hardware is RTX4090D/Xeon6426Y.

**Comparison conditions.** String accuracy measures gold-answer containment, not EM. MuSiQue judge accuracy 32.1 is below HippoRAG2 32.6. Token-free describes community consolidation; online query expansion and answering consume tokens. Same unit count does not guarantee equal context tokens, and the pooled corpus is not full Wikipedia. Entropy defines an objective; global-optimum computation and factual correctness do not follow automatically. Entity extraction details, large-corpus scaling and independent-seed uncertainty need further specification.

**Version.** Formal PMLR metadata and proceedings first page list Yifan Wei, Dan Yuan, Xiaoyan Yu and Angsheng Li. First-submission date is unspecified; September 29, 2026 is the volume publication date.

**Authors and versions.** The PMLR Software link identifies weiyifan1023/SeRAG; the paper’s shorter github.com/SeRAG text is retained in the source-version record.

The scientific description follows ICML 2026 proceedings, sections 2–4, PDF pages 2–8, Equations 1–13 and Tables 1–3; Appendix A, pages 12–14, prompts, hardware, hyperparameters and no-self-query controls.

## ProphetKV

**[ProphetKV: User-Query-Driven Selective Recomputation for Efficient KV Cache Reuse in Retrieval-Augmented Generation](https://proceedings.mlr.press/v306/wang26y.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26y/wang26y.pdf)

Authors: Shihao Wang, Jiahao Chen, Yanqi Pan, Hao Huang, Yichen Hao, Xiangyu Zou, Wen Xia, Chongyang Qiu, Wentao Zhang, Pengfei Wang.

**Mechanism.** ProphetKV uses query-to-context attention across layers to prioritize selective recomputation of independently cached document KV states.

**Training and operation.** Stage I forwards only the terminal query against cached context and averages query attention over heads, query tokens and layers. The resulting score selects one shared token subset for full-depth Stage II recomputation. The value-function derivation uses query attention as a proxy for decoding attention and assumes recomputed states approximate full-prefill values. No fine-tuning is required.

**Experiments and metrics.** Llama3.1-8B, Qwen2.5-14B and thinking Qwen3-14B use 512-token chunks, RULER 8k plus 4k/16k extensions, and LongBench. At 20% recomputation, Llama RULER mean is 84.71 versus full 88.82; LongBench is 50.80 versus 50.19. Qwen2.5 values are 88.60/90.28 and 53.43/54.86. Batch-one H100 Llama16k TTFT is 1.13 seconds versus full5.23, EPIC1.08 and CacheBlend1.29. Stage I/II is 0.050/1.082 seconds; sampled peak memory is 27.8 GiB versus full51.2. Selection, depth fusion, context and chunk controls are separate.

**Comparison conditions.** Mean task-score retention differs from identical answers or factuality guarantees. Stage I adds work, and EPIC is faster in the cited TTFT cells. Query-last layout and proxy-attention assumptions constrain interpretation. Oracle-selection diagnostics run full and naive forwards to obtain privileged scores and are distinct from practical inference. HuggingFace eager-attention timings do not establish the same ratios with optimized kernels, concurrency, cache construction or transfers. Missing Qwen3 repeat-heavy tasks and Qwen2.5 over-limit/OOM cases are excluded explicitly. No verified author code entry is supplied by the reviewed sources.

**Version.** Proceedings first-page authors match PMLR metadata, with Shihao Wang and Jiahao Chen marked equal contribution. First-submission date is unspecified.

The scientific description follows ICML 2026 proceedings, sections 3–5, PDF pages 3–8, Equations 1–7 and Tables 1–2; Appendix E/F, pages 17–18, memory, latency breakdown, complete TTFT and task exclusions.

## Compare under fixed conditions

CORE changes reader evidence text, SeRAG changes hierarchical index aggregation, and ProphetKV changes computation over an existing cache. Match questions, corpus, reader and complete-answer quality, then itemize training/index updates, compressor input/output, query expansion, retrieval, cache recomputation, prefill and decoding. Token retention, summary-free indexing and 20% KV recomputation use different denominators.

## Data and experiment protocols

| Method | Input/output and source | Samples, split and generalization | Metrics, baselines and budget | Official entry and access conditions |
| --- | --- | --- | --- | --- |
| CORE-RAG | Question and 2018-Wiki passages to summary to answer; 100 words/passage | Four QA tasks; NQ/Trivia test and Hotpot/2Wiki dev; validation-tuned alpha; filtered training count unspecified; reader/dataset transfer separate | EM/F1, evidence tokens; five-passage training to ten-passage evaluation; frozen14B and1.5B compressor; token table excludes few-shot examples | [Paper](https://proceedings.mlr.press/v306/cui26i.html) · [Author code](https://github.com/ziqiangcui/CORE-RAG-ICML26); dataset-owner terms apply; source version/license checked separately |
| SeRAG | Pooled supporting/distractor passages to entropy hierarchy to retrieved passages to answer | 1,000 validation questions per dataset across three benchmarks; not full Wikipedia; independent seeds unspecified | Answer containment/model judgment; common MiniLM/GPT-4o-mini, three evidence units; separate index/retrieval seconds | [Paper](https://proceedings.mlr.press/v306/wei26ae.html) · [Author code](https://github.com/weiyifan1023/SeRAG); consult repository and dataset terms |
| ProphetKV | Independent512-token document KV and terminal query to recomputed KV to answer | RULER4k/8k/16k and original/extended LongBench distinguished; over-limit/repetitive-output exclusions | Task scores, TTFT and GiB; common20% recomputation; H100 batch-one timings; full/EPIC/CacheBlend/KVShare controls | [Paper](https://proceedings.mlr.press/v306/wang26y.html); reviewed sources provide no verified author-code entry |

All three are ICML2026 proceedings studies. The conference took place in July and the PMLR volume was published on2026-09-29. Open bodies, implementation sources, fixed commits and runtime environments are separate resources.
