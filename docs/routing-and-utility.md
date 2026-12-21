[Papers](../README.md)

# From relevance to routing utility: supervision, selection and credit

Retrieval utility is conditional on a generator, history state and budget. These nine studies update a retriever, choose retrievers, allocate samples or shape outcome reward. Their scores belong to those levels of control.

| Work | Optimized object / visible feedback | Supported comparison | Boundary |
| --- | --- | --- | --- |
| [ARK](https://aclanthology.org/2026.acl-long.371/) | Answer-likelihood positives and KG curriculum for retriever learning | Ten tasks; curriculum/scoring ablations; inference without KG | Training uses answers and a graph; some reader transfers regress |
| [Agentic-R](https://aclanthology.org/2026.findings-acl.785/) | Original question/subquery, relevance and replaced-evidence agent continuation | Seven QA tasks, dual-signal ablation and cross-agent tests | Gold answers label construction; continuation success depends on the current agent |
| [R³AG](https://aclanthology.org/2026.acl-long.939/) | Dual capability channels and identity tokens for eight retrievers plus no retrieval | EM/F1, channel ablations and reader transfer | New identity tokens need learned capabilities; fixed-best reference differs from per-query oracle |
| [Retriever Portfolios](https://proceedings.mlr.press/v306/stouras26a.html) | Submodular best-member coverage offline, top-t routing online | Coverage oracle, actual routed EM and matched-document controls | Approximation guarantee concerns coverage; routing/judge errors are separate |
| [DF-RAG](https://aclanthology.org/2026.findings-eacl.150/) | Query-plan support scores choose gMMR diversity | Three word budgets, two LLMs and five QA tasks | Ten candidate LLM evaluations cost resources; single runs and local regressions |
| [Eval-RAR](https://aclanthology.org/2026.findings-acl.189/) | 0.1gold-answer-substring reward when the final answer is wrong | Explicit evaluation and reward-removal training ablations | Substring presence does not measure step logic or causal contribution |
| [RANGER](https://arxiv.org/abs/2610.28010) | Target-edge-masked graph navigation and a terminal mentor | Matched triple budgets, policy/mentor ablations and hybrid retrieval | One semantic trajectory reward differs from edge-level labels |
| [ReCon](https://arxiv.org/abs/2611.35803) | Mean absolute advantage by conflict type and failed-branch sampling | Matched maximum rollouts and selected three-seed comparisons | Absolute advantage is a proxy; equal rollout limits leave token/time differences |
| [ACARe](https://arxiv.org/abs/2610.35840) | Yes-minus-no reranking conditioned on objective and reasoning | Multiple agents, input controls and answer-generation transfer | Input conditioning and fine-tuning effects separate; reranking-service cost excluded |


## Conditions under which utility is learned

ARK uses answer-conditioned likelihood for a single passage, aligning positives with answer use. Agentic-R expands the condition to the original question, current subquery and subsequent agent trajectory. Its labels inherit the agent’s competence, sampling variation and training-time gold access. GAC’s relevance-prioritized ordering remains a useful mechanism whose causal contribution requires controlled interventions. ARK’s KG serves training; RANGER’s graph is the online action space, with different construction and query costs.

R³AG encodes retriever identity as learned capability tokens. Appendix B specifies dedicated tokens without textual retriever descriptions or example outputs. Adding a token to the architecture and learning a useful new capability are separate steps. Cross-generator Table5 average EM40.82 trails fixed-best41.27, showing a transfer boundary. Portfolios first selects complementary retrievers, then incurs online choice errors.

## Three oracle definitions

R³AG’s Oracle Single Best fixes one retriever for an entire dataset. DF-RAG’s oracle scans lambda for each question using the gold answer and selects maximal F1. Portfolios’ coverage curve takes the best support score within a combination for each query. These are respectively a fixed-policy reference, gold-assisted parameter search and combination-coverage upper bound. DF-RAG’s91.3% gap closure concerns a particular setting and scale.

Portfolios’1−1/e guarantee applies to best-member coverage under assumptions including bounded scores, finite candidates and IID sampling. Online routing and judge selection among answers add two error sources. Its efficiency figure restricts candidates to the same MPNet/Vendi pool, whereas the main table’s largest combination is heterogeneous. Report coverage benefit, routing loss and answer-selection loss separately.

## Process text, terminal reward and resource allocation

Eval-RAR checks whether concatenated evaluation text contains any gold answer, adding0.1only when the final answer is incorrect. Step entailment and the correctness of a stated knowledge gap need separate checks. More searches and longer responses at training end show changed behavior; necessity and cost require matched controls. Main-table baselines imported from prior papers retain their training-budget differences.

RANGER’s mentor evaluates the completed path once. ReCon changes training allocation using mean absolute advantage within conflict types, then branches from entropy shifts in failed trajectories. Absolute values matter: signed averages would cancel. All-success or all-failure groups can still have zero advantage variation, bounding this competence proxy.

## Cost and transfer

ReCon Appendix F reports8.6hours versus GRPO7.3hours, a17.8% increase for7B training. Appendix I retains gains with at most eight rollouts per question. Equal rollout ceilings leave token counts, shared-prefix computation and time as separate budgets. Appendix H reruns two close comparisons, defining the scope of its multi-seed evidence.

ACARe’s BCP control compares55.9answer accuracy for an input-matched base reranker with57.6after fine-tuning; the1.7point difference misses corrected significance. Some gain comes from supplying the original objective and reasoning. Reported cost counts agent API usage and explicitly excludes retrieval/reranking services. Fewer searches relative to a base reranker can coexist with higher cost relative to no reranking.

DF-RAG performs training-free online set selection, Portfolios amortizes some choice offline, and R³AG trains a separate router. Evaluate offline labeling/training/indexing and online candidate scoring, retrieval, generation and judging with independent budgets. Test unseen queries, unseen retrievers and changed generators separately.

## Method profiles and experimental conditions

### ARK

[ARK](https://aclanthology.org/2026.acl-long.371/) — ARK: Answer-Centric Retriever Tuning via KG-augmented Curriculum Learning

Finance and Legal each supply 200 seed QA pairs. Answer entities seed personalized PageRank on an LLM-extracted graph; score gaps define subgraphs that generate answer-preserving questions and hard negatives. Forward answer likelihood, reverse question likelihood and embedding similarity select positives. Qwen3-Embedding-0.6B learns in-batch, easier graph-augmented and harder graph-augmented negatives sequentially. Inference does not query the graph.

Five LongBench tasks and five unseen UltraDomain domains use a Mistral-7B-v0.2 reader, 512-token chunks and five passages, with F1 and GPT-4.1 pairwise preference. Positive-scoring, curriculum-order, graph-augmentation and reader-transfer ablations are included. With a Llama reader, NarrativeQA declines from 17.70 to 15.04.

Offline extraction, augmentation, answer labels and tuning remain costs. Conditional likelihood is an answer-alignment proxy, not sufficient-evidence verification. Training uses gold answers. MuSiQue/2Wiki are not best against every baseline, and transfer gains can reverse.

### Agentic-R

[Agentic-R](https://aclanthology.org/2026.findings-acl.785/) — Agentic-R: Learning to Retrieve for Agentic Search

Retriever input concatenates the original question and current subquery. A 72B model rates top-20 relevance; each candidate replaces current evidence before a fixed agent continues to produce a GAC success signal. GAC takes priority over relevance when selecting successful positives with relevance at least 60, using sixteen contrastive items. PPO agent training with a fixed retriever alternates with retriever updates for two rounds.

TriviaQA/HotpotQA training, 2018 Wikipedia, E5 initialization and a Qwen2.5-7B agent allow five searches with three passages each. Seven-set mean EM is 45.0 versus REPLUG 41.78. Original-question inputs, relevance/GAC, alternation count and transfer to fixed other agents are tested. More alternation does not keep improving results.

Label construction uses complete trajectories and final gold answers to infer subanswers, followed by costly agent reruns. GAC is continuation success under a particular agent, with additional conditions needed for a causal marginal-contribution interpretation. Some OOD tasks do not improve over the original retriever.

### R³AG

[R³AG](https://aclanthology.org/2026.acl-long.939/) — R^3AG: Retriever Routing for Retrieval-Augmented Generation

Eight retrievers, comprising BM25 and seven dense models, plus a null option receive learned IDs. Separate contrastive encoders learn retrieval-quality and generation-utility signals. These encoders are frozen while query-conditioned multi-head attention learns to combine signals for routing.

TriviaQA, NQ and HotpotQA use 2018 Wikipedia, Llama-3-8B, five passages and 2,048 context tokens. Mean EM/F1 is 43.06/53.86. MHA, retrieval-quality and generation-utility ablations, null rates and weights examine the route. With a Qwen3-8B reader, EM 40.82 is below the best fixed retriever’s 41.27.

Oracle Single Best selects a single retriever for a dataset, not separately for each question. Learned IDs lack natural-language descriptions; a new token needs training, so these results do not establish zero-shot routing to an unseen retriever. Multiple indexes and supervised utility labels add cost, and reader transfer does not always beat the best fixed option.

### Retriever Portfolios

[Retriever Portfolios](https://proceedings.mlr.press/v306/stouras26a.html) — Retriever Portfolios: A Principled Approach to Adaptive RAG

A training question-by-configuration score matrix defines expected best-member utility. Greedy selection under a cardinality limit has a bounded-IID approximation and concentration analysis. A query-embedding router selects top-t members; each generates an answer and a judge chooses among them. The candidate pool has 360 MPNet/E5 diversity-sampling, Vendi and entity-graph configurations. The router uses a frozen Flan-T5-large text encoder fused with cached MPNet/E5 query embeddings.

HotpotQA, 2Wiki, TriviaQA and MuSiQue use 512-token chunks, 50-token overlap and four passages. Gemma3-27B and Llama3.1-70B comparisons separate oracle portfolio coverage from realized answer EM. Longer-context fixed-retriever controls, random/fixed/oracle routing and top-t ablations are included. The efficiency figure uses an MPNet/Vendi-only pool, narrower than the main heterogeneous pool.

The approximation guarantee concerns the best portfolio member; router and judge errors remain. Constructing the full score matrix, storing multiple indexes and generating top-t answers add cost. Efficiency of the restricted pool cannot be assigned to the full pool. Operating-point selection by mean EM needs an independent validation split.

### DF-RAG

[DF-RAG](https://aclanthology.org/2026.findings-eacl.150/) — DF-RAG: Query-Aware Diversity for Retrieval-Augmented Generation

gMMR combines query relevance with normalized geometric distance from the selected-chunk centroid, greedily taking five chunks. A Planner decomposes the query and an Evaluator scores each set0–5 per plan item. Ten lambda values from .1 to 1 are compared, with median-lambda tie-breaking. The IC variant also injects the plan and evaluator’s short answer.

Four LongBench tasks and InfinityBench En.QA use Llama 3.3-70B/Qwen 2.5-72B,500/1,000/1,500-word contexts and single-run F1. Gold-selected Oracle lambda, dataset-fixed best lambda and online DF-RAG are distinct. RAPTOR/LongRAG/HippoRAG are compared. At 1,000 words Qwen MuSiQue 28.8 is below vanilla 31.9; IC can also regress.

LLM support evaluation of ten evidence sets adds calls. Gold oracle scores use privileged access, and fixed-lambda selection needs test-tuning isolation checks. Supporting a plan leaves plan correctness open. Single runs and memory-failed baselines limit uncertainty and coverage.

### Eval-RAR

[Eval-RAR](https://aclanthology.org/2026.findings-acl.189/) — Eval-RAR: Evaluation-Driven Retrieval-Augmented Reasoning via Reinforcement Learning

Search-then-Evaluate describes available evidence and gaps. GRPO masks retrieved tokens. Reval is 0.1 when any gold-answer string occurs in the concatenation of evaluation texts, otherwise zero. A correct final answer receives the answer reward; only a wrong final answer receives Reval.

Qwen2.5-3B Base/Instruct train for 200 steps on NQ and HotpotQA with E5-base over 2018 Wikipedia and top-three retrieval. Seven QA datasets report EM. Base mean EM is 0.413 versus the included AutoRefine-Base value 0.405; removing evaluation reward gives 0.360. Figure 3 shows about 2.25 searches and growing responses late in training.

String hits do not verify step logic, source entailment or causal contribution. Gold answers remain supervision. Main baselines reuse Search-R1/AutoRefine literature numbers, so they are not a uniformly rerun experiment. Longer responses and search-count changes do not establish lower total cost.

### RANGER

[RANGER](https://arxiv.org/abs/2610.28010) — RANGER: Retrieval Agent for Navigating Graphs with Semantic Evaluation Rewards

Corpus entities/relations define self-supervised navigation tasks with the direct target edge removed. Starts include entities or two-to-five-hop neighbors; actions include forward/reverse edges, virtual semantic edges and END. Fixed sentence vectors and a small transformer train from scratch with GRPO and no KL reference. An LLM mentor scores the terminal path 0/.5/1 once; target-entity heuristics and cosine shaping provide separate signals.

The first 150 questions from HotpotQA/TriviaQA/DiaASQ use a24B mentor/reader and a larger independent judge. Decomposed queries launch parallel paths, whose triples are embedding-ranked under a total budget. PPO/heuristic rewards and 8/24/128B mentors are compared. Hotpot independent semantic score is.697 versus Water Circles.673; hybrid retrieval reaches.810, reported separately.

Terminal mentor feedback leaves per-edge causal credit unresolved. The graph contains training facts and some masked-edge targets become unreachable. Self-supervision still uses an LLM mentor. Fixed triples leave training/generation costs unequal. The IEEE2017 footer/DOI is a template; formal publication remains unconfirmed and the work stays an arXiv preprint.

### ReCon

[ReCon](https://arxiv.org/abs/2611.35803) — ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts

Mean absolute GRPO advantages are tracked for IC/CM separately. Imbalance prioritizes recent weak-category failures; trajectory entropy and gold-versus-wrong-answer conditional probability select correctable paths, with continuations at entropy jumps. Answer correctness rewards train a shared mixture, concentrating extra samples on failures.

ConflictBANK training transfers to RAMDocs and counterfactual Hotpot/2Wiki with Qwen 2.5-3B/7B and Llama 3.1-8B. Subcategory F1 and whole-set micro use separate denominators. Main7B F1 is 82.75 versus GRPO 76.59, training 8.6h versus 7.3h. AppendixH partially reruns three seeds; AppendixI matches at most 8B rollouts/step and gives 82.43. KCR remains slightly higher on IC.

Mean absolute advantage is a training-signal proxy; all-correct and all-wrong groups can both produce zero. Conflict labels and gold answers are required for closeness. Maximum rollout equality leaves token/runtime costs distinct. Three-seed reruns cover two close comparisons, leaving other main-table uncertainty separate.

### ACARe

[ACARe](https://arxiv.org/abs/2610.35840) — ACARE: Agent-Context-Aware Reranker for Iterative Search

Qwen3-Reranker-4B uses yes-minus-no logits and listwise contrastive training with one positive and seven negatives. Subqueries are always retained; original goals and current reasoning each receive.5 dropout for four input modes. DR-Synth expands to 16,601 trajectories, with gold support/answer-oracle labels and original-question-grouped validation. Training/inference lengths are 5,120/8,192 tokens.

BCP, BRIGHT, TRQA and five LLM families usually rerank top 100to10 across at least five runs. BCP same-checkpoint nDCG rises from subquery-only 70.8 to full-context 72.6. Piika has 57 questions and six large-corpus runs; Luna answer 71.1 matches the original 4B while precision rises. A200-question same-context control improves 55.9 to 57.6, but 1.7 points fails multiplicity-corrected significance.

Context-input benefits and fine-tuning benefits need separate comparisons. Same-checkpoint input ablations leave training-context effects unresolved. Reported API fees exclude retrieval/reranking services, and both rerankers are slower than no reranker. Fixed corpora and oracle-labeled training limit transfer to live web or inaccessible reasoning.

