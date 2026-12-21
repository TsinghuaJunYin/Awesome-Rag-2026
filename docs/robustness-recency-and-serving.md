[Papers](../README.md)

# Robustness, knowledge recency and serving: evaluation boundaries

These six studies address answering under poisoned evidence, changing knowledge or constrained serving budgets. Attacks, defenses, temporal benchmarks and service routing use different permissions, feedback and denominators.

| Study | Controlled object | Key evidence | Scope boundary |
| --- | --- | --- | --- |
| [CamoDocs](https://aclanthology.org/2026.emnlp-main.477/) | Camouflaged corpus poisoning | Seven defenses and NeoQA evidence-removal/clean-utility checks | Corpus-insertion and target-query access are assumed |
| [SDAG](https://aclanthology.org/2026.emnlp-main.1399/) | Inter-document attention isolation | In-set/in-corpus corruption, combinations and clean oracle | Internal mask access; lower ASR can shift errors to other wrong answers |
| [HoG-GRAG](https://aclanthology.org/2026.acl-short.47/) | Hop-wise anomaly monitoring and subgraph repair | Originally-correct then poisoned-wrong subset; two graph pipelines and benign triggers | AM denominator uncertain; two hops and accurate decomposition |
| [SAFER-RAG](https://aclanthology.org/2026.findings-emnlp.2302/) | Rewrite-rank spectral signals, partitioning and fallback | Matched backends, corruption levels, attacks, balanced accuracy, answer and latency | GMM posterior is assumption-dependent; some ASR cells favor comparators |
| [Chronos](https://aclanthology.org/2026.findings-acl.546/) | Time windows, history reconstruction and event trajectories | Five QA categories; history/view/augmentation ablations | Small quadruple store and model-generated historical facts |
| [CONFRAG / CONFQA](https://aclanthology.org/2026.emnlp-industry.171/) | Confidence abstention and early stopping of parallel retrieval | Correct/abstain/wrong rates and pipeline replay latency quantiles | Initial search API still fires; replay and live A/B have different scope |


## Joint attack and clean-utility evaluation

CamoDocs tests defenses that rely on query copying or embedding clusters. Retrieval-dependent NeoQA exposes the effect of discarding useful evidence. Under its Llama configuration, TrustRAG removes91.48%of retrieved documents without attack while accuracy changes29.13→5.79. Parametric recall on familiar benchmarks can mask evidence loss. Keep seven-defense averages, weakest-defense and strongest-defense outcomes separate.

SDAG blocks contamination between documents inside the generator while allowing question and output tokens to attend to all documents. Its white-box mask access differs from black-box API filtering. Lower attack success can coexist with other wrong responses. Appendix F clean-oracle Hotpot accuracy0.78→0.71for Llama is an untrained setting;0.92after1000training questions for three epochs is a separately adapted setting.

## Repair success and its denominator

HoG-GRAG monitors empty/multiple candidate sets, then recovers evidence or backtracks through a graph retaining benign edges. The graph may contain poison; repair assumes the benign relations remain available. A coherent incorrect chain can evade structural alarms, and bad question decomposition can misclassify useful evidence.

Each dataset selects300two-hop questions originally correct and then wrong after poisoning. Table2 AM61.32–84.52%has an incompletely specified denominator. Its decimal values are compatible with integer counts in a detected subset; this compatibility leaves the actual implementation to be checked. Benign AM explicitly covers all benign questions and has its own denominator. Include3.12–3.97additional small-model calls in the repair budget.

SAFER-RAG rescores a fixed pool under query rewrites, applies spectral projection/GMM partitioning, then tries the safe set before fallback to suspicious evidence. Repeated scoring of a pool differs from30fresh database searches. Fallback ablations show why discarding suspicious evidence can harm clean/lightly poisoned inputs. Stable benign facts, non-equivalent rewrites and adaptive attacks can change the posterior boundary. Some lightly poisoned Hotpot ASR cells favor SeCon-RAG, defining a tradeoff within the reported table.

## Query time, fact validity and source date

Chronos extracts time windows over timestamped quadruples, builds event graphs, reconstructs history and augments temporal/entity views. Removing history reconstruction sharply harms historical questions while improving some current-question categories. The513quadruples,59complex C3questions and assumed pre-2024 knowledge cutoff define a small controlled evaluation. Generated historical events require independent source verification. Parameter editing, fine-tuning and repeated graph calls have different compute and information access, so compare them under matched conditions.

## Savings depend on where the pipeline stops

CONFRAG’s CONFQA uses reference answers to train answer-or-abstain behavior. Direct QA and RAG run in parallel. Confident answers can stop subsequent crawling, extraction and summarization; the first search API is still issued. A5–39%reduction in completed processing stages therefore applies to those stages and billing units.

CRAG P90 latency changes2780→1955ms, while SimpleQA reaches2650ms and factuality changes67.6→65.7. The roughly95%ceiling assumes every triggered retrieval answers correctly and serves as an upper bound. Latency uses benchmark replay of a production-representative pipeline. Keep factual quality, coverage, abstention, hallucination and tail latency separate before drawing deployment conclusions.

## Method profiles and experimental conditions

### CamoDocs

[CamoDocs](https://aclanthology.org/2026.emnlp-main.477/) — CamoDocs: A Poisoning Attack Against Retrieval-Augmented Language Models Using Camouflaged Documents

The threat model permits corpus insertion without access to victim retriever/generator parameters. Benign and false-answer content are combined with a surrogate-encoder dispersion objective and readability filtering. This tests assumptions about query overlap and document clustering.

HotpotQA, NQ and MS MARCO, seven defenses and three open models use ten nonoverlapping rounds of 100 questions; GPT-4.1-mini judges accuracy/ASR. Two API models and cross-retriever transfer extend evaluation. Without attack on NeoQA, TrustRAG removes 91.48% of evidence and accuracy changes 29.13 to 5.79. Component, random-replacement and readability controls are separate.

Corpus-writing access, known target queries and reference/target answers are important permissions. Surrogate optimization costs remain. Filtering and harm depend on contamination, model and judge; seven-defense means are not universal worst-case bounds. Utility and ASR should be reported together, including retrieval-dependent and older-knowledge tasks.

### SDAG

[SDAG](https://aclanthology.org/2026.emnlp-main.1399/) — Addressing Corpus Knowledge Poisoning Attacks on RAG Using Sparse Attention

A block-sparse mask at every layer/head lets document tokens attend to instructions and their own preceding block. Post-document question/output tokens retain causal access to the full context. It requires no filtering or fine-tuning in the principal attack tests and can combine with pre-generation defenses.

Three QA datasets use 1,000 validation questions each, 2018 Wikipedia, E5/Contriever/BM25, Llama/Qwen/Mistral and top-five/ten retrieval. Forced in-set contamination is distinguished from in-corpus tests; single/multiple corruptions, random/near/far and adaptive attacks are tested. HotpotQA Llama/E5 top-five accuracy changes 0.15 to 0.23 and ASR 0.68 to 0.41. Appendix F clean oracle accuracy falls 0.78 to 0.71; separate three-epoch LoRA on 1,000 training questions reaches 0.92.

Mask control needs model-internal access. Lower target-ASR can accompany other wrong answers. Clean-oracle degradation and fine-tuned recovery are different configurations; recovery adds training and does not establish general clean-traffic preservation. Mainly English small-model closed QA supports no universal certified guarantee.

### HoG-GRAG

[HoG-GRAG](https://aclanthology.org/2026.acl-short.47/) — Defense Against Knowledge Poisoning Attack on GraphRAG

Given ordered subquestions, each hop runs on the current subgraph. Missing candidates trigger a whole-graph search; multiple candidates create cached branches, with rollback on later failure. Final-hop overlap with committed evidence breaks ties. The threat model inserts poisoned relations while preserving benign edges.

HotpotQA/MuSiQue and Microsoft GraphRAG/LightRAG first select initially correct, subsequently poisoned-wrong examples, 300 per setting, using two hops and existing decompositions. Another 300 benign examples test false triggering. TPR spans 70.67–82.67%; Table 2 AM is 61.32–84.52%, benign AM 97.67–99%, with 3.12–3.97 extra small-model calls on average.

Conditional sample selection does not measure net benefit across all queries. AM’s denominator is unspecified; values align with detected-subset integer counts, so they should not be treated as recovery over all 300 cases. A consistent false chain can pass hop checks. Accurate decomposition and preserved benign edges are assumptions; deletion attacks and longer chains are untested.

### SAFER-RAG

[SAFER-RAG](https://aclanthology.org/2026.findings-emnlp.2302/) — Towards Robust Retrieval-Augmented Generation via Reliability-Aware Adaptive Evidence Selection

The original question retrieves a fixed pool of 4k candidates; thirty rewrites rescore that same pool. A leading V-transpose-V direction and two-component Gaussian mixture separate safe/suspicious items. Candidate answers and supports are ranked by mean support reliability. Unsupported safe-set queries fall back; multi-hop questions are handled through subquestions.

NQ/MS MARCO use 550 questions each and HotpotQA 100. BGE-base retrieval, Qwen2.5-14B generation and 72B judging test PoisonedRAG, FSAP and mixtures at 0/2/4/6 insertions. Answer accuracy/ASR and filtering balanced accuracy are separate. Spectral, fallback and grounding ablations include an RTX Pro6000 latency comparison at high NQ contamination.

Ranking stability and mixture posterior are proxies rather than source truth or calibrated safety probabilities. Rewrites, attack ranking patterns and spectral-direction labeling matter. Some low-contamination Hotpot ASR cells exceed SeCon-RAG. Batch rewrite generation still entails rescoring and model calls; thirty rescoring operations are not thirty database retrievals.

### Chronos

[Chronos](https://aclanthology.org/2026.findings-acl.546/) — RAG or Learning? Understanding the Limits of LLM Adaptation under Continuous Knowledge Drift in the Real World

An LLM extracts entities, a time-stripped query and a time window. MPNet retrieval applies exponential decay outside the window. Top-four events are time-ordered; the model reconstructs history and generates or retrieves supplementary facts, forming multiple views and entity chains before answering without parameter updates.

Ten domains contain 513 quadruples; evaluation groups are historical111, C1 513, C2 218 and C3 59, plus817 TruthfulQA questions. GPT-4o/Claude3-Haiku/Llama3.1 use EM against direct generation, editing/LoRA, vanilla RAG and at-most-three-step ReAct. GPT-4o overall changes47.48 to 73.86 versus vanilla. Removing history reconstruction reduces historical accuracy 63.96 to 6.31 but improves C1/C2/C3.

A small quadruple store differs from open raw-document retrieval, with only 59 C3 questions. Assumed knowledge cutoffs do not remove all parametric contamination. Model-generated historical facts lack independent external verification. Editing/tuning and repeated graph calls have different costs; results do not invalidate all parameter-update methods.

### CONFRAG / CONFQA

[CONFRAG / CONFQA](https://aclanthology.org/2026.emnlp-industry.171/) — CONFRAG: Confidence-Guided Retrieval-Augmented Generation

Three thousand DBPedia facts supply questions answered by a70B model and judged by 405B against gold. Correct cases target the gold answer; wrong cases target unsure. One SFT epoch plus a confidence instruction trains CONFQA. Static questions run CONFQA/RAG in parallel; confident answers cancel crawling/summarization. Dynamic questions remain on RAG.

Head-to-Tail, SimpleQA and CRAG report correct/wrong/abstain, factuality defined as correct-minus-wrong, and trigger precision/recall under a three-answer internal oracle. Production-representative pipeline replay gives CRAG P90 2,780 to 1,955 ms and factuality 37.3 to 38.8; SimpleQA P90 2,780 to 2,650 ms while factuality 67.6 falls to 65.7. Data/label/instruction, long-answer and MMLU tests are included.

Parallel mode still starts the first search API. Reported5%–39% reductions concern completed retrieval processing, not every API call or total bill. Replay differs from online A/B and depends on traffic/cancellation timing. Ceiling accuracy assumes RAG is correct on all triggered cases. Coverage and 5.2% DBPedia error are retained.

