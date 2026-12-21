[Papers](../README.md)

# Reflection, sufficiency and conflict: when to retrieve and how to answer

Continuing retrieval, evidence support, conflict between sources and long-answer coverage are different decisions. Self-RAG, CWM, RioRAG and CoMMA supply reflection, prompt control, information coverage and memory-version handling at these respective levels.

| Work | Controlled object | Feedback and deployment access | Output or evaluation unit | Interpretation boundary |
| --- | --- | --- | --- | --- |
| [Self-RAG](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html) | Retrieval/relevance/support/utility tokens and segmented beam search | GPT-4 labels, critic and150k augmented supervision; inference uses learned reflection | Six-task answer hits, FactScore and citation precision/recall | Learned judgments;50k ablation differs from150k main training |
| [CWM](https://aclanthology.org/2026.findings-emnlp.56/) | Self-PPL-guided keyword embedding scaling/direction | No parameter training; white-box probabilities/embeddings; triggered gold context | 100questions per set; hyperparameter Best/AVG; three complete-pipeline calls | Ideal evidence access differs from live retrieval; Qwen retrieves100% |
| [RioRAG](https://aclanthology.org/2026.acl-long.612/) | GRPO coverage reward and final-answer length decay | ELI5 questions without human training answers; model-extracted/merged web nuggets | Fact recall/density and RAGChecker | Nugget provenance, source truth and completeness are separate; domain/subset scope uncertain |
| [CoMMA](https://aclanthology.org/2026.aacl-long.88/) | Version clusters, intent and four answer modes | Heuristics then optional LLM; stored memory stays intact | Answerable-question lexical scores, all-question actions and conflict objects | Oracle sessions, one backbone/run; structured-conflict F1 is5.3 |


## Retrieval frequency and knowledge

Self-RAG’s threshold controls retrieval frequency, with PopQA more sensitive to reduced retrieval than PubHealth. CWM uses question perplexity as a control signal. Low perplexity can accompany a recently changed fact; unfamiliar wording can raise perplexity while leaving the underlying answer unchanged. Its full procedure includes module choice, meta-prompting and answer generation. The single Self-PPL forward pass measures one component of that procedure.

## Training feedback and reward semantics

Self-RAG uses supervised reflection-token learning. RioRAG removes human answer labels from training, while extraction, deduplication and coverage assessment still depend on models. Traceable nuggets make rewards inspectable; web errors, omitted claims and conflict merging can enter the target list. Verify both the original source and the nugget-to-source mapping when using coverage as a training signal.

RioRAG’s information density divides fact count by answer length. Values138.8 or224.6 retain that scale. Serial reward evaluation takes2.32s versus1.19s for a generative reward; parallel/asynchronous figures depend on execution choices. Length decay applies to the final answer, so total reasoning tokens and wall-clock cost require direct measurement.

## Missing evidence and conflicting versions

CoMMA controls different versions of the same entity-slot according to question intent. A current-state question can adopt a correction, a historical question can preserve an earlier value, and a source question can explain who said what and when. Additional retrieval addresses missing information; intent and provenance govern which version answers the question. Action evaluation merges direct and qualified responses into answer, leaving qualification quality as a separate outcome.

The50-question conflict diagnostic gives answer F1 57.2, while structured-conflict F1 is5.3 and overwrite EM31.3 exceeds CoMMA27.1. Both methods reach95 on the20-case external diagnostic. Baselines returning no structured conflict object have a different output interface from the explicit conflict scorer. These settings support bounded read-time control claims; larger-history retrieval and write-time maintenance need their own comparisons.

## Hyperparameters, uncertainty and endpoints

CWM’s Best denotes the highest hyperparameter setting and AVG averages settings. Seed uncertainty needs repeated runs with fixed settings. Qwen’s100% retrieval rate describes a configuration that performs retrieval throughout. Evaluate retrieval utility, incorrect stopping, redundant calls, answer quality and full cost together, using the same evidence permissions and final-answer scorer.

## Method profiles and experimental conditions

### Self-RAG

[Self-RAG](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html) — Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection

GPT-4 labels retrieval, relevance, support and utility. A distilled 7B critic augments 150k instruction pairs offline. Llama2-7B/13B learns text and reflection tokens with next-token loss while masking retrieved-text loss. Retrieve-probability thresholds trigger retrieval; parallel document continuations and segment beam 2 combine relevance/support/utility scores with adjustable weights.

Six tasks cover long-tail PopQA 1,399, Trivia 11,313, PubHealth, ARC, Bio and ASQA.13B PopQA 55.8/Trivia 69.3 use gold-substring hits. ASQA citation precision/recall 70.3/71.3 compare with Ret-ChatGPT65.1/76.6. Default five documents sometimes add five web pages. In50k ablations, removing the critic changes ASQA str-em 32.1 to 18.1; greater support weight improves citation precision while reducing MAUVE.

GPT-4 and critic outputs supply supervision. Citation support remains separate from external factual truth and unsupported outputs remain. Multi-segment/document beams add compute; lowering retrieval particularly harms PopQA. Task-specific corpora and search access must be matched, and 50k ablations have a different training scale from 150k main results.

### CWM

[CWM](https://aclanthology.org/2026.findings-emnlp.56/) — CWM: Controllable White-Box Meta-Prompting for Adaptive Retrieval-Augmented Generation and Reasoning Ability

Pre-generation NLL/Self-PPL maps through three thresholds and smoothed pieces to a signed control. Retrieval-keyword spans receive scaling and orthogonal-direction changes to avoid normalization cancellation. A subset of forty atomic modules forms the meta-prompt. No training is required, but logits and embeddings need white-box access.

HotpotQA, MuSiQue and StrategyQA each use 100 questions with GPT-oss20B, Qwen3-14B and Llama3.1-8B. Triggered methods receive identical gold contexts. Qwen Hotpot best/mean F1 is 84.96/84.26 versus direct gold-context81.95; Qwen retrieves100% on all three sets. The complete workflow makes three generation calls. Hotpot time36.23s versus Self-Discover37.34 uses neither vLLM nor FlashAttention. BBH/T4D/MATH500 are additional tests.

Gold-context routing is distinct from real end-to-end retrieval. Best/AVG summarize hyperparameter settings, not independent training seeds. A Self-PPL forward is only one component of the pipeline. Familiar-looking fresh questions may still need evidence. Router saturation exposes model dependence; text-only black-box APIs lack required access.

### RioRAG

[RioRAG](https://aclanthology.org/2026.acl-long.612/) — Reinforced Informativeness Optimization for Long-Form Retrieval-Augmented Generation

Ten thousand ELI5 questions are retained while human answers are discarded. Extract extracts page nuggets and MergeCluster deduplicates them while retaining stances. GRPO rewards the fraction covered by the final answer and exponentially penalizes its length; reasoning tokens are outside that length penalty.

Qwen2.5-1.5B, 7B and 14B support initialization analyses. Across eight LongFact categories, mean factual recall/information density is 72.8/138.8 versus 63.2/119.7 for SFT Gopher. RAGChecker reports factual recall 66.3, information density 224.6 and faithfulness 58.2. Reward, decomposition, length and off-policy ablations are included. Serial reward time is 2.32 seconds versus 1.19 for a generation judge; parallel and asynchronous variants are 0.98 and 0.72 seconds.

LLM-derived nuggets can contain errors and are not a count of independent sources. Information density is a facts-per-length measure, not a percentage. The text describes ten RAGChecker domains while appendix results show four subsets, and some metric definitions remain unclear. Hardware, seeds and future-tense implementation wording leave reproduction details incomplete.

### CoMMA

[CoMMA](https://aclanthology.org/2026.aacl-long.88/) — CoMMA: Conflict-Aware Read-Time Control for Conversational Memory QA

Retrieved turns yield entity-slot-value claims with time/source metadata and conflict clusters. Current/historical/source intent guides correction, temporal and speaker heuristics, then optional LLM resolution. The system returns an action and conflict trace without overwriting stored memory.

LongMemEval-Oracle first narrows500 questions to gold-evidence sessions, then retrieves five turns. A single GPT-4.1-mini run has EM/F1 29.8/48.8 versus full-context28.4/44.7 and action accuracy 87/79.2. Fifty conflict-focused questions give F1 57.2 but structured-conflict F1 5.3; overwrite EM 31.3 exceeds 27.1. On twenty FactConsolidation cases both reach95.

Oracle-session preselection differs from full-history retrieval. One backbone/run and small diagnostics limit uncertainty claims; MemR3-style is a local approximation. Lexical metrics count answerable questions while action accuracy counts all, merging direct/qualified as answer. Zero structured-conflict output from baselines does not establish no implicit conflict handling.

