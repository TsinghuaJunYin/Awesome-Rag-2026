[Papers](../README.md)

# Ordered evidence, logical modules and multimodal state graphs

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

## Match graph objects and feedback permissions

TRT stores video-event chains; CausalRAG2 organizes corpus modules/logical gates; VimRAG stores within-question action/memory state. Fix evidence and reader, then measure extraction errors, gate judgments, parent dependencies and answers. Separate training labels, construction/update costs and online re-encoding.

| Protocol | Data units/splits | Metrics, controls and budget | Resources/access |
| --- | --- | --- | --- |
| VideoTrace-R1 | Qwen2.5-VL-7B training holds out 10% of five sufficiently large sources; TutorialVQA is training-only. Three unseen reasoning benchmarks test OOD transfer. Video-Holmes 43.51 compares with Video-R1 38.54 and VRBench 76.23 with 69.25; STAR 66.87 trails VideoChat-R1 73.13. Frozen-host experiments separately give Qwen3B MLVU 66.2 to 69.9. Component-removal tables retain their own configurations. | Symbolic verification is relative to an LVLM-extracted index; existence/order checks leave extraction truth and complete event support separate. Printed GRPO shares one trajectory advantage, so summing block rewards alone gives no independent blockwise credit. Repetition/length caps and read-body training counts, frames, lambda/group size and seeds remain incompletely specified. Full-budget, cross-video and streaming validation are separate. | [Paper](https://proceedings.mlr.press/v306/cao26m.html); Original data/source terms apply; versions and training environments retain separate checks. |
| CausalRAG2 | Five standard QA sets and five HolisQA domains share root graphs, 384-dimensional all-MiniLM-L6-v2 and gpt-5-nano. Gemini2.5-Flash-Lite/Ragas evaluates CR/AR alongside F1. HolisQA uses continuous 2025-paper slices with at least three supporting sentences. On 500 questions with matched gate counts, random/semantic/causal F1 is 23.86/24.87/31.62. Experts accept 191/200 gates with 92% agreement. NQ F1 is 49.50 versus Lean 35.46; QASC 13.35 trails Hippo 14.73 and Hotpot CR 40.30 trails Light 48.17. | Logical-path judgments leave statistical causation and source truth separate; undirected gates do not encode direction. Recent sources and construction checks leave pretraining overlap unresolved. Read tables do not establish full QA counts/splits; nodes, modules and characters retain those units. Query 0.801s/$0.00049 and construction 9.622s/$0.0015 per thousand corpus tokens are separate. Structural tests condition on graph-mappable gold nodes. | [Paper](https://proceedings.mlr.press/v306/wang26ea.html) · [Code](https://github.com/Pwnb/CausalRAG2); Original data/source terms apply; versions and training environments retain separate checks. |
| VimRAG | GVE7B searches about 200k merged multimodal items using one-minute video clips. Nine tasks use Qwen3-VL4B/8B and Qwen3-Max binary judging. 8B Overall 43.6 to 50.1 and 4B 40.6 to 45.2 approximate equal-weight means across nine task scores. Graph/multimodal/energy additions and pruning controls are separate. LVBench 103 videos averaging about 68 minutes describe corpus units, leaving actual evaluation QA counts separate. | Agent-selected ancestry is a proxy for necessary evidence. Failed-trajectory filtering uses references; pilot counterfactual replays differ from training masks. Figure 6 latency is action counts, with service seconds and dynamic re-encoding/indexing/training/judging costs separate. Actual test counts and training-video/XVBench separation remain incompletely specified. The Table 4 MMLongBench scale unit needs verification before treating 6492 as a document count. | [Paper](https://proceedings.mlr.press/v306/wang26ip.html) · [Code](https://github.com/Alibaba-NLP/VRAG); Original data/source terms apply; versions and training environments retain separate checks. |
