[Papers](../README.md)

# Modality routing, evidence adaptation and faithfulness audits

Errors can arise in collection choice, incomplete-input processing, evidence use, citation propagation or answer evaluation. These six studies observe routing accuracy, response clocks, background reasoning, parameter adaptation, citation attribution and scientific reranking. Each endpoint measures a particular part of a RAG system.

| Study | Intervention / observed object | Controls and protocol | Interpretation |
| --- | --- | --- | --- |
| [UniversalRAG](https://aclanthology.org/2026.acl-long.177/) | Seven retrieval/no-retrieval modality-granularity paths | 10ID/6OOD sets; random, unified-space, full-store and oracle controls | Domain-derived routing labels and OOD quality need separate reporting |
| [Stream RAG](https://proceedings.mlr.press/v306/arora26a.html) | Tool-query launch/update during partial speech | Fixed/learned triggers; matched post-trained sequential retrieval; synthetic/human audio, vLLM, SLUE-SQA | Scheduling gains depend on speech/tool configurations and the response clock |
| [Critic–Reasoner](https://proceedings.mlr.press/v306/chen26et.html) | Same-model masking, extraction, reasoning and fallback roles | Six correctness-by-background cases; SFT/DPO, masking and query-only controls | Model factual judgments, attention proxies and answer correctness remain distinct |
| [NeuRIT](https://aclanthology.org/2026.emnlp-main.2083/) | IG-related neuron localization and selected-layer adaptation | Random localization, EOT/summary stages, layer/neuron and backbone/retriever controls | Localization informs adaptation; layer and individual-neuron effects differ |
| [Agent to Blame](https://aclanthology.org/2026.emnlp-main.1681/) | Local input/citation checks and recursive system tracing | 20tasks,3deep-research systems;50human sentences; independent fixes on50English tasks | Local error rate and share of final errors have different denominators |
| [SciRerankBench](https://aclanthology.org/2026.emnlp-main.2613/) | Reranking relevance and downstream answer-token recall | Five disciplines, abstract synthesis, NC/SSLI/CC, multihop;top100→10;13rerankers | Relevant evidence in top10 and its use by the reader are separate outcomes |


## Routing and early invocation

UniversalRAG derives routing labels from dataset task features, capturing useful modality/granularity distinctions while allowing domain shortcuts. The formal version’s seven paths are None, paragraph, document, table, image, clip and full video, with joint cross-modal selection. Qwen3-VL-2B routing accuracy95.81%ID falls to71.29%OOD. Quality is averaged within modalities before across modalities; EM, F1 and BERTScore retain their own scales. GPT-5 ID average41.68in Table5 and39.26in Table1 remain inconsistent values for comparison purposes.

Its theory assumes sufficiently strong modality bias and specified noise/routing accuracy. Apply that result under those assumptions. Retrieval latency omits some description, encoding, indexing, router training and generation operations. The formal10ID datasets and earlier eight-benchmark preprint retain separate version records.

Speech Stream RAG starts work before an utterance ends. The fixed-interval version creates multiple threads and confirms consistency with the endpoint query; the learned trigger emits a query or NO QUERY, keeps one active thread and learns recovery from injected stale queries. Synthetic AudioCRAG accuracy34.2is close to matched post-trained sequential34.9. Tool post-training supplies much of the quality gain; streaming retains similar quality while hiding waits. In the stated vLLM human-audio configuration, median first-token latency3.16→1.36seconds gives57% reduction.

SLUE-SQA’s−0.68seconds uses recording end as zero and includes human trailing silence/endpoint delay. Remaining spoken qualifications can still change a query. WavRAG uses speech documents while this Stream RAG uses text passages and a different backbone. Preference74.5%over100utterances with two annotators has that evaluation scope. Speech Stream RAG and video StreamRAG retain separate identities.

## Evidence utilization and factual judgment

Critic–Reasoner uses two sequential roles of one model: MASK incorrect answer spans, retain surrounding background, then extract, reason or fall back. Llama IR-QA70.58versus the best same-table baseline44.59is25.99percentage points in that setting. A response passes when EM, F1≥0.7or GPT-4o accepts it, a different scorer from strict EM. CR-QA80.14trails82.62. Its critic and parametric fallback depend on model knowledge; attention concentration and BUR are mechanism proxies. Failed-masking stress cases condition on previously successful masking. A50-example cost sample and3.82second generation duration define bounded comparisons with a distilled DeepSeek reasoning model.

NeuRIT separates localization-guided layer selection from updating individual neurons. Five-task means68.46full,68.20without neuron-only updates and61.77without layer updates place most measured benefit in selected-layer adaptation. EOT followed by relevant-summary training matters; EOT alone can suppress useful information. Test-instance exclusion and retriever replacement controls support the stated setting, while integrated-gradient groups and output/judge scores leave functional decomposition and independent factual truth as separate questions.

## Tracing errors through evidence chains

Agent to Blame tests whether each invocation follows its own inputs and carries citations, then traces confirmed final errors backward through logs. AI-Q’s84.7%coordinator share uses final errors as denominator; its30.9%local coordinator error rate uses coordinator outputs. Replacing outputs with source extracts changes citation recall64.5→69.7; an independent instruction intervention reaches69.6. Each has its own baseline; standard errors describe sampling rather than training-seed variation.

Human checks on50sentences show76%classification agreement, kappa0.62and75%relevant-sentence localization. Evaluation failures remaining after retries are filtered; table cells and underlying source truth lie outside the local check. Role depth and model competence are observational associations. The three-system adapters and recursive pipeline retain their declared coverage.

SciRerankBench uses no-context, semantically similar answerless and counterfactual distractors. Downstream token recall measures completeness and can coexist with verbose or contradictory answers. Abstract synthesis, default model configurations and human-sample/agreement limits bound architecture comparisons. RankGPT has small-sample timing estimates, with no full effectiveness result. Audit collection choice, timing, retained evidence, output grounding, citations and answer metrics at their actual observation levels.

## Method profiles and experimental conditions

### UniversalRAG

[UniversalRAG](https://aclanthology.org/2026.acl-long.177/) — UniversalRAG: Retrieval-Augmented Generation over Corpora of Diverse Modalities and Granularities

Seven routes cover none, passage, document, table, image, clip and complete video, including multilabel combinations. Dataset-task-derived labels train LoRA/BCE routing at threshold 0.8; GPT-5 prompting and ensembles are separate routes. Corpora retain independent encoders; video uses 32 sampled frames, and the reader architecture remains separate from retrieval-space design.

The formal version has ten in-domain and six OOD datasets with three LVLMs. Main Qwen3-VL-2B routing mean 42.40 approaches designated oracle42.45, while route accuracy falls95.81 to 71.29 OOD. Random routing, unified vectors, all-corpus retrieval, modality/granularity and router size are controlled. Means aggregate within then across modalities.

Benchmark-derived labels can encode domain shortcuts rather than per-question optimal evidence. GPT-5 ID scores41.68 in Table5 and 39.26 in Table1 conflict. Theory requires modality-bias/noise and routing-accuracy assumptions. Retrieval latency excludes full training/indexing/generation, and one run is not multiseed uncertainty.

### Stream RAG

[Stream RAG](https://proceedings.mlr.press/v306/arora26a.html) — Stream RAG: Instant and Accurate Spoken Dialogue Systems with Streaming Tool Usage

Fixed-interval queries run in parallel and compare final top-five web/KG results for reuse. A learned trigger reads partial speech and the previous query to emit a query or NO QUERY, keeping one active tool thread. ASR timestamps and LLM pseudo-labels train triggering;10% erroneous histories teach recovery. Complete audio and tool results condition speech output.

Sixteen thousand synthetic TriviaQA utterances adapt the model. AudioCRAG has 1,862 synthetic and 618 human recordings, with SLUE-SQA/CORAL extensions. Qwen-OMNI synthetic accuracy changes11.1 to 34.2, while equally post-trained sequential retrieval is 34.9. With vLLM, human P50 first-token latency changes3.16 to 1.36s. Two annotators evaluate100 human examples, with 74.5% preference.

The negative latency -0.68s is relative to speech end and depends on silence/endpoint detection. Retrieval modalities and backbones vary between baselines. A57% reduction is configuration-specific. Main tools are simulated and conversations single-turn; pronunciation errors and complete real-service cost remain. This is separate from video StreamRAG.

### Critic–Reasoner

[Critic–Reasoner](https://proceedings.mlr.press/v306/chen26et.html) — From Extraction to Deduction: Resolving Functional Misalignment in RAG via a Collaborative Critic-Reasoner Framework

Two serial role prompts produce original text, masked text or empty evidence for extraction, contextual deduction or parametric fallback. Synthetic counterfactual, preservation and negative cases train SFT; DPO combines path rules and answer correctness. A separable-preference KL-regularized optimum motivates the objective without guaranteeing factual critic judgments.

Two main backbones plus a3B extension evaluate six answer-correctness by background-relevance environments, ConFiQA, multi-hop and NQ transfer. Llama IR-QA accuracy changes44.59 to 70.58 versus the best comparison column. Correctness accepts EM or F1 at least0.7 or GPT-4o approval. SFT/DPO, data mix, query-only, overmask and undermask tests are included, with a fifty-example cost comparison against a distilled DeepSeek reasoner.

Critic decisions and parametric fallback depend on model knowledge. Last-layer attention and BUR are proxies, not causal confirmation. CR-QA80.14 falls below best 82.62. Appendix3.82s is this method’s generation time, not a3.82s reduction. Synthetic conflicts and combined acceptance metrics differ from external fact verification.

### NeuRIT

[NeuRIT](https://aclanthology.org/2026.emnlp-main.2083/) — Where Does Robustness Live? Neuron-Guided Adaptation for Retrieval-Augmented Language Models

Twenty-step integrated gradients on 389 HotpotQA training instances probe a binary answerability task under relevant/irrelevant contexts, identifying 100 relevant, thirty shared and 100 irrelevant neurons. An initial stage trains the irrelevant group to emit EOT without evidence; another updates the three densest layers and neuron groups using GPT-4.1-mini relevant summaries. A common evidence-extraction/short-answer prompt is used at inference.

SPLADE retrieves fifty and selects five passages. Llama3-8B and other backbones cover seven QA tasks; mean score is 66.28, or 69.48 with reranking. Randomized probes, stages, layers, neurons and data are ablated. Removing neuron-specific updates changes 68.46 to 68.20; removing layer updates gives 61.77. SPLADE probes transfer to Contriever without remining. Four QA development sets also use a SOLAR-10.7B judge.

The strongest ablation supports layer selection; the entire gain cannot be attributed to changing only 230 neurons. Top ranks/zero scores partly proxy relevance labels. EOT-only training over-suppresses. Answer Match and model judgments are separate from independent fact checks. Probe, teacher-data and tuning costs remain.

### Agent to Blame

[Agent to Blame](https://aclanthology.org/2026.emnlp-main.1681/) — Who is the Agent to Blame? Localizing Faithfulness and Citation Mistakes in Agentic Deep Research

Sentence-level support extraction, literal-span checks and entailment separate hallucinations, use of uncited inputs, uncited outputs and incomplete citations. Source excerpts receive a contextual-support test. The final report is traced recursively through calls using GPT-5-mini judgments; failed evaluations are retried then filtered.

Three open deep-research systems and twenty DeepResearchBench tasks sample at most ten sentences per agent/task. Fifty sentences receive two annotators plus adjudication: category agreement is 76%, kappa 0.62 and relevant-sentence localization 75%. In AI-Q, 84.7% of confirmed final-report errors trace to the coordinator. On fifty English tasks, source-excerpt inputs or citation instructions independently increase recall 64.5 to 69.7/69.6, while RACE is 52.6 to 52.4/52.6; uncertainty is standard error.

Log-based provenance and local support are distinct from intervention-based causal responsibility or world truth. Error shares use confirmed final errors as denominator. Table cells are not audited, and filtering failures may select examples. The two repairs are separate experiments, not additive gains.

### SciRerankBench

[SciRerankBench](https://aclanthology.org/2026.emnlp-main.2613/) — SciRerankBench: Benchmarking Rerankers Towards Scientific Retrieval-Augmented Generation with LLMs

A BGE/Qdrant corpus contains 100k scientific abstracts. T5 generates answers/single-hop questions; shared entities build multi-hop questions. NC mixes five relevant with 95 random cross-domain passages; SSLI/CC mix ninety standard with ten similar-unanswerable or false rewritten passages. Top-100 reranking selects ten reader passages. Ranking labels and answer-token recall have separate denominators.

About 5.5k synthetic question/context/answer items cover five disciplines, thirteen rerankers and multiple reader families. Three runs on four A100s report Recall@5/10, AP/MRR and generation-token recall. No-context, original-retrieval and reranked conditions cover three distractions. Three scientific annotators assess fluency, consistency and interference. RankGPT timing is estimated from a small subset, not full evaluation.

Synthetic abstracts and constructed pools differ from real scientific-user traffic. Low factual ratings of SSLI suggest the distractor category is not purely logical irrelevance. Answer-token recall can reward verbosity and does not establish overall factual correctness. Human sample size/agreement and complete tool/generation costs are insufficiently specified.

