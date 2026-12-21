[Papers](../README.md)

# Draft-guided diffusion retrieval and joint planning/execution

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

## Compare two intervention axes

SARDI changes when evidence enters generation: match reasoning SFT and the reader, then vary query/commit thresholds and refresh frequency. JADE changes how planning and execution are trained together: fix the planner while replacing executors, and compare selector inclusion/removal. Stepwise evidence recall and team return measure different layers. A matched experiment can fix corpus, reader and document-access budget, reporting final QA, unique documents, generated tokens, first-token time and complete-answer latency.

## Data, splits and budgets

| Protocol | Input and output | Source and split | Scale, units and generalization | Metrics, budget and baselines | Official entry and access |
| --- | --- | --- | --- | --- | --- |
| SARDI | Question and external passages to reasoning trace and short answer | 2Wiki/Hotpot training splits; gold passages and gpt-4o-mini SFT traces; five test benchmarks | Five benchmarks, not five samples; complete test-question counts unspecified; CofCA/SynthWorlds-SM use fictional facts to reduce pretraining-memory confounds | EM, current/cumulative gold-passage recall, unique documents, unbatched seconds on one B200; BM25 K7/E5, matched-SFT AR/DLM; Search-R1 separate | [Paper](https://proceedings.mlr.press/v306/junger26a.html) · [Author code](https://github.com/pauljngr/SARDI); consult each dataset owner for license and access |
| JADE | Question and Wiki index to subquestion workflow and answer | English Wikipedia/E5; training gold-answer F1; full sampling/split inventory unspecified | Seven QA benchmarks; executor replacement covers NQ/HotpotQA; question counts and independent seeds unspecified | F1, rounds and retrieval calls; Qwen2.5-7B, static and planner-only baselines, fixed-planner executor replacement | [Paper](https://proceedings.mlr.press/v306/chen26gh.html) · [Author code](https://github.com/chenyiqun/JADE); repository terms govern code licensing and environment requirements |

The open proceedings bodies and author repository entry pages are accessible. Fixed-commit source archives and environment validation are separate resource states. The conference took place in July 2026; PMLR volume publication is 2026-09-29.
