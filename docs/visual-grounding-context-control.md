[Papers](../README.md)

# Visual grounding, relevant text and internal intervention

## MAD-RAG

**[When RAG Hurts: Diagnosing and Mitigating Attention Distraction in Retrieval-Augmented LVLMs](https://proceedings.mlr.press/v306/zhao26g.html)** · ICML 2026 · [PDF](https://arxiv.org/pdf/2602.00344) · [Code](https://github.com/ubc-tea/MAD-RAG)

Authors: Beidi Zhao, Wenlong Deng, Xinting Liao, Yushu Li, Nazim Shaikh, Yao Nie, Xiaoxiao Li.

**Mechanism.** MAD-RAG places the question both after the image and after retrieved text, then mixes per-layer question attention outputs to preserve visual grounding when relevant context still degrades visual QA.

**Training and operation.** The input [I,QI,C,QC] gives the first question access to the image before context, while the second integrates text. Per-layer attention-output mixing uses alpha=0.5 in the main setting without fine-tuning. Equation 3 injects an image-attention subblock and Equation 5 mixes complete question outputs; their equivalence depends on contributions from other question tokens and needs an implementation check.

**Experiments and metrics.** LLaVA-1.5 7B/13B and Qwen2.5-VL 3B/7B use one A100, greedy decoding and seed zero. Test sets contain 5,046/3,750/4,708 questions with 110,000/50,000/100,000 knowledge passages. Main-table M2KR oracle context gives LLaVA-7B OK/E/Info accuracy 65.46/53.89/44.01 to 70.22/63.09/50.19. Separate controls test CLIP-L real retrieval at one/three/five chunks, question placement, removal of mixing and alpha.

**Comparison conditions.** Oracle sources use answer-string heuristics or construction/human associations, bounding main-table inference beyond natural retrieval. The 74.68% recovery rate conditions on closed-book-correct/RAG-wrong examples; some originally RAG-correct examples regress. Qwen-7B OK accuracy 64.91 is below CAD 65.45, so individual cells retain their comparators. Rounded 0.30-to-0.34-second values cannot reconstruct the exact listed 1.10x latency ratio; overhead is measurable under the stated inference setup. Weak initial visual grounding can make mixing harmful. One seed and internal-attention access constrain transfer.

**Version.** The PMLR identity and seven-author list are separate from the read arXiv v2. First submission is 2026-01-30, v2 is 2026-06-14, and PMLR volume publication is 2026-09-29; identical publisher bytes are not assumed.

**Authors and versions.** The seven first-page authors match the formal ordered list.

The scientific description follows arXiv2602.00344v2, sections 3–6, PDF pages 3–8 and Tables 1–4; Appendices F/G, pages 13/16 for data/tuning, and J, pages 18–19 for failure conditions.

## Organize comparisons by evidence access and failure subsets

MAD-RAG changes how fixed context enters a generator. [MR-RAG](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MR-RAG_Multimodal_Relevance-Aware_Retrieval-Augmented_Generation_for_Medical_Visual_Question_Answering_CVPR_2026_paper.html) changes ranking/injection, while [ECF](https://arxiv.org/abs/2608.07006) selects visual candidates. Match candidate pools and models, then switch retrieval, representation, question position and internal mixing individually. Measure answers, source support, clean-sample regressions, abstention and every additional forward pass separately.

| Protocol | Task, input and output | Data and counting units | Metrics, controls and budget | Official resources and conditions |
| --- | --- | --- | --- | --- |
| MAD-RAG | Image, question and retrieved text to dual-question/output mixing to answer | 5,046 OK-VQA, 3,750 E-VQA and 4,708 InfoSeek test QA; 110,000/50,000/100,000 knowledge passages; oracle/real retrieval separate | Four models, greedy/seed zero, one A100; correctness transitions, accuracy and inference seconds/example; position, duplication, mixing, alpha and one/three/five-chunk controls | [ICML record](https://proceedings.mlr.press/v306/zhao26g.html) · [Author code](https://github.com/ubc-tea/MAD-RAG); arXiv v2 scientific body, original dataset/source terms apply, pinned environment checked separately |

Relevant text can still displace image evidence. Oracle context isolates the generation stage; CLIP experiments add a different recall condition. Closed-book visual attention can itself be wrong, so report both originally correct and incorrect subsets when testing restoration.
