[Papers](../README.md)

# Retrieval selection, training feedback and contribution attribution

Similar-document retrieval, answer-helpful evidence selection, model dependence on a sentence and factual correctness are distinct targets. Starting from DPR's indexable representations, this comparison examines compression, search policies, distraction resistance, graph benchmarks and visual-cultural retrieval. Formal conference identity and the scientific body version remain separate.

## Intervention and feedback source

| Work | Object changed | Training or selection feedback | Main evaluation | Interpretation conditions |
| --- | --- | --- | --- | --- |
| [DPR](https://aclanthology.org/2020.emnlp-main.550/) | Query/passage dual encoders and a separate span reader | Positive QA pairs, in-batch negatives and BM25 hard negatives | Top-k hits and answer EM on five QA datasets; negative/sample-count ablations | Answer-string hits do not validate evidence truth; the extractive reader differs from free generation; SQuAD does not benefit |
| [OSCAR](https://arxiv.org/abs/2504.07109v2) | Online query-aware soft-token compression and optional reranking | Uncompressed teacher answers and reference reranker scores; compressor/reader joint training | Six QA tasks, answer containment, model judgments, pairwise comparisons, compression and FLOPs | Teacher supervision and backbone adaptation remain requirements; standard-input FLOPs differ from complete wall-clock service |
| [HybridDeepSearcher](https://arxiv.org/abs/2508.19113v3) | Parallel queries and sequential reasoning | SFT on final-correct hybrid traces, without RL | Five search-QA tasks, accuracy/turn AUC, API curves, coverage and summarizer ablations | A turn can contain multiple calls; low-call budgets can hurt; BrowseComp results use subsets |
| [Knowledgeable-R1](https://arxiv.org/abs/2506.05154v4) | Parametric/context answer policy and relative advantage | Gold correctness; re-score the same no-context trajectory with context | Five distraction settings, full-set/PK-answerable EM, three objectives and beta ablations | Supplied benchmark contexts replace full-corpus retrieval; parametric knowledge can be false or stale |
| [GraphRAG-Bench](https://arxiv.org/abs/2506.05690v1) | Corpus, logic and task complexity | GPT-generated ontology, evidence and questions with filtering | Two corpora, four tasks, retrieval/generation scores, graph statistics and tokens | A graph does not establish relational truth; v1 formulas/budgets do not support unqualified cross-version rankings |
| [WebSeer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ad922aa85d4027ff3502e8e5f406e828-Abstract-Conference.html) | Multi-tool search and correction | Gold-filtered SFT reflections; repeated RL submissions receive gold-token F1 | Single-final-answer accuracy, tool calls, scale/warm-start/submission ablations | Training and inference feedback differ; alternate prompts on one backbone are not an independent truth verifier |
| [LDAR](https://arxiv.org/abs/2509.21865v2) | Continuous quantile band over similarity-ranked passages | Frozen-reader answer correctness and lightweight policy gradients | LaRA/HELMET transfer, quality, tokens, complete latency and amortization | Score-only input still needs training; a contiguous band cannot select arbitrary complementary evidence; hallucination-task training is excluded |
| [ARC-JSD](https://arxiv.org/abs/2505.16415v5) | Sentence-deletion distribution attribution and internal-component interventions | JSD for a fixed answer under full/deleted context, without additional fine-tuning | Top-one annotated-sentence overlap, compute and activation ablations | Dependence differs from truth; logits/internal access and repeated forwards are required; multi-hop evidence needs joint analysis |
| [RAVENEA](https://arxiv.org/abs/2505.14462v2) | Cultural image/document retrieval and tasks | Human relevance labels on three dimensions, classification/ranking and score regularization | MRR, precision, nDCG, MC accuracy, caption/RegionScore and human ratings | Country-name mentions do not establish cultural correctness; eight-country English-Wikipedia coverage is bounded |

## Measure similarity, utility and truth separately

DPR places likely answer-bearing content into a precomputable vector space for large-corpus search. It does not adjudicate between new evidence and stale model knowledge. Its main top-k metric counts a question as a hit when at least one retrieved passage contains an answer span; it is not passage precision. SQuAD degradation illustrates the effect of data construction on dense-versus-sparse retrieval.

LDAR learns which passage bands help a particular reader answer correctly. Similarity distributions can reflect distraction sensitivity while leaving equally scored, factually opposed sentences indistinguishable. The reward optimizes answer correctness; token reductions are observations. Restricting actions to a continuous quantile band reduces complexity but may exclude optimal discontinuous evidence sets. Training on unanswerable tasks induces a refusal shortcut, so that task instead uses zero-shot evaluation of the Location model.

Knowledgeable-R1 compares context and no-context generation. RPK re-scores the same PK token sequence with context rather than generating an independent trajectory. This differs from [CK-PLUG](paper-notes.md#ck-plug). Experiments use supplied benchmark contexts and do not test improved corpus retrieval. Questions already answered correctly by a query-only model favor parametric knowledge and should remain separate from whole-set results when discussing factual updates.

## Search topology and training credit

HybridDeepSearcher learns hybrid parallel/sequential search through SFT under its reported conditions. Training retains final-correct trajectories that may contain intermediate errors followed by recovery. This does not independently validate each action. WebSeer instead supplies gold-token-F1 feedback within multi-submission training, while evaluation accepts one final answer. Feedback permissions, backbones, external summarizers and tools differ; a final score cannot establish a general RL-versus-SFT ordering.

A budget comparison should fix total search-API calls, summarizer and answer-token budget before plotting quality. Hybrid turns may contain parallel queries; WebSeer tool calls also include webpage reading, execution and submissions. These units cannot be exchanged one-for-one. Hybrid BrowseComp-dagger contains 150 questions solvable by o3 within five minutes; the project also shows BrowseComp-50. Neither is the full benchmark.

## Compression and attribution address different questions

OSCAR supplies generator-readable soft tokens. Its online compression belongs alongside generation cost. Compression-plus-generation FLOPs under a standard input support a compute comparison; retrieval, batching, memory and output length affect complete latency. Shared-forward reranking can save work when the original pipeline otherwise runs a comparable reranker at matched quality.

ARC-JSD deletes a sentence and observes the fixed answer distribution. An influential sentence can be wrong; redundant evidence can make single deletions appear unimportant. The method avoids additional fine-tuning/backpropagation while still requiring repeated forwards, so a text-only black-box API cannot directly supply its inputs. Component-activation ablations add intervention evidence beyond a correlation plot. The single-model, 200-example gating demonstration and Table 4 hallucination denominator remain insufficiently specified for a general correction guarantee.

## Audit benchmark construction

GraphRAG-Bench separates two corpora, four tasks and retrieval/generation metrics, helping study when graph construction is useful. GPT ontologies can contain errors, and graph-generated questions may favor similar structures. Its v1 appendix writes FC as 2TP/(TP+FP+FN), which can exceed one. The pinned implementation instead uses standard F-beta blended with semantic similarity. The textual formula therefore does not identify the actual table algorithm. Context Relevance code calls the same prompt twice and averages normalized valid scores; these calls are not statistically independent observations. Paper tables and the checked code version remain unaligned, so task trends are retained without merging cross-version numerical rankings. GraphRAG-Bench and TopoGraphRAG-Bench are different works.

RAVENEA provides human cultural relevance labels and separates retrieval from downstream tasks. RegionScore checks whether the correct country/name appears; listing more country names can raise it without correct attributes. The v2 body evaluates seventeen VLMs, caption human comparisons cover fourteen, and abstract/formal-page fifteen is another count. Data-quality kappa 0.83 and thirty-example caption-preference recheck kappa 0.595 measure different tasks. Equation 5 regularizes image/text similarity scores without directly computing pairwise document-vector diversity.

## Conditions for a combined system

A matched combined-system test needs common context/tool access, separate answer/evidence metrics, explicit training feedback and complete budgets. Existing studies show these choices can change conclusions. Sustained performance of their combination remains an additional empirical question.

[Papers](../README.md) · [Structured index](../data/papers.json) · [Video evidence](../README.md#video-speech-and-streaming-evidence)

Implementation/formula comparisons and metric definitions are described in the [benchmark and budget matrix](benchmarks.md).
