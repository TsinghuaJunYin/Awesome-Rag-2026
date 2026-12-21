[Papers](../README.md)

# Working memory, training evidence and cross-request caching

## HGMem

**[HGMem: Hypergraph-based Working Memory to Improve Multi-step RAG for Long-Context Complex Relational Modeling](https://proceedings.mlr.press/v306/zhou26bk.html)** · ICML 2026 · [PDF](https://iris-backend.cuhk.edu.hk/ws/portalfiles/portal/718615224/icml2026_camera-ready.pdf) · [Code](https://github.com/Encyclomen/HGMem)

Authors: Chulun Zhou, Chunkang Zhang, Guoxin Yu, Fandong Meng, Jie Zhou, Wai Lam, Mo Yu.

**Mechanism.** HGMem maintains query-specific hypergraph working memory whose descriptions and entity sets evolve across retrieval steps.

**Training and operation.** GPT-4o/LightRAG builds a query-independent entity graph from 200-token chunks with 50-token overlap; BGE-M3 embeds nodes, relations and chunks. Online local investigation searches memory-anchor neighborhoods, while global exploration searches outside remembered entities. LLM update, insertion and merging revise hyperedges, combining entity sets and descriptions. Final answering reads memory and associated original chunks. Main limits are three steps, twenty entities per subquery, five relations per entity, ten chunks per retrieval and fifty aggregated chunks.

**Experiments and metrics.** LongBench-V2-derived financial/government/legal data contain 20/22/7 documents and 100/98/55 generated queries. NarrativeQA uses ten books/100 questions, NoCha four books/126, Prelude five books/135. GPT-4o and Qwen2.5-32B use common graphs and step/chunk constraints. Qwen NarrativeQA/NoCha/Prelude accuracy is 51.00/70.63/62.22 versus no-merging43.00/61.11/57.78. Generative comprehensiveness/diversity and NarrativeQA entailment use GPT-4o judges. A 120-query human categorization has kappa 0.88.

**Comparison conditions.** A merged hyperedge is a model-produced proposition, not a verified relation. Primitive-query subsets can worsen with merging. Sampled books and generated global questions do not establish full-benchmark coverage. Online NarrativeQA cost is reported as4,436.43 tokens/15.84 seconds versus DeepRAG3,904.18/13.94; indexing is excluded. Token/time values have an almost constant ratio, leaving their measurement derivation to clarify. More forced steps cease improving accuracy after about step3. Complete source/environment and independent-seed validation remain separate.

**Version.** The institution labels this a published version with a July1,2026 cover date and CC BY-NC-SA/general-rights notice. PMLR volume publication is September29,2026. The file adds one cover page; its bytes are a distinct archive from the unavailable publisher asset. First submission is unspecified.

**Authors and versions.** The seven ordered body authors match formal PMLR metadata. The author repository uses the earlier Improving Multi-step RAG with Hypergraph-based Memory… wording.

The scientific description follows CUHK-hosted published-version PDF, actual file pages4–9 and 13–16, corresponding to paper pages3–8 and 12–15; Tables1–3/5–7 and AppendixB/D/E.

## LazyAttention

**[LazyAttention: Efficient Retrieval-Augmented Generation with Deferred Positional Encoding](https://proceedings.mlr.press/v306/xia26f.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2606.04302) · [Code](https://github.com/illinoisdata/lazy-attention)

Authors: Haocheng Xia, Mihir Pamnani, Hanxi Fang, Supawit Chockchowwat, Yongjoo Park.

**Mechanism.** LazyAttention defers positional adjustment into attention kernels so one physical document KV copy can serve different logical offsets.

**Training and operation.** The RoPE relative-offset identity moves rotation into the fused operation: prefill rotates keys once and decode rotates query tiles at document-offset changes. Separate Triton kernels integrate with vLLM 0.8.5.post1, PyTorch 2.7 and CUDA 12.4. The primary checkpoint is Tulu3-Block-FT, already fine-tuned for Block-Attention.

**Experiments and metrics.** Four QA datasets and an H100 (96 GB)/GH200 setup test matched paging, batching and memory under uniform versus Zipf-alpha2.1 streams with five documents/request. The abstract reports1.37-fold TTFT and 1.40-fold throughput gains over Block-Attention under skew. A separate trace simulation uses 100k documents, ten/query and skew1.1/1.5/2.1. At1GB/high-skew, cache-hit ratio is 13.57% versus Block-Attention7.27%; no-limit/mid-skew is 29.09/27.38%. Mean QA EM is 69.2 versus same-vLLM Block-Attention69.3 and Full-Attention71.8. Measured decode overhead is 0.13%.

**Comparison conditions.** Exact positional realignment is relative to identical cached-chunk/block-attention computations; it does not restore missing cross-document causal history or match full attention. Numerical quality varies by dataset: NarrativeQA 59.7 versus same-vLLM61.0. Serving measurements and cache simulations use different document-count protocols. Gains depend on reuse, memory and workload. Cached hot-document tests exclude initial construction. Broader hardware/model tests are not independent reproduction.

**Version.** The read body is arXiv v1 first submitted2026-06-03 and contains an ICML2026 header. Formal PMLR metadata/ordered authors are checked separately; the publisher PDF request failed and this preprint is not labeled as identical publisher bytes.

The scientific description follows arXiv:2606.04302v1, sections2–4, PDF pages2–9, Equations1–7, Tables1–2 and Figures4–5.

## BAR-RAG

**[Rethinking the Reranker: Boundary-Aware Evidence Selection for Robust Retrieval-Augmented Generation](https://proceedings.mlr.press/v306/sun26p.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2602.03689) · [Code](https://github.com/GasolSun36/BAR-RAG)

Authors: Jiashuo Sun, Pengcheng Jiang, Saizhuo Wang, Jiajun Fan, Heng Wang, Siru Ouyang, Ming Zhong, Yizhu Jiao, Chengsong Huang, Xueqiang Xu, Pengrui Han, Peiran Li, Jiaxin Huang, Ge Liu, Heng Ji, Jiawei Han.

**Mechanism.** BAR-RAG trains a selector to construct challenging evidence for generator training, then discards that selector for ordinary retrieval-time inference.

**Training and operation.** Within a fixed E5 top-25 pool, eight five-document sets each receive ten generator rollouts. A triangular reward targets empirical reward-threshold pass rate0.5, alongside relevance, format and count terms. Alternate GRPO phases train selector then generator with LoRA rank 32. Generator reward mixes F1/EM and a target count of two cited documents; citation count is not entailment verification.

**Experiments and metrics.** Training uses 79,168 NQ plus8,757 HotpotQA pairs, total87,925 before filtering; a21M-passage2018-Wiki corpus supports seven QA tests. Three iterations run on eight A100 (40 GB) GPUs. Qwen2.5-7B third-iteration mean EM is 39.1 versus RAG26.9, reranking28.0 and RAG-SFT31.8. Three-set ablation mean is 44.2 versus no-filter35.6 and no-boundary40.2; however no-Stage1 HotpotQA 41.9 exceeds full 38.8. Filtering and selector evaluation use reported thresholds0.5 and 0.8, respectively.

**Comparison conditions.** Empirical reward-threshold passing is not independent evidence sufficiency, and citation counts do not validate citations. Gold answers supervise training. Multiple evidence sets/rollouts add training cost. The prose quotes NQ 51.2 where Table1 gives 46.9; comparisons here use named table cells. The3B second iteration 34.3 exceeds third34.2. Undefined cross-references and threshold conventions need source clarification. Since the selector is removed at inference, gains measure generator adaptation rather than an installed reranker advantage.

**Version.** arXiv first submission is 2026-02-03; the PDF dateline says Preprint February4,2026. Formal ICML/PMLR publication is separate,2026-09-29. Sixteen ordered authors match the formal metadata; the unavailable publisher asset is not assumed byte-identical.

The scientific description follows arXiv:2602.03689v1, sections2–3, PDF pages2–7, Equations1–18, Tables1–2; Appendices A.5–A.7 pages14–15.

## Match state and access permissions

HGMem evolves memory within a question. BAR-RAG uses gold feedback to adapt the generator and removes its selector at inference. LazyAttention preserves physical document KV across requests. First define cross-question persistence, then match corpus, original evidence, reader/adaptation access and workload. Separately measure source support, answer quality, calls, amortized indexing/training and complete service time.

| Protocol | Task, input and output | Data and counting units | Feedback, metrics and budget | Official resources and conditions |
| --- | --- | --- | --- | --- |
| HGMem | Long-document query, graph and text to memory to answer | NarrativeQA10books/100questions; NoCha4/126; Prelude5/135; three LongBench domains total49documents/253generated queries | Merge/local/global controls; GPT-4o judging; main three steps, ten chunks/retrieval, fifty-chunk cap; online cost excludes indexing | [Formal record](https://proceedings.mlr.press/v306/zhou26bk.html) · [Author code](https://github.com/Encyclomen/HGMem); institutional body has rights notice; dataset-owner terms apply |
| BAR-RAG | Gold QA and top25 to selector/generator training to ordinary RAG inference |87,925 pre-filter training pairs; seven test datasets; filtering/selector reward thresholds separate | Eight sets by ten rollouts/question; LoRA/GRPO; EM and stage removals; citation-count reward does not check entailment | [Formal record](https://proceedings.mlr.press/v306/sun26p.html) · [Author code](https://github.com/GasolSun36/BAR-RAG); scientific reading uses arXivv1; consult original dataset/code terms |
| LazyAttention | Document KV and offsets to kernel alignment to answer | Five documents/request serving;100k-document, ten/query simulation kept separate | Matched vLLM/batching/paging/memory; TTFT, throughput, block hits and QA EM; exact alignment relative to cached-block computation distinct from full-attention quality | [Formal record](https://proceedings.mlr.press/v306/xia26f.html) · [Author code](https://github.com/illinoisdata/lazy-attention); arXivv1 scientific body, source pins/environment separate |

The conference took place in July2026; PMLR publication is2026-09-29. Institutional published versions, preprint versions and publisher assets retain their own provenance.
