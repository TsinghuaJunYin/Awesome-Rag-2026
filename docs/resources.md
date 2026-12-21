[Papers](../README.md) · [Method comparison](protocol-comparison.md) · [Datasets and metrics](benchmarks.md) · [Development](development.md) · [Resources](resources.md)

# Paper and author resources

Paper, PDF and author implementation links are listed separately. Formal proceedings identity and the scientific body version are retained independently where they differ. Repository links identify implementations; dependency, model and dataset releases define additional requirements.

## Author implementations

- [Q-RAG](https://github.com/griver/Q-RAG) · [fixed commit](https://github.com/griver/Q-RAG/tree/42358d78ac491843763b90677f07237471c97086)
- [FrugalRAG](https://github.com/microsoft/FrugalRAG) · [fixed commit](https://github.com/microsoft/FrugalRAG/tree/3056d6275d6415489ce4567c0269eccfecb71faa)
- [MergePRAG](https://github.com/Liu-Xuebing/MhQA_hypernetwork) · [fixed commit](https://github.com/Liu-Xuebing/MhQA_hypernetwork/tree/74f14b41732b008434958fd95f52dfe30cbfce5b)
- [HiPRAG](https://github.com/qualidea1217/HiPRAG) · [fixed commit](https://github.com/qualidea1217/HiPRAG/tree/3e64036521a02128fc5eebda8c65fe1ea5326ef5)
- [DeepRAG](https://github.com/icip-cas/DeepRAG) · [fixed commit](https://github.com/icip-cas/DeepRAG/tree/26e5fcdccfe249d9611b465fdb5c358c3226e658)
- [GQR](https://github.com/IBM/test-time-hybrid-retrieval) · [fixed commit](https://github.com/IBM/test-time-hybrid-retrieval/tree/3e152544e278dd57e2ec0f083999656c6a78baa8)
- [ARC-JSD](https://github.com/ruizheliUOA/ARC_JSD) · [fixed commit](https://github.com/ruizheliUOA/ARC_JSD/tree/6572d3be974c6eca69d9754d360756a5e6397dae)

- [GRIP](https://github.com/WisdomShell/GRIP) — token-controlled retrieval and training/evaluation code.
- [DeepControl](https://github.com/xiongsiheng/DeepControl) — information-control training and inference code.

## Data and evaluation entries

- [HotpotQA](https://hotpotqa.github.io/) — question answering and supporting facts; CC BY-SA 4.0.
- [MuSiQue](https://github.com/StonyBrookNLP/musique) — multi-hop QA and evaluation tools.
- [RULER](https://github.com/NVIDIA/RULER) — synthetic long-context tasks.
- [BabiLong](https://github.com/booydar/babilong) — fact reasoning in long distracting contexts.
- [ViDoRe](https://github.com/illuin-tech/vidore-benchmark) — visual-document retrieval evaluation.

Dataset subsets, source corpora, model releases and implementation code retain their individual terms. See [experimental protocols](benchmarks.md) for units, splits, metrics and budget conditions.

## Diffusion retrieval and dynamic execution

- [SARDI](https://github.com/pauljngr/SARDI): author implementation of diffusion-draft retrieval.
- [JADE](https://github.com/chenyiqun/JADE): author implementation of joint planning and execution.

SARDI interleaves draft states and retrieval updates; JADE jointly adapts planning and execution. [Revision-specific interfaces](implementation-interfaces.md) distinguish inference wrappers, configuration and training dispatch.

## Text compression and vector hierarchies

- [CORE-RAG](https://github.com/ziqiangcui/CORE-RAG-ICML26)
- [SeRAG](https://github.com/weiyifan1023/SeRAG)

CORE-RAG compresses reader input text; SeRAG builds vector hierarchies. Indexing tokens, compression ratios and final-answer budgets retain separate comparisons.

## Working memory, training and caches

- [HGMem](https://github.com/Encyclomen/HGMem)
- [LazyAttention](https://github.com/illinoisdata/lazy-attention)
- [BAR-RAG](https://github.com/GasolSun36/BAR-RAG)

HGMem builds per-question working memory, BAR-RAG changes training evidence distributions, and LazyAttention reuses document KV across requests. Memory, generator adaptation and physical-cache reuse are distinct comparison objects.

## Visual grounding and context

- [MAD-RAG](https://github.com/ubc-tea/MAD-RAG)

The proceedings Software record supplies the author entry. Compare dual-question layouts, attention-output mixing and actual retrieval conditions.

## Logical modules and visual memory

- [CausalRAG2](https://github.com/Pwnb/CausalRAG2)
- [VimRAG author framework](https://github.com/Alibaba-NLP/VRAG)

CausalRAG2 module gates and VimRAG multimodal trajectory states act at different interfaces. Match candidates, backbone and supervision permissions before comparing.

## Rationale selection and dynamic defense

- [RADAR](https://github.com/Etherealllllll/RADAR_code)
- [METEORA](https://github.com/YashSaxena21/METEORA)

METEORA current demonstrations and paper Llama experiments retain separate configurations. Original data and model terms govern access.

## Attention proxies and robustness

- [AV Filter](https://github.com/sarthak-choudhary/Stealthy_Attacks_Against_RAG)

AV Filter selects evidence using response-to-passage attention differences. Match main-model, auxiliary-model and attention interfaces; original data/model access terms apply.

## Preferences and citation language

- [Linguistic Nepotism](https://github.com/dayeonki/lang_preference)
- [EPIC](https://github.com/UbiquitousAILab/EPIC)

Language probes and on-device models retain their own configurations; original data, source and model terms govern access.

## Reranking and security protocols

- [P3A](https://github.com/YyyxKun/P3A)

The first page/arXiv metadata associate the implementation. Match reranker fine-tuning,candidate normalization,white-box access and poisoning/evaluation budgets. Source,original corpora and models retain their access and license terms.

## Reward verification and conflict retrieval

- [MA-RAG](https://github.com/NJU-RL/MA-RAG)

MA-RAG supplies candidate-entropy/extrinsic-score inference, retrieval and evaluator-service interfaces. Match medical subcorpus sources,evaluation questions,supervised evaluator and inference budgets. Source,data and model terms apply separately.

## Asynchronous speech retrieval

- [MoshiRAG](https://github.com/kyutai-labs/moshi-rag)
- [Inference wrapper](https://github.com/kyutai-labs/moshi-rag/blob/8c6dfc101b7871baa428424bcdc583b74fb561d9/moshi/moshi/run_inference.py)
- [Reference encoder service](https://github.com/kyutai-labs/moshi-rag/blob/8c6dfc101b7871baa428424bcdc583b74fb561d9/moshi/moshi/server_conditioner.py)

The author implementation provides an inference wrapper and reference-encoder service. Python parts use MIT and the Rust backend Apache-2.0. Models/data retain separate licenses; runtime conditions depend on the frontend,backend and hardware.

## Revision-specific interfaces and bylines

[Implementation interfaces](implementation-interfaces.md) locate inputs, outputs and control points by method. [Authors and versions](authors-and-versions.md) preserve formal-citation and printed-body display differences.
