[Papers](../README.md)

# Evidence representations, constraints and downstream utility

Retrieving evidence, finding relevant text, supporting an answer and improving the final response are distinct claims. These six studies change visual units, helpfulness proxies, language, temporal constraints, training data or evaluation. Each interpretation of better retrieval needs its own observations.

| Work and scientific body | Intervention | Metrics and controls | Interpretation boundary |
| --- | --- | --- | --- |
| [SCAN](https://arxiv.org/html/2505.14381v3) | Semantic page units to OCR or visual indexing | Retrieval, gold-page generation and end-to-end; text and visual paths | Better OCR/answering can accompany lower recall; token cost and batched time can move oppositely |
| [Utility-MRAG](https://aclanthology.org/2026.acl-long.1620/) | Small-model single-image helpfulness to top-K selection | Same candidate pool; main-table GT injection, appendix pure retrieval and cross-family transfer | Raw True logits need calibration; single-image ranking leaves set synergy open |
| [CrossRAG](https://aclanthology.org/2026.findings-eacl.35/) | Multilingual retrieval to English evidence translation and original-language answers | mono/t/Multi/CrossRAG, translator choice and output language | English-origin benchmarks and unequal language corpora limit transfer; flexible substring matching has its own definition |
| [Q-TIE](https://aclanthology.org/2026.emnlp-main.2611/) | Time-window extraction to soft temporal kernel and semantic PoE | Retrieval P/R/NDCG, expression OOD, answers and time | Soft temporal penalties permit out-of-window evidence; answer and retrieval rankings can differ |
| [DRAGON](https://aclanthology.org/2026.findings-eacl.56/) | Clue mappings to domain QA synthesis and retriever fine-tuning | Expert evaluation, logic/completeness ablations, transfer and CSG | Independent expert tests still reflect selected domains and structured question construction |
| [Evidence Utility](https://arxiv.org/html/2608.26379v1) | Answer-support qrels and evidence substitution | Matched random deletion, cross-fitting, fixed tokens and two judges | Changed retrieval leaderboards alone leave downstream selection gains unresolved; judges can reverse conclusions |

## Evidence units determine what survives

SCAN groups text, tables and figures on one subtopic into relatively coarse rectangles and retains global units such as headings. Its textual route applies VLM OCR per block, then reconstructs page text in coordinate order. The visual route retrieves blocks directly. OHR textual end-to-end performance changes from 31.1 to 33.8 while retrieval changes from 59.6 to 58.9. A reader-friendly representation can therefore have a less effective retrieval interface. Document processing needs recall, conversion fidelity and answers alongside isolated OCR/layout metrics.

Utility-MRAG asks a small model whether each image helps answer the question and uses its raw True logit. This differs from confidence estimated by answer sampling. The information-gain/helpfulness argument assumes conditions including non-harmful candidates and a mixture model; interpreting the practical logits probabilistically needs further calibration. Equation 6 retains its raw-logit definition. Ground-truth injection in the main candidate pools makes the main table a conditional selection experiment. Appendices D.1/E.2 also test BGE-VL pure retrieval and noisy pools. Their more deployment-oriented conditions should accompany the main scores.

## Language and time change evidence usability

CrossRAG translates evidence already retrieved by MultiRAG into English. In tRAG, the question is translated first and only the English corpus is searched. These routes change different stages: CrossRAG preserves broader corpus access, while tRAG restricts the retrieval domain. Output-language accuracy and flexible answer-substring hits measure different behavior. Changing translators shows that intermediate translation quality affects gains. English-origin and translation-derived benchmarks constrain extrapolation to low-resource knowledge.

Q-TIE normalizes temporal intent into month-level intervals and combines a Gaussian temporal kernel with semantic scores through a product of experts. Its soft kernel leaves some out-of-window documents eligible. On TempRAGEval, answer F1/accuracy are 24.80/45.07 versus the 4B reranker's 26.88/49.76; reported times are 154.64 versus 2924.31 seconds. This is a quality–speed tradeoff. Implicit event dates, missing timestamps and within-month changes are separate extensions.

## Synthesis and evaluation define utility

DRAGON maps answer sentences to clues and clues to source sentences to synthesize questions at varying logical complexity and evidence completeness. It trains retrievers for domain terminology and incomplete subquestions. Independent expert QA and two rounds of rubric review reduce direct synthetic-test reuse, while clue mappings, domain selection and question construction still shape transfer. CSG's improved agreement with humans was validated under the tested Zelda conditions. Table 6 metric labels and the prose description of complete-system scores remain distinct; its values cannot all be interpreted as standard answer EM.

Evidence Utility asks directly whether replacing relevance labels with answer-support labels improves RAG retriever selection. All five retrieval leaderboards change, but only TREC-COVID clearly exceeds the matched random-deletion control. Reranking-training intervals leave reliable aggregate improvement unresolved. Query-wise cross-fitted selection on eighteen held-out evaluation questions has no stable downstream gain with the standard prompt; a coverage-oriented prompt changes the direction. The evaluation procedure itself is an experimental variable.

A particularly diagnostic intervention filters evidence and fills the budget back to twenty passages and 12,000 tokens. The Qwen judge finds positive effects on 13/18 questions; independent Claude judgments give eight wins, one tie and nine losses. The answers are the same, while the judge changes the conclusion. Human review covers 107 independent texts with 93.5% agreement on double-coded items and calibrates support filtering, leaving final-answer quality a separate assessment. Eighteen questions with one generator also bound broad claims about evidence utility.

## Match cost and statistical units to the mechanism

SCAN's ten-page cost experiment increases input tokens from about 1,320 to 9,683 while four-GPU batched time falls from 68.0 to 56.3 seconds. Token billing and local batch latency can favor different choices. Utility-MRAG still makes N small-model probes; CrossRAG adds translation, Q-TIE adds temporal-extractor inference, and DRAGON shifts expenditure into synthesis and fine-tuning. Generator-call counts alone omit these costs.

A controlled comparison first fixes evidence-access permissions and candidate recall, then the reader and budget, and finally measures support labels, answers, time/language compliance and complete cost separately. Relevance, single-unit helpfulness, set completeness and downstream answer utility retain their own counting units. Establishing the chain between them needs interventions at the relevant stages.
