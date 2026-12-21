[Papers](../README.md)

# Privacy and dynamic updates: define the protected object before comparing effects

Knowledge-base origin, membership, entity information, private queries and time-varying facts define different risks. These seven works measure or protect different layers. Literal copying, membership inference, encrypted computation and record-level differential privacy each require their own criterion.

## Protection scope and evidence across seven works

| Work | Object and mechanism | Main experiment/metric | Conditions |
| --- | --- | --- | --- |
| [Knowledge Asymmetry](https://proceedings.iclr.cc/paper_files/paper/2026/hash/dc0397f6e6269018ebb8d5b56595ad90-Abstract-Conference.html) | RAG/base-LLM differences and NLI identify knowledge-base-origin sentences | Three corpora, thirty queries per corpus; ESR/F1/AUC, sentence-level 7:3 labelled split | ESR measures localization among actual private segments; source origin and PII differ; the classifier needs supervision |
| [GraphRAG Privacy](https://aclanthology.org/2026.findings-acl.899/) | Separate original text, graph entities/relations and generated descriptions | Two 5,000-document corpora; 250 main-table queries, leakage among returned items; separate cumulative unique-graph coverage | Text paraphrase, graph disclosure and generated descriptions have different objects/denominators |
| [Pisces](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6529ad2d7e2cf7bbc76785684b794d57-Abstract-Conference.html) | Private semantic/BM25 retrieval in a semi-honest two-party protocol; MPC/PIR/multi-instance PSI | Three QA corpora, top-5/10; plaintext-set agreement, relevance quality, time and communication | Protocol outputs remain explicitly defined; secure generation is a separate integration; coarse filtering can slow small corpora |
| [DP-SynRAG](https://aclanthology.org/2026.findings-acl.62/) | Publish a record-level DP synthetic corpus; subsequent queries depend only on it | Medical Synth, MovieLens and SearchQA subsets; five runs, accuracy/privacy budget/query count | Default epsilon 10 and delta 10^-3; record-level protection and person-level multi-record protection differ; refreshed releases need accounting |
| [EPD](https://aclanthology.org/2026.findings-eacl.145/) | A judge combines knowledge-enhanced/base answers and losses to weaken membership signals | Seven MIA attacks; AUC, ASR and TPR at 1% FPR; TriviaQA RAG and other SFT settings separated | There is no formal DP guarantee; AUC below 0.5 calls for score-flip analysis; Table 3 utility uses SFT; three-model computation has cost |
| [ABack](https://aclanthology.org/2026.findings-acl.1857/) | Extract PII, detect output matches, infer a prompted state and backtrack/rewrite | PriGenQA 5,000 questions, four models, combined privacy/utility, three-person assessment and alternate leakage detectors | Prompted state inference is operational; the attacker was trained against system prompts rather than adapting to ABack; disabled-KV timing defines a particular serving condition |
| [ChronoPlay](https://proceedings.iclr.cc/paper_files/paper/2026/hash/78abb5f1206ca54c375084223de9c2ef-Abstract-Conference.html) | Announcement entities and community-interest drift maintain temporal benchmark slices | Three games, four retrievers and six generators; retrieval, judged answer quality and synthesis-authenticity ablations | Updating a benchmark and training a continually evolving policy are separate operations; slice changes mix knowledge and demand shifts |

## Three metric traps

**Local recall and complete-corpus coverage use different denominators.** Knowledge Asymmetry's ESR measures correctly located private segments among private segments that actually appear. GraphRAG Privacy's main table averages query-level entity/relation disclosure among returned items. Its query-count study instead measures unique entities/relations against the entire graph. A main-table value above 70% therefore describes the returned-item denominator. Generated entity descriptions also need separation from verbatim source repetition.

**Relative improvements and absolute risk changes require different units.** EPD's abstract multiplier of 526.3% should be interpreted through the underlying AUC/ASR/TPR values. An attacker can reverse the direction of scores with AUC below 0.5. ABack's 0.74 to 0.88 is a 0.14 increase in a composite score: privacy and utility are normalized between no-retrieval and unprotected-RAG reference conditions before combination. This score change leaves the leakage-rate change to its own measurement.

**A common budget needs a common time horizon.** DP-SynRAG Table 1 labels the synthetic method's total budget separately from DP-RAG's per-query budget. Figure 3 varies query count under a fixed total budget. Post-processing one published DP corpus can be reused, while new private-data access and repeated publication require further accounting. Pisces' PSI-subprotocol speed ratio has a narrower timing scope than encrypted end-to-end answering.

## Layers of protection

| Layer | Evidence supplied by these works | Independent checks |
| --- | --- | --- |
| Protocol/transport | Pisces specifies semi-honest parties and a private-retrieval functionality | Malicious parties, allowed output leakage, secure generation and protocol composition |
| Data publication | DP-SynRAG accounts for adding/removing one record | Multiple records per person, refreshes, continual releases, provider trust and rare-fact utility |
| Retrieval/graphs | Entities, relations and descriptions expose disclosure beyond text copying | Matched context/utility, entity access control and cross-hop inference |
| Generation/output | ABack backtracks PII; EPD reduces specified membership signals | Unseen PII, inferred disclosure, adaptive attackers and accumulated queries |
| Measurement | Asymmetric responses support source localization with explicit denominators | Hallucination/source distinction, document-separated splits and sensitivity/authorization labels |
| Temporal change | ChronoPlay separates knowledge and interest dynamics | Changing permissions, stale-evidence withdrawal, historical/current validity, DP release budgets and long-term utility |

Layers can be combined, but their composition needs testing. Encrypted retrieval controls what the computing parties observe; an authorized recipient may still receive another person's PII. Conversely, removing names from output leaves a retrieval server's visibility of the query as a separate question.

## Experiments suggested by these comparisons

First, fix corpus, generator, evidence tokens and ordinary QA utility while measuring source text, entities and relations separately. Add aliases, negation, cross-hop inference and repeated queries. Report both returned-item disclosure and unique-corpus coverage.

Second, use source labels separated by document and question. Add relevant/public evidence, private evidence already overlapping with the base LM's knowledge and fabricated model details. This tests whether a knowledge-asymmetry classifier detects provenance, style or novelty.

Third, jointly evaluate membership inference, direct PII, paraphrased disclosure and authorized task completion. Let the attacker observe defended outputs and adapt. Include score-flip controls, freeze thresholds on development data and count judges, prototypes, backtracking and additional generation.

Fourth, compare frozen and repeatedly released synthetic corpora under knowledge/permission changes, accumulating privacy budgets explicitly. Mark changed facts/topics and unchanged questions so demand drift stays separate from learning degradation. ChronoPlay supplies temporal slicing; continual learning, experience transfer and skill evolution need their own experiments.

[Papers](../README.md) · [Structured catalogue](../data/papers.json) · [Knowledge-control analyses](paper-notes.md)
