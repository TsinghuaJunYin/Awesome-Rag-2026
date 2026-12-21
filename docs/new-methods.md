[Papers](../README.md)

# Retrieval control, evidence auditing and abstract trees

## GRIP

[Retrieval as Generation: A Unified Framework with Self-Triggered Information Planning](https://aclanthology.org/2026.acl-long.196/) · ACL 2026 · [PDF](https://aclanthology.org/2026.acl-long.196.pdf)

**Mechanism：** GRIP expresses retrieval triggering, query reformulation and termination through four control tokens within generation, learned with structured SFT followed by DAPO.

**Method：** RETRIEVE/INTERMEDIARY continue evidence acquisition; ANSWER/SOLVED complete the response. The retriever remains external. TriviaQA/NQ provide 40,000 SFT and 5,000 RL examples; BLEU answer rewards combine with control-token rewards. Default inference permits three rounds with BM25 top-3 per round.

**Experiments and protocol：** LLaMA3-8B main and Qwen2.5-7B supplementary experiments cover five QA tasks. EM, mean ROUGE-1/2/L and token F1 form fifteen equally weighted cells in Avg.Score. Table 1 reports 41.0 for GRIP, 40.7 without RL and 37.0 for InstructRAG, averaged across three seeds.

**Comparison conditions：** Tokenized actions expose decisions while sufficiency remains learned. Full-parameter SFT uses eight epochs/eight A800s, with teacher and RL costs additional. PopQA/NQ contain small EM–F1 ordering inconsistencies that require scorer/table-version checks; those cells are not used here for exact rankings. RL gains vary by dataset.

## CRAFT

[Does Faithfulness-Guided Alignment Hurt Accuracy? Unlocking Accurate and Faithful Post-Retrieval Reasoning](https://aclanthology.org/2026.emnlp-main.1447/) · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1447.pdf)

**Mechanism：** CRAFT structures post-retrieval responses into plan, gold_docs, reason and answer fields and trains them with format, citation, answer and semantic-audit rewards.

**Method：** GRPO trains Qwen2.5 policies from 0.5B to 7B. The model predicts its gold_docs field, compared with labelled supporting documents for reward. Qwen3-30B-A3B checks plan adherence, citation boundaries, answer entailment and grounding. Training averages component checks; evaluation uses a separate overall verdict.

**Experiments and protocol：** Each template uses 20,000 training examples: 10,000 MuSiQue, 5,000 HotpotQA and 5,000 2Wiki. Each dataset has 1,000 test questions evaluated ten times. The 7B main-table EM values are 53.13/64.06/78.23; Faithfulness is 83.87/96.31/96.79. Two annotators audit 500 MuSiQue traces, with 93.0% macro agreement and mean kappa 0.78.

**Comparison conditions：** The study fixes retrieved evidence, ordering and search policy. Faithfulness is an operational audit criterion; the shared training/evaluation judge can induce correlated judgments despite human checks. The 0.5B model stays near the accuracy floor. Release-level train/test isolation needs checking; ten evaluations are repeated measurements of 1,000 questions.

## Ψ-RAG

[Hierarchical Abstract Tree for Cross-Document Retrieval Augmented Generation](https://proceedings.mlr.press/v306/zhao26bk.html) · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26bk/zhao26bk.pdf)

**Mechanism：** Psi-RAG builds abstract trees by similarity-ranked merging/collapse and combines tree retrieval, BM25 and an iterative answering agent for cross-document evidence.

**Method：** A pairwise chunk-similarity matrix drives merging, depth-aware collapse and rebalancing. Abstract nodes contain summaries or keywords. Top-down retrieval and an agent's query reformulation support repeated retrieval; a reranker or RRF fuses tree and lexical results. Summarization disables iteration and the sparse index.

**Experiments and protocol：** Qwen3-Embedding-8B, Llama3.3-70B abstraction/answering and Qwen3-Reranker-8B. Five QA datasets use 1,000 sampled questions each; MultiHop-RAG uses its first 1,000. Narrative tests select ten documents and the first 100 LongBook documents; QMSum/WCEP test summarization. Summary-tree mean F1 is 62.77 versus RAPTOR 36.69 and HippoRAG 2 at 55.41 in Table 2.

**Comparison conditions：** Pairwise similarities/sorting, 70B abstraction and agent rounds incur separate costs. Retrieval settings vary by task. Table 2's BM25 mean EM is printed as 23.55 while its six cells average 30.05; that aggregate is excluded from comparisons here. Finite corpora and two-dimensional visualizations do not establish universal distribution optimality.

## DeepControl

[Adaptive Information Control for Search-Augmented LLM Reasoning](https://aclanthology.org/2026.findings-emnlp.52/) · Findings of EMNLP 2026 · [PDF](https://aclanthology.org/2026.findings-emnlp.52.pdf)

**Mechanism：** DeepControl monitors novelty and task utility to control both search continuation and evidence granularity, then anneals away external intervention.

**Method：** Training scores hierarchical leaves and traces their ancestors to guide selective expansion. Repeated low utility triggers stopping; high utility plus a low gold-answer score can force one further search. Controlled-rollout probability anneals through 0.9/0.5/0.2/0. PPO is primary and GRPO is tested separately; final inference has no controller.

**Experiments and protocol：** 2018 Wikipedia with E5, NQ/HotpotQA training and seven QA benchmarks using EM. Qwen2.5-7B mean EM is 0.479 versus Search-R1-instruct at 0.385, a 9.4-point gain; 3B is 0.411 versus 0.325, an 8.6-point gain. Roots expose titles/first sentences and leaves expose complete passages under an effective-evidence budget.

**Comparison conditions：** Gold-answer scoring and leaf utilities are training permissions. Novelty/effectiveness are operational feedback proxies. Hierarchy, expansion and control costs belong in the full account; PPO and GRPO have different stability behavior. The Findings paper and earlier ICLR SPOT workshop version represent one work.

