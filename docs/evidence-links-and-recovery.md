[Papers](../README.md)

# From reachable candidates to complete evidence: links, selection and recovery

Graph connectivity, semantic similarity, complete evidence coverage and correct answers are different objects. This comparison follows the stated scientific versions, intervention stages, supervision and cost, leaving cross-paper scores within their original protocols.

| Work and body | Controlled object | Evidence and controls | Budget and conditions |
| --- | --- | --- | --- |
| [EAGR](https://arxiv.org/abs/2611.01910v1), sections 3–5 | Accumulated evidence guides implicit graph exploration; descriptors are VectorDB metadata | Four seeds, at most thirty passages; three multi-hop sets with 1,000 questions each; evidence/edge/reranking removals; separate substring/model accuracy with matched reader | Offline extraction and node/frontier LLM calls remain. Evidence-chain values are support proxies. Table 1 gains 7.3 points over vanilla; the abstract's 17% has a different stated magnitude |
| [PAGE-RAG](https://arxiv.org/abs/2608.29753v1), Method/Tables 1–3/Appendix A | Temporary candidate-pool graph; provenance, specificity and hub penalties guide paths | Five sentences or five native backend documents/passages/chunks; support scoring/selection ablations and candidate noise | Units leave tokens/build budgets distinct. GraphRAG is a controlled local-connectivity baseline. Abstract +3.3 and main-table +7.00 points remain separate |
| [EvLink](https://arxiv.org/abs/2609.29695v2), sections 3–4/Appendix A | Source-backed relation links expose bridge passages; noisy-OR selects complementary evidence | Five QA sets with 1,000 questions each; matched seeds/edges/degrees; R@5 versus All@5 | 11.85M offline and 1.51M online auxiliary tokens for 1,000 questions exclude final answers. Some baselines are quoted. Fixed-score coverage guarantees leave source truth separate |
| [TIGRAG](https://arxiv.org/abs/2606.30093v1), sections 3–4/Tables 1–10 | Token co-occurrence PPR, then new-entity query expansion | Three sets with 1,000 questions each; common Gemma3/Nomic/hardware; BM25/PPR/cosine/hop controls | Table 4 online time includes generation. NER/encoding/indexing remain despite avoiding LLM relation extraction. MuSiQue EM is slightly below HippoRAG2 |
| [On-policy State Training](https://arxiv.org/abs/2610.40409v1), sections 3–5/Appendices B/E/F | Query encoder learns recovery from its own erroneous histories, with fixed document index | Dynamic gold-evidence oracle; half standard histories/half per-epoch policy states; fixed-state recovery, error deletion, synthetic corruption and shared negatives | Supervision remains despite no LLM reward. Dagger-marked long-chain graph baselines use smaller corpora. Main results use five seeds; most mechanism probes use one |
| [VikingRAG](https://arxiv.org/abs/2609.11390v2), sections 3–6/Tables 2–7 | URI access, query-conditioned experience edges and one-round-to-multi-round escalation | Six structured-document sets; independently generated historical questions and edges frozen before test access; cold/warm conditions separate | Query-token ratios exclude historical question generation/answering. Ingestion previews add cost. Same-document history differs from unseen-document transfer; N/A denotes twenty-four-hour ingestion failure |
| [Distill-SynthKG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b144c7c9d0c0e050a0d83b7b8c8734e8-Abstract-Conference.html), sections 3–7 | Synthetic decontextualized propositions/quadruples distilled into 8B, then a proposition/entity graph | 100K synthetic items, 30K main training; three sets of 1,000 questions; KG-source/retrieval-framework crossings and human triple/output checks | Recall coverage differs from precision. Average previous-chunk reference distance leaves arbitrary distant-reference guarantees open. Synthesis/training, indexing and reranking have separate costs |
| [RGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8c194e385f1d116710e24c30315dd2f-Abstract-Conference.html), sections 3–5/Appendix A | Reranker-guided DiskANN traversal expands beyond an initial pool | BRIGHT/FollowIR/M-BEIR; 100/300/500 scanned documents; embedding, graph and reranker controls | Scan limits leave calls/tokens unmatched, though Appendix A Figure 7 separately compares real API/tokens and retains BRIGHT gains. nDCG measures retrieval; navigability assumptions bound graph guarantees |
| [CompactDS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/114273bb8d7969c60ab2a97adad609e1-Abstract-Conference.html), sections 3–4/Appendix C | Diverse high-quality corpora, ANN and stronger encoder reranking test simple retrieval | Five reasoning sets/multiple bases; same-Contriever and GRIT reranking separate; 13-gram and post-hoc LLM decontamination | Main index uses 456GB RAM. Subsecond timing covers retrieval. Gold-answer oracle is privileged; decontamination leaves pretraining/semantic overlap unresolved |

## Differences that change the conclusion

EAGR stores shared descriptors for implicit neighbors and lets online evidence guide exploration. EvLink constructs directed transitions backed by source facts offline. PAGE-RAG forms a graph inside an existing pool, while RGS searches a larger document-neighbor graph with a reranker. Final top-five outputs therefore have different reachability conditions.

TIGRAG reduces relation-extraction cost using statistical co-occurrence. SynthKG instead distills extraction from synthetic supervision into a smaller model. The former offers weaker semantic edges; the latter pays synthesis/training costs. CompactDS further shows that corpus diversity and a strong encoder can change reasoning scores. Complex control policies need a well-tuned simple-retrieval comparator.

On-policy training's fixed erroneous-state evaluation reduces the possibility that a new encoder merely encounters easier states. Shared-negative-pool tests retain gains while acknowledging that changing negatives explains part of the improvement. Gold-guided error deletion remains a research oracle. VikingRAG's experience edges come from historical task traces, so history coverage and warming cost accompany results.

## Fields to retain in a common evaluation

| Object | Report | Interpretation to test |
| --- | --- | --- |
| Complete recall | Supporting R@k, complete C@k/All@k and candidate recall ceiling | High average recall establishes a complete chain |
| Evidence units | Sentences/passages/documents, tokens/bytes and summaries/propositions | Five items establish equal input budgets |
| Supervision | Gold passages, synthetic QA, answer rewards and threshold/checkpoint selection sets | Avoiding LLM training removes supervision |
| Cost | Synthesis/training, ingestion, historical warming, online retrieval/verification/final generation | Query-token savings establish lifecycle savings |
| Truth/auditability | Source spans, relation audits, independent answer scoring and error sets | Traceability establishes relation truth or factual answers |

Versions, implementations and limitations remain in the [structured index](../data/papers.json) and [home](../README.md). These studies do not jointly constitute a shared-corpus, shared-base, full-budget leaderboard.
