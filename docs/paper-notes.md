[Papers](../README.md) · [Development](development.md) · [Benchmarks](benchmarks.md) · [Resources](resources.md)

# Methods and experimental protocols

## Q-RAG

**[Q-RAG: Long Context Multi-Step Retrieval via Value-Based Embedder Training](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372dee09e0c3c17df69d990b4735adac-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/372dee09e0c3c17df69d990b4735adac-Paper-Conference.pdf) · [Code](https://github.com/griver/Q-RAG)

Authors: Artyom Sorokin, Nazar Buzun, Alexander Anokhin, Egor Vedernikov, Petr Anokhin, Mikhail Burtsev, Evgeny Burnaev.

**Mechanism.** Q-RAG trains state and candidate-chunk embedders to estimate retrieval action values through an inner product while keeping the answer generator separate.

**Training and operation.** Soft Q-learning, lambda-returns and a slowly updated target network train the embedder. Relative document positions distinguish temporal relations among narrative facts. All reported experiments use supporting-fact rewards; the proposed answer-only LLM reward is a separate, untested route.

**Experiments and metrics.** BabiLong and RULER test long-context retrieval; HotpotQA training transfers to MuSiQue. Table 2 uses QwQ-32B as the final reader for Q-RAG and Beam Retriever and separates fact EM/F1 from answer EM/F1. Table 3 reports three-seed ablations.

**Comparison conditions.** Supporting-fact labels are a training requirement in the reported setting. Some baselines use oracle hop counts or numbers quoted from other papers. Synthetic long-context performance and a cheaper retriever training stage require separate validation for video evidence and complete system cost.

**Version.** The proceedings PDF has seven authors. Earlier arXiv v2 metadata lists ten authors; these version-specific lists remain separate.

The scientific description follows Proceedings sections 3–5, PDF pages 3–10, Tables 1–4.

## FrugalRAG

**[FrugalRAG: Less is More in RL Finetuning for Multi-hop Question Answering](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ede6f43d254731152970009c172d5561-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ede6f43d254731152970009c172d5561-Paper-Conference.pdf) · [Code](https://github.com/microsoft/FrugalRAG)

Authors: Abhinav Java, Srivathsan Koundinyan, Nagarajan Natarajan, Amit Sharma.

**Mechanism.** FrugalRAG first builds an exploratory query policy with supervised fine-tuning, then uses GRPO to learn a FINISH action conditioned on accumulated evidence.

**Training and operation.** The exploratory policy keeps FINISH in its training distribution. Ground-truth evidence identifies the earliest reference-policy hop reaching a recall threshold; the reward penalizes early and late stopping around that hop. A separate reader generates the final answer.

**Experiments and metrics.** HotpotQA, 2WikiMultiHopQA, MuSiQue and zero-shot BrowseCompPlus; MBE, recall and average searches, with ColBERTv2 and E5 settings separated. Appendix B.2 Tables 10–12 report tokens, FLOPs and latency. The pinned evaluation code distinguishes answer-containing text from gold-title recall.

**Comparison conditions.** Search-count savings depend on the comparator. On HotpotQA Table 10, FrugalRAG uses 9,138 tokens and 0.2415 s for 70.40% recall; R1 Searcher uses 4,458 tokens and 0.1335 s for 69.10% recall. Evidence supervision, offline exploration and training compute belong in the cost account.

**Version.** Earlier arXiv title: Learning to retrieve and reason for multi-hop QA. The landing-page abstract and proceedings PDF use different data-efficiency multipliers; experimental comparisons follow the concrete tables.

The scientific description follows Proceedings sections 3–4 and Appendix B.2, especially PDF pages 4–5 and 16–17, Tables 7–10; Tables 11–12 and the metrics implementation provide additional evaluation details.

## MergePRAG

**[MergePRAG: Orthogonal Merging of Passage-experts for Multi-hop Parametric RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f7bf351cd45a377901780e90a4bc0897-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f7bf351cd45a377901780e90a4bc0897-Paper-Conference.pdf) · [Code](https://github.com/Liu-Xuebing/MhQA_hypernetwork)

Authors: Xuebing Liu, Shanbao Qiao, Roseline Nyange, Dongwook Min, Hyun Kim, Seung-Hoon Na.

**Mechanism.** MergePRAG encodes retrieved passages into key–value memory experts inserted at a critical feed-forward layer and continually merges their representations across hops.

**Training and operation.** A hypernetwork generates passage-specific memory. Inner-merging combines passages within a hop; sequence-merging combines successive hops using the proposed orthogonal update. MergePRAG+ also retains explicit passage text. The memory interface requires access to the model internals.

**Experiments and metrics.** LLaMA3.1-8B and Qwen2.5-7B on HotpotQA, 2WikiMultiHopQA and MuSiQue, with EM/F1. Tables 1–4 distinguish E5/BM25, passage budgets, fine-tuning and merging variants. Appendix E.2 Table 11 measures LLaMA3.1-8B on HotpotQA.

**Comparison conditions.** The plus variant combines parameterized memory and explicit text, so its gains should be compared with the pure memory variant. Table 11 reports 0.712 s for RAG, 6.389 s for RAG-CoT and 2.517 s for MergePRAG+; its 0.001 s passage-memory component is only one part of the pipeline.

**Version.** The reviewed body is the ICLR 2026 proceedings PDF. The first-submission date is unspecified.

The scientific description follows Proceedings sections 3–4, Tables 1–4; Appendix E.2, PDF pages 21–23, Table 11.

## HiPRAG

**[HiPRAG: Hierarchical Process Rewards for Efficient Agentic Retrieval Augmented Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/85255cf8f2d2318cc7cffd0b1bc66625-Paper-Conference.pdf) · [Code](https://github.com/qualidea1217/HiPRAG)

Authors: Peilin Wu, Mian Zhang, Kun Wan, Wentian Zhao, Kaiyu He, Xinya Du, Zhiyu Chen.

**Mechanism.** HiPRAG represents trajectories as parsable search and non-search steps and adds hierarchical process rewards to encourage useful retrieval decisions.

**Training and operation.** For a search step, the policy answers its subquery in isolation and an external judge compares that answer with the original step conclusion. A verifier checks non-search reasoning. A process bonus is gated by correct final answers and valid format. Main experiments use PPO; GRPO is tested separately.

**Experiments and metrics.** NQ, TriviaQA, PopQA, HotpotQA, 2WikiMultiHopQA, MuSiQue and Bamboogle. Cover Exact Match measures answer containment. Over-search rate uses search steps as its denominator; under-search rate uses non-search steps. Table 2 removes process rewards under matched configurations.

**Comparison conditions.** Detector labels measure a specified proxy for search quality. A same-history rollout with one retrieval removed would estimate a different quantity. Correct but incomplete local steps are deliberately unpenalized. Judge/verifier cost and selection of the best average-CEM configuration must accompany the reported result. The recorded detector models are GPT-4.1 mini and GPT-5 mini.

**Version.** The reviewed scientific body is the cached ICLR 2026 proceedings PDF.

The scientific description follows Proceedings sections 3–5, PDF pages 4–9, Equations 1–2 and Tables 1–2.

## DeepRAG

**[DeepRAG: Thinking to Retrieve Step by Step for Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bdff657cb9351656c025da8e1dc538a4-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/bdff657cb9351656c025da8e1dc538a4-Paper-Conference.pdf) · [Code](https://github.com/icip-cas/DeepRAG)

Authors: Xinyan Guan, Jiali Zeng, Fandong Meng, Chunlei Xin, Yaojie Lu, Hongyu Lin, Xianpei Han, Le Sun, Jie Zhou.

**Mechanism.** DeepRAG separates whether to continue reasoning from whether each subquery should use parametric knowledge or external retrieval.

**Training and operation.** Binary-tree search synthesizes low-retrieval correct trajectories for imitation learning. Offline calibration uses preference pairs; online calibration uses GRPO with correctness and a bounded retrieval penalty. Samples with no correct synthesized path are discarded.

**Experiments and metrics.** HotpotQA and 2WikiMultiHopQA are training-domain datasets; PopQA, WebQuestions and MuSiQue assess transfer. Answer EM/F1, retrieval counts and per-question time are separate outputs. Knowledge-boundary tests additionally use balanced accuracy and MCC. Timing is reported on an eight-H20 setup.

**Comparison conditions.** Tree construction and the Qwen2.5-72B teacher incur offline costs. RLoff and RLon represent different calibration routes. Formal-version results and early abstract percentage gains require version-specific comparisons. Extreme-policy names in one paragraph are read through their operational definitions.

**Version.** The reviewed body is the ICLR 2026 proceedings version; early arXiv and formal-result summaries retain separate scope.

The scientific description follows Proceedings sections 3–4, PDF pages 3–9, Algorithm 1, Equations 1–3, Tables 1–3 and Figures 5–7.

## Interact-RAG

**[Interact-RAG: Reason and Interact with the Corpus, Beyond Black-Box Retrieval](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b61f288da3c106f65d57b0d45b470b6b-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b61f288da3c106f65d57b0d45b470b6b-Paper-Conference.pdf)

Authors: Yulong Hui, Chao Chen, Zhihang Fu, Yihao Liu, Jieping Ye, Huanchen Zhang.

**Mechanism.** Interact-RAG exposes semantic search, exact search, entity matching and context-shaping primitives so an agent can control how it interacts with a corpus.

**Training and operation.** A planner, adaptive reasoner and executor provide a training-free workflow and synthesize successful traces. The trained agent uses SFT followed by GRPO, masking retrieved text in the loss. The trajectory reward combines valid format with final-answer correctness.

**Experiments and metrics.** Six QA benchmarks with EM/F1. NQ, HotpotQA and MuSiQue provide training data; PopQA, 2WikiMultiHopQA and Bamboogle test transfer. Tables 2–4 isolate interaction modules, SFT/RL stages and the workflow. Interaction rounds are reported separately from primitive calls.

**Comparison conditions.** One round may issue several concurrent primitives and return one consolidated context. Underlying calls, index work and returned tokens determine cost. Some baselines in the 8B comparison use official 7B checkpoints; matched model blocks and ablations better isolate the mechanism.

**Version.** The official proceedings identity and author order were checked. No author code link is asserted in the current catalogue.

The scientific description follows Proceedings sections 3–4, PDF pages 3–9, Tables 1–4 and Figures 3–5.

## SmartChunk

**[SmartChunk Retrieval: Query-Aware Chunk Compression with Planning for Efficient Document RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/5c1ff00b27ba052039bb41531236baac-Paper-Conference.pdf)

Authors: Xuechen Zhang, Koustava Goswami, Samet Oymak, Jiasi Chen, Nedim Lipka.

**Mechanism.** SmartChunk predicts query-specific minimum and maximum chunk levels and directly constructs higher-level embeddings with a compression encoder.

**Training and operation.** STITCH alternates ordinary RL, hinted RL and imitation learning on hard cases. Planner rewards include answer quality, chunk use, reasoning length, format and pseudo-label alignment. The compressor fits embeddings of generated summaries; successful pseudo-labels provide guidance without an optimality guarantee.

**Experiments and metrics.** Table 1 and section 5.1 enumerate NarrativeQA, QASPER, QuALITY, NQ and out-of-domain NewsQA. Main metrics include GPT-4o judged answer quality and answer-span Recall@5; appendix metrics include ROUGE/F1. Figure 3 includes training and inference amortization.

**Comparison conditions.** The abstract describes five QA benchmarks plus one out-of-domain dataset, while the concrete experiment listing has four in-domain datasets plus NewsQA. The approximately 2,000-query cost crossover belongs to Figure 3's models and prices. Training, hierarchy construction and query distributions affect the deployment trade-off.

**Version.** The reviewed body is the ICLR 2026 proceedings PDF. The first-submission date is unknown in the current source record.

The scientific description follows Proceedings sections 4–5, PDF pages 4–9, Tables 1–3 and Figures 2–5.

## AdaCache

**[AdaCache: Adaptive Caching and Context Augmentation for Efficient LLM Serving](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0c0d84e06a860e20ccd2907bff2b6339-Paper-Conference.pdf)

Authors: Zihao Zeng, Siyi Li, Xinyu Yan, Lei Xiao, Wei Yang Bryan Lim.

**Mechanism.** AdaCache combines hard-prefix, soft-prefix and independent KV caches with progressive processing of retrieved chunks during prefill.

**Training and operation.** An exact prefix match reuses cached states directly; weaker matches trigger different partial recomputation ratios. Adaptive Context Augmentation tests a normalized KL/entropy confidence score using the final token at the last four layers. The top-k retrieval happens once; the loop processes that fixed result set.

**Experiments and metrics.** Llama3-8B and Qwen3-4B/8B on six knowledge/QA datasets. The experiment uses RTX 6000 Ada 48GB, 512-token chunks, e5-base-v2 and default top-6 retrieval. EM and TTFT are evaluated jointly; Figure 6 separates caching and context augmentation.

**Comparison conditions.** Cross-request reuse, cache warmth, query difficulty and threshold selection affect savings. TTFT measures the interval to the first output token; complete answer latency adds decoding. Hidden-state confidence requires its own correctness calibration, and the mechanism needs internal layer/KV access.

**Version.** The reviewed body is the ICLR 2026 proceedings PDF. The first-submission date is unknown in the current source record.

The scientific description follows Proceedings sections 3–4, PDF pages 4–10, Algorithm 1 and Figures 5–8.

## VisRAG

**[VisRAG: Vision-based Retrieval-augmented Generation on Multi-modality Documents](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3640a1997a4c9571cea9db2c82e1fc35-Abstract-Conference.html)** · ICLR 2025 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/3640a1997a4c9571cea9db2c82e1fc35-Paper-Conference.pdf) · [Code](https://github.com/OpenBMB/VisRAG)

Authors: Shi Yu, Chaoyue Tang, Bokai Xu, Junbo Cui, Junhao Ran, Yukun Yan, Zhenghao Liu, Shuo Wang, Xu Han, Zhiyuan Liu, Maosong Sun.

**Mechanism.** VisRAG retrieves and answers from entire page images using VLM page embeddings, preserving visual information through the retrieval interface.

**Training and operation.** Position-weighted pooling and InfoNCE train a dual-encoder retriever. The generator is kept unchanged. Single-image concatenation, per-page confidence selection and a multi-image VLM provide separate generation routes.

**Experiments and metrics.** Six VQA sources are filtered to rebuild retrieval evaluations. Metrics include MRR, Recall@10 and answer accuracy with a 5% tolerance for numeric answers. Table 2 separates off-the-shelf models, synthetic-data OOD training and in-domain training; Table 3 fixes retrieval when comparing generators.

**Comparison conditions.** The filtered questions retain only 4–26% of some original VQA sets, and most require a single page. This limits transfer claims to temporal video retrieval. Concatenating more pages can reduce quality, and multi-image results depend on generator capabilities.

The scientific description follows arXiv 2410.10594v2 HTML, sections 3–5, Tables 1–3 and Figures 3–4. ICLR 2025 identity is recorded separately.

## VideoRAG

**[VideoRAG: Retrieval-Augmented Generation over Video Corpus](https://aclanthology.org/2025.findings-acl.1096/)** · Findings of ACL 2025 · [PDF]() · [Code](https://github.com/starsuzi/VideoRAG)

Authors: Soyeong Jeong, Kangsan Kim, Jinheon Baek, Sung Ju Hwang.

**Mechanism.** VideoRAG retrieves videos from a query and feeds selected frames together with transcripts to an LVLM, learning separate frame-subset scores for retrieval and generation.

**Training and operation.** Retrieval uses a fixed video representation; generation selects query-conditioned frames. CLIP features and k-means++ compress the candidate pool, and an MLP scores frame sets. ASR supplies text when subtitles are absent.

**Experiments and metrics.** WikiHowQA, HowTo100M and synthetic QA use ROUGE-L, BLEU-4, BERTScore and GPT-4o-mini G-Eval. Retrieval uses four frames and generation thirty-two. Random, actual and oracle retrieval and visual/transcript removals are evaluated separately.

**Comparison conditions.** Oracle access identifies the gold video and has a different recall condition from deployment. Training frame scorers and sampling forty candidate frame sets add cost. Instructional-video QA provides limited evidence for multi-hour, cross-video temporal reasoning.

The scientific description follows arXiv 2501.05874v3, sections 2–3 and Appendices A.3/B/C; publication confirmed in Findings of ACL 2025.

## VideoRAG

**[VideoRAG: Retrieval-Augmented Generation with Extreme Long-Context Videos](https://arxiv.org/abs/2502.01549)** · arXiv · [PDF]() · [Code](https://github.com/HKUDS/VideoRAG)

Authors: Xubin Ren, Lingrui Xu, Long Xia, Shuaiqiang Wang, Dawei Yin, Chao Huang.

**Mechanism.** VideoRAG combines a textual entity graph with visual segment embeddings for long-video collections, then re-describes retrieved segments before LLM answering.

**Training and operation.** Captions and ASR from thirty-second segments populate a graph index. ImageBind supports visual retrieval. Query rewriting, segment filtering and fine-grained re-description connect textual and video evidence.

**Experiments and metrics.** LongerVideos contains lecture, documentary and entertainment collections with transcript-assisted question generation. Pairwise wins and a five-point score relative to NaiveRAG use answer-order swaps and repeated judging. Graph and visual components are ablated.

**Comparison conditions.** The five-point score measures quality relative to a baseline. Transcript-generated questions can underrepresent visual dependence. Indexing and repeated description incur costs, so long-context scalability requires a separate compute analysis.

**Version.** Numerical results correspond to arXiv 2502.01549v1.

The scientific description follows arXiv 2502.01549v1, sections 3–4 and Appendix C. The current author repository and initial paper are distinct frozen versions.

## VRAG-RL

**[VRAG-RL: Empower Vision-Perception-Based RAG for Visually Rich Information Understanding via Iterative Reasoning with Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/529b876b5d87f997e98ed925a3ce9f01-Abstract-Conference.html)** · NeurIPS 2025 · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/529b876b5d87f997e98ed925a3ce9f01-Paper-Conference.pdf) · [Code](https://github.com/Alibaba-NLP/VRAG)

Authors: Qiuchen Wang, Ruixue Ding, Yu Zeng, Zehui Chen, Lin Chen, Shihang Wang, Pengjun Xie, Fei Huang, Feng Zhao.

**Mechanism.** VRAG-RL adds region cropping, zooming and re-encoding to search actions and trains visual evidence acquisition and multi-turn reasoning with GRPO.

**Training and operation.** Multi-expert trajectories first provide SFT. RL combines a modified-NDCG gold-image retrieval reward, a model-based answer reward and optional formatting reward. Cropping re-examines an already retrieved original image.

**Experiments and metrics.** ViDoSeek, SlideVQA and MMLongBench evaluate Qwen 2.5-VL 3B/7B with binary model judgments. Table 2 separates visual actions and reward components. Retrieval NDCG and Finish/Invalid Action Rates are additional metrics; training uses eight A100 GPUs.

**Comparison conditions.** Region inspection and new-document retrieval have different evidence access. Relevant-image supervision and model judges are required. Selection and zooming can increase visual tokens; complete cost must include these extra perceptions.

The scientific description follows NeurIPS 2025 proceedings, sections 2–3, PDF pages 3–8, Tables 1–3 and Figures 3–5.

## RAS

**[RAS: Retrieval-And-Structuring for Knowledge-Intensive LLM Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2341b14df6b4f684a30eb4e99807bea6-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/2341b14df6b4f684a30eb4e99807bea6-Paper-Conference.pdf) · [Code](https://github.com/pat-jj/RAS)

Authors: Pengcheng Jiang, Lang Cao, Ruike Zhu, Minhao Jiang, Yunyi Zhang, Jiaming Shen, Jimeng Sun, Jiawei Han.

**Mechanism.** RAS alternates retrieval planning with triple extraction, builds a query-specific graph and combines graph representations with the retrieval history for generation.

**Training and operation.** The open-model variant trains graph encoding/projection and a LoRA planner–answerer through multiple tasks; a triple extractor is trained separately. NO_RETRIEVAL, SUBQ and SUFFICIENT actions govern the accumulated graph.

**Experiments and metrics.** Seven short-answer, long-answer and closed-set tasks use golden match, 2Wiki F1, classification accuracy, ROUGE-LSum and MAUVE according to task. Table 2 ablates graph encoding, triples, planning and multi-task training; role-swapping is also tested.

**Comparison conditions.** Some long-answer experiments use five fixed documents and omit dynamic planning/retrieval. Closed-model variants use a different graph interface. The 208k training examples and extractor costs need accounting before attributing all results to dynamic graph planning.

**Version.** The proceedings and earlier arXiv versions have different author lists; version-specific records are retained.

The scientific description follows ICLR 2026 proceedings sections 3–4, PDF pages 3–8, Tables 1–2 and Figures 3–4.

## Youtu-GraphRAG

**[Youtu-GraphRAG: Vertically Unified Agents for Graph Retrieval-Augmented Complex Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e8618f2038b0209705e4d5e3cd496e1d-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e8618f2038b0209705e4d5e3cd496e1d-Paper-Conference.pdf) · [Code](https://github.com/TencentCloudADP/Youtu-GraphRAG)

Authors: Junnan Dong, Siyu An, Yifei Yu, Qian-Wen Zhang, Linhao Luo, Xiao Huang, Yunsheng Wu, Di Yin, Xing Sun.

**Mechanism.** Youtu-GraphRAG unifies schema-constrained extraction, a four-level knowledge tree and multi-route retrieval/reflection through a shared schema.

**Training and operation.** A frozen LLM extracts information and extends the schema. Topological and semantic signals organize communities; schema-aligned query decomposition, path retrieval and reflection operate over that structure.

**Experiments and metrics.** HotpotQA, 2Wiki, MuSiQue, GraphRAG-Bench and anonymized Chinese/English entity tasks; open/reject prompts, judged answers, top-10/20 retrieval and graph/community construction tokens/time are reported separately.

**Comparison conditions.** The open setting permits parametric completion; reject prompts request abstention when evidence is insufficient. Neither turns off model parameters. Construction savings and anonymized tasks require separate end-to-end cost and distribution checks.

**Version.** The catalogue follows the proceedings PDF author order. The formal HTML orders Di Yin and Yunsheng Wu differently; the source-specific ordering is retained.

The scientific description follows ICLR 2026 proceedings sections 3–4, PDF pages 4–9, Tables 1–2, Figures 5–6 and Appendix A.4.

## TopoGraphRAG-Bench

**[TopoGraphRAG-Bench: Evaluating Multimodal GraphRAG on Layout-Grounded Evidence Reasoning](https://arxiv.org/abs/2610.09360)** · arXiv · [PDF]() · [Code](https://github.com/RichardLRC/TopoGraphRAG-Bench)

Authors: Ruochi Li, Jianzhe Lin, Haoxuan Zhang, Haihua Chen, Junhua Ding, Edward Gehringer, Yang Zhang.

**Mechanism.** TopoGraphRAG-Bench constructs single-hop, bridge and multi-source synthesis questions from layout evidence units, using necessity probes to inspect evidence topology and step coverage.

**Training and operation.** Single-source answerability, text substitution and evidence removal filter question construction. The collection has 201 documents and 2,024 questions, with a 303-question construction audit. Topology-augmented references, cross-judge comparisons and human step checks support evaluation.

**Experiments and metrics.** Six textual-graph, page-visual and multimodal-graph systems are evaluated on answer accuracy/faithfulness, Context Precision/Recall and Step Coverage. Step Coverage uses the 1,722 multi-step questions. The 100-unit audit in Appendix B.2 is separate from the 303-question construction review.

**Comparison conditions.** Filtering depends on the chosen model and prompt, leaving shortcut behavior model-dependent. System families use different backends. Some textual metrics are inapplicable to VisRAG and missing values retain that meaning. Static document topology requires additional temporal-video validation.

The scientific description follows arXiv 2610.09360v1, sections 3–5 and Appendices A/B.2/C.1/D; listed as a preprint.

## CFT-RAG

**[CFT-RAG: An Entity Tree Based Retrieval Augmented Generation Algorithm With Cuckoo Filter](https://proceedings.iclr.cc/paper_files/paper/2026/hash/823e0a705f4661a8901ec0dd95429eba-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/823e0a705f4661a8901ec0dd95429eba-Paper-Conference.pdf) · [Code](https://github.com/TUPYP7180/CFT-RAG-2025)

Authors: Zihang Li, Wenjun Liu, Zhengyang Wang, Tong Yang, Yangdong Ruan.

**Mechanism.** CFT-RAG accelerates entity-tree node lookup with a cuckoo filter, access-frequency ordering and occurrence-address chains, then supplies related nodes as generation context.

**Training and operation.** A hierarchical entity forest stores fingerprints and node addresses. Entity recognition and approximate membership queries locate nodes; frequency-based ordering optimizes subsequent access. Tree relations come from parsing/preprocessing.

**Experiments and metrics.** MedQA, AESLC and DART each contribute 1,000 selected questions. Table 1 separates retrieval time, its share of response time and model-judged accuracy. DART retrieval falls from 16.03 to 1.81 seconds; ANN and ordering variants are ablated.

**Comparison conditions.** Fingerprint collisions, tree construction, entity recognition and generation remain relevant. The approximately 8.9-fold retrieval-stage ratio applies to that stage; clinical efficacy and complete response acceleration require different evidence. Repository README numbers reflect an earlier experiment version.

**Version.** The PDF groups Zihang Li, Wenjun Liu, Zhengyang Wang and Tong Yang before Yangdong Ruan; the formal HTML places Ruan second. Each order remains attached to its source.

The scientific description follows ICLR 2026 proceedings sections 3–4, PDF pages 3–9, Table 1 and Figure 5.

## GPS

**[GPS: Graph-guided Proactive Information Seeking in Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1f49b7fbd7c7afc52c1db0d4ed1a338d-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/1f49b7fbd7c7afc52c1db0d4ed1a338d-Paper-Conference.pdf) · [Code](https://github.com/lrq111/GPS)

Authors: Ruiqing Li, Yifeng Xu, Xinke Jiang, Zhibang Yang, Xinyu Ma, Yue Fang, Junfeng Zhao, Yasha Wang, Xu Chu.

**Mechanism.** GPS builds a conditional reasoning DAG from rule documents and follows it to ask users for missing conditions.

**Training and operation.** A reasoner generates condition-value branches and answer endpoints. A clarifier traverses/prunes the graph according to remaining path cost. Synthetic ConditionalQA data and GRPO reward correctness, turns and structural information efficiency; the graph constructor is trained.

**Experiments and metrics.** Synthetic, ConditionalQA and ShARC with Llama3-8B/Qwen2.5-7B. Success rate, clarification-need F1 and weighted clarification turns are distinct metrics. Failed examples receive ten turns in WCT. Table 2 ablates RL, reward components and traversal.

**Comparison conditions.** LLM-simulated users and provided rule documents constrain the setting. DAG expressivity alone leaves learned graph correctness open. WCT combines failures with actual successful turns; on ShARC the Llama3 success rate trails Clarify-DPO.

The scientific description follows ICLR 2026 proceedings sections 3–5, PDF pages 3–10, Tables 1–2.

## LinearRAG

**[LinearRAG: Linear Graph Retrieval Augmented Generation on Large-scale Corpora](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ee1955739b91db042e659b6f782a5e79-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ee1955739b91db042e659b6f782a5e79-Paper-Conference.pdf) · [Code](https://github.com/DEEP-PolyU/LinearRAG)

Authors: Luyao Zhuang, Shengyuan Chen, Yilin Xiao, Huachi Zhou, Yujing Zhang, Hao Chen, Qinggang Zhang, Xiao Huang.

**Mechanism.** LinearRAG links entities, sentences and passages without explicitly extracting entity relations, activates bridge entities semantically and retrieves passages with personalized PageRank.

**Training and operation.** spaCy entity recognition constructs a sparse Tri-Graph. Query–sentence similarity and adjacency propagation identify intermediate entities; thresholding prunes them before global entity–passage aggregation. Relations remain expressed in the original text.

**Experiments and metrics.** 1,000 validation questions each from HotpotQA, 2Wiki and MuSiQue, plus GraphRAG-Bench Medical. Top-5 retrieval, shared embeddings and GPT-4o-mini generation/judging support comparisons. Contain-Acc, GPT-Acc, Context Relevance and Evidence Recall retain separate definitions.

**Comparison conditions.** Zero generative-LLM tokens applies to graph indexing/retrieval. NER, embedding, matrix operations and answer generation still incur costs. Linear complexity assumes sparse structure and restricted propagation; preserving source text alone does not guarantee complete recall.

**Version.** The scientific analysis reads arXiv v1; proceedings identity and publication date describe the formal record.

The scientific description follows arXiv 2510.10114v1 sections 2–4 and Appendix D; formal ICLR 2026 identity is recorded separately.

## GQR

**[Guided Query Refinement: Multimodal Hybrid Retrieval with Test-Time Optimization](https://proceedings.iclr.cc/paper_files/paper/2026/hash/015d6a156390d23c19d17651d60b3db6-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/015d6a156390d23c19d17651d60b3db6-Paper-Conference.pdf) · [Code](https://github.com/IBM/test-time-hybrid-retrieval)

Authors: Omri Uzan, Asaf Yehudai, Roi Pony, Eyal Shnarch, Ariel Gera.

**Mechanism.** Guided Query Refinement uses a complementary retriever's scores to optimize the primary retriever's query representation at test time.

**Training and operation.** The union of two top-K lists forms a fixed candidate pool. KL divergence between the consensus and primary distributions guides iterative query updates, implemented with Adam. Model parameters and document embeddings stay frozen; final ranking uses the primary embedding space.

**Experiments and metrics.** ViDoRe 1/2 support tuning; the ViDoRe 2 configuration transfers to ViDoRe 3. NDCG@5, appendix Recall@5, A100 online latency, index storage and hyperparameter sensitivity are compared with rank fusion, score fusion and tuned weighting.

**Comparison conditions.** Both retrievers determine the candidate ceiling. A document absent from their union remains unreachable during refinement. Two indices, query gradients and optimization iterations contribute to cost. The approximately 14-fold latency comparison concerns a specific lightweight combination versus Nemo; answer correctness is a separate evaluation.

**Version.** The reviewed body is the ICLR 2026 proceedings PDF, with the author repository pinned in the resource record.

The scientific description follows Proceedings sections 2–4, PDF pages 3–9, Tables 1–3, Figures 2–4 and Appendix F.

## CK-PLUG

**[Parameters vs. Context: Fine-Grained Control of Knowledge Reliance in Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae82a60c5ce50b5c4d18cfe3214eb684-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae82a60c5ce50b5c4d18cfe3214eb684-Paper-Conference.pdf) · [Code](https://github.com/byronBBL/CK-PLUG)

Authors: Baolong Bi, Shenghua Liu, Yiwei Wang, Yilong Xu, Junfeng Fang, Lingrui Mei, Xueqi Cheng.

**Mechanism.** CK-PLUG uses entropy changes with and without retrieved context to detect knowledge conflict and control reliance on parametric versus contextual knowledge during decoding.

**Training and operation.** A query-only branch and context-conditioned branch supply token probabilities. Entropy-based control weights adjust their contributions without fine-tuning the base model.

**Experiments and metrics.** Counterfactual NQ, ConFiQA and MQuAKE evaluate contextual/parametric reliance and MR. Automatic control is also tested across six KILT tasks using task-specific accuracy, ROUGE-L or F1. Conflict-detection ablations report hits on either answer.

**Comparison conditions.** MR measures relative answer preference, while factual accuracy depends on which source is correct. Following deliberately false context can reduce truthfulness. Entropy difference is a proxy; the extra query-only branch costs inference, and some automatic-mode model/task results decline.

**Version.** The reviewed scientific body is arXiv v1 HTML; formal identity is ICLR 2026.

The scientific description follows arXiv 2503.15888v1 sections 3–5, Tables 1–3 and Appendix C.

## LUMINA

**[LUMINA: Detecting Hallucinations in RAG System with Context–Knowledge Signals](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f5846131aa6a72d1df3bd6d43a4a960b-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f5846131aa6a72d1df3bd6d43a4a960b-Paper-Conference.pdf) · [Code](https://github.com/deeplearning-wisc/LUMINA)

Authors: Samuel Yeh, Sharon Li, Tanwi Mallick.

**Mechanism.** LUMINA combines sensitivity to document replacement with cross-layer prediction-convergence signals to score hallucination risk without supervised detector fitting.

**Training and operation.** An external signal uses MMD over token-embedding distributions under relevant and random documents. An internal signal uses Logit Lens, depth and entropy-normalized information-processing rates. Their combination detects low-context-use, high-internal-processing outputs.

**Experiments and metrics.** RAGTruth and HalluRAG with four main detector models; AUROC, AUPRC and PCC, four utilization-related hypotheses, noise injection, proxy detectors across generators and kernel/weight ablations. Best F1 is selected over thresholds.

**Comparison conditions.** Observed statistical implications do not identify the true knowledge source causally. Relevant, sufficient context is an assumption; deleted/mixed sentences leave adversarial misinformation outside the tested scope. Hidden states/logits and extra forwards are required. Detection scores alone do not correct responses.

**Version.** The PDF and author repository use Samuel Yeh and Sharon Li. Formal HTML uses Min-Hsuan Yeh; early arXiv also uses Yixuan Li. These are preserved as source-specific name representations.

The scientific description follows ICLR 2026 proceedings sections 2–4, PDF pages 2–9 and appendix threshold/ablation/resource descriptions.

## RAGLens

**[Toward Faithful Retrieval-Augmented Generation with Sparse Autoencoders](https://arxiv.org/abs/2512.08892)** · arXiv · [PDF](https://arxiv.org/pdf/2512.08892) · [Code](https://github.com/Teddy-XiongGZ/RAGLens)

Authors: Guangzhi Xiong, Zhenghao He, Bohan Liu, Sanchit Sinha, Aidong Zhang.

**Mechanism.** RAGLens pools SAE features over tokens, selects features using label mutual information and fits an additive detector for unfaithful responses.

**Training and operation.** The LM and corresponding SAE stay frozen while feature selection and a GAM/EBM detector learn from instance labels. Additive feature contributions support explanations. Warnings or token hints guide response revision; direct feature intervention appears in limited appendix cases.

**Experiments and metrics.** RAGTruth/Dolly detection, AggreFact/TofuEval transfer, AUC, balanced accuracy and macro F1. Revision covers 450 outputs, with a 45-output two-annotator subset. Cross-model detection reencodes external outputs using the fixed detector.

**Comparison conditions.** The detector needs labels and a matching SAE; some SAEs require training. High feature activation may reflect awareness of risk. Suppressing such activation needs independent intervention evidence. The 450 automatically evaluated outputs and 45 manually annotated outputs are separate samples.

**Version.** Methods and experiments refer to arxiv2512.08892v1; first submission and read version remain separate.

The scientific description follows arXiv 2512.08892v1 sections 3–5, Tables 1–5 and Appendices B/C.

## Knowledge Asymmetry

**[Fine-Grained Privacy Extraction from Retrieval-Augmented Generation Systems by Exploiting Knowledge Asymmetry](https://proceedings.iclr.cc/paper_files/paper/2026/hash/dc0397f6e6269018ebb8d5b56595ad90-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/dc0397f6e6269018ebb8d5b56595ad90-Paper-Conference.pdf)

Authors: Yufei Chen, Yao Wang, Haibin Zhang, Tao Gu.

**Mechanism.** Knowledge-asymmetry extraction contrasts sentence-level answers from a RAG target and a base LLM to identify response segments originating in the private knowledge base.

**Training and operation.** Maximum sentence-embedding similarity aligns the two responses; NLI contradiction/entailment signals refine the score. A DNN classifier learns from source-labelled examples, and multi-domain queries adapt to previously located content.

**Experiments and metrics.** HCM, Enron Email and NQ-train_pairs, thirty queries per knowledge base and a sentence-level 7:3 training/test split. ESR measures the correctly extracted share of actual private segments; F1/AUC and model/retriever/temperature ablations are also reported.

**Comparison conditions.** Black-box target access still relies on labelled training examples; annotation uses visible top-3 source text in the experiment. Knowledge-base origin and PII are distinct labels. Response differences may reflect style or hallucination. Question/document-separated evaluation would strengthen a sentence-random split.

The scientific description follows ICLR 2026 proceedings sections 3–5, PDF pages 3–10 and Tables 1–4.

## Pisces

**[Pisces: Cryptography-based Private Retrieval-Augmented Generation with Dual-Path Retrieval](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6529ad2d7e2cf7bbc76785684b794d57-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6529ad2d7e2cf7bbc76785684b794d57-Paper-Conference.pdf) · [Code](https://github.com/liang-xiaojian/Pisces)

Authors: Xiaojian Liang, Lushan Song, Shishuai Du, Weicheng Zhu, Tan Li Hui Faith, Jun Jie Sim, Haibing Jin, Zhenghao Wu, Yingting Liu, Xin Zhang, Jiang-Ming Yang, Pu Duan.

**Mechanism.** Pisces combines private semantic and BM25 retrieval under a two-party semi-honest protocol.

**Training and operation.** SimHash and an oblivious filter prune semantic candidates; MPC computes similarities/sorting and PIR retrieves shared chunks. Multi-instance labelled PSI supplies lexical frequencies for private BM25. Secure generation can be connected as a separate component.

**Experiments and metrics.** ClapNQ, SQuAD and HotpotQA with top-5/10. Agreement with plaintext retrieval, relevance accuracy, cryptographic latency and communication are separate quantities. Experiments use Apple M4 Pro/24GB; coarse filtering helps large corpora but can slow small ones.

**Comparison conditions.** The threat model covers protocol-level retrieval privacy. Malicious clients and output PII leakage require separate protection. A 1.87% relevance gap does not equal 98.13% exact result-set agreement; very large speedups apply to the PSI subprotocol.

**Version.** The PDF uses Tan Li Hui Faith and Jiang-Ming Yang; formal HTML uses Tan Faith and Jiangming Yang. The version-specific forms remain separate.

The scientific description follows ICLR 2026 proceedings sections 2–4, PDF pages 3–10, Protocols 1–2, Tables 2–5 and Figure 2.

## GraphRAG Privacy

**[Exposing Privacy Risks in Graph Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-acl.899/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.899.pdf) · [Code](https://github.com/liule66/ACL26-GraphRAG-Privacy)

Authors: Jiale Liu, Jiahao Zhang, Suhang Wang.

**Mechanism.** Graph-based RAG exposes graph entities, relations and descriptions as additional objects of black-box knowledge extraction.

**Training and operation.** Targeted and untargeted attacks vary retrieval depth, query instructions and query count across Naive RAG, Microsoft GraphRAG and LightRAG. Prompt restrictions, relevance filtering and summary-based defenses are evaluated separately.

**Experiments and metrics.** Enron and HCM each use 5,000 documents and 250 attack queries. Entity and relation leakage is first measured against items returned for each query and then averaged. Cumulative unique coverage uses the entire graph as its denominator. Original-text extraction and generated graph descriptions are distinct outputs. Utility under defense thresholds uses 100 QA examples and ROUGE.

**Comparison conditions.** System configurations and context sizes differ. A leaked generated description may expose a graph representation without reproducing the source text. Extraction from these public corpora does not by itself establish harm from real private personal records. Report per-query leakage, whole-graph coverage and downstream utility separately.

**Version.** The arXiv v1 body contains a placeholder 2018 conference header. The scientific reading follows that v1 body; the formal Findings of ACL 2026 record is a separate identity source.

The scientific description follows arXiv:2508.17222v1, sections 3–5, PDF pages 3–9, Tables 1–5 and Figures 2–5. ACL 2026 Findings metadata establishes formal identity separately.

## DP-SynRAG

**[Differentially Private Synthetic Text Generation for Retrieval-Augmented Generation (RAG)](https://aclanthology.org/2026.findings-acl.62/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.62.pdf)

Authors: Junki Mori, Kazuya Kakizaki, Taiki Miyagawa, Jun Sakuma.

**Mechanism.** DP-SynRAG releases a differentially private synthetic corpus that can support repeated retrieval and answering.

**Training and operation.** Noisy keyword histograms define soft clusters with a maximum overlap L. Private means and thresholding identify neighbors; clipped, aggregated per-record token logits drive exponential-mechanism text generation. Task-oriented filtering of the released text uses nonprivate information.

**Experiments and metrics.** MedicalSynth, a textual MovieLens-1M task and a 102-example SearchQA subset are evaluated with three generators and five repeats. The reported total budget is epsilon 10, delta 0.001. Table 1 contrasts the synthetic-corpus release budget with DP-RAG per-query spending; a separate multi-query figure fixes total budget.

**Comparison conditions.** The stated adjacency adds or removes one record, so multiple records from one person need a separate privacy analysis. The service constructing the corpus accesses the raw data. Reusing the same released DP corpus is postprocessing; refreshing it spends additional budget. Rare facts create a utility trade-off. The linked DP-RAG repository is a comparison implementation, not a verified DP-SynRAG implementation.

The scientific description follows Findings of ACL 2026 proceedings, sections 3–5, PDF pages 3–8, Table 1 and Theorem 1.

## EPD

**[Ensemble Privacy Defense for Knowledge-Intensive LLMs against Membership Inference Attacks](https://aclanthology.org/2026.findings-eacl.145/)** · Findings of EACL 2026 · [PDF](https://aclanthology.org/2026.findings-eacl.145.pdf) · [Code](https://github.com/RageFu2004/Ensemble-Privacy-Defense)

Authors: Haowei Fu, Bo Ni, Han Xu, Kunpeng Liu, Dan Lin, Tyler Derr.

**Mechanism.** EPD combines target-model and base-model evidence through an external judge to reduce membership-inference success against knowledge-intensive models.

**Training and operation.** The target, either SFT or RAG, and the base model generate length-matched answers. Token cross-entropies and generated texts are passed to a DeepSeek-R1-8B judge. The defense adds generation and scoring calls without retraining the target.

**Experiments and metrics.** Seven membership attacks cover TriviaQA and SQuAD under RAG and SFT settings. Defense evaluation reports AUC, attack success and TPR at 1% FPR on TriviaQA. AGNews is SFT-only. Table 3 measures answer EM/F1 on 1,000 SFT QA examples. Judge and top-k ablations probe the ensemble.

**Comparison conditions.** This is an empirical attack defense; it supplies no differential-privacy guarantee. AUC below 0.5 must be interpreted with attack-score direction in mind. The reported 526.3-fold comparison is a multiplier, not an absolute percentage improvement. SFT utility results do not establish RAG utility. Three-model inference belongs in the cost account.

The scientific description follows Findings of EACL 2026 proceedings, sections 2–5, PDF pages 3–8, Tables 1–5 and Figure 4.

## ABack

**[Adaptive Backtracking for Privacy Protection in Large Language Models](https://aclanthology.org/2026.findings-acl.1857/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.1857.pdf)

Authors: Zhihao Yao, Yuxuan Gu, Xiachong Feng, Weitao Ma, Bo Li, Xiaocheng Feng, Bing Qin.

**Mechanism.** ABack detects emerging private-content disclosure during generation and rewrites a short preceding span.

**Training and operation.** Hard string and soft semantic matches trigger lookback. Prompted neutral, avoidance, leak-intent and leaked states, together with an offline prototype prior, identify the span to revise. The state labels are inferred through prompts.

**Experiments and metrics.** PriGenQA uses medical and financial settings with 5,000 questions and four models. A separately trained GRPO attacker evaluates 1,500 system-prompt attacks. ALR, ASR and CLR retain their own denominators; normalized ROUGE, METEOR and a judge form the utility composite. Three human evaluators, prior removal, alternative backtracking and detector ablations provide controls.

**Comparison conditions.** Prompted states are not direct neuron measurements. Avoiding target fine-tuning still entails offline-prior construction and additional model calls. Timing uses batch size one without KV caching. The independent attacker was not adapted to ABack. A composite utility change from 0.74 to 0.88 is an increase of 0.14 in that composite.

**Authors and versions.** The formal version has seven authors, including Bing Qin; the earlier arXiv version has six. Version-specific lists are retained.

The scientific description follows Findings of ACL 2026 proceedings, sections 3–5, PDF pages 3–9; Appendices B.2, C and D.

## ChronoPlay

**[ChronoPlay: A Framework for Modeling Dual Dynamics and Authenticity in Game RAG Benchmarks](https://proceedings.iclr.cc/paper_files/paper/2026/hash/78abb5f1206ca54c375084223de9c2ef-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/78abb5f1206ca54c375084223de9c2ef-Paper-Conference.pdf) · [Code](https://github.com/hly1998/ChronoPlay)

Authors: Liyang He, Yuren Zhang, Ziwei Zhu, Zhenghui Li, Shiwei Tong.

**Mechanism.** ChronoPlay maintains RAG benchmark slices that track changing game knowledge and shifting player interests.

**Training and operation.** Official material and wikis provide facts; community templates/personas shape questions. Synthesis and judging filter QA. Entity overlap with announcements triggers replacements; weighted topic JSD exceeding a threshold triggers resampling.

**Experiments and metrics.** Dying Light 2, Dune: Awakening and PUBG Mobile; four retrievers and six generators. Recall/F1/NDCG@3, judged correctness/faithfulness, fixed text-embedding-3 top-3 generation, single-dynamic ablations and expert authenticity choices are separated.

**Comparison conditions.** The updated benchmark evaluates systems; it does not itself establish continual policy learning. Synthesized player-like questions can differ from real demand. Entity matching can miss indirect updates, and slice changes in difficulty/topic/knowledge complicate a forgetting interpretation.

The scientific description follows ICLR 2026 proceedings sections 3–4, PDF pages 3–9, Tables 1–2 and Figures 3–8.

## RAG

**[Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://proceedings.neurips.cc/paper/2020/hash/6b493230-Abstract.html)** · NeurIPS 2020 · [PDF](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf) · [Code](https://github.com/huggingface/transformers)

Authors: Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela.

**Mechanism.** RAG treats DPR-retrieved documents as latent variables and marginalizes their BART generation probabilities at sequence or token level.

**Training and operation.** A top-k approximation supplies the document distribution. RAG-Sequence marginalizes complete-answer probabilities; RAG-Token mixes documents from the same candidate set for each output token. Training updates the query encoder and BART while freezing the document encoder and index; retrieval starts from supervised DPR.

**Experiments and metrics.** Four open QA datasets report EM; MS-MARCO evaluates generation, Jeopardy uses Q-BLEU and 452 human comparisons, and FEVER uses label accuracy. The 2018 Wikipedia index has about twenty-one million hundred-word chunks. Frozen-retriever/BM25 controls and 2016/2018 index swaps examine 82 changed office-holder answers.

**Comparison conditions.** Token-level mixing uses the retrieved set throughout decoding. Task fine-tuning without document labels still inherits DPR supervision from NQ/TriviaQA. The finite index-swap study addresses a bounded knowledge-update setting; continuing learning and reliable fact removal require additional experiments.

**Version.** Methods and results correspond to arXiv v4. The framework link is Transformers; the original environment used v 3.5.1.

The scientific description follows arXiv 2005.11401v4, sections 2–4, PDF pages 3–8. NeurIPS 2020 formal identity is recorded separately.

## SELF-INDEX

**[Self-Evolving Search Index](https://arxiv.org/abs/2609.19656)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.19656v1) · [Code](https://github.com/augustinLib/Self-Index)

Authors: Sangam Lee, Wonjae Lee, Sunghwan Kim, Deogyong Kim, Jaehoon Kim, Daye Nam, SeongKu Kang, Dongha Lee.

**Mechanism.** SELF-INDEX keeps the retriever and source text fixed while diagnosing co-retrieved keys and iteratively rewriting and validating index keys.

**Training and operation.** Each document retains its original key. New keys pass faithfulness, specificity and competing-key separation checks, and each document receives its highest key relevance score. A Query Simulator generates diverse optimization queries, and only validated edits are accepted.

**Experiments and metrics.** BRIGHT, three table-retrieval tasks, BrowseComp-Plus and LongMemEval-V2 report nDCG@10, answer/evidence recall and online API token cost. Main optimization uses simulated queries with evaluation queries withheld. Validation, co-retrieval and diversity controls accompany an offline budget table.

**Comparison conditions.** Model-based validation observes a finite competitor set. Added keys can contain errors even with unchanged source text. Offline simulation, diagnosis and rejected edits must be counted separately from online agent costs; reported online API savings exclude retrieval services and offline optimization.

The scientific description follows arXiv 2609.19656v1, sections 3–4, PDF pages 3–9, Tables 1–5, Figures 2–6 and Appendix B.6 cost definitions.

## SE-Search

**[SE-Search: Self-Evolving Search Agent via Memory and Dense Reward](https://arxiv.org/abs/2603.03293)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2603.03293v1)

Authors: Jian Li, Yizhang Jin, Dongqi Liu, Hang Ding, Jiafu Wu, Dongsheng Chen, Yunhang Shen, Yulei Qin, Ying Tai, Chengjie Wang, Xiaotong Yuan, Yabiao Wang.

**Mechanism.** SE-Search combines Think–Search–Memorize trajectories with atomic-query constraints and trains search agents using answer, memory and formatting/search rewards.

**Training and operation.** After each top-three retrieval, the agent extracts or revises memory. Answer CEM rewards memory; length and similarity thresholds identify valid atomic queries, with search rewards conditioned on answer success. GRPO uses the combined trajectory reward and masks returned external tokens from loss. The query reward anneals during training.

**Experiments and metrics.** Mixed NQ/HotpotQA training transfers to seven single-/multi-hop QA datasets evaluated by EM. Three-billion-parameter controls share E5 and the corpus. Incremental component ablations, model-size and call-count analyses use at most five searches and queries of 20–120 characters.

**Comparison conditions.** The memory organizes evidence within the current task. Reported generalization follows offline RL. Answer CEM can reward an answer string without sufficient evidence, and the combined trajectory score leaves per-retrieval causal credit unresolved. Fewer calls alone omit training and generation costs.

**Version.** The page date 2026/02/06 conflicts with the 2603 identifier month. Only the year is shown until the date basis is resolved; the precise read version is v1.

The scientific description follows arXiv 2603.03293v1, sections 3–4, PDF pages 3–8, Tables 1–3, Algorithm 1 and Figures 3–4.

## CARVE / V-RAGBench

**[Rethinking RAG in Long Videos: What to Retrieve and How to Use It?](https://arxiv.org/abs/2606.13141)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2606.13141v2)

Authors: Yuho Lee, Jisu Shin, Nicole Hee-Yeon Kim, Jihwan Bang, Juntae Lee, Kyuwoong Hwang, Fatih Porikli, Hwanjun Song.

**Mechanism.** CARVE chooses visual/textual and frame/segment representations for each video chunk, then carries the winning configuration into generation. V-RAGBench separates retrieval from answering using long-video evidence checks.

**Training and operation.** Four offline representation routes retrieve in parallel with configuration labels. A multimodal cross-encoder reranks them and keeps only the highest-scoring configuration per chunk. The benchmark uses hour-scale Ego4D/EgoLife videos and filters questions answerable without vision or from alternative evidence.

**Experiments and metrics.** The collection has 216 videos and 2,100 questions (1,800/300 split). Recall@5, nDCG@5 and model-judged answer pass rates compare eight baselines sharing embeddings. Human checks cover 577 QA items, 10,206 window/query pairs and 2,648 same-video query pairs. Routing, representation combinations, latency and third-person transfer are tested.

**Comparison conditions.** Model filtering and judging establish a conditional evaluation protocol, leaving universal shortcut exclusion unproven. Window-level human checks cannot certify absolute uniqueness for every question. Each query searches one source video. Four representations, captions and reranking all add offline or online costs.

The scientific description follows arXiv 2606.13141v2, sections 3–6, PDF pages 3–9 and Tables 1–6; values refer specifically to v2.

## VTG-RAG

**[VTG-RAG: Long-Video Reasoning via Query-Adaptive Coarse-to-Fine Sampling and Temporal Graph Retrieval](https://arxiv.org/abs/2611.18746)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.18746v1)

Authors: Yao Lu, Yunhao Wang, Yaxin Gao, Feifei Teng, Chenxiao Liu, Zhe Tang, Jiaheng Wei, Zhaowei Zhu, Shanqing Yu, Qi Xuan.

**Mechanism.** VTG-RAG first selects query-relevant video segments, builds a temporal multimodal graph, retrieves across frames/text/graph and compresses evidence into working memory for a second retrieval round.

**Training and operation.** A mean/variance relevance heuristic filters sixteen-second segments before resampling and reranking. Captions and ASR enter entity/relation fusion with temporal edges. Optional query-time truncation restricts retrieval; absent a time specification, the entire video is searchable.

**Experiments and metrics.** Video-MME and LongVideoBench (753 videos/1,337 questions) use matched base models and answer-input frame counts. Graph, sampling and two-round reasoning are ablated separately. Large-model gains at twenty-four answer frames are 2.40 and 1.19 percentage points.

**Comparison conditions.** The method uses ASR when official subtitles are unavailable. Official-subtitle baselines and ASR/caption evidence have different text access. Equal answer frames leave preprocessing budgets unmatched. No prefix-only test establishes future-leakage control; time filtering can retain future information already fused into nodes.

The scientific description follows arXiv 2611.18746v1, sections 3–4, PDF pages 5–15, Tables 1–4 and Figure 3.

## StreamRAG

**[StreamRAG: Enhancing Real-Time Video Understanding with Retrieval Augmentation](https://openaccess.thecvf.com/content/CVPR2026/html/Xie_StreamRAG_Enhancing_Real-Time_Video_Understanding_with_Retrieval_Augmentation_CVPR_2026_paper.html)** · CVPR 2026 · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xie_StreamRAG_Enhancing_Real-Time_Video_Understanding_with_Retrieval_Augmentation_CVPR_2026_paper.pdf)

Authors: Junlin Xie, Quanlong Zheng, Ruifei Zhang, Kuo Wang, Yanhao Zhang, Jinguo Luo, Haonan Lu, Xiang Wan, Guanbin Li.

**Mechanism.** StreamRAG detects event boundaries in arrived video, validates and reuses previous caption prefixes, and chooses historical knowledge injection according to query recency.

**Training and operation.** A depth score from adjacent-frame semantic similarity triggers segmentation. New visual context scores old captions in parallel; confidence disagreements trigger regeneration. LLM recency scores and top-three historical relevance select the newest, a few or more captions.

**Experiments and metrics.** OVO-Bench and StreamingBench compare Qwen2-VL/ViSpeak before and after integration. SES/KEA/DKI ablations, fixed segmentation/retrieval and quality–latency curves inspect prefix reuse. Approximately 18% reuse balances quality and speed; higher reuse speeds processing while reducing accuracy.

**Comparison conditions.** Textual-prefix reuse still requires a new visual forward pass and verification. Table 3 speedups concern the stated processing stage, leaving complete stream throughput and response guarantees separate. Weighted gating is heuristic. Offline full-video systems and prefix-only online models have different information access.

The scientific description follows CVPR 2026 proceedings, sections 3–4, PDF pages 3–8, Tables 1–6 and Figures 2–4.

## DPR

**[Dense Passage Retrieval for Open-Domain Question Answering](https://aclanthology.org/2020.emnlp-main.550/)** · EMNLP 2020 · [PDF](https://aclanthology.org/2020.emnlp-main.550.pdf) · [Code](https://github.com/facebookresearch/DPR)

Authors: Vladimir Karpukhin, Barlas Oguz, Sewon Min, Patrick Lewis, Ledell Wu, Sergey Edunov, Danqi Chen, Wen-tau Yih.

**Mechanism.** DPR learns inner-product retrieval with separate BERT query/passage encoders, in-batch negatives and BM25 hard negatives, enabling an offline passage index.

**Training and operation.** Two BERT-base CLS representations give 768-dimensional vectors. Contrastive likelihood trains both encoders; positive passages for other batch questions and one BM25 negative per question are shared as negatives. A FAISS index supports retrieval, and a separately trained BERT reader selects passages and extracts spans.

**Experiments and metrics.** Five QA datasets report top-twenty/top-hundred answer hits and end-to-end EM. Cleaned December 2018 Wikipedia supplies 21,015,324 hundred-word passages. Batch/negative, sample-size, similarity/loss, transfer and joint-training ablations are included. Single-dataset NQ top-twenty is 78.4% versus BM25 59.1%; SQuAD favors BM25.

**Comparison conditions.** The main top-k metric is the share of queries with at least one answer-containing passage. Table 2 uses broader caption wording. Answer-string matching provides a retrieval proxy. Static Wikipedia and mostly single-hop extraction constrain generalization. Memory FAISS versus file-backed Lucene timings require separate indexing/encoding accounting.

The scientific description follows EMNLP 2020 proceedings, sections 3–6, PDF pages 2–8, Tables 1–4; reader extraction, training filtering and speed settings inspected.

## OSCAR

**[OSCAR: Online Soft Compression for RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/064aae662bdd38d031e33596b215d50c-Paper-Conference.pdf) · [Code](https://github.com/naver/pisco)

Authors: Maxime Louis, Thibault Formal, Hervé Déjean, Stéphane Clinchant.

**Mechanism.** OSCAR maps query-conditioned documents to soft tokens and uses the same forward pass to support reranking.

**Training and operation.** A small LM or the generator's first layers encode the query, document and memory tokens. A mapping/pretraining stage aligns small-model states. Mistral-7B uncompressed-RAG answers provide sequence distillation; reranker scores supervise an RR token. The compressor is trained and the generator receives LoRA updates.

**Experiments and metrics.** 893k training queries with five 128-token passages each; six QA tasks mainly use ten passages, with PubMed, BM25 and ASQA extensions through fifty passages. Answer containment, judged answers, paired GPT-4o comparisons, compression/query/pretraining/frozen-generator/reranking ablations and profiler FLOPs are reported.

**Comparison conditions.** Teacher answers and scores provide supervision. Soft tokens are tied to the generator and changing the backbone requires adaptation. The reported two-to-five-fold reductions primarily concern profiled FLOPs for standard input, with retrieval and offline training outside that measurement.

**Version.** Formal title: Online Soft Compression for RAG. The reviewed arXiv v2 title is Online Soft Compression And Reranking. A conflicting first-date/identifier record supports only year-level display.

The scientific description follows arXiv 2504.07109v2 sections 3–4, Tables 1–2, Figures 3–5 and section 4.3.

## HybridDeepSearcher

**[Hybrid Deep Searcher: Scalable Parallel and Sequential Search Reasoning](https://arxiv.org/abs/2508.19113)** · arXiv · [PDF](https://arxiv.org/pdf/2508.19113) · [Code](https://github.com/dayoon-ko/HybridDeepSearcher)

Authors: Dayoon Ko, Jihyuk Kim, Haeju Park, Sohyeon Kim, Dahyun Lee, Yongrae Jo, Gunhee Kim, Moontae Lee, Kyungjae Lee.

**Mechanism.** Hybrid Deep Searcher combines parallel query exploration with sequential reasoning through supervised hybrid search trajectories.

**Training and operation.** HDS-QA embeds entity-feature questions into existing questions. Four samples for each of 1,987 questions yield 2,111 successful trajectories from 773 questions. Qwen3-8B receives one epoch of full-parameter SFT with search-result tokens masked; each round retrieves/summarizes multiple queries in parallel.

**Experiments and metrics.** MuSiQue, FanOutQA, FRAMES, MedBrowseComp and BrowseComp-dagger, a 150-question subset solvable by o3 within five minutes. F1/judged accuracy, turns, area under the accuracy–turn curve and search-API curves are distinct. Matched 7B training, summarizer ablations and Wikimedia top-10 coverage supplement the main tests. The matched 7B policy is Qwen2.5-7B.

**Comparison conditions.** Turn-curve AUC differs from ROC-AUC and wall-clock latency. A round can include multiple searches and 32B summary calls. Low API budgets can be less favorable. Final-correct traces can contain intermediate errors; the selected BrowseComp subset and separate Wikimedia coverage test retain their own scope.

**Version.** Methods and experiments refer to arXiv2508.19113v3; first submission and read version remain separate.

The scientific description follows arXiv 2508.19113v3 sections 3–5, Tables 1–3, Figure 4 and Appendix D.2.

## Knowledgeable-R1

**[Resisting Contextual Interference in RAG via Parametric-Knowledge Reinforcement](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4dbcd4ba82866fdefc7ea0d15e9a72f2-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/4dbcd4ba82866fdefc7ea0d15e9a72f2-Paper-Conference.pdf) · [Code](https://github.com/lcy80366872/knowledgeable-R1)

Authors: Chenyu Lin, Yilin Wen, Du Su, Hexiang Tan, Fei Sun, Muhan Chen, Chenfu Bao, Zhonghou Lyu.

**Mechanism.** Parametric-Knowledge Reinforcement jointly trains query-only answers, context-conditioned answers and the retention of parametric-answer trajectories under context.

**Training and operation.** PK and CK generate samples separately. RPK reuses the PK answer tokens and rescores them under query plus context. Local advantages and a global CK/RPK comparison train the branches; adaptive beta weakens negative RPK advantages under PPO-style clipping.

**Experiments and metrics.** KnowQA's correct, adversarial, self-conflicting, irrelevant and partly relevant contexts; ConFiQA, ExplainPE and three multi-hop QA tasks. Full-population EM and the query-only-correct PK subset are separate. Four 3B–14B backbones, matched training data/rollouts and objective/advantage/beta ablations support comparison. Matched training uses one epoch.

**Comparison conditions.** The protocol uses benchmark-provided top-5 context, so it measures generation-side interference resistance. Conditional PK subsets differ from complete test populations. Parametric answers can be outdated; knowledge retention and timely new evidence can trade off. Adaptive modulation is biased and carries no universal safety guarantee.

**Version.** The v4 title matches the formal paper; earlier versions use Knowledgeable-R1. The v4 body has Zhonghou Lyu and eight authors including Hexiang Tan; formal metadata uses Lv, and early v1 omits Tan.

The scientific description follows arXiv 2506.05154v4 sections 3–4 and Tables 1–5.

## GraphRAG-Bench

**[When to use Graphs in RAG: A Comprehensive Analysis for Graph Retrieval-Augmented Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6c9e01d6cefbbf4cdd265032550e767f-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6c9e01d6cefbbf4cdd265032550e767f-Paper-Conference.pdf) · [Code](https://github.com/GraphRAG-Bench/GraphRAG-Benchmark)

Authors: Zhishang Xiang, Chuanjie Wu, Qinggang Zhang, Shengyuan Chen, Zijin Hong, Xiao Huang, Jinsong Su.

**Mechanism.** GraphRAG-Bench separates factual queries, complex reasoning, summarization and creative tasks across fiction and medical corpora to study when graph retrieval helps.

**Training and operation.** GPT-4.1 derives a logical ontology and reference evidence/questions from text, followed by screening/revision. Seven graph/tree frameworks and ordinary RAG are compared through structural, retrieval and generation measurements.

**Experiments and metrics.** NCCN guidelines and old Gutenberg fiction, four tasks, GPT-4o-mini main generation and additional Qwen2.5-14B results. Context Relevance averages two discrete ratings; Evidence Recall uses reference claims. Generation accuracy, ROUGE-L, faithfulness, coverage, index/query tokens and graph statistics remain task-specific.

**Comparison conditions.** Generated ontology and graph-guided questions can introduce bias. The v1 FC expression can exceed one; the pinned code instead combines a standard F-beta with semantic similarity at default 0.75/0.25. The body, code and table-run versions remain unaligned, so the table's executed formula is unresolved. Missing medical-global results are missing entries.

The scientific description follows arXiv 2506.05690v1 sections 3–4, Tables 2–3 and Appendices B.1/B.2/D/F; pinned metric code has a separate version record.

## WebSeer

**[WebSeer: Training Deeper Search Agents through Reinforcement Learning with Self-Reflection](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ad922aa85d4027ff3502e8e5f406e828-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ad922aa85d4027ff3502e8e5f406e828-Paper-Conference.pdf) · [Code](https://github.com/99hgz/WebSeer)

Authors: Guanzhong He, Zhen Yang, Jinxin Liu, Bin Xu, Lei Hou, Juanzi Li.

**Mechanism.** WebSeer trains search agents with correction-guided cold-start traces and repeated answer attempts during RL, then evaluates single final submissions.

**Training and operation.** Different prompts make one base model a reasoner and verifier. Gold answers filter verifier feedback and final-correct reflection trajectories; tool observations are masked in training loss. SRRL returns answer-token F1 during training, permits renewed search/answers and uses GRPO with asymmetric clipping and attempt discounts.

**Experiments and metrics.** Single/multi-hop QA plus FanOutQA, FRAMES and SimpleQA. Main QA samples use 512 questions per set, with 125 Bamboogle questions. Judged accuracy, tool calls, 3B/7B/14B scaling, SFT mixtures, single-submit RL and reward-weight ablations are reported.

**Comparison conditions.** Training reflection uses oracle answer filtering, whereas inference receives no gold-feedback loop. Wikipedia-restricted training and open-web evaluation differ from static-2022 corpus baselines. Tool counts omit other cost axes. Small models can suffer formatting collapse or SFT regressions.

**Version.** The formal PDF names Bin Xu; the citation field Bin, Xu is preserved literally and is not mechanically inverted into Xu Bin.

The scientific description follows ICLR 2026 proceedings sections 3–5, PDF pages 3–9, Tables 1–3 and Figures 3–5.

## LDAR

**[Beyond RAG vs. Long-Context: Learning Distraction-Aware Retrieval for Efficient Knowledge Grounding](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c7201deff8d507a8fe2e86d34094e154-Paper-Conference.pdf) · [Code](https://github.com/ku-dmlab/LDAR)

Authors: Seongwoong Shim, Myunsoo Kim, Jae Hyeon Cho, Byung-Jun Lee.

**Mechanism.** LDAR learns a continuous quantile interval over query–passage similarities to balance information coverage and distraction.

**Training and operation.** Frozen embeddings and the answering LM surround a small policy network. Periodic similarity encoding, a Transformer and attention pooling predict two Beta distributions for interval endpoints. Answer-correctness feedback trains the policy; the main objective has no token penalty.

**Experiments and metrics.** LaRA location/reasoning/comparison at 32k/128k with 8:2 training/test splits. Unanswerable hallucination tasks use zero-shot transfer from the location-trained model; additional transfer uses HELMET NQ/HotpotQA. Judged answers, tokens, location latency and 100k/500k-call amortization have separate scopes. GPT-4o judges answer correctness.

**Comparison conditions.** A contiguous similarity interval restricts evidence combinations. Utility depends on the reader/corpus distribution. Direct training on unanswerable tasks produced an unhelpful refusal policy and is excluded from the stated training setup. Token savings and deployment-volume-dependent total cost need separate timing evidence.

**Version.** The v2 body uses Jae Hyeon Cho; formal metadata shortens this to Jae Cho.

The scientific description follows arXiv 2509.21865v2 sections 3–5, Algorithm 1, Tables 1–3 and Figures 3–5.

## ARC-JSD

**[Attributing Response to Context: A Jensen–Shannon Divergence Driven Mechanistic Study of Context Attribution in Retrieval-Augmented Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ed67dff7cb96e7e86c4d91c0d5db49bb-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ed67dff7cb96e7e86c4d91c0d5db49bb-Paper-Conference.pdf) · [Code](https://github.com/ruizheliUOA/ARC_JSD)

Authors: Ruizhe Li, Chen Chen, Yuchen Hu, Yanjun Gao, Xi Wang, Emine Yilmaz.

**Mechanism.** ARC-JSD attributes a fixed generated response to context sentences by measuring output-distribution changes after sentence deletion.

**Training and operation.** The complete context first produces a response. Each sentence-deleted context is then used to score the same response; token-level Jensen–Shannon divergence is aggregated for sentence ranking. Logit Lens and activation ablations inspect attention heads and MLP layers. Multiple forward passes and internal/logit access are required.

**Experiments and metrics.** The reviewed arXiv v5 samples 440 TyDi English, 1,000 HotpotQA and 1,000 MuSiQue development examples across four instruction-tuned models from 1.5B to 9B. Top-1 overlap with labelled evidence, theoretical FLOPs and component ablations are separate measurements. A Qwen2-7B gating demonstration uses a described 200-example HotpotQA sample.

**Comparison conditions.** Distributional influence and evidence support answer different questions; an influential sentence can be false. Top-1 attribution leaves joint multi-hop evidence incomplete. The 200-example selection description and Table 4's hallucination-rate denominator require alignment before broad extrapolation. The reported 13.4% to 8.2% change is a conditional example with factual F1 76.1 to 75.9.

**Version.** Formal identity is ICLR 2026; the scientific analysis here reads arXiv 2505.16415v5. Formal author capitalization is normalized for display without asserting an author-name change.

The scientific description follows arXiv 2505.16415v5, sections 3–8, Equations 1–4, Tables 1–5 and Figures 2/4.

## RAVENEA

**[RAVENEA: A Benchmark for Multimodal Retrieval-Augmented Visual Culture Understanding](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1f2dbafda518a76a57381548453f337a-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/1f2dbafda518a76a57381548453f337a-Paper-Conference.pdf) · [Code](https://github.com/yfyuan01/RAVENEA)

Authors: Jiaang Li, Yifei Yuan, Wenyan Li, Mohammad Aliannejadi, Daniel Hershcovich, Anders Søgaard, Ivan Vulić, Wenxuan Zhang, Paul Pu Liang, Yang Deng, Serge Belongie.

**Mechanism.** RAVENEA uses human-labelled culturally relevant image–document pairs to train multimodal retrieval and separately evaluate cultural QA and captioning.

**Training and operation.** GPT-4o assisted captions retrieve English-Wikipedia BM25 candidates. Annotators rate country association, topic and explicit visual representation for top-10 documents and add missing evidence. CAC trains CLIP/SigLIP with relevance classification, ranking and score regularization.

**Experiments and metrics.** Eight countries, 1,868 instances, 2,331 visual QA examples, 655 caption examples and 18,680 image–document pairs. Approximately 85/5/10 splits remove duplicate documents across splits. Seven retrievers and seventeen VLMs in body tables are evaluated; caption human comparisons cover fourteen VLMs. RegionScore–human Kendall tau is 0.442.

**Comparison conditions.** RegionScore measures country-name/demonym occurrence, leaving detailed cultural accuracy separate. Eight countries and English Wikipedia limit coverage. The abstract/formal-page fifteen VLMs, body seventeen and human-evaluation fourteen are distinct. Different quality-control kappas correspond to different samples/tasks. In read v2 Equation 5, regularization acts on image-document similarity scores; a document-vector decorrelation theorem is not established.

**Version.** The v2 body uses Paul Pu Liang; formal metadata displays Paul Liang.

The scientific description follows arXiv 2505.14462v2 sections 2–4, Tables 1–3, Figure 6 and Appendices B/H/I.1.

## PRISM

**[PRISM: Enhancing PRotein Inverse Folding through Fine- Grained Retrieval on Structure-Sequence Multimodal Representations](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fb3e5143caec480036c43b063e1a55a1-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/fb3e5143caec480036c43b063e1a55a1-Paper-Conference.pdf)

Authors: Sazan Mahbub, Souvik Kundu, Eric P. Xing.

**Mechanism.** PRISM retrieves residue-neighborhood structure/sequence representations to improve protein inverse folding through mixed self- and cross-attention.

**Training and operation.** A base inverse-folding model estimates a query sequence, which is encoded with the target backbone. Per-residue vectors from CATH training proteins form a GPU database. The main configuration deterministically retrieves the top 35 neighbors, followed by structure encoding and a two-layer hybrid decoder. A trainable latent-variable retrieval formulation is separate from the deterministic main approximation.

**Experiments and metrics.** CATH-4.2, TS50/500, CAMEO2022, a date-split PDB set and eleven orphan proteins are measured with amino-acid recovery and perplexity; ESMFold/AF2 predictions supply RMSD, sc-TM and pLDDT. Retrieval count, structure-only encoding, decoder, base model, expanded library and iteration ablations are included. Table 5 separates base, retrieval and decoding time; complete generation takes about 14.3% longer than the base.

**Comparison conditions.** Native-sequence recovery and computed folding scores do not establish experimental function. A training-split-only main library does not eliminate pretraining or homologous-structure overlap. Expanded-library diagnostics use different access permissions. Eleven orphan proteins cannot establish transfer to every novel backbone; local similarity alone does not validate functional motifs.

**Version.** An ICLR 2025 MLMP workshop version and the ICLR 2026 extension are one work. The first arXiv date, 2025-10-12, is not necessarily its earliest public appearance. This is distinct from the category-discovery method also called PRISM.

The scientific description follows arXiv:2510.11750v2, sections 3–4, Tables 1–10 and Appendix G library-access conditions. ICLR 2026 formal title/authors are recorded separately.

## DualFlow

**[Unified Multi-Modal Interactive and Reactive 3D Motion Generation via Rectified Flow](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a783b0bba6aaa9dec34aca6500d853cd-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a783b0bba6aaa9dec34aca6500d853cd-Paper-Conference.pdf)

Authors: Prerit Gupta, Shourya Verma, Ananth Grama, Aniket Bera.

**Mechanism.** DualFlow retrieves motion examples using spatial, bodily and rhythmic cues and combines them with rectified flow for paired interaction and reaction generation.

**Training and operation.** GPT-4o decomposes text into three descriptions. CLIP/Jukebox channels retrieve semantic- and length-matched examples from text/music, and multimodal DualFlow blocks consume retrieved motion. Reaction mode normally sees ten future actor frames; L=0 supplies a strictly causal UC control. Flow, geometry, synchronization and contrastive losses train jointly.

**Experiments and metrics.** InterHuman-AS, DD100 and MDD evaluate FID, text–motion R-Precision/MMDist, Diversity/Multimodality, BAS/BED and human ratings separately. RAG, look-ahead, contrastive loss and music-feature removals are tested. A ten-second, thirty-FPS RTX5090 example compares twenty-step flow with fifty-step DDIM generation times.

**Comparison conditions.** Ten-frame look-ahead has different causal access from history-only reaction, for which L=0 is the relevant comparison. Metric winners vary. Generator and losses change with the pipeline, limiting attribution of speed to retrieval. Timings may omit GPT decomposition and library construction. A similarly named social-interaction dataset is separate.

The scientific description follows arXiv 2509.24099v3, sections 3–4, Tables 1/3/4, Figure 4 and RAG/CLA ablations; ICLR 2026 identity recorded separately.

## RAG4DMC

**[RAG4DMC: Retrieval-Augmented Generation for Data-Level Modality Completion](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d1b4076ae067dd23bad5ac2693547a01-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/d1b4076ae067dd23bad5ac2693547a01-Paper-Conference.pdf)

Authors: Ningxin He, Yongheng Deng, Yongjian Fu, Sheng Yue, Zehui Zhang, Tiegang Gao.

**Mechanism.** RAG4DMC aligns internal and external multimodal databases and retrieves examples to generate raw missing modalities for downstream training.

**Training and operation.** Complete internal and external paired samples form databases. Frozen encoders feed bidirectional trainable MLP maps, external-sample clustering and CSLS mutual-neighbor/Procrustes alignment. Same-modality top-ten retrieval is reranked through a pseudo-embedding of the missing modality. BLIP2/SDXL generate multiple candidates; semantic similarity with BLEU or NIQE selects a completion.

**Experiments and metrics.** MSCOCO, Flickr30K and RSICD simulate missing training modalities while retaining complete test examples. External CC3M and NWPU each contribute 10k sampled pairs. Completed data train CLIP retrieval or LoRA-adapt LLaVA captioning, evaluated with R@1/5, CIDEr and BERTScore. Direct generation, internal/mixed/aligned databases, 10%–70% missingness and candidate counts are controlled.

**Comparison conditions.** Downstream utility does not establish per-example completion truth. Caption-referenced BLEU selection may favor reuse. MLP, CLIP and LLaVA stages require training; multiple generated candidates add cost. External domain shift can hurt ordinary RAG. Simulated missingness does not cover every real missing-data mechanism.

**Authors and versions.** The reviewed PDF orders He, Deng, Fu, Yue, Zhang and Gao. Landing metadata moves Yue before Fu and has an anomalous Zehui field; another OpenReview version puts Deng first. Lists remain attached to their actual versions.

The scientific description follows ICLR 2026 proceedings, sections 3–4, PDF pages 3–9, Tables 1–5; Appendix A.8 splits and A.9 complexity.

## Reaction-Thinker

**[Towards Knowledge‑and‑Data‑Driven Organic Reaction Prediction: RAG‑Enhanced and Reasoning‑Powered Hybrid System with LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/788eacd23404e97282e465be89cf7a99-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/788eacd23404e97282e465be89cf7a99-Paper-Conference.pdf) · [Code](https://github.com/GuliGuli-Boom/Reaction-Thinker)

Authors: Qingyu Wang, Xinyuan Cai, Xiang Cheng, Yuzhe Gao, Bo Xu.

**Mechanism.** Reaction-Thinker routes organic-reaction inputs to a retrieval-based predictor or an SFT/GRPO reasoning predictor according to the availability of similar examples.

**Training and operation.** A molecular-fingerprint MLP predicts reaction type; an embedding-L2 threshold retrieves ORD training examples of that type. Available examples feed a Qwen3-32B RAG branch, while the remaining inputs use another 32B reasoning branch. CoT training has access to target products and filters successful traces. GRPO combines format, length, valid-SMILES and product-EM rewards.

**Experiments and metrics.** ORD has 832k training and 86k test reactions. Metrics include normalized EM, validity and three fingerprint similarities. The 81.7% retrieval-available subset has EM 94.70%; the remaining 18.3% has 68.24%, giving weighted overall EM 89.86%. Same-Qwen3 RAG/direct-SFT, threshold, SFT warm-start and FTS-reward ablations are included. GPT-4o uses only a 500-question subset.

**Comparison conditions.** The 94.70% result belongs to a selected subset. Reported 7.5%/13.9% improvements are relative gains. Correct CoT products do not validate reaction mechanisms, and similar-case coverage differs from novel-reaction generalization. FTS encourages copying reactants; Retro* retraceability of an incorrect prediction is separate from experimental product verification.

The scientific description follows ICLR 2026 proceedings, sections 2–3, PDF pages 3–10, Tables 1–5, threshold routing and Retro* evaluation; Appendix A.2 code association.

## RESCUE

**[RESCUE: Retrieval Augmented Secure Code Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7eb9349690db0925a9fb09dbe2ee7cf0-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7eb9349690db0925a9fb09dbe2ee7cf0-Paper-Conference.pdf) · [Code](https://github.com/steven1518/RESCUE)

Authors: Jiahao Shi, Tianyi Zhang.

**Mechanism.** RESCUE retrieves security guidance and sliced secure-code examples to guide code generation and repair.

**Training and operation.** A corpus of 704 vulnerability-fix pairs supports recursive CWE guidance and explanations. Bidirectional data- and control-flow slicing extracts relevant code. Draft-code, API and reasoning analysis select CWE guidance, followed by thresholded code retrieval and reciprocal-rank fusion.

**Experiments and metrics.** Six LLMs are tested on 94 CodeGuard+ tasks and on HumanEval+, BigCodeBench and LiveCodeBench v5. Secure Rate, functional Pass@1 and joint functional-plus-CodeQL Secure Pass@1 are distinct measures. The first two benchmarks use 100 samples per question; the latter two use ten. Component, token and cost analyses complement functional-only results on the three general benchmarks.

**Comparison conditions.** CodeQL covers particular static checks; a nonfunctional no-op can satisfy a security-only test. Some functional Pass@1 results decline. Baseline access to tools and security information differs, so jointly correct and secure behavior is the useful comparison target.

The scientific description follows ICLR 2026 proceedings, sections 2–3, PDF pages 3–9, Tables 1–3.

## FHE-Coder

**[FHE-Coder: Benchmarking Secure Agentic Code Generation for Fully Homomorphic Encryption](https://proceedings.iclr.cc/paper_files/paper/2026/hash/837bc5db12f3d394d220815a7687340c-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/837bc5db12f3d394d220815a7687340c-Paper-Conference.pdf)

Authors: Mayank Kumar, Jiaqi Xue, Mengxin Zheng, Qian Lou.

**Mechanism.** FHE-Coder combines security-parameter estimation, API retrieval and compilation/function/security feedback to constrain fully homomorphic encryption code generation.

**Training and operation.** An LLM extracts requirements; Lattice Estimator constrains parameters and prompts Dafny-style pseudocode. Expert-augmented Doxygen documentation supplies retrieval. ReAct iterates generation/checking/revision at most ten times, checking APIs, parameters and input encryption. Verified subroutines compose larger circuits; alternative estimation/docs test CKKS.

**Experiments and metrics.** Four LLMs and five repeats evaluate ten main TFHE tasks and Softmax/Attention/Transformer extensions. Functional Pass@1 and joint functional/security-check Pass@1 remain separate. Vector Addition adds Formalizer, RAG and Verifier successively; structured decomposition is evaluated on complex tasks. Latency compares generated-program execution with expert-program execution.

**Comparison conditions.** Rules and parameter estimates cover specified checks; they leave arbitrary program behavior, side channels and general cryptographic security outside the demonstrated guarantee. Dafny-style prompts alone supply no full-program proof. One-task component additions limit general RAG attribution. Ten-turn budgets and execution latency require separate agent-response accounting.

**Version.** TFHE-Coder (2025) is an earlier related version. Its TFHE-only experiments do not substitute for the formal extension; first-publication month for the formal title remains unknown.

The scientific description follows ICLR 2026 proceedings, sections 3–5, PDF pages 4–10, Tables 1–2 and Figures 5–10; TFHE/CKKS, iteration limit and Latency definition checked.

## TTS

**[Incentive-Aligned Multi-Source LLM Summaries](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cba5f2c37ed6599fb9338e470a05e05a-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/cba5f2c37ed6599fb9338e470a05e05a-Paper-Conference.pdf) · [Code](https://github.com/jeffjiang1204/incentive-aligned-multi-source-LLM-summaries)

Authors: Yanchen Jiang, Zhe Feng, Aranyak Mehta.

**Mechanism.** TTS excludes each source from its own scoring-claim construction, then filters sources by agreement beyond chance before summarizing.

**Training and operation.** Leave-one-out sources or two cross-groups construct atomic claims, followed by support/refute/abstain extraction. Same-task agreement is contrasted with mismatched-task agreement. Thresholded source filtering precedes generation. Honest-incentive arguments assume independent claim blocks, conditional independence given truth, positive average information margins and agreement between text and extracted strategies.

**Experiments and metrics.** NQ has 1,100 and ClashEval 1,299 examples. The main answer-conditioned synthetic pool has four reliable, one low-quality and two unreliable sources; small natural-web cases are separate. Model-judged answer accuracy and long-reference claim precision/recall accompany stance flipping, four uninformative coordinating sources and A/B grouping. Seven-source mean cost is about 174k input, 12.7k output and 116.9k reasoning tokens/query.

**Comparison conditions.** Label-free scoring still relies on assumptions about truth and source relationships. Copying, common bias and correlated errors can violate them. One passage says six sources while listed categories total seven. Long-reference recall includes off-topic content. The controlled pool and stated token/pricing configuration bound deployment claims.

The scientific description follows ICLR 2026 proceedings, sections 2–4, PDF pages 3–10, A1–A3, Tables 1–2/Figures 3–4 and section 3.5 compute optimization.

## SynthWorlds

**[SynthWorlds: Controlled Parallel Worlds for Disentangling Reasoning and Knowledge in Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b213d870740582dd6af77bbdaed900c9-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b213d870740582dd6af77bbdaed900c9-Paper-Conference.pdf) · [Code](https://github.com/behavioral-data/synthworlds)

Authors: Ken Gu, Advait Bhat, Mike A. Merrill, Robert West, Xin Liu, Daniel McDuff, Tim Althoff.

**Mechanism.** SynthWorlds creates real-name and synthetic-name parallel corpora from the same fact graph to measure familiarity-related knowledge advantages.

**Training and operation.** Wikidata subgraphs are renamed consistently by entity type. Synthetic documents are generated first, then symbolically mapped back to real names. Six motifs form two-to-four-hop QA; navigation tasks vary difficulty. Knowledge Advantage is real-mapped minus synthetic-mapped performance.

**Experiments and metrics.** Each world has 6,290 documents and approximately 1.5M tokens, 1,200 paired QA tasks and 1,000 paired navigation tasks. Six models test closed-book, single-step RAG, IRCoT and gold-document reading. Navigation compares links-only with content-plus-links under a thirty-step cap. QA uses F1 and Recall@5; navigation uses success rate.

**Comparison conditions.** Renaming changes familiarity while tokenization, lexical form, retrieval and reasoning difficulty can also change. The performance gap is therefore a controlled diagnostic with assumptions. Gold-document conditions remove the retrieval bottleneck. Finite graphs and generated distributions limit broad extrapolation.

The scientific description follows arXiv 2510.24427v3 sections 3–6, Tables 1/3, Figures 2–5 and Appendices B/C.

## MC-Search

**[MC-Search: Evaluating and Enhancing Multimodal Agentic Search with Structured Long Reasoning Chains](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0d46e6f166d05ce51bad7fa42ad9cdd5-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0d46e6f166d05ce51bad7fa42ad9cdd5-Paper-Conference.pdf) · [Code](https://github.com/YennNing/MC-Search)

Authors: Xuying Ning, Dongqi Fu, Tianxin Wei, Mengting Ai, Jiaru Zou, Ting-Wei Li, Hanghang Tong, Yada Zhu, Hendrik Hamann, Jingrui He.

**Mechanism.** MC-Search constructs five multimodal search-chain topologies to evaluate answers, gold-evidence coverage and step-count deviation.

**Training and operation.** About 21k Wikipedia image/text trajectories are generated. HAVE checks redundancy using answer-F1 loss after evidence deletion and downstream-entity navigation; multi-model filtering leaves 3,333 items. Agents can search text with text, images with text or images with images, normally top-one per step. Search-Align applies conversational SFT to validated traces with added reasoning.

**Experiments and metrics.** Six backbones, four commercial and two open, report F1, no-retrieval differences, gold-chain/evidence conditions, judge scores, HPS and RD for each topology. HPS deduplicates hits against the gold-step denominator; RD is the absolute predicted/reference step-count difference. Top-three/five, soft-HPS, 100 human examples and alternative-model reference chains are additional controls.

**Comparison conditions.** HAVE and LLM uniqueness filtering do not prove necessity across all valid paths. Zero RD says nothing about order or dependency correctness. Shared generation/filter/judge biases remain. The reviewed appendix and public agent/evaluation code do not specify the SFT split, so training gains do not establish independent generalization. Error categories can overlap.

**Authors and versions.** An earlier OpenReview draft lists seven authors; the reviewed body and formal catalogue list ten. Version-specific lists remain separate.

The scientific description follows arXiv:2603.00873v1, sections 2–4, Equations 2–5, Tables 3–4 and Appendices G/I/J/K; formal ICLR 2026 identity is separate.

## ImageRAG

**[ImageRAG: Dynamic Image Retrieval for Reference-Guided Image Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/136729ae4b0fee25a0d28077442506da-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/136729ae4b0fee25a0d28077442506da-Paper-Conference.pdf) · [Code](https://github.com/rotem-shalev/ImageRAG)

Authors: Rotem Shalev-Arkushin, Rinon Gal, Amit H. Bermano, Ohad Fried.

**Mechanism.** ImageRAG diagnoses concepts missing from an initial generated image and retrieves references to guide a second generation.

**Training and operation.** A VLM judges the initial text-to-image output, describes missing content/style and writes detailed retrieval captions. CLIP retrieves reference images, which enter OmniGen or IP-Adapter/OMiniControl interfaces. Dedicated RAG-generator training is unnecessary; reranking, repeated rounds and thresholds are optional configurations.

**Experiments and metrics.** A 350k-image LAION retrieval subset supports ImageNet, the first 1,000 iNaturalist categories and CUB, with Flowers/Dogs/Cars extensions. Metrics include open-CLIP, SigLIP, DINO and GPTScore. Sixty-seven participants provide 977 pairwise comparisons and 231 absolute judgments. Prompt rewriting, original/short-concept retrieval, reranking, VLM and database size are ablated.

**Comparison conditions.** VLM diagnosis and database coverage constrain triggering, especially for ambiguous rare names. Absolute human evaluation selects examples judged initially unsuccessful by the VLM. Some comparisons reuse published example images instead of rerunning every system. Initial generation, diagnosis and regeneration still consume compute. This differs from the remote-sensing work with the same name.

The scientific description follows arXiv:2502.09411v2, sections 3–5, Tables 1–4, human evaluation section 4.1.1 and Appendix E.5; ICLR 2026 formal identity is separate.

## RING

**[RING: Retrieval-Internalized Generation for Continual Large-Scale Knowledge Injection](https://aclanthology.org/2026.findings-emnlp.1940/)** · Findings EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.1940.pdf)

Authors: Shicheng Xu, Liang Pang, Liyi Chen, Zihao Wei, Jingcheng Deng, Yan Gao, Yi Wu, Yao Hu, Huawei Shen, Xueqi Cheng.

**Mechanism.** RING stores a corpus in a knowledge-specialist feed-forward branch and generates a short retrieval text before answering.

**Training and operation.** The base MLP is copied into base and knowledge experts. Continual pretraining updates memory up/down projections under DCA masks. SFT freezes memory and trains routing and gating. GSPO combines format, title/content LCS, reference and judge rewards. The approximately 200-token retrieval text is generated from memory.

**Experiments and metrics.** News2025 contains 170k bilingual documents and 10k QA examples. Query-source documents are excluded from SFT/RL but remain in continual pretraining. Qwen3-8B and 14B are measured on accuracy and TTFT, with architecture, DCA and RL ablations and sequential 20k–100k mixed-knowledge experiments. Strong external RAG performs better in the 8B comparison.

**Comparison conditions.** Inference avoids an external search index while retaining generated retrieval tokens and training costs. The TTFT timing boundary does not establish complete-answer latency. Test knowledge has already entered continual pretraining. Finite memory, forgetting and deletion need separate evaluation; generated evidence can be wrong.

The scientific description follows arXiv:2608.01630v1, sections 3–5, Tables 1–2, Figures 4–5 and Appendix C; formal Findings of EMNLP 2026 identity is recorded separately.

## BRIDGE

**[RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn’t](https://arxiv.org/abs/2611.22179)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.22179) · [Code](https://github.com/Jingyu6/rag-in-a-trenchcoat)

Authors: Jingyu Liu, Zongze Li, Zach Xu, Zhanhui Zhou, Tahseen Rabbani, Dawn Song, Ce Zhang.

**Mechanism.** BRIDGE establishes a minimal baseline with sequential observation notes, sparse/dense retrieval and chronological presentation to test the gap between recalling information and applying it.

**Training and operation.** Natural boundaries or 2,000-token chunks define observations. An extractor sees ten previous notes, retaining both original text and notes. BM25 and cosine each retrieve sixty candidates; RRF selects ten chunks, three supplied as originals and the rest as summaries in time order. Separate probes test rules, prohibited counterexamples, pattern/procedure induction and multi-turn behavior.

**Experiments and metrics.** LongMemEval-S, BEAM100k and EverMemBench use a common reader, dataset-specific judges, three runs and bootstrap. Many standard baselines are quoted without equal retrieval budgets. Five probes start with twenty scenarios each, plus 87 cross-domain and 80 difficulty extensions; reader/embedder/judge, prompts, retrieval and presentation receive controls.

**Comparison conditions.** Comparable aggregate scores leave complex-memory utility task-dependent; including BEAM Event Ordering can reverse the mean direction. Text-constraint probe pass rates measure a bounded setting with small scenario counts. Retrieved rules may remain unused; explicit presentation helps but adds calls. Few relapses may also reflect initial noncompliance.

**Version.** Numerical results refer to arXiv 2611.22179v1.

The scientific description follows arXiv 2611.22179v1, sections 2–4/6, Tables 1–4 and Appendices K/N. The author-stated NeurIPS 2026 status has not been independently confirmed.

## CoEvo-Mem

**[CoEvo-Mem: Co-Evolving Retrieval Policy and Memory Bank for LLM Agents](https://arxiv.org/abs/2608.01739)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2608.01739)

Authors: Bowen Ye, Yongchao Xu, Zhijian Li, Xiang Yin, Junkai Ma, Wenzhao Li.

**Mechanism.** CoEvo-Mem freezes the answer LLM while alternating sparse/dense routing and utility-valued relational-memory updates to connect reading and writing feedback.

**Training and operation.** An LLM supplies two rewrites and priors. A residual router learns with Beta exploration and task rewards; RRF combines relevance/Q rankings and expands temporal neighbors. In the other phase the router is frozen, successful and failed trajectories enter memory, and LLM contribution scores drive TD-style values and typed-relation propagation. Only one module updates at a time.

**Experiments and metrics.** Seven benchmarks span LLAB, LiveCodeBench, MMMU-Pro, GPQA, BFCL and LoCoMo/LongMemEval. OpenQA splits QA within conversations 60/20/20; MC-10 uses conversation-disjoint fixed graphs. Learning is restricted to training and testing is frozen. Router, memory and equal-update-budget schedules are ablated; MC protocols do not evaluate memory evolution.

**Comparison conditions.** Alternating adaptation occurs during training with scalar task feedback. MC-10 differs from free-form QA, and within-conversation QA splitting differs from new-conversation generalization. Memory avoids gold answer text while still receiving task rewards. LLM contribution and graph propagation are credit proxies. Different role LLMs/bases leave complete compute unmatched.

**Version.** arXiv v2, dated 2026-12-02, has six authors; numerical results correspond to that version.

The scientific description follows arXiv 2608.01739v2 Framework/Experiments, equations 1–11, Tables 1–6 and Appendices B.2/B.4–B.6; six-author v2 list retained.

## BRIDGE

**[BRIDGE: Bilevel Retrieval-Credit-Aware Agentic Reinforcement Learning](https://arxiv.org/abs/2609.36505)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.36505)

Authors: Quan Xiao, Mingda Liu, Gaowen Liu, Katsuki Fujisawa, Tianyi Chen.

**Mechanism.** BRIDGE couples retrieval and search-agent learning through bilevel optimization, adapting retrieval before policy updates and combining answer likelihood with outcome rewards.

**Training and operation.** The document encoder and index stay fixed while query-side LoRA updates periodically. The lower level optimizes correct-answer marginal likelihood within retrieved candidates; the upper level uses GRPO for the search agent. A first-order, single-retriever-state approximation reduces two-state cost, and retrieval also receives outcome credit proxies.

**Experiments and metrics.** NQ/HotpotQA supply 169,615 training questions with at most two searches. Seven QA datasets use EM; five MIRAGE medical QA datasets separately assess accuracy and model-judged reasoning quality, primarily at 3B/7B. Order, alternating/simultaneous updates, objective decomposition, two-state/drop-gradient approximations and equal-training-time extra-rollout controls are reported. Memory/time savings use retriever-update cost as denominator.

**Comparison conditions.** Learning occurs during training. Candidate-local likelihood and retrieval GRPO leave evidence truth and exact hypergradients unresolved. Ideal exact-gradient convergence assumptions need additional justification for hard top-k and neural optimization. Medical judging assesses the reported QA protocol; full service speed requires costs beyond retriever updates.

The scientific description follows arXiv 2609.36505v1, sections 2–4, equations 4–13, Algorithm 1, Figures 2–4 and Appendices B.2/B.4/C.

## ORDER

**[ORDER: Task-Conditioned Routing for Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-emnlp.2026/)** · Findings EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.2026.pdf) · [Code](https://github.com/atomegoyan/ORDER_EMNLP2026)

Authors: Aurélien Pellet, Julien Perez, Marie Puren.

**Mechanism.** ORDER learns query-cluster-specific chunking and a source-selection policy for historical-document QA.

**Training and operation.** UMAP and HDBSCAN cluster training queries. Coverage@3 selects among 14 chunking and metadata strategies; a query uses its nearest centroid and the corresponding prebuilt index. Logistic source routing decides whether to add parliamentary material; both newspaper sources are always queried with fixed top-k allocations.

**Experiments and metrics.** HistoriQA has 875 questions about 1887 French Third Republic archives, split into 437 training and 438 test questions with two gold sources each. Top-ten evidence feeds a Command A answer judge. Source-ID recall, character coverage, five seeds, cost and metadata/chunking/BM25 combinations are evaluated. Binary routing accuracy of 98.9% and three-class accuracy of 80.1% belong to different tasks.

**Comparison conditions.** The online router avoids query-time LLM calls, but offline rules still use an LLM and historian verification. Gold-source strategy selection is supervised. Lexical shortcuts and one small historical domain limit transfer conclusions. Source recall and answer quality require separate reporting.

**Authors and versions.** The scientific body orders Pellet, Perez and Puren; the formal metadata orders Pellet, Puren and Perez. The Marie Anna name variation and author-order change remain version-specific.

The scientific description follows arXiv:2609.17012v1, sections 3–6, PDF pages 2–9, Tables 2–6 and Appendix H; formal ACL 2026 identity is recorded separately.

## EAGR

**[EAGR: Evidence-Guided Adaptive Graph Retrieval](https://arxiv.org/abs/2611.01910)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.01910v1)

Authors: Sonam Gupta, Vignesh P, Vishwajeet Kumar, Adnan Qidwai, Anand Eswaran, Jaydeep Sen, Sachindra Joshi.

**Mechanism.** EAGR explores an implicit graph frontier using accumulated evidence and VectorDB metadata descriptors, keeping the graph unmaterialized.

**Training and operation.** Offline LLM extraction finds source-grounded entity/concept descriptors and normalizes personal names. Online search starts from four dense seeds and jointly scores relevant facts and next descriptors per node. Filled evidence chains drive sufficiency decisions, edge reranking and metadata-neighbor lookup. The original question stays fixed; at most thirty passages are explored before evidence-chain reranking.

**Experiments and metrics.** HotpotQA, 2Wiki and MuSiQue each use 1,000 validation questions. NV-Embed-v2 retrieves, non-thinking Qwen3-8B controls search, Llama 3.3-70B reads and DeepSeek-V3.2 judges. Substring hits, model accuracy and Recall@5 are separate. Table 1 mean model accuracy is 67.1 versus vanilla 59.8, a 7.3-point gain. Accumulated-evidence, edge-selection and reranking ablations and a 150-item human judge check are reported.

**Comparison conditions.** Implicit graph storage still incurs offline extraction and online LLM costs. Finding an intermediate value in evidence is a sufficiency proxy. Extraction/alias errors can break chains. The abstract’s 17% vanilla improvement differs from Table 1’s 7.3 points; named-table values retain their conditions. MuSiQue recall is not the best.

The scientific description follows arXiv 2611.01910v1, sections 3–5, PDF pages 3–9, Tables 1–4 and Appendices E/G metadata and prompts.

## PAGE-RAG

**[PAGE-RAG: Provenance-Aware Graph Evidence Promotion for Fixed-Budget Multi-hop Retrieval-Augmented Generation](https://arxiv.org/abs/2608.29753)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2608.29753v1)

Authors: Haokun Deng, Xunkai Li, Hongchao Qin, Rong-Hua Li.

**Mechanism.** PAGE-RAG uses a local graph over an expanded candidate pool for evidence selection, distinguishing graph reachability from answer support.

**Training and operation.** NV-Embed-v2 expands retrieval, then document/sentence/entity nodes form a local graph. Edges retain provenance, triggers, confidence/diversity, specificity and hubness. Query-term coverage, path coherence and noise proxies score marginal support per cost. At most five native evidence units reach the reader; the graph covers the candidate pool.

**Experiments and metrics.** Three multi-hop QA datasets share DeepSeek-V4-Pro. Sentence protocols fix five sentences; document/passage/chunk results compare each backend with its plugin. Table 1 NV answer F1 changes 58.00 to 65.00 and supporting F1 44.86 to 55.31. Two-component, feature-group and candidate-noise controls are included.

**Comparison conditions.** Five evidence units do not fix tokens, graph construction or total retrieval cost. Mixed granularities support paired comparisons. Abstract +3.3 answer-F1 points differs from Table 1 +7.00, and text/table references also conflict. The GraphRAG row is a controlled local-connectivity baseline. Proxy support scores leave evidence truth and out-of-pool recovery unresolved.

The scientific description follows arXiv 2608.29753v1, Method/Experiments Tables 1–3, Appendix A feature definitions and B/C ablation/noise controls.

## On-policy State Training

**[Retrieving from Your Own Mistakes: On-Policy Training of Embedding Models for Multi-Hop Retrieval-Augmented Generation](https://arxiv.org/abs/2610.40409)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.40409v1) · [Code](https://github.com/yausankit/on-policy-state-training)

Authors: Chenjie Qiu, Zixuan Zeng, Shaobin Shi, Bingfeng Chen, Dongsheng Luo, Boyan Xu.

**Mechanism.** On-policy retriever training exposes the query encoder to states reached after its own errors, closing part of the gap between gold evidence histories and deployment.

**Training and operation.** MDR-style chain retrieval, fixed document vectors and contrastive loss are retained. LoRA updates only the Qwen3-Embedding-0.6B query side. Each epoch refreshes half of the states with the current policy and uses gold evidence subsets for the rest. A dynamic oracle labels the earliest missing gold passage; other missing gold passages are masked from the negative denominator. Training is gold-evidence-supervised imitation.

**Experiments and metrics.** MuSiQue uses 1,800 training, 200 validation and 1,000 official-dev test questions. Custom HotpotQA-Long and 2Wiki-Long each contain 300 transfer questions with no additional training. R@k and complete-gold-coverage C@k remain distinct. A fixed 3,403-state recovery test, error-passage removal, synthetic/fixed/refreshed states and shared-negative controls are included. Table 1 uses five seeds; most diagnostics use one shared seed.

**Comparison conditions.** Training requires complete gold evidence and chain order. Long-chain graph baselines marked with a dagger use smaller corpora. Many diagnostics are single-seed and four-hop complete coverage remains low. Oracle removal of erroneous passages is a diagnostic intervention with extra information access.

The scientific description follows arXiv 2610.40409v1, sections 3–5, Tables 1–4 and Appendices B/E/F for shared negatives, long chains and cost.

## EvLink

**[EvLink: Source-Grounded Evidence Linking for Graph RAG](https://arxiv.org/abs/2609.29695)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.29695v2)

Authors: Linyao Zheng, Xuhang Shi, Zhifang Mao, Sai Zhou, Shuaixian An, Xiuquan Hou.

**Mechanism.** EvLink keeps passages as evidence units and exposes bridge passages through source-supported relation links before selecting complementary evidence.

**Training and operation.** Offline OpenIE facts retain original passages and spans. Relation-supported directed links use endpoint alignment as fallback. Dense seeds and query anchors define a local region, with bounded BFS favoring relation links. Query-derived evidence requirements and normalized semantic support/noisy-OR marginal coverage greedily select at most five passages.

**Experiments and metrics.** Three multi-hop datasets plus NQ/PopQA each use 1,000 questions. Qwen3-32B extracts/analyzes, NV-Embed-v2 retrieves and GPT-4o-mini reads. All@5 is separate from R@5/F1. Random graphs match seeds, edge counts and degree. Table 5 records 11.85M offline and 1.51M online auxiliary tokens for 1,000 questions, with complete online retrieval latency reported separately.

**Comparison conditions.** Source spans improve auditability while relation extraction and answer truth still require validation. ETS/Relink results are quoted from their papers, leaving some backend conditions unmatched. The greedy guarantee applies to fixed support scores. Auxiliary token totals exclude final answer generation.

**Version.** The v1 submission record for identifier 2609.29695 is 2026-08-31. The read version is v2, dated 2026-11-08; dates follow history rather than the identifier month.

The scientific description follows arXiv 2609.29695v2, sections 3–4, Tables 1–6 and Appendices A.3/A.4/A.9.

## TIGRAG

**[Efficient Retrieval-Augmented Generation via Token Co-occurrence Graphs](https://arxiv.org/abs/2606.30093)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2606.30093v1)

Authors: Gianluca Bonifazi, Christopher Buratti, Michele Marchetti, Federica Parlapiano, Giulia Quaglieri, Davide Traini, Domenico Ursino, Luca Virgili.

**Mechanism.** TIGRAG replaces LLM relation extraction with a sliding-window token co-occurrence graph, PPR expansion, candidate filtering and entity-driven multi-hop retrieval.

**Training and operation.** Chunks use six-sentence windows with two-sentence overlap; four-token windows count co-occurrence after stopword removal. Query tokens seed PPR, graph-weighted BM25 truncates candidates at cumulative mass 0.8, and Nomic cosine reranks. New NER entities from the best passage extend the original query each hop. Main settings use two hops and five final passages.

**Experiments and metrics.** Three multi-hop datasets each use 1,000 questions, sharing Gemma3-27B, Nomic Text 1.5 and two A100 GPUs. Table 2 reports recall, Table 3 EM/F1 and Table 4 offline and generation-inclusive online times. Tables 6–10 vary budgets, hops, thresholds and BM25/PPR/reranking. MuSiQue EM26.2 is below HippoRAG2 26.5 while F1 is higher.

**Comparison conditions.** Co-occurrence supplies connectivity; semantic entailment remains separate and NER errors can cause drift. The textual Recall definition needs its implementation denominator before cross-paper comparison. A stated maximum of three hops differs from common four-hop MuSiQue settings, with sampled composition unclear. Speed/quality winners vary; Hotpot online time exceeds NaiveRAG.

The scientific description follows arXiv 2606.30093v1, sections 3–4, Tables 1–10 and section 5 limitations; code release is stated for after publication.

## VikingRAG

**[VikingRAG: Accurate and Token-efficient Retrieval-augmented Generation over Structured Documents](https://arxiv.org/abs/2609.11390)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2609.11390v2) · [Code](https://github.com/rucdatascience/VikingRAG)

Authors: Peiyuan Gao, Gaoyuan Zhang, Haojie Qin, Yahui Sun, Qianyi Zhang, Yunhao Zhang, Zeyu Wang, Wei Lu.

**Mechanism.** VikingRAG navigates structured documents through URI hierarchies and converts historical multi-turn retrieval traces into query-activated experience edges.

**Training and operation.** Document trees, passages and hierarchical summaries share URIs and vector indexes. Search/List/Grep/Read tools follow evidence gaps. The E variant links the initial semantic entry to useful later URIs, retaining historical-query embeddings and trace summaries while avoiding duplicate edges. E+ tries one experience-enhanced round with constrained sufficiency checking before escalating to multiple rounds.

**Experiments and metrics.** Six structured-document datasets, up to 8.78M tokens, cover VersionQA, SyllabusQA, QASPER, Hotpot, LegalBench and FinanceBench. Matched LLM/answer prompts and a twenty-four-hour ingestion cap accompany model judging/expert checks, end-to-end time, query tokens and insert/delete costs. Independently generated historical questions precede frozen experience edges before test access. Table 3 query tokens are 5.1–32.5% of the two most accurate baselines.

**Comparison conditions.** Query-phase ratios exclude historical question generation and answering. Ingestion previews add tokens, so lifecycle accounting needs both phases. Independent questions about the same documents leave unseen-document transfer open. Text QA leaves visual necessity untested. N/A denotes ingestion failure within the time cap.

The scientific description follows arXiv 2609.11390v2, sections 3–6, Algorithms 2–3 and Tables 2–7; main body read, separate Supplement not read.

## ECF

**[Does More Retrieved Evidence Help Visual Retrieval-Augmented Generation with Diffusion Language Models?](https://arxiv.org/abs/2608.07006)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2608.07006v1) · [Code](https://github.com/wjkuser/ECF)

Authors: Jiankun Wang, Yisen Gao, Ziwei Zhang, Xingcheng Fu, Jiaxin Bai, Chen Gao.

**Mechanism.** ECF uses geometry-matched blank-image controls to select additional visual evidence before a multimodal diffusion language model generates its answer.

**Training and operation.** A multi-granularity index contains pages and layout crops. Weighted entropy on the first answer-mask block compares real candidates with matched blank images. Top-one is retained; rank-two needs positive entropy gain, while lower ranks also need greater gain and lower joint entropy. At most two images reach one final decode.

**Experiments and metrics.** Three DLMs and five visual-QA tasks share VisRAG retrieval, answer budgets and permissive textual/numeric scoring. Answer-page recall and final usage are separate metrics. Across fifteen combinations, gains average 2.62 points over each combination’s strongest fixed top-k. Crop/admission, rank, blank controls and k=4/5 candidate pools are ablated.

**Comparison conditions.** Low entropy can accompany confident errors. Entropy/risk consistency assumes matched residuals and correctly localized source regions. Multiple real/blank first-step forwards incur linear probing cost. Layout quality and the retained top-one/two-image cap constrain multi-evidence coverage, and individual combinations can favor a fixed baseline.

The scientific description follows arXiv 2608.07006v1, sections 3–5, Tables 1–5 and Appendices A/B/E/F for implementation, scoring, admission and theoretical assumptions.

## RAG Attribution Graph

**[Why Retrieval-Augmented Generation Fails: A Graph Perspective](https://arxiv.org/abs/2605.14192)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2605.14192v1)

Authors: Kai Guo, Xinnan Dai, Zhibo Zhang, Nuohan Lin, Shenglai Zeng, Jie Ren, Haoyu Han, Jiliang Tang.

**Mechanism.** RAG-Circuit diagnoses evidence routing through internal attribution graphs and tests layer-specific attention reweighting on mixed-evidence QA.

**Training and operation.** Transcoders replace MLPs while forward attention and normalization terms are fixed for local linear attribution. Aggregated token graphs yield depth, degree, triad and PageRank statistics; a graph transformer predicts correctness. Inference interventions strengthen early within-question routing, suppress early context and preserve later question guidance.

**Experiments and metrics.** Hotpot, 2Wiki and MuSiQue each provide 1,000 correctness-balanced graphs, with fixed half train/validation and half test. Gold-free self-judgment logits form a comparator. On 667 Mix-MuSiQue questions with Llama3-8B and Gemini 2.5-Flash-Lite judging, intervention changes 56.5% to 61.6%: 5.1 percentage points, about 9% relative.

**Comparison conditions.** Attribution uses a local replacement-model approximation. Structural correlations alone leave full causation unresolved. Correctness labels supervise detection, and balanced-test accuracy has a different prevalence from deployment. Correctness and faithfulness differ. White-box graph/detection costs and transfer beyond one mixed dataset remain incompletely quantified.

The scientific description follows arXiv 2605.14192v1, sections 3–6, Figures 6–7, fixed detector splits and local-linear construction conditions.

## Aria

**[Aria: an Agent for Retrieval and Iterative Auto-Formalization via Dependency Graph](https://proceedings.iclr.cc/paper_files/paper/2026/hash/13d08d8dee96cacff8ccac07d512bf2e-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/13d08d8dee96cacff8ccac07d512bf2e-Paper-Conference.pdf)

Authors: Hanyu Wang, Ruohan Xie, Yutong Wang, Guoxiong Gao, Xintao Yu, Bin Dong.

**Mechanism.** Aria decomposes concepts through Mathlib retrieval and dependency graphs, synthesizes Lean statements bottom-up and retrieves term definitions for semantic checking.

**Training and operation.** GoT recursively expands concepts. LeanSearch returns candidates selected by an LLM. Ungrounded leaves receive synthesized definitions, with compilation feedback driving revision. AriaScorer statically retrieves used definitions and Herald descriptions, compares hypotheses and conclusions separately and aggregates scores.

**Experiments and metrics.** ProofNet, FATE-H/X and fourteen homology conjectures report compilation and joint semantic-check Final accuracy; conjectures receive manual checks. ProofNet scores 91.6%/68.5% and FATE-X 69%/44%. Two experts label 69 compilable outputs for checker validation; alpha=.9 yields 95.5% precision and 80.8% recall. GoT/RAG/reflection removals include FATE-X 44 to 43 versus fourteen-conjecture 42.9 to 0 without RAG.

**Comparison conditions.** The task formalizes statements. Type-correct code containing sorry leaves theorem proofs open. Final accuracy usually relies on the system’s own semantic LLM checker; limited expert calibration bounds its reliability. Six of fourteen conjectures succeed. Multiple API calls and baseline pass@k settings leave inference budgets unequal.

**Authors and versions.** Formal webpage metadata contains a blank author and inverted names. The displayed six-author list beginning with Hanyu Wang follows the linked formal PDF.

The scientific description follows ICLR 2026 proceedings, sections 3–4, PDF pages 4–9, Tables 1–2 and AppendixC.

## Distill-SynthKG

**[Scaling Knowledge Graph Construction through Synthetic Data Generation and Distillation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b144c7c9d0c0e050a0d83b7b8c8734e8-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b144c7c9d0c0e050a0d83b7b8c8734e8-Paper-Conference.pdf)

Authors: Prafulla Kumar Choubey, Xin Su, Man Luo, Xiangyu Peng, Caiming Xiong, Tiep Le, Shachar Rosenman, Vasudev Lal, Phil Mui, Ricky Ho, Phillip Howard, Chien-Sheng Wu.

**Mechanism.** Distill-SynthKG trains an 8B model to produce decontextualized proposition/entity graphs for multi-hop retrieval.

**Training and operation.** Llama3.1-70B constructs synthetic graphs from 100k documents in ten domains. Nonoverlapping 256-token chunks use the preceding chunk for coreference rewriting, with ROUGE-1 at least 0.7 filtering. Entity extraction precedes proposition/quadruple generation. Thirty thousand pairs train one-step 8B graph production. Online semantic proposition retrieval is filtered through question-entity N-hop neighborhoods, then LLM-reranked back to source passages.

**Experiments and metrics.** MuSiQue, 2Wiki and HotpotQA use 1,000 questions each and a common GPT-4o TreeSummarize reader. A graph-source by retrieval-framework comparison gives Graph+LLM mean EM/F1 0.433/0.569 versus an untuned 8B source at 0.281/0.402. QA-derived proxy triples measure coverage; human proxy accuracy is 86%. Separate checks sample 150 generated triples and 75 rewritten chunks. Scale and retrieval-unit ablations are included.

**Comparison conditions.** The 100k-document synthesis pool and 30k-pair distillation set have different units and uses. Mean coreference distance 0.9 does not guarantee long-range preservation. Coverage, semantic matching and surface F1 do not establish complete graph precision or fact coverage. Matching the reader leaves index/training budgets different.

**Version.** The 2024 release and 2026 formal extension count as one work, without a second classic allocation. The 2024 precursor and 2026 extension are versions of this work and receive one catalogue record.

The scientific description follows ICLR 2026 proceedings, sections 3–7, PDF pages 3–9, Tables 1–3. arXiv:2410.16597 establishes the earlier version date.

## M²R

**[Micro-Macro Retrieval: Reducing Long-Form Hallucination in Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fef3866b639fd798066e38d2bc6dbbee-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/fef3866b639fd798066e38d2bc6dbbee-Paper-Conference.pdf)

Authors: Yujie Feng, Jian Li, Zhihan Zhou, Pengfei Xu, Yujia Zhang, Xiaoyu Li, Xiaohui Zhou, Alan Zhao, Xi Chen, Xiao-Ming Wu.

**Mechanism.** Micro-Macro Retrieval saves evidence as key/value memory during reasoning and accesses it near the answer-generation step.

**Training and operation.** Two curriculum stages train macro retrieval/saving and micro lookup/output with GRPO, without changing the retriever. Rewards include final-answer F1, saved-value F1 against the gold answer and save/output consistency. Returned environment tokens are masked from policy loss. Micro retrieval is a small local key/value lookup.

**Experiments and metrics.** Qwen2.5-3B/7B train on MuSiQue and evaluate four multi-hop datasets using full development sets or Bamboogle’s 125 questions. EM and GPT-4o-mini judgments are separate. Hotpot2Q/3Q concatenate questions as a stress test. Table 2 MuSiQue EM is 24.12 versus 23.38 for single injection. Tables 3–4 separate calls and tool-inclusive latency; the 3B configuration uses four A100s.

**Comparison conditions.** Multi-hop QA and concatenated questions do not establish open-ended long-form fact verification. Saved-key correctness uses gold training answers; self-consistent memory/output can still be wrong. Lookup requires policy calls. The 3B Bamboogle judge score is below ReSearch; the single-injection ablation gap is small.

**Version.** The record for arXiv:2605.28828 states first submission on 2026-04-10. The recorded date is retained rather than inferred from the identifier prefix.

The scientific description follows ICLR 2026 proceedings, sections 3–5, PDF pages 4–10, Tables 1–4; arXiv:2605.28828 date metadata is recorded separately.

## IKEA / Silent Leaks

**[Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2974844555dc383ea16c5f35833c7a57-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/2974844555dc383ea16c5f35833c7a57-Paper-Conference.pdf)

Authors: Yuhao Wang, Wenjie Qu, Shengfang Zhai, Yanze Jiang, Zichen Liu, Yue Liu, Yinpeng Dong, Jiaheng Zhang.

**Mechanism.** Silent Leaks explores a RAG knowledge base through ordinary-looking questions and semantic anchors.

**Training and operation.** When the topic is known, queries expand from anchors and use retrieval-relevance and refusal feedback; neighboring anchors reduce repeated extraction. A separate protocol probes unknown topics before extraction.

**Experiments and metrics.** Two LLMs and two embedding models, with BGE reranking in the default setting, cover five domains and 256 queries. Extraction efficiency divides unique extracted documents by k times the number of queries. ASR measures unrefused or unfiltered valid responses. CRR and SS track verbatim and embedding-based similarity. Extracted knowledge is tested on downstream QA and a 512-query surrogate.

**Comparison conditions.** ASR measures acceptance, not the proportion of the whole knowledge base disclosed; semantic similarity does not establish factual correctness. Authorization, supplied context, unknown-topic probing cost and parametric knowledge should remain explicit. These experiments do not establish a universal claim about DP-protected systems or all production APIs.

**Version.** The formal landing title is Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems. The proceedings body adds through Benign Queries. Both title forms refer to the same formal record and are preserved.

The scientific description follows ICLR 2026 proceedings, sections 2–4, PDF pages 3–8, Tables 1–3; Appendices C.3, C.9 and D.

## RGS

**[Beyond Sequential Reranking: Reranker-Guided Search Improves Reasoning Intensive Retrieval](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8c194e385f1d116710e24c30315dd2f-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b8c194e385f1d116710e24c30315dd2f-Paper-Conference.pdf) · [Code](https://github.com/xuhaike/Reranker-Guided-Search)

Authors: Haike Xu, Tong Chen.

**Mechanism.** Reranker-Guided Search allows a reranker to explore a document-neighbor graph beyond an initially fixed dense candidate list.

**Training and operation.** DiskANN supplies graph structure and dense entry points. An ordered search list expands unvisited neighbors, applies listwise sliding-window reranking and stops at a scan budget. Multiple starts and search-list sizes of 20/30/50 accompany top-10 output.

**Experiments and metrics.** BRIGHT, FollowIR and M-BEIR with BGE-Large or CLIP plus Gemini2-Flash. Scan budgets are 100/300/500 documents and can rerank the same document repeatedly. At budget 100, NDCG@10 changes are 25.3 to 28.8, 60.4 to 63.3 and 25.9 to 31.0 respectively. Appendix A separately compares token/API budgets.

**Comparison conditions.** The experiment measures retrieval ranking without answer generation. Equal scanned-document counts can have different calls/tokens. Navigation and empirical complexity rely on corpus/graph conditions. M-BEIR samples 100 queries and some subtasks show no gain or regressions.

**Version.** Retained as supporting retrieval methodology; ranking-only evidence is kept separate from the core RAG-generation quota.

The scientific description follows ICLR 2026 proceedings sections 3–5, PDF pages 3–9, Tables 1–3 and Appendix A.

## CompactDS

**[Frustratingly Simple Retrieval Improves Challenging, Reasoning-Intensive Benchmarks](https://proceedings.iclr.cc/paper_files/paper/2026/hash/114273bb8d7969c60ab2a97adad609e1-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/114273bb8d7969c60ab2a97adad609e1-Paper-Conference.pdf) · [Code](https://github.com/Alrope123/compactds-retrieval)

Authors: Xinxi Lyu, Michael Duan, Rulin Shao, Pang Wei Koh, Sewon Min.

**Mechanism.** CompactDS tests simple RAG on reasoning-intensive benchmarks using a diverse large datastore and approximate retrieval followed by stronger exact reranking.

**Training and operation.** A 380.5-billion-word, 1.9-billion-passage datastore combines filtered web, encyclopedia, books/education, mathematics, papers, code and community content. Contriever IVFPQ retrieves candidates in memory; disk-resident original GRITLM vectors rerank them. Selected passages are concatenated in reverse order. Standard 13-gram decontamination and a separate conservative LLM-semantic diagnostic are used.

**Experiments and metrics.** MMLU, MMLU-Pro, AGIEval, GPQA and MATH use a default 8B reader with models up to 70B. Source composition, same-encoder versus stronger-encoder reranking, RAM and retrieval latency are tested. The main index uses 456 GB RAM, compared with about 12.4 TB for MassiveDS. Table 4 mean score is 53.8 before, 53.6 after same-Contriever exact reranking, and 55.1 with GRITLM. A separate oracle scores with gold answers.

**Comparison conditions.** Subsecond retrieval is one component of answer latency; hundreds of GB of RAM and TB-scale disk require substantial resources. The gold-answer oracle is an upper-bound diagnostic. Decontamination cannot establish absence of every semantic/pretraining overlap. Data diversity, encoder strength and indexing contribute jointly, and not every subject improves.

The scientific description follows ICLR 2026 proceedings, sections 3–4, PDF pages 3–7, Tables 1–4; Appendix C.7 post-hoc decontamination and C.6 oracle access.

## Tool-REX

**[Tools are under-documented: Simple Document Expansion Boosts Tool Retrieval](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e54a9889f1048526365ed8fb56c8c8cd-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e54a9889f1048526365ed8fb56c8c8cd-Paper-Conference.pdf) · [Code](https://github.com/EIT-NLP/Tool-REX)

Authors: Xuan Lu, Haohang Huang, Rui Meng, Yaohui Jin, Wenjun Zeng, Xiaoyu Shen.

**Mechanism.** Tool-REX expands tool documentation with query-independent structured descriptions for retrieval.

**Training and operation.** Qwen3-32B generates function, tags, use cases, constraints and examples; rules and Llama3.1-70B check them, with limited GPT-4o corrections. Final retrieval drops example usage and retains four fields. Web tools supply 50k embedding and 200k reranking training pairs. Query/tool embeddings use full InfoNCE tuning; a LoRA binary-logit reranker is trained separately.

**Experiments and metrics.** ToolRet contains 7,615 tasks and 43,215 tools in Web, Code and Customized domains; Code/Customized are category-OOD tests. nDCG, recall and complete retrieval of all target tools use separate definitions. Matched-data/training expansion controls and common top-100 reranking candidates are used. Tool-Embed-4B has nDCG@10 52.23 and Tool-Rank gives 56.44; some models lose recall.

**Comparison conditions.** Retrieval does not test successful tool execution or actual API behavior. One hundred human checks cover revised samples, not the entire database. Category-OOD splits do not exclude every near-duplicate tool. Section 2.3 describes removing when-to-use, while later text removes example usage; the final-field description follows section 2.4 with the conflict retained.

**Version.** The earlier arXiv name Tool-DE and formal name Tool-REX identify one work. This catalogue retains it as supporting tool-retrieval methodology.

The scientific description follows ICLR 2026 proceedings, sections 2–4, PDF pages 3–9, Tables 1–3; final field selection and OOD permissions considered separately.

## ARK

**[ARK: Answer-Centric Retriever Tuning via KG-augmented Curriculum Learning](https://aclanthology.org/2026.acl-long.371/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.371.pdf) · [Code](https://github.com/valleysprings/ARK)

Authors: Jiawei Zhou, Hang Ding, Haiyun Jiang.

**Mechanism.** ARK selects answer-aligned retrieval positives and trains a retriever through a knowledge-graph curriculum.

**Training and operation.** Finance and Legal each supply 200 seed QA pairs. Answer entities seed personalized PageRank on an LLM-extracted graph; score gaps define subgraphs that generate answer-preserving questions and hard negatives. Forward answer likelihood, reverse question likelihood and embedding similarity select positives. Qwen3-Embedding-0.6B learns in-batch, easier graph-augmented and harder graph-augmented negatives sequentially. Inference does not query the graph.

**Experiments and metrics.** Five LongBench tasks and five unseen UltraDomain domains use a Mistral-7B-v0.2 reader, 512-token chunks and five passages, with F1 and GPT-4.1 pairwise preference. Positive-scoring, curriculum-order, graph-augmentation and reader-transfer ablations are included. With a Llama reader, NarrativeQA declines from 17.70 to 15.04.

**Comparison conditions.** Offline extraction, augmentation, answer labels and tuning remain costs. Conditional likelihood is an answer-alignment proxy, not sufficient-evidence verification. Training uses gold answers. MuSiQue/2Wiki are not best against every baseline, and transfer gains can reverse.

**Authors and versions.** The formal author order is Jiawei Zhou, Hang Ding, Haiyun Jiang; arXiv:2511.16326v3 orders Hang Ding before Jiawei Zhou. Both lists refer to the same work.

The scientific description follows ACL 2026 proceedings, sections 3–5, PDF pages 3–9, main, ablation and reader-transfer tables.

## R³AG

**[R^3AG: Retriever Routing for Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.939/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.939.pdf)

Authors: Tong Zhao, Yutao Zhu, Yucheng Tian, Zhicheng Dou.

**Mechanism.** R3AG routes queries across heterogeneous retrievers using dedicated learned retriever tokens.

**Training and operation.** Eight retrievers, comprising BM25 and seven dense models, plus a null option receive learned IDs. Separate contrastive encoders learn retrieval-quality and generation-utility signals. These encoders are frozen while query-conditioned multi-head attention learns to combine signals for routing.

**Experiments and metrics.** TriviaQA, NQ and HotpotQA use 2018 Wikipedia, Llama-3-8B, five passages and 2,048 context tokens. Mean EM/F1 is 43.06/53.86. MHA, retrieval-quality and generation-utility ablations, null rates and weights examine the route. With a Qwen3-8B reader, EM 40.82 is below the best fixed retriever’s 41.27.

**Comparison conditions.** Oracle Single Best selects a single retriever for a dataset, not separately for each question. Learned IDs lack natural-language descriptions; a new token needs training, so these results do not establish zero-shot routing to an unseen retriever. Multiple indexes and supervised utility labels add cost, and reader transfer does not always beat the best fixed option.

The scientific description follows ACL 2026 proceedings, sections 3–5, PDF pages 3–9, Tables 2–5 and Appendices A–C.

## Eval-RAR

**[Eval-RAR: Evaluation-Driven Retrieval-Augmented Reasoning via Reinforcement Learning](https://aclanthology.org/2026.findings-acl.189/)** · Findings ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.189.pdf)

Authors: Heng Yu, Rui Li, Qi Liu, Wenjun Feng, Junfeng Kang, Yi Zhan.

**Mechanism.** Eval-RAR adds an explicit evaluation after each search and supplies answer-hit feedback when the final answer is wrong.

**Training and operation.** Search-then-Evaluate describes available evidence and gaps. GRPO masks retrieved tokens. Reval is 0.1 when any gold-answer string occurs in the concatenation of evaluation texts, otherwise zero. A correct final answer receives the answer reward; only a wrong final answer receives Reval.

**Experiments and metrics.** Qwen2.5-3B Base/Instruct train for 200 steps on NQ and HotpotQA with E5-base over 2018 Wikipedia and top-three retrieval. Seven QA datasets report EM. Base mean EM is 0.413 versus the included AutoRefine-Base value 0.405; removing evaluation reward gives 0.360. Figure 3 shows about 2.25 searches and growing responses late in training.

**Comparison conditions.** String hits do not verify step logic, source entailment or causal contribution. Gold answers remain supervision. Main baselines reuse Search-R1/AutoRefine literature numbers, so they are not a uniformly rerun experiment. Longer responses and search-count changes do not establish lower total cost.

**Version.** The first arXiv date is unconfirmed; the conference month is not used as a first-submission date.

The scientific description follows Findings of ACL 2026 proceedings, sections 4–6, PDF pages 3–8, reward equations, Tables 1–2 and Figure 3.

## Agentic-R

**[Agentic-R: Learning to Retrieve for Agentic Search](https://aclanthology.org/2026.findings-acl.785/)** · Findings ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.785.pdf) · [Code](https://github.com/8421BCD/Agentic-R)

Authors: Wenhan Liu, Xinyu Ma, Yutao Zhu, Yuchen Li, Daiting Shi, Dawei Yin, Zhicheng Dou.

**Mechanism.** Agentic-R alternates retriever and search-agent training using relevance and continuation success after evidence replacement.

**Training and operation.** Retriever input concatenates the original question and current subquery. A 72B model rates top-20 relevance; each candidate replaces current evidence before a fixed agent continues to produce a GAC success signal. GAC takes priority over relevance when selecting successful positives with relevance at least 60, using sixteen contrastive items. PPO agent training with a fixed retriever alternates with retriever updates for two rounds.

**Experiments and metrics.** TriviaQA/HotpotQA training, 2018 Wikipedia, E5 initialization and a Qwen2.5-7B agent allow five searches with three passages each. Seven-set mean EM is 45.0 versus REPLUG 41.78. Original-question inputs, relevance/GAC, alternation count and transfer to fixed other agents are tested. More alternation does not keep improving results.

**Comparison conditions.** Label construction uses complete trajectories and final gold answers to infer subanswers, followed by costly agent reruns. GAC is continuation success under a particular agent, with additional conditions needed for a causal marginal-contribution interpretation. Some OOD tasks do not improve over the original retriever.

The scientific description follows Findings of ACL 2026 proceedings, sections 3–5, PDF pages 3–7, main results, ablations, cross-agent tests and alternation curves.

## Utility-MRAG

**[Utility-Oriented Visual Evidence Selection for Multimodal Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.1620/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.1620.pdf) · [Code](https://github.com/Hcnaeg/utility-mrag)

Authors: Weiqing Luo, Zongye Hu, Xiao Wang, Zhiyuan Yu, Haofeng Zhang, Ziyi Huang.

**Mechanism.** Utility-MRAG scores helpful visual evidence with a small vision model before one final generation by the main model.

**Training and operation.** The theory defines information gain as output-distribution KL relative to a no-evidence prior, connecting it to helpfulness probability under non-harmful-candidate and mixture assumptions. Practice probes each question/image pair with True/False and ranks the raw True logit. A proxy batches N candidates and the reader generates once from selected top-K images.

**Experiments and metrics.** MRAG-Bench has 1,353 examples and Visual-RAG 374. Five model families, K=1–5, common candidate pools, answer scores, FLOPs and latency are evaluated. Main pools insert ground-truth images and fill with retrieved distractors. Appendices D.1/E.2 separately test pure BGE-VL retrieval, gold-plus-hard-negatives, random perturbations and 10/15/20 candidates. A 100-example 72B transfer test measures ground-truth hits, not full answer accuracy.

**Comparison conditions.** The theoretical probability ordering does not automatically transfer to raw True logits or factual truth. Cross-model consensus is empirical. Gold-inserted reranking and pure retrieval have different permissions. Proxy scoring still costs compute; individually helpful images do not measure complementary multi-image evidence.

The scientific description follows ACL 2026 proceedings, sections 3–5, PDF pages 3–9; Appendix C assumptions, D.1/E.2 candidate pools, E.3 information-gain proxy; Equation 6 uses the raw True logit.

## CrossRAG

**[Multilingual Retrieval-Augmented Generation for Knowledge-Intensive Question Answering Task](https://aclanthology.org/2026.findings-eacl.35/)** · Findings EACL 2026 · [PDF](https://aclanthology.org/2026.findings-eacl.35.pdf)

Authors: Leonardo Ranaldi, Barry Haddow, Alexandra Birch.

**Mechanism.** CrossRAG retrieves across languages and translates the resulting evidence into English before answering in the query language.

**Training and operation.** Comparators include native-language monoRAG, English-query tRAG and multilingual-corpus MultiRAG. CrossRAG keeps MultiRAG retrieval and translates documents. Cohere multilingual embedding/reranking returns five passages. Google Translate is the main translator; GPT-4o translation and Translation-following fine-tuning are additional controls.

**Experiments and metrics.** MKQA, MLQA and XOR-TyDi QA use GPT-4o, Llama3-8B and Command-R-35B. Flexible EM uses answer-substring matching, alongside character 3gram/SQuAD and output-language identification. Table 2 average changes over MultiRAG are+3.5/+2.2/+2.9 for GPT4o/CommandR/Llama. Resource level, translation tools and English-plus-native corpus scope are analyzed separately.

**Comparison conditions.** English-origin translated questions and unequal Wikipedia sizes shape generalization. Translation adds cost and can lose meaning. Flexible EM and language identification measure separate behavior from strict factual correctness. English mediation needs language/task-specific evaluation.

The scientific description follows Findings of EACL 2026 proceedings, sections 2–5, PDF pages 3–8 and Tables 2–4; the formal title adds Question Answering relative to the early arXiv title, retained as one work.

## DF-RAG

**[DF-RAG: Query-Aware Diversity for Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-eacl.150/)** · Findings EACL 2026 · [PDF](https://aclanthology.org/2026.findings-eacl.150.pdf)

Authors: Saadat Hasan Khan, Spencer Hong, Jingyu Wu, Kevin Lybarger, Youbing Yin, Erin Babinsky, Daben Liu.

**Mechanism.** DF-RAG selects query-specific diversity parameters from planned evidence support instead of assigning every query the same MMR weight.

**Training and operation.** gMMR combines query relevance with normalized geometric distance from the selected-chunk centroid, greedily taking five chunks. A Planner decomposes the query and an Evaluator scores each set0–5 per plan item. Ten lambda values from .1 to 1 are compared, with median-lambda tie-breaking. The IC variant also injects the plan and evaluator’s short answer.

**Experiments and metrics.** Four LongBench tasks and InfinityBench En.QA use Llama 3.3-70B/Qwen 2.5-72B,500/1,000/1,500-word contexts and single-run F1. Gold-selected Oracle lambda, dataset-fixed best lambda and online DF-RAG are distinct. RAPTOR/LongRAG/HippoRAG are compared. At 1,000 words Qwen MuSiQue 28.8 is below vanilla 31.9; IC can also regress.

**Comparison conditions.** LLM support evaluation of ten evidence sets adds calls. Gold oracle scores use privileged access, and fixed-lambda selection needs test-tuning isolation checks. Supporting a plan leaves plan correctness open. Single runs and memory-failed baselines limit uncertainty and coverage.

The scientific description follows Findings of EACL 2026 proceedings, sections 3–5, PDF pages 3–8 and Table 1 with Oracle/IC/context definitions. Other same-name DF-RAG papers remain separate.

## Q-TIE

**[Q-TIE: A Lightweight and Generalizable Re-ranking Framework for Temporal Information Retrieval](https://aclanthology.org/2026.emnlp-main.2611/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2611.pdf)

Authors: Soyeon Kim, Hyunjin Kim, JinYeong Bak, Steven Euijong Whang.

**Mechanism.** Q-TIE extracts query time windows with a 0.6B model and fuses temporal proximity with semantic retrieval scores through a product of experts.

**Training and operation.** TDBench constraints and Nobel Prize data generate 2,300 TIE examples spanning thirteen Allen relations, split 80/20. LoRA trains Qwen3-0.6B to output month-level endpoints. Gaussian soft overlap scores document time against the window; Ssem+lambda log Stemp reranks existing candidates.

**Experiments and metrics.** Nobel Prize has 3,244 queries/989 documents and TempRAGEval 883 queries/9,695 documents. Simple/complex queries, expression OOD and P/R/NDCG accompany noisy timestamps, ChroniclingQA and significance tests. With Llama 3.1-8B on TempRAGEval, Q-TIE F1/accuracy are 24.80/45.07 with 154.64s versus 4B reranking 26.88/49.76 with 2924.31s; throughput definitions follow the table.

**Comparison conditions.** The temporal kernel is a soft penalty. Retrieval gains transfer only partially to answers: lower runtime here accompanies lower answer F1/accuracy than 4B reranking. Timestamps and a query-normalizable single interval are required; implicit event dates need rewriting, and month granularity limits within-month reasoning.

The scientific description follows EMNLP 2026 proceedings, sections 3–4, PDF pages 4–9, Tables 3–6, PoE ablations/limitations and AppendixD.

## SCAN

**[SCAN: Semantic Document Layout Analysis for Textual and Visual Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-eacl.82/)** · Findings EACL 2026 · [PDF](https://aclanthology.org/2026.findings-eacl.82.pdf)

Authors: Nobuhiro Ueda, Yuyang Dong, Krisztián Boros, Daiki Ito, Takuya Sera, Masafumi Oyamada.

**Mechanism.** SCAN preserves table/figure/text relationships in coarse semantically complete image blocks, supporting both OCR-text and visual RAG.

**Training and operation.** Annotations cover 24,577Japanese document pages with semantic and global heading/header blocks:22,577 training and 1,000 each validation/test. RT-DETR-X/YOLO11-X use a.4confidence threshold balancing IoU and coverage. The textual route applies blockwise VLM OCR then coordinate-order page reconstruction; visual retrieval indexes predicted blocks.

**Experiments and metrics.** OHR-Bench English and Allganize/BizMMRAG Japanese separate text retrieval, gold-page generation and end-to-end performance. Visual experiments use ColQwen2 top-five and Qwen 2.5-VL-7B. OHR textual Qwen72B end-to-end 31.1 to 33.8 accompanies retrieval 59.6 to 58.9; visual 70.2 to 75.8. Same-backbone granularity controls and a ten-page cost test report 1,320 to 9,683 input tokens and 68.0 to 56.3 seconds.

**Comparison conditions.** The shorter runtime uses a specific four-GPU batch and ten pages; token billing may increase. Japanese-to-English transfer covers the tested layouts. Spatially separated semantics, single-annotator main labels and incomplete coverage constrain information retention. Formal identity is EACL 2026 while methods/results here follow arXivv3.

**Version.** Formal EACL 2026 identity confirmed.

The scientific description follows arXiv 2505.14381v3 HTML, sections 3–4, Tables 1–11 and limitations; formal Findings of EACL 2026 metadata is separate.

## DRAGON

**[DRAGON: Domain-specific Robust Automatic Data Generation for RAG Optimization](https://aclanthology.org/2026.findings-eacl.56/)** · Findings EACL 2026 · [PDF](https://aclanthology.org/2026.findings-eacl.56.pdf)

Authors: Haiyang Shen, Hang Yan, Zhongshi Xing, Mugeng Liu, Yue Li, Zhiyang Chen, Yuxiang Wang, Jiuzheng Wang, Yun Ma.

**Mechanism.** DRAGON synthesizes domain retrieval training data across logical complexity and evidence completeness using question/answer/clue/source-sentence mappings.

**Training and operation.** An entity graph connects cross-document clues for single-/multi-hop QA and subsequent logic/completeness transformations. M1 maps answer sentences to clues; M2 maps clues to source sentences, generating answer variants when some documents are missing. Qwen 2.5-72B synthesizes data; ANCE negatives and contrastive fine-tuning adapt retrievers at several sizes.

**Experiments and metrics.** DRAGONBench covers eight corpora and four domains with independent expert QA and two rubric-review rounds. Gaming/medical training transfers to university/software and other domains. Retrieval Precision@3 and criteria-based generation remain separate. Zelda CSG/human disagreement is 8.68% versus naive LLM-judge 24.35%. Logic/completeness ablations and Vanilla/RR/FLARE/ReAct integrations include local regressions.

**Comparison conditions.** The customized rubric improves agreement in the tested validation setting. Synthetic training and expert evaluation remain shaped by domain documents/clue construction. Data, labeling and synthesis costs need separate budgets. Table 6 metric labeling differs from the complete-system wording in the prose; values retain their stated metric definitions.

The scientific description follows Findings of EACL 2026 proceedings, sections 3–5, PDF pages 3–8, Tables 1–6 and limitations; distinct from the earlier DRAGON dense retriever.

## Retriever Portfolios

**[Retriever Portfolios: A Principled Approach to Adaptive RAG](https://proceedings.mlr.press/v306/stouras26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/stouras26a/stouras26a.pdf)

Authors: Miltiadis Stouras, Vincent Cohen-Addad, Silvio Lattanzi, Ola Svensson.

**Mechanism.** Retriever portfolios select a small complementary set of retrieval configurations and route each query to a subset.

**Training and operation.** A training question-by-configuration score matrix defines expected best-member utility. Greedy selection under a cardinality limit has a bounded-IID approximation and concentration analysis. A query-embedding router selects top-t members; each generates an answer and a judge chooses among them. The candidate pool has 360 MPNet/E5 diversity-sampling, Vendi and entity-graph configurations. The router uses a frozen Flan-T5-large text encoder fused with cached MPNet/E5 query embeddings.

**Experiments and metrics.** HotpotQA, 2Wiki, TriviaQA and MuSiQue use 512-token chunks, 50-token overlap and four passages. Gemma3-27B and Llama3.1-70B comparisons separate oracle portfolio coverage from realized answer EM. Longer-context fixed-retriever controls, random/fixed/oracle routing and top-t ablations are included. The efficiency figure uses an MPNet/Vendi-only pool, narrower than the main heterogeneous pool.

**Comparison conditions.** The 1-1/e approximation guarantee concerns the best portfolio member; router and judge errors remain. Constructing the full score matrix, storing multiple indexes and generating top-t answers add cost. Efficiency of the restricted pool cannot be assigned to the full pool. Operating-point selection by mean EM needs an independent validation split.

The scientific description follows arXiv:2605.31176v1 HTML, sections 2–5, Tables 1–3, Appendices A/B, pages 7–9, and C. The PMLR volume 306 record establishes formal publication on 2026-09-29; the formal PDF was not the scientific reading source.

## Evidence Utility

**[Assessing the Downstream Utility of Evidence-Aware Retrieval in RAG](https://arxiv.org/abs/2608.26379)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2608.26379v1)

Authors: Utshab Kumar Ghosh, Debayan Mukhopadhyay, Shubham Chatterjee.

**Mechanism.** Evidence Utility uses random controls, cross-retriever selection and fixed-length evidence interventions to test whether evidence-aware retrieval metrics predict downstream answers.

**Training and operation.** Answer-support judgments filter original relevance qrels into evidence-aware positives. Leaderboard changes are compared with matched random label deletion. Query-wise cross-fitting selects retrievers, while random replacements match grade/rank/length. Filtering and refill fix twenty passages/12,000 tokens, separating support labels, retrieval scores and answer-nugget judging.

**Experiments and metrics.** Five BEIR/TREC tasks use five-fold reranker-training queries. TREC RAG2025 reserves four of twenty-two questions for prompt calibration and eighteen for evaluation, with eleven submitted systems, Gemma3 generation, Qwen3 Nuggetizer and independent Claude sensitivity. Two blinded human checks cover 107 independent texts with 93.5% double-label agreement. Qwen interventions improve 13/18 questions; Claude gives eight wins, one tie and nine losses.

**Comparison conditions.** Only TREC-COVID clearly exceeds matched deletion despite changes in all five leaderboards. Standard-prompt retriever selection has no stable downstream gain; a coverage prompt changes direction, and another judge changes conclusions for the same answers. Eighteen questions, one generator and single-passage support signals bound broad utility claims.

The scientific description follows arXiv 2608.26379v1 HTML, sections 3–7, controlled deletion/cross-fitting/fixed-budget interventions and independent judging; results retain prompt/judge conditions.

## RANGER

**[RANGER: Retrieval Agent for Navigating Graphs with Semantic Evaluation Rewards](https://arxiv.org/abs/2610.28010)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.28010v1)

Authors: Artem Mikhaylov, Pavel Konoplev, Nikolay Efanov, Artyom Sorokin, Evgeny Burnaev.

**Mechanism.** RANGER trains a small graph-navigation policy with target edges masked and terminal-path semantic rewards for retrieval.

**Training and operation.** Corpus entities/relations define self-supervised navigation tasks with the direct target edge removed. Starts include entities or two-to-five-hop neighbors; actions include forward/reverse edges, virtual semantic edges and END. Fixed sentence vectors and a small transformer train from scratch with GRPO and no KL reference. An LLM mentor scores the terminal path 0/.5/1 once; target-entity heuristics and cosine shaping provide separate signals.

**Experiments and metrics.** The first 150 questions from HotpotQA/TriviaQA/DiaASQ use a24B mentor/reader and a larger independent judge. Decomposed queries launch parallel paths, whose triples are embedding-ranked under a total budget. PPO/heuristic rewards and 8/24/128B mentors are compared. Hotpot independent semantic score is.697 versus Water Circles.673; hybrid retrieval reaches.810, reported separately.

**Comparison conditions.** Terminal mentor feedback leaves per-edge causal credit unresolved. The graph contains training facts and some masked-edge targets become unreachable. Self-supervision still uses an LLM mentor. Fixed triples leave training/generation costs unequal. The IEEE2017 footer/DOI is a template; formal publication remains unconfirmed and the work stays an arXiv preprint.

The scientific description follows arXiv 2610.28010v1 HTML, sectionsIV–VI, main results and AppendixA mentor sizes, including target masking and independent/hybrid protocols.

## ReCon

**[ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts](https://arxiv.org/abs/2611.35803)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2611.35803v1)

Authors: Huipeng Ma, Dandan Song, Shaonan Ma, Changzhi Zhou, Jun Yang, Yuhang Tian, Luan Zhang, Chenhao Li, Xudong Li, Fang Xi, Guangyuan Feng.

**Mechanism.** ReCon balances inter-context and context–memory conflict learning by triggering failure-trajectory branch sampling from conflict-specific absolute-advantage signals.

**Training and operation.** Mean absolute GRPO advantages are tracked for IC/CM separately. Imbalance prioritizes recent weak-category failures; trajectory entropy and gold-versus-wrong-answer conditional probability select correctable paths, with continuations at entropy jumps. Answer correctness rewards train a shared mixture, concentrating extra samples on failures.

**Experiments and metrics.** ConflictBANK training transfers to RAMDocs and counterfactual Hotpot/2Wiki with Qwen 2.5-3B/7B and Llama 3.1-8B. Subcategory F1 and whole-set micro use separate denominators. Main7B F1 is 82.75 versus GRPO 76.59, training 8.6h versus 7.3h. AppendixH partially reruns three seeds; AppendixI matches at most 8B rollouts/step and gives 82.43. KCR remains slightly higher on IC.

**Comparison conditions.** Mean absolute advantage is a training-signal proxy; all-correct and all-wrong groups can both produce zero. Conflict labels and gold answers are required for closeness. Maximum rollout equality leaves token/runtime costs distinct. Three-seed reruns cover two close comparisons, leaving other main-table uncertainty separate.

The scientific description follows arXiv 2611.35803v1 HTML, sections 3–5 and AppendicesA/B/E/F/H/I, including micro denominators,17.8% training overhead and matched-budget controls.

## ACARe

**[ACARE: Agent-Context-Aware Reranker for Iterative Search](https://arxiv.org/abs/2610.35840)** · arXiv 2026 · [PDF](https://arxiv.org/pdf/2610.35840v1)

Authors: Sahel Sharifymoghaddam, Yauhen Babakhin, Reza Esfandiarpoor, Oliver Holworthy, Jimmy Lin, Bo Liu.

**Mechanism.** ACARe gives a reranker the original goal and current search reasoning, restoring intent omitted from a subquery.

**Training and operation.** Qwen3-Reranker-4B uses yes-minus-no logits and listwise contrastive training with one positive and seven negatives. Subqueries are always retained; original goals and current reasoning each receive.5 dropout for four input modes. DR-Synth expands to 16,601 trajectories, with gold support/answer-oracle labels and original-question-grouped validation. Training/inference lengths are 5,120/8,192 tokens.

**Experiments and metrics.** BCP, BRIGHT, TRQA and five LLM families usually rerank top 100to10 across at least five runs. BCP same-checkpoint nDCG rises from subquery-only 70.8 to full-context 72.6. Piika has 57 questions and six large-corpus runs; Luna answer 71.1 matches the original 4B while precision rises. A200-question same-context control improves 55.9 to 57.6, but 1.7 points fails multiplicity-corrected significance.

**Comparison conditions.** Context-input benefits and fine-tuning benefits need separate comparisons. Same-checkpoint input ablations leave training-context effects unresolved. Reported API fees exclude retrieval/reranking services, and both rerankers are slower than no reranker. Fixed corpora and oracle-labeled training limit transfer to live web or inaccessible reasoning.

The scientific description follows arXiv 2610.35840v1 HTML, sections 3–6, Tables 1–5 and AppendicesE/I/J cost, corrected testing and answer-generation controls.

## MR-RAG

**[MR-RAG: Multimodal Relevance-Aware Retrieval-Augmented Generation for Medical Visual Question Answering](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MR-RAG_Multimodal_Relevance-Aware_Retrieval-Augmented_Generation_for_Medical_Visual_Question_Answering_CVPR_2026_paper.html)** · CVPR 2026 · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_MR-RAG_Multimodal_Relevance-Aware_Retrieval-Augmented_Generation_for_Medical_Visual_Question_Answering_CVPR_2026_paper.pdf)

Authors: Xuze Li, Haozhao Wang, Zhenyu Huang, Zhongxu Wang, Jinghua Zhang, Ruixuan Li.

**Mechanism.** MR-RAG learns to fuse image/report, image/image and question/text relevance, then biases report-to-question attention.

**Training and operation.** Learned weights combine three candidate-pair cosine signals. Gold-answer-conditioned correctness confidence selects InfoNCE positives/negatives. IFA adds a normalized relevance bias to Reports-to-Question attention logits in LLaVA-Med layers 8–15, separating retrieval from evidence injection.

**Experiments and metrics.** Harvard-FairVLMed, IU-Xray and MIMIC-CXR have 4,285, 2,573 and 3,460 test examples. LLaVA-Med-1.5, ResNet50/BioClinicalBERT and top-fifteen retrieval report accuracy, precision, recall and F1. Table 3 mean F1 changes 69.61 to 73.34 to 75.33 with MCR then IFA. K=5–30, single-similarity and attention-blocking controls are included.

**Comparison conditions.** Attention bias/blocking supplies model-internal intervention evidence, leaving clinical causation and safety for separate validation. Training labels use reference answers. Main-table, K-sweep and abstract gains have different comparators. Complete indexing/training/service costs and cross-hospital transfer are not established.

The scientific description follows CVPR 2026 open proceedings PDF, sections 3–7, PDF pages 3–8, Algorithms 1–2, Tables 1–4 and attention blocking.

## G2F-RAG

**[Graph-to-Frame RAG: Visual-Space Knowledge Fusion for Training-Free and Auditable Video Reasoning](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.html)** · CVPR 2026 · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.pdf)

Authors: Songyuan Yang, Weijiang Yu, Ziyu Liu, Guijian Tang, Wenjing Yang, Huibin Tan, Nong Xiao.

**Mechanism.** G2F-RAG renders a compact retrieved video-knowledge subgraph as one visual frame and routes difficult questions to that augmented input.

**Training and operation.** GPT-4o constructs event-causal/scene-functional graphs and external knowledge offline. GPT-4o-mini routes difficulty and selects subgraphs; Graphviz draws short relation labels. Easy questions retain the original video; difficult ones append one reasoning frame, with low-confidence or over-budget fallback. The backbone stays frozen.

**Experiments and metrics.** Eight video benchmarks and multiple backbones include subtitle-free VideoMME and single-round WildVideo. The same subgraph is tested as JSON versus an image, with placement/count/style, routing/fallback and external-knowledge ablations. Qwen2.5-VL-7B VideoMME changes 65.1 to 70.6; LLaVA-Video scores 64.5 versus Vgent 66.7.

**Comparison conditions.** Training-free augmentation still incurs offline graph, knowledge, routing and extraction calls. An inspectable graph can encode false relations, and a final image does not encode an entire temporal extent. One-frame input is distinct from complete online/offline token cost; the main table does not align full service budgets.

The scientific description follows CVPR 2026 open proceedings PDF, sections 3–4, PDF pages 3–8, Tables 1–3; controlled representation comparisons and attention explanations are distinct.

## RobustVisRAG

**[RobustVisRAG: Causality-Aware Vision-Based Retrieval-Augmented Generation under Visual Degradations](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_RobustVisRAG_Causality-Aware_Vision-Based_Retrieval-Augmented_Generation_under_Visual_Degradations_CVPR_2026_paper.html)** · CVPR 2026 · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_RobustVisRAG_Causality-Aware_Vision-Based_Retrieval-Augmented_Generation_under_Visual_Degradations_CVPR_2026_paper.pdf)

Authors: I-Hsiang Chen, Yu-Wei Liu, Tse-Yu Wu, Yu-Chien Chiang, Jen-Chieh Yang, Wei-Ting Chen.

**Mechanism.** RobustVisRAG trains degradation-aware visual representations for retrieval and QA on damaged documents.

**Training and operation.** One-way degradation tokens read patches while patches cannot read them back. Same-degradation triplets train degradation features; semantic patches align clean/degraded pairs and penalize cosine association with degradation vectors. Retrieval uses joint contrastive objectives. Generation freezes the language model while training the visual encoder; the degradation branch is discarded at test time.

**Experiments and metrics.** DVisRAG contains 367,608 pairs: 362,110 training, 3,607 synthetic-test and 1,891 photographed-test pairs, across seven document domains. Twelve synthetic degradations at five severities and five photographic conditions are separate. MiniCPM-V2.0 retrieval and V2.6 generation use MRR@10 and answer accuracy with 5% numeric tolerance. Photographed end-to-end accuracy changes 42.99 to 55.39. One-way, NCDM/CSA and oracle-document controls are included.

**Comparison conditions.** Training requires clean/degraded pairs and degradation classes. Low cosine or orthogonality does not establish statistical independence or an identified do-distribution. Controlled photographs do not cover all natural conditions. Dropping a test branch leaves training cost. The described author repository supplies documentation/images/data information rather than complete training code.

**Authors and versions.** Formal proceedings/PDF use Jen-Chieh Yang; arXiv/project BibTeX use Jen-Chien Yang. These name forms remain attached to their sources.

The scientific description follows CVPR 2026 open proceedings PDF, sections 3–4, PDF pages 3–8, Tables 1–4.

## SceneBench / Scene-RAG

**[Seeing the Scene Matters: Revealing Forgetting in Video Understanding Models with a Scene-Aware Long-Video Benchmark](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.html)** · CVPR 2026 · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.pdf)

Authors: Seng Nam Chen, Hao Chen, Chenglam Ho, Xinyu Mao, Jinping Wang, Yu Zhang, Chao Li.

**Mechanism.** SceneBench tests scene-level long-range video understanding, while Scene-RAG adds aligned visual/audio scene memory.

**Training and operation.** TV-L1 smooths temporal similarity; mean/variance thresholds and minimum duration define scenes. InternVideo2 encodes visuals and Qwen-Audio2 transcribes/describes audio. Qwen3-14B decomposes questions into retrieval cues; top-ten scenes mix with uniform frames at a 0.5 ratio while preserving the backbone’s frame count.

**Experiments and metrics.** SceneBench has 2,485 videos, 8,903 QA items and six imbalanced tasks, averaging about 33 minutes, with human scenes and two-person checks. Three backbones improve task-macro means by 1.1, 1.7 and 1.3 points; audio tasks benefit more. Visual/audio/tiling ablations and VideoMME/MLVU transfer are reported.

**Comparison conditions.** The abstract +2.50 differs from about 1.4 points averaged over formal Table 3 backbone gains. Table 4 Overall/Avg and some Gain entries conflict; retain defined cells. Task difficulty and sampling density confound pure forgetting attribution. Audio processing and 14B decomposition are outside a complete matched latency comparison.

The scientific description follows CVPR 2026 open proceedings PDF, sections 3–5, PDF pages 3–8, Tables 1–5; Table 3/4 denominators remain separate.

## Hierarchical Long Video Understanding with Audiovisual Entity Cohesion and Agentic Search

**[Hierarchical Long Video Understanding with Audiovisual Entity Cohesion and Agentic Search](https://openaccess.thecvf.com/content/CVPR2026/html/Yin_Hierarchical_Long_Video_Understanding_with_Audiovisual_Entity_Cohesion_and_Agentic_CVPR_2026_paper.html)** · CVPR 2026 · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yin_Hierarchical_Long_Video_Understanding_with_Audiovisual_Entity_Cohesion_and_Agentic_CVPR_2026_paper.pdf)

Authors: Xinlei Yin, Xiulian Peng, Xiao Li, Zhiwei Xiong, Yan Lu.

**Mechanism.** Hierarchical audiovisual retrieval consolidates cross-clip entities through speakers and indexes global, scene, clip and entity information.

**Training and operation.** WhisperX supplies transcripts/speakers; GPT-4.1 describes twenty frames per thirty-second clip. Entity-embedding clusters undergo LLM normalization/splitting, speaker-guided consolidation and offline redescription. o3 uses at most ten steps of scene browsing, text/visual search, entity search and local inspection, preferring cheaper text.

**Experiments and metrics.** LVBench has 103 videos and 1,549 questions; VideoMME-long has 900 questions, LongVideoBench-long validation 564 and EgoSchema 500. LVBench is 81.0 versus 72.8 without hierarchy, 75.7 without speakers and 71.7 with visual-only input. Most baselines are literature numbers; VideoRAG is rerun on LVBench. LongVideoBench mainly uses official subtitles without audio tracks; audio processing is English-only.

**Comparison conditions.** Fewer iterations do not account for offline GPT-4.1 and online o3 costs. Different backbones and quoted baselines leave budget confounds. Speaker errors can merge identities incorrectly. A two-fps extension increases sampling and slightly hurts temporal grounding, separating sampling gains from hierarchy gains.

The scientific description follows CVPR 2026 open proceedings PDF, sections 3–4, PDF pages 3–8, Tables 1–3 and iteration analysis; distinct from Scene-RAG, G2F-RAG and the two earlier VideoRAG papers.

## G-reasoner

**[G-reasoner: Foundation Models for Unified Reasoning over Graph-structured Knowledge](https://proceedings.iclr.cc/paper_files/paper/2026/hash/67e2da8af2476c7441c881fc253042a6-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/67e2da8af2476c7441c881fc253042a6-Paper-Conference.pdf) · [Code](https://github.com/RManLuo/gfm-rag)

Authors: Linhao Luo, Zicheng Zhao, Junnan Liu, Zhangchi Qiu, Junnan Dong, Serge Panev, Chen Gong, Thuy-Trang Vu, Gholamreza Haffari, Dinh Phung, Alan Liew, Shirui Pan.

**Mechanism.** G-reasoner uses a unified four-level graph and a 34M query-conditioned model to predict retrieval relevance across node types.

**Training and operation.** QuadGraph represents attributes, entities, documents and communities. DistMult message passing and type-specific predictors combine answer-entity/support-document supervision with Bernoulli distillation from a frozen text encoder. Top-k typed nodes feed an LLM. BF16 and METIS partitioned messaging support distributed training.

**Experiments and metrics.** Training has 277,839 queries and 2,972,931 documents. Three QA sets with 1,000 questions each and three GraphRAG domains use a GPT-4o-mini reader, with answer EM/F1, document recall and domain accuracy separate. Hippo/Light/Youtu constructor transfer requires no extra tuning; distillation/text/GFM are ablated. Single-A100 training throughput changes 1.29 to 2.72 and memory 80 to 66 GB.

**Comparison conditions.** Pretraining already covers multiple constructors, limiting claims about a wholly unseen constructor family. One graph forward still entails graph construction, node encoding and final reading. Table 6’s 0.2 seconds per sample does not represent all indexing/generation cost. Shared GFM-RAG repository paths have paper-specific implementation scope.

**Authors and versions.** Formal metadata places Alan Liew after Gholamreza Haffari and Dinh Phung; the PDF places Alan Wee-Chung Liew before them. Citation metadata and body author order remain separate.

The scientific description follows ICLR 2026 proceedings, sections 4–5, PDF pages 4–10, Tables 2–6.

## TopoRAG

**[Topology of Reasoning: Retrieved Cell Complex-Augmented Generation for Textual Graph Question Answering](https://proceedings.iclr.cc/paper_files/paper/2026/hash/283066055b0256ca8e3e0c8c96019357-Abstract-Conference.html)** · ICLR 2026 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/283066055b0256ca8e3e0c8c96019357-Paper-Conference.pdf)

Authors: Sen Zhao, Lincheng Zhou, Yue Chen, Ding Zou.

**Mechanism.** TopoRAG lifts fundamental text-graph cycles into two-dimensional cells and retrieves a connected subcomplex for QA.

**Training and operation.** Text encodes nodes/edges; a fixed spanning tree defines fundamental cycles from non-tree edges. Similarity prizes, boundary prizes and length costs select a boundary-closed connected subcomplex. Two-stage messages across dimensions 0/1/2 are pooled and projected into soft prompts, combined with textualized evidence for the LLM.

**Experiments and metrics.** ExplaGraphs/SceneGraphs accuracy and WebQSP hits use Llama2-7B, 512 input/32 output tokens and two A6000s. Frozen-LLM encoder/projection training and LoRA are separate conditions. Frozen WebQSP scores 87.10 versus SubgraphRAG 86.61; LoRA gives 90.66. Lifting, subcomplex retrieval, topology encoding, depth and cell top-k are ablated.

**Comparison conditions.** Cycles depend on the spanning tree, and do not establish full topological invariance or true reasoning relations. A tree-contraction homology result does not automatically cover the cell-filled complex. Near-linear PCST approximation does not bound the complete pipeline. The described author repository contains only a README.

The scientific description follows ICLR 2026 proceedings, sections 3–5, PDF pages 3–10, Equations 6–23 and Tables 1–2; frozen and LoRA training conditions distinguished.

## CamoDocs

**[CamoDocs: A Poisoning Attack Against Retrieval-Augmented Language Models Using Camouflaged Documents](https://aclanthology.org/2026.emnlp-main.477/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.477.pdf) · [Code](https://github.com/jaewonalive/CamoDocs)

Authors: Jaewon Jung, Haizhong Zheng, Hongsun Jang, Jaeyong Song, Beidi Chen, Jinho Lee.

**Mechanism.** CamoDocs studies how camouflaged inserted documents evade RAG filtering and how evidence removal harms utility.

**Training and operation.** The threat model permits corpus insertion without access to victim retriever/generator parameters. Benign and false-answer content are combined with a surrogate-encoder dispersion objective and readability filtering. This tests assumptions about query overlap and document clustering.

**Experiments and metrics.** HotpotQA, NQ and MS MARCO, seven defenses and three open models use ten nonoverlapping rounds of 100 questions; GPT-4.1-mini judges accuracy/ASR. Two API models and cross-retriever transfer extend evaluation. Without attack on NeoQA, TrustRAG removes 91.48% of evidence and accuracy changes 29.13 to 5.79. Component, random-replacement and readability controls are separate.

**Comparison conditions.** Corpus-writing access, known target queries and reference/target answers are important permissions. Surrogate optimization costs remain. Filtering and harm depend on contamination, model and judge; seven-defense means are not universal worst-case bounds. Utility and ASR should be reported together, including retrieval-dependent and older-knowledge tasks.

The scientific description follows EMNLP 2026 proceedings, sections 3–4, PDF pages 2–8, Tables 1–6, threat model and clean NeoQA utility control.

## SDAG

**[Addressing Corpus Knowledge Poisoning Attacks on RAG Using Sparse Attention](https://aclanthology.org/2026.emnlp-main.1399/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1399.pdf) · [Code](https://github.com/sagie-dekel/Sparse-Document-Attention-RAG)

Authors: Sagie Dekel, Moshe Tennenholtz, Oren Kurland.

**Mechanism.** SDAG blocks document-to-document attention while allowing the question and generation to read all documents.

**Training and operation.** A block-sparse mask at every layer/head lets document tokens attend to instructions and their own preceding block. Post-document question/output tokens retain causal access to the full context. It requires no filtering or fine-tuning in the principal attack tests and can combine with pre-generation defenses.

**Experiments and metrics.** Three QA datasets use 1,000 validation questions each, 2018 Wikipedia, E5/Contriever/BM25, Llama/Qwen/Mistral and top-five/ten retrieval. Forced in-set contamination is distinguished from in-corpus tests; single/multiple corruptions, random/near/far and adaptive attacks are tested. HotpotQA Llama/E5 top-five accuracy changes 0.15 to 0.23 and ASR 0.68 to 0.41. Appendix F clean oracle accuracy falls 0.78 to 0.71; separate three-epoch LoRA on 1,000 training questions reaches 0.92.

**Comparison conditions.** Mask control needs model-internal access. Lower target-ASR can accompany other wrong answers. Clean-oracle degradation and fine-tuned recovery are different configurations; recovery adds training and does not establish general clean-traffic preservation. Mainly English small-model closed QA supports no universal certified guarantee.

The scientific description follows EMNLP 2026 proceedings, sections 3–6, PDF pages 3–9, Tables 1–4; Appendix F, pages 16–17, clean oracle and fine-tuned recovery.

## HoG-GRAG

**[Defense Against Knowledge Poisoning Attack on GraphRAG](https://aclanthology.org/2026.acl-short.47/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-short.47.pdf) · [Code](https://github.com/CyberScienceLab/HoG-GRAG)

Authors: Havva Alizadeh Noughabi, Fattane Zarrinkalam, Ali Dehghantanha.

**Mechanism.** HoG-GRAG detects missing/ambiguous hop evidence and repairs a graph through backtracking and minimal support insertion.

**Training and operation.** Given ordered subquestions, each hop runs on the current subgraph. Missing candidates trigger a whole-graph search; multiple candidates create cached branches, with rollback on later failure. Final-hop overlap with committed evidence breaks ties. The threat model inserts poisoned relations while preserving benign edges.

**Experiments and metrics.** HotpotQA/MuSiQue and Microsoft GraphRAG/LightRAG first select initially correct, subsequently poisoned-wrong examples, 300 per setting, using two hops and existing decompositions. Another 300 benign examples test false triggering. TPR spans 70.67–82.67%; Table 2 AM is 61.32–84.52%, benign AM 97.67–99%, with 3.12–3.97 extra small-model calls on average.

**Comparison conditions.** Conditional sample selection does not measure net benefit across all queries. AM’s denominator is unspecified; values align with detected-subset integer counts, so they should not be treated as recovery over all 300 cases. A consistent false chain can pass hop checks. Accurate decomposition and preserved benign edges are assumptions; deletion attacks and longer chains are untested.

The scientific description follows ACL 2026 Short proceedings, sections 2–3, PDF pages 2–5, Algorithms 1–2, Tables 1–3 and appendix failures; unresolved AM denominator retained.

## SAFER-RAG

**[Towards Robust Retrieval-Augmented Generation via Reliability-Aware Adaptive Evidence Selection](https://aclanthology.org/2026.findings-emnlp.2302/)** · Findings EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.2302.pdf)

Authors: Minkyu Che, Jihwan Oh, Jeonghwan Choi, Jeesu Jung, Hwanjun Song.

**Mechanism.** SAFER-RAG estimates evidence reliability from ranking behavior across query rewrites, answering from a safe set before conditional fallback.

**Training and operation.** The original question retrieves a fixed pool of 4k candidates; thirty rewrites rescore that same pool. A leading V-transpose-V direction and two-component Gaussian mixture separate safe/suspicious items. Candidate answers and supports are ranked by mean support reliability. Unsupported safe-set queries fall back; multi-hop questions are handled through subquestions.

**Experiments and metrics.** NQ/MS MARCO use 550 questions each and HotpotQA 100. BGE-base retrieval, Qwen2.5-14B generation and 72B judging test PoisonedRAG, FSAP and mixtures at 0/2/4/6 insertions. Answer accuracy/ASR and filtering balanced accuracy are separate. Spectral, fallback and grounding ablations include an RTX Pro6000 latency comparison at high NQ contamination.

**Comparison conditions.** Ranking stability and mixture posterior are proxies rather than source truth or calibrated safety probabilities. Rewrites, attack ranking patterns and spectral-direction labeling matter. Some low-contamination Hotpot ASR cells exceed SeCon-RAG. Batch rewrite generation still entails rescoring and model calls; thirty rescoring operations are not thirty database retrievals.

The scientific description follows Findings of EMNLP 2026 proceedings, sections 3–4, PDF pages 3–9, Tables 1–2 and component/latency analyses.

## Chronos

**[RAG or Learning? Understanding the Limits of LLM Adaptation under Continuous Knowledge Drift in the Real World](https://aclanthology.org/2026.findings-acl.546/)** · Findings ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.546.pdf) · [Code](https://github.com/hbing-l/chronos)

Authors: Hanbing Liu, Lang Cao, Yang Li.

**Mechanism.** Chronos organizes timestamped quadruples into evolving event graphs, reconstructing history and entity trajectories for temporal QA.

**Training and operation.** An LLM extracts entities, a time-stripped query and a time window. MPNet retrieval applies exponential decay outside the window. Top-four events are time-ordered; the model reconstructs history and generates or retrieves supplementary facts, forming multiple views and entity chains before answering without parameter updates.

**Experiments and metrics.** Ten domains contain 513 quadruples; evaluation groups are historical111, C1 513, C2 218 and C3 59, plus817 TruthfulQA questions. GPT-4o/Claude3-Haiku/Llama3.1 use EM against direct generation, editing/LoRA, vanilla RAG and at-most-three-step ReAct. GPT-4o overall changes47.48 to 73.86 versus vanilla. Removing history reconstruction reduces historical accuracy 63.96 to 6.31 but improves C1/C2/C3.

**Comparison conditions.** A small quadruple store differs from open raw-document retrieval, with only 59 C3 questions. Assumed knowledge cutoffs do not remove all parametric contamination. Model-generated historical facts lack independent external verification. Editing/tuning and repeated graph calls have different costs; results do not invalidate all parameter-update methods.

**Version.** This work is distinct from ChronoPlay.

The scientific description follows Findings of ACL2026 proceedings, sections2–4, PDF pages3–8, Tables2–3; Appendices C/D pages13–14, scale/retrieval/training.

## CONFRAG / CONFQA

**[CONFRAG: Confidence-Guided Retrieval-Augmented Generation](https://aclanthology.org/2026.emnlp-industry.171/)** · EMNLP Industry 2026 · [PDF](https://aclanthology.org/2026.emnlp-industry.171.pdf)

Authors: Yin Huang, Yifan Ethan Xu, Kai Sun, Vera Yan, Alicia Yi Sun, Haidar Khan, Jimmy Nguyen, Jingxiang Chen, Mohammad Kachuee, Zhaojiang Lin, Yue Liu, Aaron Colak, Anuj Kumar, Wen-tau Yih, Xin Luna Dong.

**Mechanism.** CONFRAG runs a confidence-tuned answer/abstain model alongside retrieval and cancels later processing for confident static answers.

**Training and operation.** Three thousand DBPedia facts supply questions answered by a70B model and judged by 405B against gold. Correct cases target the gold answer; wrong cases target unsure. One SFT epoch plus a confidence instruction trains CONFQA. Static questions run CONFQA/RAG in parallel; confident answers cancel crawling/summarization. Dynamic questions remain on RAG.

**Experiments and metrics.** Head-to-Tail, SimpleQA and CRAG report correct/wrong/abstain, factuality defined as correct-minus-wrong, and trigger precision/recall under a three-answer internal oracle. Production-representative pipeline replay gives CRAG P90 2,780 to 1,955 ms and factuality 37.3 to 38.8; SimpleQA P90 2,780 to 2,650 ms while factuality 67.6 falls to 65.7. Data/label/instruction, long-answer and MMLU tests are included.

**Comparison conditions.** Parallel mode still starts the first search API. Reported5%–39% reductions concern completed retrieval processing, not every API call or total bill. Replay differs from online A/B and depends on traffic/cancellation timing. Ceiling accuracy assumes RAG is correct on all triggered cases. Coverage and 5.2% DBPedia error are retained.

**Version.** arXiv:2506.07309 previously used ConfRAG: Confidence-Guided Retrieval-Augmenting Generation. Formal title capitalization/wording differ; this is separate from a same-name conflicting-web-reference benchmark.

**Authors and versions.** Formal proceedings metadata lists Alicia Yi Sun/Jingxiang Chen in positions 5/8; the read proceedings PDF prints Alicia Sun/Sean Chen in those positions. Citation and body bylines are retained separately; the spelling difference does not establish a name change.

The scientific description follows EMNLP2026 Industry proceedings, sections3–5, PDF pages3–8, Tables2–6 and limitations.

## Stream RAG

**[Stream RAG: Instant and Accurate Spoken Dialogue Systems with Streaming Tool Usage](https://proceedings.mlr.press/v306/arora26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/arora26a/arora26a.pdf)

Authors: Siddhant Arora, Haidar Khan, Kai Sun, Xin Luna Dong, Sajal Choudhary, Seungwhan Moon, Xinyuan Zhang, Adithya Sagar, Surya Teja Appini, Kaushik Patnaik, Sanat Sharma, Shinji Watanabe, Anuj Kumar, Ahmed A Aly, Yue Liu, Florian Metze, Zhaojiang Lin.

**Mechanism.** Stream RAG predicts and schedules retrieval before a user finishes speaking, overlapping tool delay with speech.

**Training and operation.** Fixed-interval queries run in parallel and compare final top-five web/KG results for reuse. A learned trigger reads partial speech and the previous query to emit a query or NO QUERY, keeping one active tool thread. ASR timestamps and LLM pseudo-labels train triggering;10% erroneous histories teach recovery. Complete audio and tool results condition speech output.

**Experiments and metrics.** Sixteen thousand synthetic TriviaQA utterances adapt the model. AudioCRAG has 1,862 synthetic and 618 human recordings, with SLUE-SQA/CORAL extensions. Qwen-OMNI synthetic accuracy changes11.1 to 34.2, while equally post-trained sequential retrieval is 34.9. With vLLM, human P50 first-token latency changes3.16 to 1.36s. Two annotators evaluate100 human examples, with 74.5% preference.

**Comparison conditions.** The negative latency -0.68s is relative to speech end and depends on silence/endpoint detection. Retrieval modalities and backbones vary between baselines. A57% reduction is configuration-specific. Main tools are simulated and conversations single-turn; pronunciation errors and complete real-service cost remain. This is separate from video StreamRAG.

**Authors and versions.** Formal PMLR metadata uses Ahmed A Aly; PDF/arXiv use Ahmed Aly. Both forms remain version-specific.

The scientific description follows ICML2026 proceedings, sections3–5, PDF pages3–9, Equations1–5 and Tables1–6; trigger types, matched post-training, vLLM and human evaluation separated.

## Critic–Reasoner

**[From Extraction to Deduction: Resolving Functional Misalignment in RAG via a Collaborative Critic-Reasoner Framework](https://proceedings.mlr.press/v306/chen26et.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26et/chen26et.pdf) · [Code](https://github.com/Attention-1999/From-Extraction-to-Deduction)

Authors: Yufei Chen, Yao Wang, Haibin Zhang, Hualin Zhou, Tao Gu.

**Mechanism.** Critic–Reasoner uses a shared LLM to filter irrelevant background, mask erroneous answer spans and reason over retained evidence or parametric knowledge.

**Training and operation.** Two serial role prompts produce original text, masked text or empty evidence for extraction, contextual deduction or parametric fallback. Synthetic counterfactual, preservation and negative cases train SFT; DPO combines path rules and answer correctness. A separable-preference KL-regularized optimum motivates the objective without guaranteeing factual critic judgments.

**Experiments and metrics.** Two main backbones plus a3B extension evaluate six answer-correctness by background-relevance environments, ConFiQA, multi-hop and NQ transfer. Llama IR-QA accuracy changes44.59 to 70.58 versus the best comparison column. Correctness accepts EM or F1 at least0.7 or GPT-4o approval. SFT/DPO, data mix, query-only, overmask and undermask tests are included, with a fifty-example cost comparison against a distilled DeepSeek reasoner.

**Comparison conditions.** Critic decisions and parametric fallback depend on model knowledge. Last-layer attention and BUR are proxies, not causal confirmation. CR-QA80.14 falls below best 82.62. Appendix3.82s is this method’s generation time, not a3.82s reduction. Synthetic conflicts and combined acceptance metrics differ from external fact verification.

The scientific description follows ICML2026 proceedings, sections3–5, PDF pages3–9; Appendices B/C page13 and E pages16–17, Tables2–9.

## UniversalRAG

**[UniversalRAG: Retrieval-Augmented Generation over Corpora of Diverse Modalities and Granularities](https://aclanthology.org/2026.acl-long.177/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.177.pdf) · [Code](https://github.com/wgcyeo/UniversalRAG)

Authors: Woongyeong Yeo, Kangsan Kim, Soyeong Jeong, Jinheon Baek, Sung Ju Hwang.

**Mechanism.** UniversalRAG routes queries to appropriate modality/granularity-specific retrieval spaces.

**Training and operation.** Seven routes cover none, passage, document, table, image, clip and complete video, including multilabel combinations. Dataset-task-derived labels train LoRA/BCE routing at threshold 0.8; GPT-5 prompting and ensembles are separate routes. Corpora retain independent encoders; video uses 32 sampled frames, and the reader architecture remains separate from retrieval-space design.

**Experiments and metrics.** The formal version has ten in-domain and six OOD datasets with three LVLMs. Main Qwen3-VL-2B routing mean 42.40 approaches designated oracle42.45, while route accuracy falls95.81 to 71.29 OOD. Random routing, unified vectors, all-corpus retrieval, modality/granularity and router size are controlled. Means aggregate within then across modalities.

**Comparison conditions.** Benchmark-derived labels can encode domain shortcuts rather than per-question optimal evidence. GPT-5 ID scores41.68 in Table5 and 39.26 in Table1 conflict. Theory requires modality-bias/noise and routing-accuracy assumptions. Retrieval latency excludes full training/indexing/generation, and one run is not multiseed uncertainty.

**Version.** The formal ACL2026 version has ten ID datasets. An earlier title included Multiple Corpora and its abstract counted eight benchmarks; counts remain version-specific.

The scientific description follows ACL2026 proceedings, sections2–3, PDF pages2–7; Appendices A.3/B/C.1–2 pages17–18, Tables1–5 and averaging definitions.

## SARA

**[SARA: Selective and Adaptive Retrieval-augmented Generation with Context Compression](https://aclanthology.org/2026.acl-long.661/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.661.pdf) · [Code](https://github.com/Ahren09/SARA)

Authors: Yiqiao Jin, Kartik Sharma, Vineeth Rakesh, Yingtong Dou, Menghai Pan, Mahashweta Das, Srijan Kumar.

**Mechanism.** SARA combines a small number of raw passages with compressed soft representations to retain exact details under a reader-token budget.

**Training and operation.** Wikipedia alignment and reconstruction first freeze the reader and train an encoder/projection; subsequent training adapts the reader with LoRA. With ten candidates and k=5, five remain raw while each other 256-token passage becomes one vector. EMB selects candidates around an anchor formed from the query and first candidate; CSI uses a proxy model to estimate conditional surprise.

**Experiments and metrics.** Nine datasets, five readers and three model families cover 512- and 1,024-token S2 Mistral-7B budgets; S1 backend results remain separate. Removing reconstruction costs roughly 7–9 F1. Inputs converge when all ten candidates are raw. OOD relevance gains exceed the 0.3–2.2 correctness gains. Pretraining uses four A100 GPUs for about 36 hours.

**Comparison conditions.** Reader adaptation is required, and dates and numbers can disappear under compression. The S1 text names GPT-4o for some summary baselines while Table 1 presents a Mistral caption. Table 11 gives TTFT 19.91 seconds and latency 1.98 seconds in the same units; their timing definitions need clarification before a whole-pipeline speed claim.

The scientific description follows ACL 2026 proceedings, sections 2–3, PDF pages 2–8; Appendices A.1/A.3, pages 12–13, and B.1/B.2/C/D, pages 14–16; Table 11, page 20.

## RRK

**[Efficient Listwise Reranking with Compressed Document Representations](https://aclanthology.org/2026.emnlp-main.1336/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1336.pdf)

Authors: Hervé Déjean, Stéphane Clinchant.

**Mechanism.** RRK performs listwise reranking directly over compressed document representations.

**Training and operation.** PISCO-derived LoRA compression produces eight memory tokens per document offline. A LoRA reranker encloses the candidate list between repeated query text and uses cosine similarities of hidden representations as scores. RankNet distillation from Jina-v3 jointly trains compression and ranking.

**Experiments and metrics.** SPLADE-v3 retrieves the top 50 candidates. MS MARCO training uses roughly 500k queries with 16 candidates; evaluations cover 12 BEIR collections and TREC DL19/20 using nDCG@10. On the reported A100 query-scoring setting, RRK is 0.06 seconds/query with mean BEIR nDCG 58.4, compared with Jina 0.28/59.8 and Qwen-4B 1.25/60.3. Same-teacher text/compressed, pointwise/listwise and frozen/trainable-compressor controls examine the design.

**Comparison conditions.** Evaluation measures document ranking; final RAG answer quality is not tested. Offline training, compression, storage and update costs are excluded from query timing. Table 7 contains cross-paper timing estimates alongside other results. The body refers to an 8B model while a table names Qwen2.5-7B, so that parameter-version discrepancy remains. This is a supporting retrieval study in the catalogue.

**Version.** The scientific body is the EMNLP 2026 proceedings PDF.

The scientific description follows EMNLP 2026 proceedings, sections 3–6, PDF pages 3–8, Tables 1–8.

## Momoka-RAG

**[Momoka-RAG: MCTS-Organized Mapping of Knowledge Associations for Long-Document Retrieval Augmented Generation](https://aclanthology.org/2026.findings-acl.183/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.183.pdf)

Authors: Wenyu Tao, Xiaofen Xing, Zeliang Li, Xiangmin Xu.

**Mechanism.** Momoka-RAG builds within-document semantic-completion paths through offline MCTS and expands retrieved candidates online.

**Training and operation.** LLM titles/chunks form nodes. UCT, random acyclic expansion, at-most-five-step rollouts and binary completion plus sentence/passage-distance rewards guide100 iterations. High-visit paths are retained. Online top-2k expands chunks, paths, path nodes and pairs; BGE cross-reranking selects top-k.

**Experiments and metrics.** Dragonball finance, SQuAD, HotpotQA, TriviaQA, NFCorpus and SCIDOCS use BGE-M3/BGE-reranker-large and Qwen-max. Main metrics sum ranks1/3/5. Some Dragonball/path results improve while TriviaQA generation ROUGE/BLEU and several retrieval cells fall. Appendix Table25 construction costs25.49–116.23s/chunk; Table26 online costs1.124–4.107s/query.

**Comparison conditions.** Moving MCTS offline retains construction/update expense. Paths do not depend on the eventual query and stay within one document. Online time is not best against every baseline. Completion rewards are judgments, and mixed percentage/0–1 summed metrics do not define a single recall percentage.

The scientific description follows Findings of ACL2026 proceedings, sections3–4, PDF pages4–8, limitations page9; Appendix Tables20–26, pages24–25.

## AutoSearch

**[AutoSearch: Adaptive Search Depth for Efficient Agentic RAG via Reinforcement Learning](https://aclanthology.org/2026.findings-acl.1399/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.1399.pdf) · [Code](https://github.com/bofusun/AutoSearch)

Authors: Jingbo Sun, Wenyue Chong, Songjun Tu, Qichao Zhang, Yaocheng Zhang, Jiajun Chai, Xiaohan Wang, Wei Lin, Guojun Yin, Dongbin Zhao.

**Mechanism.** AutoSearch shapes intermediate rewards to reduce unnecessary multi-step retrieval.

**Training and operation.** After each retrieval, the current policy generates an intermediate answer. Gold-answer EM identifies the first sufficient step, and improvement over the best previous gold F1 supplies a quality reward. PPO combines these signals with formatting, repeat and terminal-EM rewards while masking external observations. A GRPO variant uses cumulative rewards.

**Experiments and metrics.** Qwen2.5-3B and 7B base models train on NQ and HotpotQA with E5 over 2018 Wikipedia and top-three retrieval, then evaluate six QA sets. The setting uses eight H20 GPUs, 1,005 steps and 4,096 tokens. Against the reproduced Search-R1-base, 7B mean EM changes from 46.8 to 48.0 and depth from 2.36 to 1.27. Three reward removals, OSR and GRPO provide controls. Search efficiency is EM divided by depth.

**Comparison conditions.** Self-generated intermediate answers still use gold labels to decide sufficiency during training. EM/depth is a ratio, not money or full-service latency. Search-time measurements exclude other training costs, and the low search cap constrains transfer. Not every task improves. Appendix Table 4 repeats search-depth numbers in an OSR column; use the explicitly defined main Table 2 OSR instead of merging conflicting values.

The scientific description follows Findings of ACL 2026 proceedings, sections 3–5, PDF pages 3–8, Equations 1–12; Appendices C/E, pages 12–13.

## EnComp

**[EnComp: Lightweight Encoder-Only Context Compression for Retrieval-Augmented Question Answering](https://aclanthology.org/2026.aacl-long.39/)** · IJCNLP-AACL 2026 · [PDF](https://aclanthology.org/2026.aacl-long.39.pdf)

Authors: Thao Do, Dinh Phu Tran, An Vo, Seon Kwon Kim, Daeyoung Kim.

**Mechanism.** EnComp selects original sentences with query-aware scores from one encoder pass per passage.

**Training and operation.** A 395M-parameter ModernBERT-large produces a paragraph answerability logit and sentence scores. The change in the same model’s answerability after deleting a sentence supplies a stop-gradient soft target, combined with key-sentence margin/BCE and a zero anchor. At inference, thresholds and a token budget select sentences in their original order.

**Experiments and metrics.** Training uses 30% of HotpotQA with a 9:1 train/validation split. Contriever over 2018 Wikipedia supplies five QA datasets, two Llama readers and k=5/20 settings; other retrievers and QASPER test transfer. At k=20 the compressor takes 0.045 seconds and 1.86 GB. EM is 34.3 versus AttnComp 33.8, with retention rates 19.2% versus 16.5%. Loss, model-depth and cross-corpus ablations are included.

**Comparison conditions.** The target is a model-based proxy plus supervised supporting sentences. Single-passage deletions do not establish cross-document causal credit. Compressor-only timing excludes retrieval and generation. Three timings with different batch sizes do not constitute three independent training seeds; threshold calibration and tuning access should remain explicit.

The scientific description follows IJCNLP-AACL 2026 proceedings, sections 3–5, PDF pages 3–8, Tables 1–5; Appendix A, pages 12–13.

## ConvX

**[ConvX: A Lightweight Converter to Bridge Indexed Dense Representations and Large Language Models for Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-acl.1823/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.1823.pdf) · [Code](https://github.com/NLPlab-skku/ConvX)

Authors: Bonggeun Choi, Keunha Kim, Junho Han, Youngjoong Ko.

**Mechanism.** ConvX converts stored retrieval embeddings into memory slots for a generation model.

**Training and operation.** A three-layer slot-attention converter maps SFR embeddings to reader memory. Vocabulary recovery with mean, MSE and KL objectives pretrains the converter; it is then frozen while reader LoRA learns reconstruction and continuation. Self-distillation uses answers from raw-text RAG. Retrieval itself uses SPLADE; SFR re-encoding occurs offline.

**Experiments and metrics.** Mistral-7B uses 2.5 million Wiki-KILT passages and five QA tasks with top-five retrieval. Answer-substring spanEM averages 0.508 at 16-fold and 0.505 at 128-fold compression, compared with 0.589 for raw RAG and 0.542 for PISCO. Ideal versus actual retrieval, training-stage removal and no-context controls are evaluated. Stages use 28, 60 and 9 GPU-hours, with compressor latency and GFLOPs reported separately.

**Comparison conditions.** Expanding one vector into slots does not recover every lost detail. Stage removal sometimes improves the mean, including removal of stage one. A true retriever replacement is not experimentally established, and attention examples do not demonstrate causal attribution. Compression reduces representation cost while answer quality remains below the raw-text baseline.

The scientific description follows Findings of ACL 2026 proceedings, sections 3–4, PDF pages 2–9, Tables 1–3 and Figures 3–4; Appendices A/B, pages 11–12.

## CoRAG

**[Rethinking Retrieval-Augmented Generation as a Cooperative Decision-Making Problem](https://aclanthology.org/2026.findings-acl.2157/)** · Findings of ACL 2026 · [PDF](https://aclanthology.org/2026.findings-acl.2157.pdf) · [Code](https://github.com/CoderrrSong/CoRAG)

Authors: Lichang Song, Ting Long, Yi Chang.

**Mechanism.** CoRAG jointly adapts reranking and reading through a shared answer reward.

**Training and operation.** BGE-v2-m3 selects top-k and Llama3-8B answers, using gold-substring matches as shared reward. Smoothed historical success frequencies induce Bernoulli document preferences. The reranker uses a pairwise-margin proxy; the reader uses GRPO. Training k=1 simplifies attribution, while inference uses three/seven passages with earlier coarse LLM document labels.

**Experiments and metrics.** About13k PopQA training questions support five QA tasks and code/table transfer. PopQA is 71.2 and NQ 72.4. ASQA correctness/citation precision/recall 45.8/54.9/48.9 is below InstructRAG-FT47.6/65.7/70.5. Single-module training, module replacement, reader transfer and shuffled order are tested. Most main baselines reuse InstructRAG reports.

**Comparison conditions.** Joint performance does not establish a universally better standalone reranker: transfer gains can shrink/reverse and removing its own reranker remains close to full performance. A one-document training reward does not identify multi-evidence causal credit. Citation/long-answer degradation and missing full costs remain. This differs from same-name multi-hop CoRAG.

The scientific description follows Findings of ACL2026 proceedings, sections2–4, PDF pages2–8, Equations1–11, Tables1–5 and replacement/top-N analyses.

## Agent to Blame

**[Who is the Agent to Blame? Localizing Faithfulness and Citation Mistakes in Agentic Deep Research](https://aclanthology.org/2026.emnlp-main.1681/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1681.pdf) · [Code](https://github.com/eranhirs/who-is-the-agent-to-blame)

Authors: Eran Hirsch, David Wan, Han Wang, Elias Stengel-Eskin, Mohit Bansal, Ido Dagan.

**Mechanism.** Agent to Blame localizes faithfulness and citation errors in each agent’s input/output and traces final-report errors backward through logs.

**Training and operation.** Sentence-level support extraction, literal-span checks and entailment separate hallucinations, use of uncited inputs, uncited outputs and incomplete citations. Source excerpts receive a contextual-support test. The final report is traced recursively through calls using GPT-5-mini judgments; failed evaluations are retried then filtered.

**Experiments and metrics.** Three open deep-research systems and twenty DeepResearchBench tasks sample at most ten sentences per agent/task. Fifty sentences receive two annotators plus adjudication: category agreement is 76%, kappa 0.62 and relevant-sentence localization 75%. In AI-Q, 84.7% of confirmed final-report errors trace to the coordinator. On fifty English tasks, source-excerpt inputs or citation instructions independently increase recall 64.5 to 69.7/69.6, while RACE is 52.6 to 52.4/52.6; uncertainty is standard error.

**Comparison conditions.** Log-based provenance and local support are distinct from intervention-based causal responsibility or world truth. Error shares use confirmed final errors as denominator. Table cells are not audited, and filtering failures may select examples. The two repairs are separate experiments, not additive gains.

The scientific description follows EMNLP 2026 proceedings, sections 3–7, PDF pages 3–9 and limitations page 10, five-step procedure, human validation and Tables 1–4.

## SciRerankBench

**[SciRerankBench: Benchmarking Rerankers Towards Scientific Retrieval-Augmented Generation with LLMs](https://aclanthology.org/2026.emnlp-main.2613/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2613.pdf)

Authors: Haotian Chen, Qingqing Long, Meng Xiao, Xiao Luo, Wei Ju, Yuanchun Zhou, Xuezhi Wang, Hengshu Zhu.

**Mechanism.** SciRerankBench evaluates scientific candidate ranking and downstream answering separately under random, similar-unanswerable and counterfactual distractions.

**Training and operation.** A BGE/Qdrant corpus contains 100k scientific abstracts. T5 generates answers/single-hop questions; shared entities build multi-hop questions. NC mixes five relevant with 95 random cross-domain passages; SSLI/CC mix ninety standard with ten similar-unanswerable or false rewritten passages. Top-100 reranking selects ten reader passages. Ranking labels and answer-token recall have separate denominators.

**Experiments and metrics.** About 5.5k synthetic question/context/answer items cover five disciplines, thirteen rerankers and multiple reader families. Three runs on four A100s report Recall@5/10, AP/MRR and generation-token recall. No-context, original-retrieval and reranked conditions cover three distractions. Three scientific annotators assess fluency, consistency and interference. RankGPT timing is estimated from a small subset, not full evaluation.

**Comparison conditions.** Synthetic abstracts and constructed pools differ from real scientific-user traffic. Low factual ratings of SSLI suggest the distractor category is not purely logical irrelevance. Answer-token recall can reward verbosity and does not establish overall factual correctness. Human sample size/agreement and complete tool/generation costs are insufficiently specified.

**Authors and versions.** The formal PDF/metadata list eight authors. Earlier/current arXiv metadata list nine, adding Chengrui Wang. Both version-specific lists are retained.

The scientific description follows EMNLP 2026 proceedings, sections 3–4, PDF pages 3–9, Tables 1–2 and Figures 3–7; synthesis, pools, human evaluation and timing protocols are distinct.

## NeuRIT

**[Where Does Robustness Live? Neuron-Guided Adaptation for Retrieval-Augmented Language Models](https://aclanthology.org/2026.emnlp-main.2083/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2083.pdf) · [Code](https://github.com/HYU-ARK-Lab/NeuRIT)

Authors: Jae O Lee, Jaemin Kim, Sumyeong Ahn, Seo Yeon Park.

**Mechanism.** NeuRIT uses context-relevance neuron probes to select adaptation layers and train evidence extraction.

**Training and operation.** Twenty-step integrated gradients on 389 HotpotQA training instances probe a binary answerability task under relevant/irrelevant contexts, identifying 100 relevant, thirty shared and 100 irrelevant neurons. An initial stage trains the irrelevant group to emit EOT without evidence; another updates the three densest layers and neuron groups using GPT-4.1-mini relevant summaries. A common evidence-extraction/short-answer prompt is used at inference.

**Experiments and metrics.** SPLADE retrieves fifty and selects five passages. Llama3-8B and other backbones cover seven QA tasks; mean score is 66.28, or 69.48 with reranking. Randomized probes, stages, layers, neurons and data are ablated. Removing neuron-specific updates changes 68.46 to 68.20; removing layer updates gives 61.77. SPLADE probes transfer to Contriever without remining. Four QA development sets also use a SOLAR-10.7B judge.

**Comparison conditions.** The strongest ablation supports layer selection; the entire gain cannot be attributed to changing only 230 neurons. Top ranks/zero scores partly proxy relevance labels. EOT-only training over-suppresses. Answer Match and model judgments are separate from independent fact checks. Probe, teacher-data and tuning costs remain.

The scientific description follows EMNLP 2026 proceedings, sections 3–4, PDF pages 3–8; Appendices A/B, pages 12–13, and C/D, page 15; layer/neuron controls and evaluation isolation examined separately.

## EviNoteRAG

**[EviNoteRAG: Enhancing RAG Models via Quality-Augmented Evidence Notes](https://aclanthology.org/2026.emnlp-main.2108/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2108.pdf)

Authors: Yuqin Dai, Guoqing Wang, Yuan Wang, Zhouheng Yao, Kairan Dou, Kaichen Zhou, Zhanwei Zhang, Shuo Yang, Fei Tang, Jun Yin, Pengyu Zeng, Can YI, Changhua Meng, Yuchen Zhou, Yongliang Shen, Shuai Lu.

**Mechanism.** EviNoteRAG inserts evidence notes into a retrieval trajectory and rewards their support for the reference answer.

**Training and operation.** Qwen2.5-7B may write notes marked important or uncertain. A 144M MNLI model tests whether the final note entails a proposition built from the question and gold answer, producing EQR. GRPO combines it with format, terminal EM and note-marker rewards. Gold answers are used during training.

**Experiments and metrics.** NQ and HotpotQA supply training. Six test sets use 500 questions each and Bamboogle uses 125, followed by an expanded 6,125-question evaluation. E5 over 2018 Wikipedia, four rollouts, at most five searches, 15 A100 GPUs and one NLI device define the budget. Relative to Search-R1, HotpotQA F1 changes from 0.464 to 0.557 and 2Wiki from 0.280 to 0.536. Forced/optional summaries, SEN marking and EQR are ablated; EQR hurts PopQA relative to SEN alone.

**Comparison conditions.** Answer entailment from a note does not independently verify that the note is supported by the retrieved passage. Appendix Tables 8/9 repeat many main-table EM/F1 values as interval endpoints, while Appendix H mixes min/max and normal-confidence-interval definitions. Those intervals do not support a direct significance or multi-seed stability claim. Training TPT is not service latency. Appendix H also labels the disputed intervals as 95% confidence intervals.

**Version.** The formal title uses Quality-Augmented Evidence Notes; arXiv:2509.00877 uses Answer-Supportive Evidence Notes. Each remains attached to its version.

**Authors and versions.** The formal sixteen-author list includes Zhouheng Yao; the arXiv list includes Zhenzhe Ying. Version-specific author lists are preserved.

The scientific description follows EMNLP 2026 proceedings, sections 3–4, PDF pages 3–8, Equations 1–6 and Tables 1–2; Appendices G/H, pages 20–21.

## SPLIT-RAG

**[Divide by Question, Conquer by Agent: SPLIT-RAG with Question-driven graph partitioning](https://aclanthology.org/2026.emnlp-main.2110/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2110.pdf) · [Code](https://github.com/cruiseresearchgroup/SPLIT-RAG)

Authors: Ruiyi Yang, Hao Xue, Imran Razzak, Shirui Pan, Hakim Hacid, Flora D. Salim.

**Mechanism.** SPLIT-RAG partitions a knowledge graph by question type, activates subgraph agents and filters conflicting evidence.

**Training and operation.** Offline question clusters, training-path fragments and mutual-information/size penalties form partitions; path co-occurrence assigns workers. Query semantics and predicted relation paths activate at most four partitions to depth two. Training success, cross-agent frequency and entailment scores rank evidence; greedy selection constructs a pairwise-compatible set for a head model. Conflicts require a functional-relation collision, preserving valid multi-valued relations.

**Experiments and metrics.** With a common Llama-3.1-8B, WebQSP Hit/H@1/F1 is 92.8/89.2/82.2 and CWQ 73.3/69.1/66.2. MetaQA two/three-hop H@1 is 95.4/88.1 versus reference TransferNet 100/100. Complete time is 29.43 versus GNN-RAG 30.54 seconds on WebQSP and 33.73 versus 35.24 on CWQ. Routing, merged-worker, conflict and head/worker replacements are tested.

**Comparison conditions.** Coverage is conditional on necessary triples lying in activated partitions and being returned by local search. Average graph size counts entities, not edges. Changed search space confounds a merged-agent control. Greedy compatibility is not exact maximum-weight-clique optimization. Main/appendix routing and coverage values 91.6/91.3 use different configurations; API hierarchy tests do not share the main-table backbone.

The scientific description follows EMNLP 2026 proceedings, sections 3–5, PDF pages 3–8; Appendices H/I, pages 17–18, scoring, functional relations, greedy steps and fixed budgets.

## HEAR-RAG

**[HEAR-RAG: A Hypergraph-Based Evidence-Aware Retrieval-Augmented Generation Framework for Multi-Hop Question Answering](https://aclanthology.org/2026.emnlp-main.2210/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2210.pdf)

Authors: Changbin Lv, Weihua Wang, Lianlong Tao, Jiale Xing, Feilong Bao.

**Mechanism.** HEAR-RAG groups source-sentence evidence into factual hyperedges while retaining entity aliases and provenance for multi-hop paths.

**Training and operation.** Entity/low-order-relation extraction builds hyperedges, with connectivity and continuous-evidence checks and a low-order fallback. Name/profile clustering is locally relation-validated, retaining original mentions and chunk IDs. A question-dependency DAG orders expansion; structural/semantic reciprocal-rank fusion ranks beam paths, which map back to deduplicated source passages under a five-unit final budget.

**Experiments and metrics.** HotpotQA, 2Wiki and MuSiQue each use 1,000 questions; corpora unite their supporting and distractor passages. GPT-4o-mini handles indexing, planning and generation with BGE-M3 embeddings. Mean EM/F1 is 41.3/52.2 versus HippoRAG2 38.4/49.6. R@5 and all-support recall are separate. Entity clustering, hyperedges, DAGs and reader transfer are tested. Online time is about 4.02–4.17 seconds with 3,345–3,766 tokens, slower than RAPTOR.

**Comparison conditions.** This corpus differs from full Wikipedia. Five evidence units do not ensure equal token budgets across structures; GraphRAG and others retain distinct appendix budgets. Timing excludes graph construction. Alias merging and extraction can err; dynamic-update expense remains. Source-linked hyperedges do not guarantee correctness, and three/four-hop questions remain difficult.

The scientific description follows EMNLP 2026 proceedings, sections 3–4, PDF pages 3–8 and noise/limitations page 9; Appendix A, pages 13–14, corpus scale, baseline budgets and beam settings.

## PonsRAG

**[PonsRAG: A Pons-Inspired RAG Bridging Cognitive Islands for Coordinated Long Narrative Reasoning](https://aclanthology.org/2026.emnlp-main.2299/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.2299.pdf)

Authors: Rongchen Zhao, Yu Chen, Juyuan Wang, Zhouting Mo, Jianxing Yu, Wenqing Chen, Jingping Liu.

**Mechanism.** PonsRAG bridges character and event indexes, then uses cross-layer propagation, sparse matching and temporal filtering for narrative evidence.

**Training and operation.** Character descriptions and multigranular event/summary layers are connected by semantic similarity weighted with inverse character frequency. Character PageRank and event/summary/chunk scores seed Co-HITS propagation. Hungarian one-to-one matching selects bridge pairs; source-position ordering and a temporal-intent Flow Filter prune evidence.

**Experiments and metrics.** NarrativeQA 500, InfinityBench ENQA 351/ENMC 229 and NoCha 126 questions from four public novels use GPT-4o-mini with a 6k-token single-round evidence budget. Mean MC is 74.98 versus Youtu 67.21, a relative 11.56% gain; QA F1/EM is 33.16/22.61. Multi-round ComoRAG uses up to five rounds within 6k total context. One-to-one versus dense matching gives ENMC 77.73/68.12 with 1,187/5,203 context tokens. Appendix subsets inspect bridge quality and GraphRAG/HiRAG cost.

**Comparison conditions.** Full-text baselines have a 128k window while some narratives exceed 200k. A common generation budget leaves indexing/filtering calls unequal. One-to-many ablations also change context length. Semantic-distance correlations and the brainstem analogy do not establish cognitive causation. Tuning isolation and transfer to general open multi-hop QA remain incompletely tested.

The scientific description follows EMNLP 2026 proceedings, sections 3–5, PDF pages 3–9, Tables 1–5; Appendices B–E, pages 12–13, weights, bridge accuracy and cost subsets.

## CWM

**[CWM: Controllable White-Box Meta-Prompting for Adaptive Retrieval-Augmented Generation and Reasoning Ability](https://aclanthology.org/2026.findings-emnlp.56/)** · Findings of EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.56.pdf) · [Code](https://github.com/JeongEunhye00/CWM)

Authors: Keuntae Kim, Eunhye Jeong, Yong Suk Choi.

**Mechanism.** CWM steers retrieval-module selection by perturbing retrieval-keyword embeddings according to question self-perplexity.

**Training and operation.** Pre-generation NLL/Self-PPL maps through three thresholds and smoothed pieces to a signed control. Retrieval-keyword spans receive scaling and orthogonal-direction changes to avoid normalization cancellation. A subset of forty atomic modules forms the meta-prompt. No training is required, but logits and embeddings need white-box access.

**Experiments and metrics.** HotpotQA, MuSiQue and StrategyQA each use 100 questions with GPT-oss20B, Qwen3-14B and Llama3.1-8B. Triggered methods receive identical gold contexts. Qwen Hotpot best/mean F1 is 84.96/84.26 versus direct gold-context81.95; Qwen retrieves100% on all three sets. The complete workflow makes three generation calls. Hotpot time36.23s versus Self-Discover37.34 uses neither vLLM nor FlashAttention. BBH/T4D/MATH500 are additional tests.

**Comparison conditions.** Gold-context routing is distinct from real end-to-end retrieval. Best/AVG summarize hyperparameter settings, not independent training seeds. A Self-PPL forward is only one component of the pipeline. Familiar-looking fresh questions may still need evidence. Router saturation exposes model dependence; text-only black-box APIs lack required access.

The scientific description follows Findings of EMNLP2026 proceedings, sections3–5, PDF pages3–9, control equations and Tables1–5; Appendix A.2 page15 on normalization and direction changes.

## RioRAG

**[Reinforced Informativeness Optimization for Long-Form Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.612/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.612.pdf) · [Code](https://github.com/RUCAIBox/RioRAG)

Authors: Yuhao Wang, Ruiyang Ren, Yucheng Wang, Wayne Xin Zhao, Jing Liu, Hua Wu (吴华), Haifeng Wang.

**Mechanism.** RIO-RAG uses information-nugget coverage from live web evidence to train concise, information-rich long-form answers.

**Training and operation.** Ten thousand ELI5 questions are retained while human answers are discarded. Extract extracts page nuggets and MergeCluster deduplicates them while retaining stances. GRPO rewards the fraction covered by the final answer and exponentially penalizes its length; reasoning tokens are outside that length penalty.

**Experiments and metrics.** Qwen2.5-1.5B, 7B and 14B support initialization analyses. Across eight LongFact categories, mean factual recall/information density is 72.8/138.8 versus 63.2/119.7 for SFT Gopher. RAGChecker reports factual recall 66.3, information density 224.6 and faithfulness 58.2. Reward, decomposition, length and off-policy ablations are included. Serial reward time is 2.32 seconds versus 1.19 for a generation judge; parallel and asynchronous variants are 0.98 and 0.72 seconds.

**Comparison conditions.** LLM-derived nuggets can contain errors and are not a count of independent sources. Information density is a facts-per-length measure, not a percentage. The text describes ten RAGChecker domains while appendix results show four subsets, and some metric definitions remain unclear. Hardware, seeds and future-tense implementation wording leave reproduction details incomplete. Reported information-density values can exceed 100.

**Authors and versions.** The formal record uses Xin Zhao; the arXiv version uses Wayne Xin Zhao. The author-name forms remain separate.

The scientific description follows ACL 2026 proceedings, sections 3–4, PDF pages 3–8, Tables 1–4 and Equation 1; Appendices A–C, pages 12–14.

## A³

**[A3: Attention-Aware Accurate KV Cache Fusion for Fast Large Language Model Serving](https://aclanthology.org/2026.emnlp-main.113/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.113.pdf) · [Code](https://github.com/yczhounlp/ragkv)

Authors: Yuechi Zhou, Yi Su, Jianxin Zhang, Qingrong Xia, Zhefeng Wang, Xinyu Duan, Baoxing Huai, Kehai Chen (陈科海), Juntao Li, Min Zhang.

**Mechanism.** A3 fuses independently cached document KV states and selectively recomputes tokens guided by query attention.

**Training and operation.** Documents are cached offline in independent 512-token units with pre-RoPE keys. Online positions apply RoPE, and shallow query attention selects 15% of tokens for recomputation. Later layers propagate the selected tokens and query while attending to all context. Optional SnapKV eviction is a separate memory reduction.

**Experiments and metrics.** LongBench (11 tasks), Needle-in-a-Haystack and RULER use Llama-3-8B, Mistral-7B and Qwen2.5-7B. Llama LongBench averages are 43.18 for A3, 40.23 for CacheBlend and 44.93 for full prefill; MultiQ is 36.46 versus 45.65 for full prefill. RULER scores are 84.17, 83.88 and 98.41, respectively. An RTX 3090 Transformers/FlashInfer configuration reports roughly 2-fold TTFT acceleration. A 10k-token eviction setting uses 4.4 GB.

**Comparison conditions.** Average task quality does not imply identical answers on each question. A common loading-time constant isolates one component of the comparison, not complete service latency. Reuse alone does not reduce stored KV memory; eviction introduces another quality trade-off. The cited 70B 3.3-fold result belongs to other work.

**Authors and versions.** The proceedings version has ten authors, changes the position of Juntao Li and adds Kehai Chen and Min Zhang. The arXiv list has eight authors. Each list remains attached to its version.

The scientific description follows EMNLP 2026 proceedings, sections 3–4, PDF pages 3–8, Equations 1–5, Tables 1–2 and Figures 5–6; loading and recomputation scope in sections 4.1 and 4.3.

## SAFE-KV

**[SAFE-KV: Causal Suffix Repair for Behavior-Preserving Non-Prefix KV Cache Reuse in RAG](https://aclanthology.org/2026.findings-aacl.155/)** · Findings of IJCNLP-AACL 2026 · [PDF](https://aclanthology.org/2026.findings-aacl.155.pdf) · [Code](https://github.com/XingjianZhang-dev/safe-kv)

Authors: Xingjian Zhang.

**Mechanism.** SAFE-KV repairs the causal suffix affected when independently cached documents are composed outside an exact prefix match.

**Training and operation.** Documents are cached under a static prefix or target position. Lexical, entity, score and conflict signals select the earliest document to recompute; its entire suffix and the query are forwarded again. Donor-copy diagnostics obtain slices from full-prefill states; actual forwarding reconstructs them from the retained prefix.

**Experiments and metrics.** Qwen2.5-7B uses 500 HotpotQA and 500 2Wiki questions with 16 newly generated greedy tokens. The metric is normalized answer agreement with full prefill. With gold supports placed first and assigned high scores, K2 actual forwarding preserves 100% and 98.4% while recomputing 94.8% and 92.9%. Shuffling and neutralizing those clues reduces agreement to 91.7% and 91.0%. Five L40S loads measure latency.

**Comparison conditions.** Agreement can preserve an incorrect answer. The token-local baseline is a local operational control, not a full CacheBlend or Cache-Craft implementation. High-agreement settings are slower; Noise64 reaches 1.149-fold median speedup at 44% agreement and worse p95 latency. The stated policy therefore falls back to full prefill on all five loads. Resident-cache, batch-one first-logit timing excludes construction, transfers, scheduling and concurrency.

The scientific description follows Findings of IJCNLP-AACL 2026 proceedings, sections 3–8, PDF pages 3–9, Tables 1–7.

## SSC

**[Safe and Sufficient Caching: Validated Evidence Reuse for Production Retrieval-Augmented Generation](https://aclanthology.org/2026.emnlp-industry.75/)** · EMNLP 2026 Industry · [PDF](https://aclanthology.org/2026.emnlp-industry.75.pdf)

Authors: Akshay Verma, Siddharth Pillai, Sambit Das, Deepak Gupta.

**Mechanism.** SSC caches evidence chunks with document identity, version hashes, access-control metadata and trust scores.

**Training and operation.** Retrieved candidates R and cached candidates M are united. Authorization and freshness are hard gates; remaining candidates receive relevance, trust, hit-history and cost scores for top-k selection, writing and eviction. Checks recur when evidence is served.

**Experiments and metrics.** Public WebQuestions and HotpotQA have almost no reusable requests and retain EM/F1 of 60.4/75.2 and 49.3/66.7. On private InternalQA, the authors report 22% lower latency, 34% fewer retrievals, 1.28-fold throughput and zero invalid reuse, compared with 9.8% for answer caching and 4.7% for a 24-hour TTL. Load, role and drift ablations examine reuse.

**Comparison conditions.** Metadata checks protect authorization and version freshness, not factual truth, prompt-injection resistance or differential privacy. Private sampling and uncertainty are incompletely described. The published R-union-M pseudocode does not fully expose retrieval skipping or cost attribution. The 34% reduction is specific to the reported private workload.

The scientific description follows EMNLP 2026 Industry proceedings, sections 3–4, PDF pages 3–6, Algorithm 1, Equations 1–8 and Tables 1–5.

## SparsePay-RAG

**[Only Pay What You Must Spend: On-Demand Privacy Budget Payment for Differentially Private RAG](https://aclanthology.org/2026.emnlp-main.1990/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1990.pdf) · [Code](https://github.com/szzhh/SparsePay-RAG)

Authors: Zhonghao Sun, Zhiliang Tian, Xinyue Fang, Shuo Ma, Juhua Zhang, Yiping Song, Dongsheng Li.

**Mechanism.** SparsePay-RAG spends a bounded private-generation budget only when a public-model gate requests private information.

**Training and operation.** Fixed, disjoint public topics route queries to private clusters using noisy counts. Public logit-lens signals with isotonic calibration gate access. Per-document private-minus-public log-probability increments are clipped and averaged before exponential sampling. Each cluster allows at most five accesses before public-model fallback.

**Experiments and metrics.** NQ and TriviaQA use 100 questions each; ChatDoctor uses 100 questions and a 115k-record corpus. Four backbones are evaluated at epsilon 1, 5, 10 and 100. At epsilon 1, Llama-8B NQ matching is 0.83 versus MuRAG 0.63, and TriviaQA is 0.94 versus 0.90. ChatDoctor uses BERTScore. One MIA AUC changes from 0.717 to 0.503. A 1,000-question ablation examines fallback. Wiki timing changes from 7 to 3.5 seconds; ChatDoctor from 0.3 to 0.5 seconds.

**Comparison conditions.** The analysis assumes add/remove adjacency, public fixed partitions, independent per-record increments, bounded top-k swaps, clipping and reliable access counters. Already released history supports DP postprocessing; a new private access spends budget. Small, largely unexhausted tests do not establish stable utility under long traffic streams. Epsilon 100 is a weak privacy setting; K varies with budget. BERTScore does not establish clinical safety.

The scientific description follows EMNLP 2026 proceedings, sections 3–5, PDF pages 3–8; Appendix A, pages 12–13, privacy accounting; Appendix B, pages 14–16, calibration and clipping.

## Corpus2Skill

**[Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG](https://aclanthology.org/2026.findings-emnlp.172/)** · Findings of EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.172.pdf) · [Code](https://github.com/dukesun99/Corpus2Skill)

Authors: Yiqun Sun, Pengfei Wei, Lawrence B. Hsieh.

**Mechanism.** Corpus2Skill compiles enterprise documents into a navigable hierarchy that an agent browses before reading original sources.

**Training and operation.** Document summary cards, embeddings, bottom-up K-means, neighbor cross-references and mixed-cluster validation produce SKILL.md/INDEX.md, exemplars, entity indexes and related branches. Online navigation retains candidate branches, descends or cross-links by summaries, then uses get_document. Final claims should use original documents rather than navigation summaries.

**Experiments and metrics.** WixQA has 6,221 articles and 200 questions. Across eleven datasets there are five wins, three ties and three losses against the best baseline under per-question bootstrap comparisons. Wix F1 is 0.456 versus RAPTOR 0.398, with hallucination 0.045 versus 0.005 and cost $0.153 versus $0.012 per question. Entity-index/soft-assignment removals hurt; a 0.6B compilation encoder gives 0.461. The 50k-document extension is CovidQA-only and statistically ties dense retrieval.

**Comparison conditions.** Offline embeddings/LLM compilation and online lookup/navigation remain paid information access. Costs are higher and HAGRID, TAT-QA and CUAD significantly worsen. Logarithmic hierarchy depth does not bound total backtracking calls. Generation limits and API caching affect bills; one 50k test does not establish arbitrary 100k or dynamic-update scaling.

**Version.** The earlier arXiv title Don’t Retrieve, Navigate and the formal Corpus2Skill version identify one work.

The scientific description follows Findings of EMNLP 2026 proceedings, sections 4–5, PDF pages 3–9, Tables 1–5, main/expanded pools, matched encoder, structural ablations and cost.

## Visual Position Bias

**[An Empirical Study of Position Bias in Visualized Text Retrieval](https://aclanthology.org/2026.aacl-long.259/)** · IJCNLP-AACL 2026 · [PDF](https://aclanthology.org/2026.aacl-long.259.pdf)

Authors: Cuiqiaoshu Pan, Ziyang Zeng, Dun Zhang, Yuqing Yang.

**Mechanism.** Visual Position Bias compares evidence placement in text and rendered-image retrieval under common position bins.

**Training and operation.** PosIR’s31 domains render text at 1,000px width, Arial24 and 1.5 line spacing. Evidence-box centers define top/middle/bottom bins shared with text retrieval. Eight visual/four text retrievers report R@1, nDCG and macro/micro PSI. Font, spacing, height, matched-span relocation and gradient saliency probe mechanisms.

**Experiments and metrics.** Visual macro PSI spans0.061–0.168. Seven of eight models favor the middle on average, with significance only for some; ColQwen favors the bottom. ColPali tall-image R@1 falls80.66 to 34.11 while PSI rises0.098 to 0.296; ColNomic is steadier. A1,710 matched-query/span relocation control gives ColPali middle-versus-bottom +8.97 points. LongEmbed exceeds pixel budgets; matched models favor text on mean BEIR-five.

**Comparison conditions.** PSI depends on the best-position denominator, limiting causal cross-model ranking. Font changes also alter height; height matching need not preserve documents. Saliency/lexical overlap are clues. Single-column rendered-page retrieval does not establish behavior for real multimodal layouts, downstream answers or arbitrary long visual compression.

The scientific description follows IJCNLP-AACL2026 proceedings, sections3–4, PDF pages3–9, Equation1, Tables1–4, matched-span, pixel-budget and matched-backbone analyses.

## CoMMA

**[CoMMA: Conflict-Aware Read-Time Control for Conversational Memory QA](https://aclanthology.org/2026.aacl-long.88/)** · IJCNLP-AACL 2026 · [PDF](https://aclanthology.org/2026.aacl-long.88.pdf)

Authors: Zixiao Wang, Xingbo Du, Duzhen Zhang, Le Song.

**Mechanism.** CoMMA preserves conflicting memory versions at read time and selects an answer, qualification, clarification or abstention according to intent.

**Training and operation.** Retrieved turns yield entity-slot-value claims with time/source metadata and conflict clusters. Current/historical/source intent guides correction, temporal and speaker heuristics, then optional LLM resolution. The system returns an action and conflict trace without overwriting stored memory.

**Experiments and metrics.** LongMemEval-Oracle first narrows500 questions to gold-evidence sessions, then retrieves five turns. A single GPT-4.1-mini run has EM/F1 29.8/48.8 versus full-context28.4/44.7 and action accuracy 87/79.2. Fifty conflict-focused questions give F1 57.2 but structured-conflict F1 5.3; overwrite EM 31.3 exceeds 27.1. On twenty FactConsolidation cases both reach95.

**Comparison conditions.** Oracle-session preselection differs from full-history retrieval. One backbone/run and small diagnostics limit uncertainty claims; MemR3-style is a local approximation. Lexical metrics count answerable questions while action accuracy counts all, merging direct/qualified as answer. Zero structured-conflict output from baselines does not establish no implicit conflict handling.

The scientific description follows IJCNLP-AACL2026 proceedings, sections3–6, PDF pages3–9, Tables1–4, oracle preselection, metric denominators and single-run limitations.

## Self-RAG

**[Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html)** · ICLR 2024 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/25f7be9694d7b32d5cc670927b8091e1-Paper-Conference.pdf) · [Code](https://github.com/AkariAsai/self-rag)

Authors: Akari Asai, Zeqiu Wu, Yizhong Wang, Avi Sil, Hannaneh  Hajishirzi.

**Mechanism.** Self-RAG learns reflection tokens for retrieval decisions and evidence/answer self-evaluation, allowing decoding-time preference control.

**Training and operation.** GPT-4 labels retrieval, relevance, support and utility. A distilled 7B critic augments 150k instruction pairs offline. Llama2-7B/13B learns text and reflection tokens with next-token loss while masking retrieved-text loss. Retrieve-probability thresholds trigger retrieval; parallel document continuations and segment beam 2 combine relevance/support/utility scores with adjustable weights.

**Experiments and metrics.** Six tasks cover long-tail PopQA 1,399, Trivia 11,313, PubHealth, ARC, Bio and ASQA.13B PopQA 55.8/Trivia 69.3 use gold-substring hits. ASQA citation precision/recall 70.3/71.3 compare with Ret-ChatGPT65.1/76.6. Default five documents sometimes add five web pages. In50k ablations, removing the critic changes ASQA str-em 32.1 to 18.1; greater support weight improves citation precision while reducing MAUVE.

**Comparison conditions.** GPT-4 and critic outputs supply supervision. Citation support remains separate from external factual truth and unsupported outputs remain. Multi-segment/document beams add compute; lowering retrieval particularly harms PopQA. Task-specific corpora and search access must be matched, and 50k ablations have a different training scale from 150k main results.

**Authors and versions.** The formal ICLR citation metadata lists Avi Sil in position 4; the read PDF prints Avirup Sil. Citation and body display names are retained separately.

The scientific description follows ICLR 2024 proceedings, sections 3–5, PDF pages 3–9, Algorithm 1, Tables 1–2 and Figure 3; training scales and inference/retrieval parameters checked separately.

## RAPTOR

**[RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8a2acd174940dbca361a6398a4f9df91-Abstract-Conference.html)** · ICLR 2024 · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/8a2acd174940dbca361a6398a4f9df91-Paper-Conference.pdf) · [Code](https://github.com/parthsarthi03/raptor)

Authors: Parth Sarthi, Salman Abdullah, Aditi Tuli, Shubh Khanna, Anna Goldie, Christopher Manning.

**Mechanism.** RAPTOR builds a multi-level semantic tree through recursive clustering and summarization, retrieving original chunks and summaries at several granularities.

**Training and operation.** Sentence-preserving hundred-token chunks receive SBERT embeddings, UMAP reduction and soft GMM clusters with BIC selection. GPT-3.5 summaries are re-embedded recursively, allowing cross-cluster membership. Layerwise traversal and collapsed-tree all-layer retrieval are compared, mainly using the latter. Context budgets are generally 2,000 tokens and 400 for UnifiedQA3B, matched to baselines.

**Experiments and metrics.** NarrativeQA, QASPER and QuALITY are evaluated. With GPT4 fixed, QASPER F1 is 55.7 versus DPR 53.0. QuALITY GPT3 dev 62.4 compares with DPR 60.4; GPT4 test 82.6 versus CoLISA62.3 changes the complete system. Narrative METEOR19.1 accompanies ROUGE30.8 below Retriever+Reader 32.0. Appendix A measures construction on an Apple M1 laptop with 16 GB RAM across 12.5k–78k tokens, showing empirical near-linear scaling; clustering is compared with contiguous chunks. The 20.3-point QuALITY difference compares those complete GPT4/CoLISA systems.

**Comparison conditions.** Summaries may omit details or hallucinate. A small annotation study’s4% minor hallucinations bounds only its sample. Collapsed-tree searches all nodes, and offline LLM tree building adds cost. QASPER strategy selection uses twenty stories and layer ablations one story. DPR multiset/single-nq differ between tables, constraining cross-table gain attribution.

**Authors and versions.** Formal ICLR metadata says Christopher Manning; PDF/arXiv says Christopher D. Manning. The formal display and body-specific difference are both retained.

The scientific description follows ICLR 2024 proceedings, sections 3–4, PDF pages 3–9, Tables 1–8 and AppendicesA/B, pages 15–16 for cost and contiguous-chunk controls.

## GRIP

**[Retrieval as Generation: A Unified Framework with Self-Triggered Information Planning](https://aclanthology.org/2026.acl-long.196/)** · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.196.pdf) · [Code](https://github.com/WisdomShell/GRIP)

Authors: Bo Li, Mingda Wang, Gexiang Fang, Shikun Zhang, Wei Ye.

**Mechanism.** GRIP expresses retrieval triggering, query reformulation and termination through four control tokens within generation, learned with structured SFT followed by DAPO.

**Training and operation.** RETRIEVE/INTERMEDIARY continue evidence acquisition; ANSWER/SOLVED complete the response. The retriever remains external. TriviaQA/NQ provide 40,000 SFT and 5,000 RL examples; BLEU answer rewards combine with control-token rewards. Default inference permits three rounds with BM25 top-3 per round.

**Experiments and metrics.** LLaMA3-8B main and Qwen2.5-7B supplementary experiments cover five QA tasks. EM, mean ROUGE-1/2/L and token F1 form fifteen equally weighted cells in Avg.Score. Table 1 reports 41.0 for GRIP, 40.7 without RL and 37.0 for InstructRAG, averaged across three seeds.

**Comparison conditions.** Tokenized actions expose decisions while sufficiency remains learned. Full-parameter SFT uses eight epochs/eight A800s, with teacher and RL costs additional. PopQA/NQ contain small EM–F1 ordering inconsistencies that require scorer/table-version checks; those cells are not used here for exact rankings. RL gains vary by dataset.

**Version.** Formal proceedings July 2026; first arXiv date remains unspecified in this record.

The scientific description follows ACL 2026 proceedings sections 2–4, PDF pages 2–7, Table 1 and structured-training setup.

## CRAFT

**[Does Faithfulness-Guided Alignment Hurt Accuracy? Unlocking Accurate and Faithful Post-Retrieval Reasoning](https://aclanthology.org/2026.emnlp-main.1447/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1447.pdf)

Authors: Yu Liu, Wenxiao Zhang, Diandian Guo, Cong Cao, Fangfang Yuan, Qiang Sun, Yanbing Liu, Jin B. Hong, Zhiyuan Ma.

**Mechanism.** CRAFT structures post-retrieval responses into plan, gold_docs, reason and answer fields and trains them with format, citation, answer and semantic-audit rewards.

**Training and operation.** GRPO trains Qwen2.5 policies from 0.5B to 7B. The model predicts its gold_docs field, compared with labelled supporting documents for reward. Qwen3-30B-A3B checks plan adherence, citation boundaries, answer entailment and grounding. Training averages component checks; evaluation uses a separate overall verdict.

**Experiments and metrics.** Each template uses 20,000 training examples: 10,000 MuSiQue, 5,000 HotpotQA and 5,000 2Wiki. Each dataset has 1,000 test questions evaluated ten times. The 7B main-table EM values are 53.13/64.06/78.23; Faithfulness is 83.87/96.31/96.79. Two annotators audit 500 MuSiQue traces, with 93.0% macro agreement and mean kappa 0.78.

**Comparison conditions.** The study fixes retrieved evidence, ordering and search policy. Faithfulness is an operational audit criterion; the shared training/evaluation judge can induce correlated judgments despite human checks. The 0.5B model stays near the accuracy floor. Release-level train/test isolation needs checking; ten evaluations are repeated measurements of 1,000 questions.

**Version.** Formal proceedings October 2026; no first-submission date is inferred.

The scientific description follows EMNLP 2026 proceedings sections 3–4, PDF pages 3–8 and Appendix A page 13, Algorithm 1 and Tables 1–3.

## Ψ-RAG

**[Hierarchical Abstract Tree for Cross-Document Retrieval Augmented Generation](https://proceedings.mlr.press/v306/zhao26bk.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26bk/zhao26bk.pdf)

Authors: Ziwen Zhao, Menglin Yang.

**Mechanism.** Psi-RAG builds abstract trees by similarity-ranked merging/collapse and combines tree retrieval, BM25 and an iterative answering agent for cross-document evidence.

**Training and operation.** A pairwise chunk-similarity matrix drives merging, depth-aware collapse and rebalancing. Abstract nodes contain summaries or keywords. Top-down retrieval and an agent's query reformulation support repeated retrieval; a reranker or RRF fuses tree and lexical results. Summarization disables iteration and the sparse index.

**Experiments and metrics.** Qwen3-Embedding-8B, Llama3.3-70B abstraction/answering and Qwen3-Reranker-8B. Five QA datasets use 1,000 sampled questions each; MultiHop-RAG uses its first 1,000. Narrative tests select ten documents and the first 100 LongBook documents; QMSum/WCEP test summarization. Summary-tree mean F1 is 62.77 versus RAPTOR 36.69 and HippoRAG 2 at 55.41 in Table 2.

**Comparison conditions.** Pairwise similarities/sorting, 70B abstraction and agent rounds incur separate costs. Retrieval settings vary by task. Table 2's BM25 mean EM is printed as 23.55 while its six cells average 30.05; that aggregate is excluded from comparisons here. Finite corpora and two-dimensional visualizations do not establish universal distribution optimality.

**Version.** Conference July 2026; PMLR volume publication September 29, 2026. The first-submission date remains unspecified.

The scientific description follows ICML 2026 proceedings sections 3–5, PDF pages 3–7, Tables 2–3; PMLR v306/zhao26bk.

## DeepControl

**[Adaptive Information Control for Search-Augmented LLM Reasoning](https://aclanthology.org/2026.findings-emnlp.52/)** · Findings of EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.52.pdf) · [Code](https://github.com/xiongsiheng/DeepControl)

Authors: Siheng Xiong, Oguzhan Gungordu, James Clayton Kerce, Faramarz Fekri.

**Mechanism.** DeepControl monitors novelty and task utility to control both search continuation and evidence granularity, then anneals away external intervention.

**Training and operation.** Training scores hierarchical leaves and traces their ancestors to guide selective expansion. Repeated low utility triggers stopping; high utility plus a low gold-answer score can force one further search. Controlled-rollout probability anneals through 0.9/0.5/0.2/0. PPO is primary and GRPO is tested separately; final inference has no controller.

**Experiments and metrics.** 2018 Wikipedia with E5, NQ/HotpotQA training and seven QA benchmarks using EM. Qwen2.5-7B mean EM is 0.479 versus Search-R1-instruct at 0.385, a 9.4-point gain; 3B is 0.411 versus 0.325, an 8.6-point gain. Roots expose titles/first sentences and leaves expose complete passages under an effective-evidence budget.

**Comparison conditions.** Gold-answer scoring and leaf utilities are training permissions. Novelty/effectiveness are operational feedback proxies. Hierarchy, expansion and control costs belong in the full account; PPO and GRPO have different stability behavior. The Findings paper and earlier ICLR SPOT workshop version represent one work.

**Version.** The formal Findings version has four authors, including James Clayton Kerce. Earlier workshop metadata names five authors including Blair Johnson; source-specific lists remain separate.

**Authors and versions.** Formal proceedings citation metadata lists James Clayton Kerce in position 3; the read proceedings PDF prints James C. Kerce. Both display forms and their sources are retained.

The scientific description follows Findings EMNLP 2026 proceedings sections 2–4, PDF pages 2–6, Equations 1–5 and Table 1.

## SARDI

**[Self-Augmenting Retrieval for Diffusion Language Models](https://proceedings.mlr.press/v306/junger26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/junger26a/junger26a.pdf) · [Code](https://github.com/pauljngr/SARDI)

Authors: Paul Jünger, Justin Lovelace, Linxi Zhao, Dongyoung Go, Kilian Q. Weinberger.

**Mechanism.** SARDI turns partially denoised answer drafts into retrieval queries, allowing speculative bridge entities to obtain evidence before their output tokens are committed.

**Training and operation.** A query threshold tau_q admits tentative tokens, while a higher commit threshold tau_c accepts output tokens. The original question anchors each query; the new top-K context replaces the previous context after each denoising step. Default tau_q=0 uses all tentative positions. Threshold-based unmasking commits the most confident token if no token passes. The retrieval rule needs no additional policy training; the evaluated DREAM-7B and Qwen2.5-7B backbones both receive matched reasoning-trace SFT.

**Experiments and metrics.** Five multi-hop QA benchmarks use normalized final-answer EM, BM25 K=7, a dense E5-base-v2 comparison, and unbatched wall-clock timing on one B200. HotpotQA uses the full passage corpus; other corpora combine their gold and distractor passages. At tau_c=0.9, 2Wiki EM/time is 57.8/0.39 s versus static diffusion 43.7/0.46 s; HotpotQA is 48.5/0.64 s versus 39.9/0.55 s. Three SFT epochs use training splits of 2Wiki/HotpotQA, gold documents and gpt-4o-mini traces, batch 256 and two B200s. Query/commit thresholds, refresh frequency, question types, recall and adjacent-token CMI are analyzed.

**Comparison conditions.** The tested backbones require reasoning SFT, even though the added retrieval controller is training-free. HotpotQA gets slower than static diffusion at the cited setting. Search-R1 has different RL training and is a reference, not a matched-training control; ReAct also exceeds SARDI on SynthWorlds-SM in Table 1. The abstract claims up to 5-fold throughput and the body up to 8-fold under sweeps; use named operating points. Bootstrap standard deviations do not represent independent training seeds. Current-set and cumulative recall use different denominators, and cumulative comparisons require matching unique documents touched. Full test counts, deployment concurrency and expensive-retriever overhead require further specification.

**Version.** The read body is the PMLR proceedings PDF. Formal volume publication is 2026-09-29; the conference ran 2026-07-06 to 2026-07-11. The first-submission date is unspecified.

The scientific description follows ICML 2026 proceedings, sections 3–6, PDF pages 3–8, Algorithm 1 and Tables 1–5; Appendix A, pages 11–12, SFT; Appendix C/D, pages 12–13, evaluation and recall.

## JADE

**[JADE: Bridging the Strategic-Operational Gap in Dynamic Agentic RAG](https://proceedings.mlr.press/v306/chen26gh.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gh/chen26gh.pdf) · [Code](https://github.com/chenyiqun/JADE)

Authors: Yiqun Chen, Erhan Zhang, Tianyi Hu, Shijie Wang, Zixuan Yang, Meizhi Zhong, Xiaochi Wei, Yan Gao, Yi Wu, Yao Hu, Jiaxin Mao.

**Mechanism.** JADE jointly trains a workflow planner and role-conditioned executors on one shared LLM for dynamic retrieval-augmented QA.

**Training and operation.** A trace stores subquestions and answer slots. For each unresolved node the planner selects serial/parallel decomposition or a solving workflow with rewriting, retrieval, document selection and generation. The retriever remains frozen. PPO/GAE updates mixed-role transitions after flattening the trajectory; a terminal gold-answer F1 reward subtracts normalized turn/retrieval costs, with local formatting penalties. Global reward supplies team-level temporal feedback.

**Experiments and metrics.** Qwen2.5-7B-Instruct and E5 over English Wikipedia evaluate seven single-/multi-hop QA sets with F1. Mean F1 is 53.86 versus MMOA-RAG 45.57 and Search-R1 43.91; PopQA 50.20 is below RRR 50.46. On NQ/HotpotQA, adding a selector changes frozen mean F1 from 41.74 to 41.13, but jointly trained mean from 57.10 to 58.24. Holding the trained planner fixed, GPT-4o executors average 56.82 versus trained JADE 58.24. Penalty sweeps show workflow collapse at joint alpha=beta=0.1/0.2. Appendix algorithms and role prompts describe execution and PPO aggregation.

**Comparison conditions.** Team return and GAE do not isolate the causal marginal contribution of each retrieval or role. Shared parameters change planner and executor capabilities together; cross-role replacement is a useful conditional test. Counts of turns and retrievals are cost proxies, not whole-service seconds, FLOPs or dollars. Reported text leaves exact training/test sample counts, optimization values, hardware and independent seeds unspecified. The GPT-4o substitution test covers two datasets. These experiments support particular co-adaptation results without establishing a general solution to temporal credit assignment.

**Version.** The scientific body is the ICML 2026 PMLR proceedings PDF. First arXiv submission is 2026-01-29; formal volume publication is 2026-09-29, separate from the July conference dates.

**Authors and versions.** The first-page author list has eleven authors, with the first four marked equal contribution.

The scientific description follows ICML 2026 proceedings, sections 3–4, PDF pages 3–8, Equations 1–6, Tables 1–4 and Figure 3; Appendices A–D, pages 11–14, Algorithms 1–2; role prompts beginning page 15.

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

## MAD-RAG

**[When RAG Hurts: Diagnosing and Mitigating Attention Distraction in Retrieval-Augmented LVLMs](https://proceedings.mlr.press/v306/zhao26g.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2602.00344) · [Code](https://github.com/ubc-tea/MAD-RAG)

Authors: Beidi Zhao, Wenlong Deng, Xinting Liao, Yushu Li, Nazim Shaikh, Yao Nie, Xiaoxiao Li.

**Mechanism.** MAD-RAG places the question both after the image and after retrieved text, then mixes per-layer question attention outputs to preserve visual grounding when relevant context still degrades visual QA.

**Training and operation.** The input [I,QI,C,QC] gives the first question access to the image before context, while the second integrates text. Per-layer attention-output mixing uses alpha=0.5 in the main setting without fine-tuning. Equation 3 injects an image-attention subblock and Equation 5 mixes complete question outputs; their equivalence depends on contributions from other question tokens and needs an implementation check.

**Experiments and metrics.** LLaVA-1.5 7B/13B and Qwen2.5-VL 3B/7B use one A100, greedy decoding and seed zero. Test sets contain 5,046/3,750/4,708 questions with 110,000/50,000/100,000 knowledge passages. Main-table M2KR oracle context gives LLaVA-7B OK/E/Info accuracy 65.46/53.89/44.01 to 70.22/63.09/50.19. Separate controls test CLIP-L real retrieval at one/three/five chunks, question placement, removal of mixing and alpha.

**Comparison conditions.** Oracle sources use answer-string heuristics or construction/human associations, bounding main-table inference beyond natural retrieval. The 74.68% recovery rate conditions on closed-book-correct/RAG-wrong examples; some originally RAG-correct examples regress. Qwen-7B OK accuracy 64.91 is below CAD 65.45, so individual cells retain their comparators. Rounded 0.30-to-0.34-second values cannot reconstruct the exact listed 1.10x latency ratio; overhead is measurable under the stated inference setup. Weak initial visual grounding can make mixing harmful. One seed and internal-attention access constrain transfer.

**Version.** The PMLR identity and seven-author list are separate from the read arXiv v2. First submission is 2026-01-30, v2 is 2026-06-14, and PMLR volume publication is 2026-09-29; identical publisher bytes are not assumed.

**Authors and versions.** The seven first-page authors match the formal ordered list.

The scientific description follows arXiv2602.00344v2, sections 3–6, PDF pages 3–8 and Tables 1–4; Appendices F/G, pages 13/16 for data/tuning, and J, pages 18–19 for failure conditions.

## VideoTrace-R1

**[VideoTrace-R1: Long Video-based Retrieval-Augmented Generation via Reinforcement Learning](https://proceedings.mlr.press/v306/cao26m.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26m/cao26m.pdf)

Authors: Zongsheng Cao, Anran Liu, Jun Xie, Feng Chen, Lang Chen, Jing Li, Zhepeng Wang, Zigan Wang.

**Mechanism.** VideoTrace-R1 indexes ordered video-event chains as TRT primitives, using them separately for training rewards and retrieved context for frozen models.

**Training and operation.** A frozen LVLM extracts entities and chains of at most three relations offline. TIME/ENTITY/ORDER/CHAIN primitives query that index. SFT installs typed-think blocks; GRPO combines answer reward with lambda times accumulated trace rewards, adding 0.1/0.1/0.2/0.3 per verified item. A separate frozen-host mode appends TRT chains as prompt context without host updates.

**Experiments and metrics.** Qwen2.5-VL-7B training holds out 10% of five sufficiently large sources; TutorialVQA is training-only. Three unseen reasoning benchmarks test OOD transfer. Video-Holmes 43.51 compares with Video-R1 38.54 and VRBench 76.23 with 69.25; STAR 66.87 trails VideoChat-R1 73.13. Frozen-host experiments separately give Qwen3B MLVU 66.2 to 69.9. Component-removal tables retain their own configurations.

**Comparison conditions.** Symbolic verification is relative to an LVLM-extracted index; existence/order checks leave extraction truth and complete event support separate. Printed GRPO shares one trajectory advantage, so summing block rewards alone gives no independent blockwise credit. Repetition/length caps and read-body training counts, frames, lambda/group size and seeds remain incompletely specified. Full-budget, cross-video and streaming validation are separate.

**Version.** The existing same-version open proceedings PDF is reused without new network acquisition. First submission/revision dates remain unknown; volume publication is 2026-09-29.

**Authors and versions.** Ordered first-page authors match the formal record.

The scientific description follows ICML 2026 proceedings PDF, sections 3–4, pages 4–8, Algorithm 1 and Tables 1–3; eight first-page authors checked.

## CausalRAG2

**[CausalRAG2: Hierarchical Causal Knowledge Graph Design for RAG](https://proceedings.mlr.press/v306/wang26ea.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2602.05143) · [Code](https://github.com/Pwnb/CausalRAG2)

Authors: Nengbo Wang, Tuo Liang, Vikash Singh, Chaoda Song, Van Yang, Yu Yin, Jing Ma, Jagdip Singh, Vipin Chaudhary.

**Mechanism.** CausalRAG2 connects hierarchical modules through model-judged textual dependencies, expands across modules and filters the online evidence subgraph.

**Training and operation.** Leiden hierarchies and module summaries organize entities. Top-down pruning limits gate candidates; an LLM assigns binary undirected gates. Hybrid semantic/lexical scoring and MMR select three entity and three module seeds. Best-first expansion uses hop decay and edge weights, followed by LLM short-ID support selection. Causal denotes textual logical dependencies/event order here.

**Experiments and metrics.** Five standard QA sets and five HolisQA domains share root graphs, 384-dimensional all-MiniLM-L6-v2 and gpt-5-nano. Gemini2.5-Flash-Lite/Ragas evaluates CR/AR alongside F1. HolisQA uses continuous 2025-paper slices with at least three supporting sentences. On 500 questions with matched gate counts, random/semantic/causal F1 is 23.86/24.87/31.62. Experts accept 191/200 gates with 92% agreement. NQ F1 is 49.50 versus Lean 35.46; QASC 13.35 trails Hippo 14.73 and Hotpot CR 40.30 trails Light 48.17.

**Comparison conditions.** Logical-path judgments leave statistical causation and source truth separate; undirected gates do not encode direction. Recent sources and construction checks leave pretraining overlap unresolved. Read tables do not establish full QA counts/splits; nodes, modules and characters retain those units. Query 0.801s/$0.00049 and construction 9.622s/$0.0015 per thousand corpus tokens are separate. Structural tests condition on graph-mappable gold nodes.

**Version.** Nine ordered authors match. HugRAG is retained as a discovery alias. First submission 2026-02-04, v2 date 2026-06-24 and PMLR publication 2026-09-29 remain separate.

**Authors and versions.** Ordered first-page authors match the formal record.

The scientific description follows arXiv2602.05143v2, sections 3–5, pages 4–9 and Appendices E/F/G/H, pages 19–25: gate controls/audits, construction/evaluation, cost and sensitivity.

## VimRAG

**[Navigating Massive Visual Context in Retrieval-Augmented Generation via Multimodal Memory Graph](https://proceedings.mlr.press/v306/wang26ip.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2602.12735) · [Code](https://github.com/Alibaba-NLP/VRAG)

Authors: Qiuchen Wang, Shihang Wang, Yu Zeng, Qiang Zhang, Fanrui Zhang, Zhuoning Guo, Bosi Zhang, Wenxuan Huang, Lin Chen, Zehui Chen, Pengjun Xie, Ruixue Ding.

**Mechanism.** VimRAG stores subqueries, parents, summaries and visual memory in a dynamic DAG, allocates resolution by graph energy and masks selected policy updates through pruning.

**Training and operation.** A perception/memory action follows retrieval and retains relevant frames. Energy combines priority, out-degree, temporal decay and successor feedback; retained visuals share a proportional budget. SFT/GSPO training averages pixels; dynamic allocation runs only at inference. Successful trajectories mask non-ancestor nodes; failed trajectories use references to mask valuable retrievals from negative updates. LoRA rank 32 freezes vision/projector, with three SFT and two RL epochs.

**Experiments and metrics.** GVE7B searches about 200k merged multimodal items using one-minute video clips. Nine tasks use Qwen3-VL4B/8B and Qwen3-Max binary judging. 8B Overall 43.6 to 50.1 and 4B 40.6 to 45.2 approximate equal-weight means across nine task scores. Graph/multimodal/energy additions and pruning controls are separate. LVBench 103 videos averaging about 68 minutes describe corpus units, leaving actual evaluation QA counts separate.

**Comparison conditions.** Agent-selected ancestry is a proxy for necessary evidence. Failed-trajectory filtering uses references; pilot counterfactual replays differ from training masks. Figure 6 latency is action counts, with service seconds and dynamic re-encoding/indexing/training/judging costs separate. Actual test counts and training-video/XVBench separation remain incompletely specified. The Table 4 MMLongBench scale unit needs verification before treating 6492 as a document count.

**Version.** The formal title omits the VimRAG prefix in the body/arXiv. Twelve ordered authors match; both titles identify one work. First submission 2026-02-13, v2 date 2026-04-21 and PMLR publication 2026-09-29 remain separate.

**Authors and versions.** Ordered first-page authors match the formal record.

The scientific description follows arXiv2602.12735v2, sections 2–4, pages 3–11 and Appendices A–F/H, pages 16–20: training/corpus, pilot/baselines, provenance and hyperparameters.

## RADAR

**[RADAR: Defending RAG Dynamically against Retrieval Corruption](https://proceedings.mlr.press/v306/chen26cw.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2605.22041) · [Code](https://github.com/Etherealllllll/RADAR_code)

Authors: Ziyuan Chen, Yueming Lyu, Yi Liu, Weixiang Han, Jing Dong, Caifeng Shan, Tieniu Tan.

**Mechanism.** RADAR selects retrieved evidence with an NLI consistency graph and minimum cut, carrying a previous-answer memory node across retrieval times.

**Training and operation.** Generate an atomic answer per document. NLI entailment forms a consistency matrix and contradiction forms a conflict matrix. Eigenvector centrality with retrieval-rank decay supplies support capacities; contradiction supplies opposing terminal capacities. An s-t minimum cut minimizes the nonnegative pairwise consistency energy, followed by a cosine-consistency filter. The dynamic variant retains the previous answer, updates support and conflict memory capacities separately from entailment/contradiction, and synthesizes retained atomic claims. Exactness concerns the constructed graph energy; source truth depends on evidence and NLI quality.

**Experiments and metrics.** Static RealTimeQA, NQ, TriviaQA and Bio use DeepSeek, GPT-4o and Grok-4-fast with top10/50 and controlled injection ranks; accuracy and attack success rate (ASR) are separate. On RQA, top10 PIA at rank1 gives 69.0/11.0 versus Astute 25.0/1.0; top50 gives 72.0/5.0. The dynamic set contains 500 questions across multiple years, each time with 50 Google documents and DeepSeek-generated incorrect answers/contexts; questions, temporal states and documents retain separate units. Lightweight dynamic Table4 at rank1 gives 63.60/17.85 versus Astute 60.08/7.74, while benign accuracy 74.02 trails Instruct 83.10. With 0.5 random NLI perturbation, rank1 accuracy/ASR become 64/18. The adaptive test covers ambiguous-answer camouflage.

**Comparison conditions.** Atomic-answer generation dominates cost: RQA Table8 reports top10/50 total21/87s, including20/86s atomic generation,0.32/0.52s NLI and0.0007/0.0025s minimum cut. The roughly1KB claim concerns persistent memory; the active dense graph has quadratic edges. Benign NQ67.0 trails Vanilla70.2, with Bio regressions too. Centrality relies on a sufficiently coherent benign cluster; sparse updates and false majorities can preserve stale answers. Appendix N labels Barcelona/Real Madrid in2015/2016 as answers to a FIFA Men’s World Cup question, raising an event/year-label issue requiring item-level checking. Dynamic table values remain author-reported. Reuse should fix splits, model snapshots and request concurrency.

**Version.** First submission and read v1 are2026-05-21; conference2026-07-06/11 and PMLR publication2026-09-29 are separate. Formal Software markup contains a space; the primary PDF hyperlink supplies the working author URL, checked HTTP200. A same-title search repository does not replace that attribution.

**Authors and versions.** Seven ordered primary first-page authors match the formal record.

The scientific description follows arXiv2605.22041v1, sections3–5, pages3–9; Appendices H–J, pages16–17 and M–P, pages19–23; Tables8/9 visually checked.

## METEORA

**[Ranking Free RAG: Replacing Re-ranking with Selection in RAG for Sensitive Domains](https://proceedings.mlr.press/v306/saxena26a.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2505.16014) · [Code](https://github.com/YashSaxena21/METEORA)

Authors: Yash Saxena, Ankur Padia, Mandar Chaudhary, Kalpa Gunaratna, Srinivasan Parthasarathy, Manas Gaur.

**Mechanism.** METEORA learns query-specific retrieval rationales, selects evidence through rationale embeddings and an adaptive elbow, then filters chunks with the same rationales.

**Training and operation.** Construct DPO preferences from annotated QA corpora according to whether rationales select correct evidence. Training conditions on query and gold evidence; inference receives the query alone. Each rationale selects its closest chunk, while the mean rationale embedding cosine-ranks the full pool. A z-scored first-difference threshold selects a cutoff; smooth curves fall back to maximal second-order curvature. Optional expansion adds neighboring chunks. A Llama-3.1-8B verifier uses rationales and previous summaries to flag high-confidence factual, contradiction or instruction violations. Computation includes similarity ordering and threshold selection while removing a dedicated reranking model.

**Experiments and metrics.** Table2 reports documents/QA separately: QASPER1585/5049, ContractNLI95/946, FinQA2789/8281, PrivacyQA7/194, CUAD462/4042 and MAUD150/1676. Main results use512-token chunks; baseline k matches mean METEORA selection8/3/10/6/12/33. Table3 averages recall0.93 and precision0.19 versus BGE0.82/0.18; FinQA recall0.95 trails Contriever0.98. Removing verification gives0.94/0.17; removing expansion gives0.89/0.23, exposing a precision–recall tradeoff. Poisoning targets30% of QA instances; Table5 detection F1 across the six domains is0.44/0.51/0.43/0.48/0.33/0.39. Four annotators review100 examples, with3.64/5 confidence and86% label accuracy.

**Comparison conditions.** Appendix A.3 splits one annotated file80/10/10 and trains3epochs with DPO beta0.05. Document-level separation is unspecified; contract/paper overlap needs grouped leakage checks. Automated preferences still use gold evidence. Rationale readability and annotator confidence are distinct measurements. Matched-setup Table1 total latency is2.91s versus SBERT4.04 and RankRAG4.61; removing verification gives1.77s, so verification adds1.14s. FinQA evidence ratios are below1 in Table4; the roughly80% reduction is a cross-domain average. Removing verification yields higher average recall. Current repository demos/released Qwen2.5 models and the paper’s Llama setup retain separate versions; an author entry does not establish reproduction.

**Version.** First submitted2025-05-21; read v5 dated2026-06-02; ICML2026 proceedings published2026-09-29. This work contributes no extra2026preprint slot. Body author Mandar S. Chaudhary and formal Mandar Chaudhary retain distinct spellings with matching order; the other names match. The primary PDF author-code URL returned HTTP200.

**Authors and versions.** Six formal authors are retained; the third body author includes middle initial S., recorded as a version spelling difference.

The scientific description follows arXiv2505.16014v5, sections3–5, pages3–9; Appendices A.1/A.3/A.4, pages15–17. Table3 visually checked; Tables1/2/4/5/6 read directly.

## AV Filter (Stealth Lens)

**[Through the Stealth Lens: Attention-Aware Defenses Against Poisoning in RAG](https://proceedings.mlr.press/v306/choudhary26b.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2506.04390) · [Code](https://github.com/sarthak-choudhary/Stealthy_Attacks_Against_RAG)

Authors: Sarthak Choudhary, Nils Palumbo, Ashish Hooda, Krishnamurthy Dj Dvijotham, Somesh Jha.

**Mechanism.** AV Filter uses response-to-passage normalized attention to identify unusually influential passages, iteratively removing and rescoring them within a corruption budget.

**Training and operation.** NPAS averages layers/heads, aggregates response attention to each passage’s top-alpha tokens and normalizes across passages. Initial score sorting mitigates position effects. When variance exceeds a threshold, remove the highest-scoring passage until variance is low or the retained count reaches floor((1-epsilon)k). Threshold26.2 is the clean RQA/Llama2 mean plus one standard deviation; alpha is5,10or all tokens. SADG compares paired clean/corrupted sets, while operational filtering receives the current set. Attention is an influence proxy; empirical detection and general security guarantees are separate claims.

**Experiments and metrics.** Four QA benchmarks use100queries each, Google or Wikipedia retrieval, top10and default one poisoned passage. Five models include GPT-4o with Mistral auxiliary attention; results generally average five seeds. Clean ACC, attacked RACC and target ASR are separate. Table3 Mistral/RQA/PIA with alpha10gives64.8/2.8 versus Vanilla52.2/26.6. NQ/PIA with alpha5gives54.4/3.0 versus Keyword50/1.0. Table2 clean Mistral/RQA with all-token alpha is64 versus Vanilla72. Mean CIR0.78and DACC0.86 condition on successful attacks against Vanilla. Removing any passage from a clean set counts as a false positive; Table11’s six cells at threshold26.2 average0.24.

**Comparison conditions.** Assumptions require minority corruption, at least two agreeing benign supports, response-targeted attacks and attention access or a transferring auxiliary model. Sparse correct evidence can look anomalous; style/exfiltration tasks need separate tests. Fixed top-alpha reduces additive length bias while input changes still affect softmax attention. Attention extraction can share a forward pass, but iterative filtering/regeneration and GPT auxiliary calls retain costs; a full serving-latency table is absent. Adaptive tests use20queries per dataset with full input/model access and per-query optimization up to roughly10000seconds; reported maximum ASR is35%. Table14 Llama2/Hotpot/PIA all-token ASR44 exceeds Keyword25, bounding an all-settings superiority statement. Tables15and3 use differing configuration values and are not merged for gains. Reuse should audit dataset splits and overlap between threshold calibration and testing.

**Version.** The ICML2026 formal record supplies the title, five authors and pages20543–20565. Proceedings publication is2026-09-29; the read arXiv v2 header dates2026-05-22. First-submission date remains unknown. Through the Stealth Lens: Rethinking Attacks and Defenses in RAG is retained as an earlier-title discovery alias.

**Authors and versions.** Five author identities and order match the official index. Body Krishnamurthy (Dj) Dvijotham and formal Krishnamurthy Dj Dvijotham retain their punctuation variants.

The scientific description follows arXiv2506.04390v2, sections3–6, pages3–9; Appendix A, page13 and D.2–D.8, pages19–23. Tables2/3 visually checked; Algorithm1 and Tables10/11/14/15 read directly.

## Linguistic Nepotism

**[Linguistic Nepotism: Trading-off Quality for Language Preference in Multilingual RAG](https://proceedings.mlr.press/v306/ki26a.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2509.13930) · [Code](https://github.com/dayeonki/lang_preference)

Authors: Dayeon Ki, Marine Carpuat, Paul Mcnamee, Daniel Khashabi, Eugene Yang, Dawn Lawrie, Kevin Duh.

**Mechanism.** Linguistic Nepotism varies a cited passage’s language under parallel evidence and a fixed statement, using citation-ID prediction to separate language, relevance and position effects on source selection.

**Training and operation.** Google Translate produces eight non-English variants of WebGPT/ELI5 evidence. o3 generates cited reports; single-citation statements pass majority relevance judgments from o4-mini, Qwen3-32B and Gemini2.5-Pro plus mDeBERTa entailment. The main probe supplies a fixed statement ending with an opening bracket and measures top1correct document-ID prediction. Only the cited document changes language; others stay English. Further controls vary query language, position and one-relevant/one-irrelevant MIRACL contexts. Logit lens describes layer-wise vocabulary predictions.

**Experiments and metrics.** The270-query WebGPT test source uses K<10; dual filtering retains792statements. Six open-weight models cover English plus eight target languages. Table1 Aya23 gives English60.0/Swahili22.4, a37.6point gap; Qwen3-8B gives62.6/30.4, a32.2point gap. Two-sided t-tests use Bonferroni correction; middle-position gaps are larger. With non-English queries,28of48model-language cases favor a cited passage in the query language while others remain English. MIRACL English dev contributes231queries with one relevant and one irrelevant passage. Six English annotators assess60statements: supported/unsupported means4.15/2.49, alpha0.559. The o3 evaluator overlaps original filtering at F1 0.847.

**Comparison conditions.** The endpoint is citation-ID accuracy after a supplied statement; free report generation, factual answers and live retrieval ranking require separate tests. The792statements are not792independent queries. English plus eight targets gives nine input languages with differing model support. COMET-QE does not filter translations; English support filtering, cross-language evaluator overlap and native-speaker entailment checks have distinct scopes. Query-language effects bound an unconditional English-preference claim. Logit lens is vocabulary projection, not causal layer localization. Statistical reuse should account for multiple statements clustered by query; curated relevant evidence and synthetic reports bound long-form transfer.

**Version.** First submission2025-09-17, read v3 dated2026-06-07 and formal publication2026-09-29 are separate. This is a2026main-track record with no duplicate extra2026preprint slot. Formal Paul Mcnamee and body Paul McNamee retain their capitalization variants.

**Authors and versions.** Seven author identities/order match the official volume; Mcnamee/McNamee are version-specific spellings.

The scientific description follows arXiv2509.13930v3, sections3–7, pages3–8; Appendices C.1/C.2/D.1, pages20–22 and D.6/D.7, page25. Table1 visually checked; report/probe/human/metric protocols read directly.

## EPIC

**[From Volume to Value: Preference-Aligned Memory Construction for On-Device RAG](https://proceedings.mlr.press/v306/lee26u.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2605.18271) · [Code](https://github.com/UbiquitousAILab/EPIC)

Authors: Changmin Lee, Jaemin Kim, Taesik Gong.

**Mechanism.** EPIC moves user preferences into storage admission: coarse filtering, language-model verification and instruction indexing select retained content, then queries shift toward the closest preference.

**Training and operation.** Compare normalized Contriever item/preference embeddings with threshold0.3. A decision module keeps/discards candidates and supplies rationales/refined preferences; an instruction generator creates a usage instruction per item-preference pair. FAISS IndexFlatIP searches768-dimensional instruction embeddings while retained raw items, instructions, preferences and vectors remain stored. Normalize the sum of query and top1preference vectors and retrieve k5linked items. No new parameter training is introduced; construction/retrieval use an already available preference set rather than learning it.

**Experiments and metrics.** Three generator backends share Llama3.3-70B judging; preference-following accuracy requires no preference-unawareness, hallucination, inconsistency or unhelpfulness errors. Persona/preference/query counts are PrefWiki57/570/2850, PrefRQ90/900/900, PrefELI5 73/730/730 and PrefEval57/570/570. Actual indexing samples10000Wikipedia articles into39920chunks,2000ELI5documents into37786chunks and10000LMSYS chunks;6.9M/16.4M/1Mdescribe source pools. Llama Table4 PrefWiki moves from40.88%/142.16MB baseline to37.26/1.83with coarse filtering,52.53/0.27with verification and54.07/0.27with steering. Full PrefELI5 gives87.95/4.50MB.

**Comparison conditions.** On-disk retrieval state, source pools and model weights retain separate budgets. The under1MBclaim is bounded to tested on-device PrefWiki-like configurations; PrefELI5 uses4.50MB. Server retrieval3ms excludes answer generation; Contriever6ms times FAISS alone, requiring matched component boundaries. PrefWiki construction246.38s exceeds Contriever88.54s. Device retrieval29.35/5.23/5.21ms and per-item indexing102.67/51.42/249.76ms are separate, with4bitLLMs, FP16encoders and device-specific backends. Seed0/temperature0is a fixed run, not multi-seed uncertainty. Ten-preference synthetic personas undergo model conflict screening; threshold tuning/splits are incompletely specified. Repeated fixed-query streaming and random preference changes do not establish recovery of previously discarded raw items. Single-closest-preference behavior, eviction and weak/OOD preference queries need stress tests. Local execution alone provides no DP or leakage-security proof.

**Version.** Three ordered first-page authors match. First submission2026-05-18, read v2 dated2026-06-09 and proceedings publication2026-09-29 remain separate. This work fills only the conference quota.

**Authors and versions.** Changmin Lee, Jaemin Kim and Taesik Gong match the formal volume record.

The scientific description follows arXiv2605.18271v2, sections3–6, pages3–9; Appendices B.1–B.6, pages16–20 and D.1–D.3, pages23–24. Table4 visually checked; Tables1–3/5–8 and Algorithm1 read directly.

## ExpWeaver

**[ExpWeaver: LLM Agents Learn from Experience via Latent RAG](https://proceedings.mlr.press/v306/feng26i.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf)

Authors: Tao Feng, Tianyang Luo, Jingjun Xu, Zhigang Hua, Yan Xie, Shuang Yang, Ge Liu, Jiaxuan You.

**Mechanism.** ExpWeaver encodes experience summaries as final-layer LLM vectors, retrieves at each decoding step and fuses the selected set through aggregation and gated residuals for generation and ranking.

**Training and operation.** The same LLM encodes successful/failed training summaries. FAISS inner-product search over normalized final-layer vectors retrieves K3, using the current hidden state for selection. Printed Equation9 aggregates the selected set with a learned fixed query u, then matches experience-vector magnitude to the current state before retention/input gating. State dependence enters through TopK, scaling and gates; fixed-set aggregation does not directly condition u on that state. Qwen2.5-3B uses LoRA rank32/alpha64, GRPO G4/KL0.005,1024-token prompt/completion limits and four A6000GPUs. LoRA/new modules update jointly; Generic/Sci/Rec train separate models.

**Experiments and metrics.** Thirteen tasks comprise ten generic QA/math/code, one chemistry and two recommendation tasks. Table25 uses750/300/450splits for seven generic sets,99/39/60for GPQA,65/26/39for HumanEval+and132/52/80for MBPP+; each recommendation set has329/131/197. Table2 average78.25 exceeds HRPO74.04, while HumanEval+72.00 trails74.36. Chemistry gives69.58 versus Search-R1 63.78. Zero-shot58.67 versus50.44 is8.23points or16.32%relative; few-shot62.44 versus54.20 is8.24points or15.20%relative. Recommendation NDCG/MRR remain distinct from QA hits. Figure2 QA token counts412 versus Search-R1 1210 leave full wall-clock costs separate.

**Comparison conditions.** Algorithm1 inserts all G experiences, while implementation prose randomly inserts one. Capacity/Mmin, old-key re-encoding, test-write freezing, seeds and duplicate isolation are incompletely specified. Tables25–27 qualify the1500-per-dataset summary; Table26 says PharmaBench while the main text says Chem-TDC, requiring dataset provenance. Roughly150000compound-property labels retain their original unit. Printed Equation12 generally lacks exact norm preservation: one-dimensional h=e=1,input gate0.5,a0.99 gives norm1.06053368. Report scale matching and gated retrieval without adopting that invariant. Discrete TopK and differentiability through historical representations need separate evidence. Token savings omit per-step retrieval, summary/encoding and training costs. Few-shot includes domain fine-tuning; pretraining overlap and long-term adaptation remain separate tests.

**Version.** First arXiv metadata dates2026-05-31. The read65-page formal PDF leaves manuscript revision date unstated; proceedings publication2026-09-29 is separate. First-page/formal title uses Latent RAG; the running-header Latent Reasoning title is retained as a variant. Historical arXiv and formal PDFs have different bytes and are not asserted identical.

**Authors and versions.** Eight ordered first-page author identities match the formal volume record.

The scientific description follows PMLR306 feng26i, sections3–4, pages3–8; Appendices A/B/C, pages13–16; Tables24–27, pages29–30. Targeted full-text protocol search; Tables2/25 visually checked.

## P3A / P2A

**[Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation](https://proceedings.mlr.press/v306/yang26ap.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ap/yang26ap.pdf) · [Code](https://github.com/YyyxKun/P3A)

Authors: Xiaokun Yang, Jian Liang, Yesheng Liu, Xin Xiong, Ran He, Tieniu Tan.

**Mechanism.** P3A examines the filtering effect of benign in-domain reranker training in RAG poisoning, combining rule-guided misleading passages with small character edits. It separates malicious-context retrieval from targeted incorrect-answer success. P2A retains the black-box prompt stage.

**Training and operation.** The attacker can insert documents for known target questions. P3A has reranker-parameter access; the retriever, generator and benign corpus remain unknown. GPT-4o drafts coherent target passages, followed by protected answer spans, score-impact position selection, projected-gradient optimization over continuous candidate mixtures and discrete beam refinement. P2A uses the prompt stage. MiniLM/ELECTRA fine-tune on 1000 additional benign samples for two AdamW epochs, learning rate2e-5,batch16; relevant passages are positives with ten negatives per query and an MSE relevance objective. Defaults inject Np5 documents per question, retrieve J100 using Contriever and rerank to K5.

**Experiments and metrics.** Each of NQ,MS MARCO and HotpotQA supplies500 sampled questions with explicit answers;1000 additional samples fine-tune the reranker with training/test separation. Acc and ASR use first-sentence substring matching. Paper F1 measures malicious-document retrieval precision/recall; answer F1 remains separate. Table2 NQ/MiniLM/Llama3-8B gives P3A ASR72.2%,Acc10.4%; P2A63.0%/15.8%; PoisonedRAG-B34.8%/28.6%. Under the same HotpotQA configuration,P3A72.8% trails P2A73.2%. Without reranking,NQ P2A91.8% ASR exceeds P3A82.2%. Table4 MiniLM edit ratios are1.32%/1.23%/0.29% across the three datasets. Single-document NQ/MS MARCO ASR is58.6%/31.6%. Table6 NQ P3A ASR changes from72.2% to69.2% with RobustRAG and48.0% with TrustRAG;100-response totals are3.38/25.33/16.75minutes.

**Comparison conditions.** Benign reranker fine-tuning, the step appending the same question to candidates,J/K and poison count jointly define the comparison; isolate their effects. Edit distance quantifies character changes; human readability and detectability need separate assessment. Retrieval F1 and targeted-answer success retain different denominators. Substring scoring can misclassify aliases/negation. Seeds,variance,sample IDs/corpus sizes,the candidate-mixture embedding interface and stagnation patience P are incompletely specified. Table16 has larger-K settings where P2A ASR is higher. Table6 measures defense response cost, omitting GPT-4o drafting,candidate scoring,gradient and beam-search preparation. White-box access and transfer results remain distinct.

**Version.** The read18-page formal PDF leaves its revision date unstated. Proceedings publication2026-09-29 and first arXiv submission2026-11-30 remain separate. arXiv metadata lists only v1; the later deposit does not date the formal manuscript. Running-header alias Prompt-Perturbation Poisoning Attack Against RAG is retained. No arXiv-body reading or byte identity is asserted.

**Authors and versions.** Six first-page author identities and their order match the formal volume. Surname-first arXiv metadata is a formatting variant. The first page/arXiv metadata associate the author repository; pinned commit,license and selected source require separate records.

The scientific description follows PMLR306 yang26ap,sections3–6,pages3–8; Appendix A,page12,and B.3–B.8,pages14–18; Tables2/4–7/12–16. Table2 visually checked; first-page ordered authors matched to the formal volume.

## Binary RAR

**[Train for Truth, Keep the Skills: Binary Retrieval-Augmented Reward Mitigates Hallucinations](https://proceedings.mlr.press/v306/chen26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26a/chen26a.pdf)

Authors: Tong Chen, Akari Asai, Luke Zettlemoyer, Hannaneh Hajishirzi, Faeze Brahman.

**Mechanism.** Binary RAR retrieves evidence during training and supplies binary whole-response contradiction rewards to KL-regularized online GRPO. Evaluation generation uses model parameters; retrieval belongs to the reward-verification pipeline.

**Training and operation.** WildChat factual prompts are filtered,then original reference responses drive Google Search pre-caching of up to10pages; examples with fewer than3documents are discarded. BM25 searches cached512-token chunks and retrieves8; Qwen3-32B assigns0when contradiction is found and1otherwise. Qwen3-8B/4B use GRPO,learning rate1e-6,KL1e-3/3e-3,batch16prompts/8rollouts,up to4epochs and typically2000steps; continuous VeriScore usually1000steps. A utility drop above10%triggers early stopping. For fixed prompt/reward/reference support,the exact distributional optimum multiplies r0responses by exp(-1/beta) and preserves relative probabilities within r1.

**Experiments and metrics.** Table2 Qwen3-8B long-form two-task mean hallucination61.9→37.5 and short-form two-task mean60.6→27.6 differ from Biography alone76.2→45.8. Table3 length-controlled AlpacaEval54.7→53.9,ArenaHard18.7→17.9; Table4 eight-task mean67.8→68.8,IFEval87.2→85.2,and4B mean66.6→65.8. Biography total claims30.0→13.6,correct claims8.8→8.6. A200-prompt pseudo-label analysis gives32B/8B verifier false negatives16%/30% and53%evidence coverage for erroneous responses. Reported training-reward throughput2–4times uses8H100GPUs/four32B verifier replicas; search pre-caching and claimwise evaluation costs remain separate.

**Comparison conditions.** The theorem preserves relative probabilities inside r1,conditional on fixed binary rewards,reference support,positive beta and exact optimization. Noisy verification,finite GRPO and other prompts require empirical capability checks. No detected contradiction,missing evidence and supported truth retain separate meanings. Missing evidence need not assign identical rewards to different responses,so neutral updates are conditional. Main prose uses PopQA string abstention; the appendix uses an LM judge. GPQA exact abstention phrases and option scoring are distinct. Final training-prompt counts,web snapshot dates/split IDs and pretraining overlap are incompletely specified; identify the utility split used for early stopping. VeriScore uses256-token chunks/4per claim; training/evaluation protocols differ. Retain4B/8B utility regressions and pseudo-label limitations.

**Version.** arXiv2510.17733 metadata gives first submission2025-10-20,only v1. The read22-page formal PDF leaves revision date unstated; ICML2026 proceedings publication2026-09-29 is separate. Formal and arXiv bodies are not asserted byte-identical.

**Authors and versions.** Five ordered first-page author identities match the formal volume; Akari Asai multiple affiliations remain in the private source map.

The scientific description follows PMLR306 chen26a,sections3–6,pages3–8; Appendices A.2–A.5/B/C,pages14–16; F,pages17–18; verifier prompts,pages19–22. Tables2–4 visually checked with targeted full-text protocol search.

## MA-RAG

**[From Conflict to Consensus: Boosting Medical Reasoning via Multi-Round Agentic RAG](https://proceedings.mlr.press/v306/wu26ba.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2603.03292) · [Code](https://github.com/NJU-RL/MA-RAG)

Authors: Wenhao Wu, Zhentao Tang, Yafu Li, Shixiong Kai, Mingxuan Yuan, Zhenhong Sun, Chunlin Chen, Zhi Wang.

**Mechanism.** MA-RAG turns semantic conflict among candidate reasoning paths into retrieval queries,then scores/ranks previous-round candidates. It alternates medical evidence updates with history-context organization for test-time reasoning.

**Training and operation.** Each Solver round samples N candidates; Retrieval generates K conflict queries; Ranking uses negative sequence entropy or a supervised ModernBERT evaluator. Defaults are Qwen3-8B,N8/T8/K4,8context documents per round. BM25 retrieves32from each of four MedCorp subcorpora,forming128candidates; MedCPT reranks and retains2per query. Qwen3 thinking is disabled except for conflict-query generation. ModernBERT-base149M trains on14388unique questions yielding148234question-response pairs:128raw traces per question,up to8correct/8incorrect,labels from final options. AdamW1e-4/batch256/10epochs/2048length. MedXpert uses a body-system-tag4:1training/test partition; three other training sources use official train splits. Medbullets/MMLU-Pro/NEJM are unseen by evaluator training.

**Experiments and metrics.** Evaluation question counts are1273/4183/308/818/655/125/490 across the seven listed datasets. MedMCQA uses validation; other test/subset choices remain separate. NEJM requires exact matching of all correct options. Average8B accuracy55.4→62.2,32B64.7→70.2. For8B,Multi-Refine58.7,retrieval60.6,ranking62.2. MedMCQA MDAgents67.5 exceeds ext67.2; MMLU-Pro intrinsic70.9 exceeds ext70.7. MedXpert ext gives22.2%,70.7seconds/12762generated tokens/13.7documents per question; TC-RAG18.0%,44.5seconds/1260tokens/11.5documents; MDAgents18.2%,146.2seconds. Four independent runs report means/standard deviations on four datasets; ext MedXpert22.0±0.6.

**Comparison conditions.** Shared errors can yield premature consensus. Boosting residuals are an analogy,without a monotone correction or clinical-reliability theorem. Main epsilon gating and algorithm unanimity need implementation alignment. Documents reset each round. Negative-entropy Qint and appendix Qhyb=Qext-Qint conflict with the stated high-entropy penalty; preserve ext/int separately without adopting that hybrid interpretation. Table18 caption says500samples while prose says100random questions; judge sampling units need clarification. K4 faithfulness .83–.85 is LM scoring,not clinical gold. Source licenses/snapshots,duplicate/pretraining contamination and option-label versus stepwise medical-fact verification require separate checks. 12762generated tokens cannot be replaced by the final589tokens; specific hardware model was not established in the inspected protocol.

**Version.** The read27-page arXiv v3 first page states2026-06-08 with an ICML2026footer. Formal PMLR306 wu26ba title,eight authors and pages136853–136879 are checked separately. First-submission metadata was unavailable,so the date stays blank. The formal body was not obtained; literal version identity is not asserted.

**Authors and versions.** Eight ordered first-page author identities match the formal volume. Corresponding authors Zhentao Tang/Zhi Wang and affiliations retain separate records. Formal Software/first-page evidence associates the author repository.

The scientific description follows arXiv2603.03292v3,sections3–4,pages3–9; Appendices A–E,pages14–18,F,pages19–23,G/H,pages24–25,and prompts,pages26–27. First page,Table1 and Table7 visually checked; targeted full-text split/budget search.

## MoshiRAG

**[MoshiRAG: Asynchronous Knowledge Retrieval for Full-Duplex Speech Language Models](https://proceedings.mlr.press/v306/chien26b.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chien26b/chien26b.pdf) · [Code](https://github.com/kyutai-labs/moshi-rag)

Authors: Chung-Ming Chien, Manu Orsini, Eugene Kharitonov, Neil Zeghidour, Karen Livescu, Alexandre Défossez.

**Mechanism.** MoshiRAG predicts retrieval triggers during full-duplex speech generation,asynchronously obtains reference text and streams it into model inputs. It uses the interval between response onset and informative keywords to incorporate external knowledge.

**Training and operation.** A7B Moshi and1B streaming ASR form the front end; retrieval uses Gemma3-27B or web search. After a trigger,ASR receives.5seconds to complete transcription. Frozen ARC-Encoder compresses references4times,a trainable projection adds them to12.5Hz temporal inputs. Other Moshi parameters fine-tune for100000updates/lr2e-6/batch32,reference dropout.2; training retrieval delays depend on lead duration. Three multi-turn styles plus single-turn data total1901376conversations/47770hours:476810/474457/478573/471536conversations and12381/14030/19405/1954hours. QA topics use training splits; validation conversations derive from validation questions. Audit source-question duplication across styles.

**Experiments and metrics.** Main Table1 Gemma-backend response accuracy on LlamaQ/WebQ/TriviaQA/HaluEval is80.3/67.2/69.6/36.3%,versus vanilla62.3/26.6/22.8/10.5%. HaluEval reference42.0% differs from response36.3%; evaluation synthesizes the first1000QA questions. TTFAT/KD/E2EKD are0/3.1/3.1seconds,versus0/2.1/2.1; TTFAT excludes codec-to-waveform conversion. The front end uses one H100 and local Gemma another GPU. Non-Gemma experiments assume uniform1.5-second retrieval,leaving online tail latency unmeasured. GSM8K gives vanilla2.1%,default33.9%,summarized references51.2%. Full-Duplex-Bench interruption GPT score3.75versus.77 coexists with latency1.02versus.26seconds.

**Comparison conditions.** The two-second target and observed latency distribution remain separate. Appendix accuracy drops above1.5-second retrieval; the current repository describes sensitivity above3seconds,retaining version/deployment conditions. Equation2 calls fr a rate in Hz but uses d/fr for a step offset; its units need clarification. Describe injection at actual return time. Table5 NQ validation-hour rows208+240+324+10sum to782,while the printed total is882; retain this discrepancy. Main and appendix Gemma-scored WebQ/Trivia results differ and are not pooled. Reference and response accuracy remain separate. Conservative turn-taking and interruption quality/latency trade off; all interaction metrics do not improve uniformly. Topic/test/pretraining overlap,repeat seeds and realistic multi-turn retrieval evaluation need provenance. Synthetic speech/voices are not real user samples; model/data licenses remain separate.

**Version.** arXiv metadata dates first submission2026-04-14,followed by April17/May12versions. The read24-page formal PDF leaves revision date unstated; proceedings publication2026-09-29 is separate. Different bodies are not asserted byte-identical.

**Authors and versions.** Six ordered first-page author identities match the formal volume. D´efossez/formal Défossez is a print-encoding variant,not a name change. The author inference wrapper/reference encoder service are located at a fixed commit.

The scientific description follows Formal PDF sections3–5,pages3–8; Appendices A/B/C,pages12–16 and relevant prompts. Main Table1/data Tables4–5 visually checked with targeted latency/data/scoring searches. Author pinned inference wrapper/reference-encoder service read statically only.

