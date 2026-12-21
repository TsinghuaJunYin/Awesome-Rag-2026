[Papers](../README.md)

# Latent experience and retrieval costs

## ExpWeaver

**[ExpWeaver: LLM Agents Learn from Experience via Latent RAG](https://proceedings.mlr.press/v306/feng26i.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf)

Authors: Tao Feng, Tianyang Luo, Jingjun Xu, Zhigang Hua, Yan Xie, Shuang Yang, Ge Liu, Jiaxuan You.

**Mechanism.** ExpWeaver encodes experience summaries as final-layer LLM vectors, retrieves at each decoding step and fuses the selected set through aggregation and gated residuals for generation and ranking.

**Training and operation.** The same LLM encodes successful/failed training summaries. FAISS inner-product search over normalized final-layer vectors retrieves K3, using the current hidden state for selection. Printed Equation9 aggregates the selected set with a learned fixed query u, then matches experience-vector magnitude to the current state before retention/input gating. State dependence enters through TopK, scaling and gates; fixed-set aggregation does not directly condition u on that state. Qwen2.5-3B uses LoRA rank32/alpha64, GRPO G4/KL0.005,1024-token prompt/completion limits and four A6000GPUs. LoRA/new modules update jointly; Generic/Sci/Rec train separate models.

**Experiments and metrics.** Thirteen tasks comprise ten generic QA/math/code, one chemistry and two recommendation tasks. Table25 uses750/300/450splits for seven generic sets,99/39/60for GPQA,65/26/39for HumanEval+and132/52/80for MBPP+; each recommendation set has329/131/197. Table2 average78.25 exceeds HRPO74.04, while HumanEval+72.00 trails74.36. Chemistry gives69.58 versus Search-R1 63.78. Zero-shot58.67 versus50.44 is8.23points or16.32%relative; few-shot62.44 versus54.20 is8.24points or15.20%relative. Recommendation NDCG/MRR remain distinct from QA hits. Figure2 QA token counts412 versus Search-R1 1210 leave full wall-clock costs separate.

**Comparison conditions.** Algorithm1 inserts all G experiences, while implementation prose randomly inserts one. Capacity/Mmin, old-key re-encoding, test-write freezing, seeds and duplicate isolation are incompletely specified. Tables25–27 qualify the1500-per-dataset summary; Table26 says PharmaBench while the main text says Chem-TDC, requiring dataset provenance. Roughly150000compound-property labels retain their original unit. Printed Equation12 generally lacks exact norm preservation: one-dimensional h=e=1,input gate0.5,a0.99 gives norm1.06053368. Report scale matching and gated retrieval without adopting that invariant. Discrete TopK and differentiability through historical representations need separate evidence. Token savings omit per-step retrieval, summary/encoding and training costs. Few-shot includes domain fine-tuning; pretraining overlap and long-term adaptation remain separate tests.

**Version.** First arXiv metadata dates2026-05-31. The read65-page formal PDF leaves manuscript revision date unstated; proceedings publication2026-09-29 is separate. First-page/formal title uses Latent RAG; the running-header Latent Reasoning title is retained as a variant. Historical arXiv and formal PDFs have different bytes and are not asserted identical.

**Authors and versions.** Eight ordered first-page author identities match the formal volume record.

The scientific description follows PMLR306 feng26i, sections3–4, pages3–8; Appendices A/B/C, pages13–16; Tables24–27, pages29–30. Targeted full-text protocol search; Tables2/25 visually checked.

## Align experience representations, test access and compute interfaces

ExpWeaver retrieves experience vectors outside the token interface; MergePRAG retains expert parameters/original text; EPIC filters preference-relevant storage. Match source experience, training references and test-write permissions, measuring representation distortion, selection, outputs and long-term updates separately. Report token reduction alongside retained source content, old-vector refresh, per-step similarity search and summary-model costs. Fixed selected sets separate aggregation from state gating.

| Protocol | Data units/splits | Metrics, controls and budget | Resources/access |
| --- | --- | --- | --- |
| ExpWeaver | Thirteen tasks comprise ten generic QA/math/code, one chemistry and two recommendation tasks. Table25 uses750/300/450splits for seven generic sets,99/39/60for GPQA,65/26/39for HumanEval+and132/52/80for MBPP+; each recommendation set has329/131/197. Table2 average78.25 exceeds HRPO74.04, while HumanEval+72.00 trails74.36. Chemistry gives69.58 versus Search-R1 63.78. Zero-shot58.67 versus50.44 is8.23points or16.32%relative; few-shot62.44 versus54.20 is8.24points or15.20%relative. Recommendation NDCG/MRR remain distinct from QA hits. Figure2 QA token counts412 versus Search-R1 1210 leave full wall-clock costs separate. | Algorithm1 inserts all G experiences, while implementation prose randomly inserts one. Capacity/Mmin, old-key re-encoding, test-write freezing, seeds and duplicate isolation are incompletely specified. Tables25–27 qualify the1500-per-dataset summary; Table26 says PharmaBench while the main text says Chem-TDC, requiring dataset provenance. Roughly150000compound-property labels retain their original unit. Printed Equation12 generally lacks exact norm preservation: one-dimensional h=e=1,input gate0.5,a0.99 gives norm1.06053368. Report scale matching and gated retrieval without adopting that invariant. Discrete TopK and differentiability through historical representations need separate evidence. Token savings omit per-step retrieval, summary/encoding and training costs. Few-shot includes domain fine-tuning; pretraining overlap and long-term adaptation remain separate tests. | [Paper](https://proceedings.mlr.press/v306/feng26i.html); Data, model and source terms/access conditions apply separately; experimental and demonstration versions retain separate records. |
