[Papers](../README.md)

# Graphs, trees and directories: how evidence connects and reaches the reader

RAG structures act at several stages. [RAPTOR](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8a2acd174940dbca361a6398a4f9df91-Abstract-Conference.html) places source text and summaries at different abstraction levels; [SPLIT-RAG](https://aclanthology.org/2026.emnlp-main.2110/) partitions an existing KG by question patterns; [HEAR-RAG](https://aclanthology.org/2026.emnlp-main.2210/) preserves factual hyperedges and alias paths; [PonsRAG](https://aclanthology.org/2026.emnlp-main.2299/) connects characters and events; [Corpus2Skill](https://aclanthology.org/2026.findings-emnlp.172/) exposes a browsable corpus directory. The comparison concerns evidence reachability, the reader interface and cost location. Scores from different tasks retain their own evaluation conditions.

| Method | Offline structure and control | Query-time evidence | Direct experiment | Comparison conditions |
| --- | --- | --- | --- | --- |
| [RAPTOR](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8a2acd174940dbca361a6398a4f9df91-Abstract-Conference.html) | 100-token leaves, UMAP/GMM soft clustering and recursive LLM summaries | Collapsed-tree retrieval across all levels; usually 2,000 tokens, or 400 with UnifiedQA | With a matched GPT-4 reader on QASPER, F1 is 55.7 versus DPR at 53.0 | Tree construction/summarization are offline costs; the 82.6 GPT-4 test result and 62.3 from a different complete system change more than the tree |
| [SPLIT-RAG](https://aclanthology.org/2026.emnlp-main.2110/) | Question clusters and training relation paths partition the KG; agent co-occurrence guides assignment | Semantic/predicted-path subgraph routing followed by greedy filtering of incompatible triples | WebQSP H@1 89.2 and CWQ 69.1; merging agents into one reduces performance | Coverage assumes evidence lies in an activated region and local retrieval returns it; entity counts and edge counts differ |
| [HEAR-RAG](https://aclanthology.org/2026.emnlp-main.2210/) | Source-sentence hyperedges and entity-equivalence clusters retain mentions/provenance | Query-dependency DAG and beam paths map back to top-5 passages | Mean F1 across three datasets: 52.2 versus HippoRAG 2 at 49.6; hyperedge/alias/DAG ablations | The corpus is the union of sampled supporting and distractor passages; five passages can have different token lengths |
| [PonsRAG](https://aclanthology.org/2026.emnlp-main.2299/) | Character and multi-granularity event layers with semantic-times-inverse-frequency bridge weights | Co-HITS expansion, Hungarian matching and a temporal Flow Filter | Multiple-choice mean 74.98 versus 67.21 is an 11.56% relative gain; denser matching reduces performance | One-to-many matching also increases context, confounding an isolated matching-constraint interpretation; the pons is an analogy |
| [Corpus2Skill](https://aclanthology.org/2026.findings-emnlp.172/) | Hierarchical clustering, summary cards, directories, entity indices and cross-references | Agent descent, backtracking and lateral navigation followed by source lookup | Across eleven datasets: five wins, three ties and three losses; entity-index/soft-assignment ablations | Wix cost is $0.153 per question versus RAPTOR at $0.012; directory navigation depends on corpus structure |

## From storage structures to reader evidence

RAPTOR lets summaries enter answer context, exchanging detail for thematic coverage and introducing summarization omissions or hallucinations. HEAR-RAG returns to source passages; Corpus2Skill asks the agent to ground answers in original text. These interfaces reduce direct reliance on routing summaries while leaving extraction, clustering and navigation errors as possible causes of missing evidence. PonsRAG's aggregated character descriptions can flatten time-specific narrative information. A graph or provenance link therefore needs a separate claim-support evaluation.

SPLIT-RAG partitions a supplied training KG using question types. HEAR-RAG extracts facts from open documents. A cross-task comparison should locate access to KG entity links, training relation paths, source extraction and answer labels. SPLIT-RAG predicts online paths and applies a greedy compatible-set filter; its reported algorithm should be evaluated in that form.

## Different pressures from coverage, noise and sparsity

HEAR-RAG uses aliases/hyperedges to reconnect support chains; SPLIT-RAG restricts activated search regions; PonsRAG imposes sparse matching after expansion. The location of the noise intervention differs. Corpus2Skill's negative cases add a useful condition: homogeneous tables or mixed open-domain corpora can have generic top-level summaries that reduce F1.

Budgets also differ. RAPTOR compares token limits with a matched reader. HEAR-RAG selects five original passages while baselines retain structure-specific budgets. PonsRAG's 6k evidence budget excludes some offline construction/filtering. Corpus2Skill incurs repeated navigation-context charges. A shared top-k alone leaves these costs unmatched.

## Strength of evidence and suitable settings

Matched-reader/retriever ablations offer clearer mechanism tests: RAPTOR compares contiguous-chunk trees, SPLIT-RAG ablates routing signals, HEAR-RAG separates DAGs/hyperedges/entity clustering, and Corpus2Skill includes bidirectional-encoder matching. PonsRAG's matching-density test changes context quantity at the same time, supporting a system-configuration comparison.

Together, these results show how structure changes whether necessary evidence reaches the reader. Benefits depend on thematic organization, extractable relations, alias quality and reader budget. A universal optimal index or lossless compression claim would require additional evidence.
