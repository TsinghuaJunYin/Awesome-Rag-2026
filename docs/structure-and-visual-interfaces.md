[Papers](../README.md)

# How structured evidence enters visual and graph reasoning

These seven studies change retrieval units, evidence representations or generator interfaces. Finding structured evidence and using it effectively are separate stages. Attention plots, graph connectivity and answer scores measure different properties.

| Work and scientific body | Evidence organization or interface | Informative controls | Conditions retained |
| --- | --- | --- | --- |
| [MR-RAG](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MR-RAG_Multimodal_Relevance-Aware_Retrieval-Augmented_Generation_for_Medical_Visual_Question_Answering_CVPR_2026_paper.html) | Three-similarity retrieval fusion and report-to-question attention bias | Single/fused signals, IFA removal, layer blocking, different K | Medical-VQA labels differ from clinical factuality; complete cost comparison is absent |
| [G2F-RAG](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.html) | Query-independent video graph to compact subgraph to one visual frame | Same-subgraph JSON versus visual frame; placement, count, routing and external knowledge | An inspectable diagram may still contain false facts; offline/online agents consume compute |
| [RobustVisRAG](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_RobustVisRAG_Causality-Aware_Vision-Based_Retrieval-Augmented_Generation_under_Visual_Degradations_CVPR_2026_paper.html) | Degradation tokens separated from semantic patch representations | Same-backbone mixed training; remove one-way attention, CSA or NCDM | Geometric separation alone establishes neither statistical independence nor causal identification |
| [Scene-RAG](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.html) | Scene-level visual/audio memory | Same frame count; add visual, audio and tiling components successively | Main-table gains differ from the abstract; task difficulty confounds a pure forgetting interpretation |
| [Hierarchical audiovisual retrieval](https://openaccess.thecvf.com/content/CVPR2026/html/Yin_Hierarchical_Long_Video_Understanding_with_Audiovisual_Entity_Cohesion_and_Agentic_CVPR_2026_paper.html) | Speaker-consolidated entities, four-level index and multigranular tools | Remove speakers, hierarchy or visual embeddings; vary iterations | Depends on ASR/speaker identification, external large models and offline redescription |
| [G-reasoner](https://proceedings.iclr.cc/paper_files/paper/2026/hash/67e2da8af2476c7441c881fc253042a6-Abstract-Conference.html) | Four-level QuadGraph and query-conditioned 34M graph model | Common reader; separate retrieval/answers; distillation, text and graph-model ablations | Pretraining on multiple constructors limits claims about a wholly unseen constructor family |
| [TopoRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/283066055b0256ca8e3e0c8c96019357-Abstract-Conference.html) | Cycles lifted to 2-cells, with subcomplex soft prompts and textualization | Frozen-backbone/LoRA conditions; remove lifting, retrieval or cross-dimensional encoding | Spanning-tree dependence, complete pipeline complexity and released implementation scope remain relevant |

## From content selection to the input interface

MR-RAG makes two interventions. Three-similarity fusion changes retrieval ranking, while IFA changes the influence of existing reports on question tokens. Gold-answer-conditioned correctness confidence constructs fusion-weight training targets; attention enhancement acts over specified layers. The stagewise ablations in Table 3 help isolate contributions. An important attention pathway does not itself validate a clinical causal mechanism. Fixed medical-VQA benchmarks establish task performance, leaving clinical suitability for separate evaluation.

G2F-RAG changes the delivery format more directly. The same retrieved subgraph can enter the model as JSON text or as an image frame. Holding the subgraph fixed tests representation effects; final-frame placement, concise labels, routing and fallback controls examine their components. Table-level exceptions remain: LLaVA-Video on VideoMME scores 64.5 with G2F, below Vgent's 66.7. Offline GPT-4o graph construction and online GPT-4o-mini decisions remain costs even with a frozen backbone.

## Structure and image degradation address different errors

RobustVisRAG aims to preserve semantic representations under blur, low light and related degradations. One-way tokens, clean/degraded alignment and same-degradation triplets have separate ablations. Real photographs and synthetic degradation, retrieval MRR, generation with a correct document, and complete retrieval-to-answer performance are reported separately. Real end-to-end accuracy changes from 42.99 to 55.39 under the reported conditions. Low cosine similarity constrains geometry; broader statistical independence or an identified intervention distribution requires additional assumptions and tests.

SCAN instead changes page semantic blocks. SCAN's segmentation and RobustVisRAG's representation robustness address different sources of error. A single answer score cannot characterize both segmentation completeness and degradation stability. The currently described RobustVisRAG repository contains documentation, images and data links; a model release does not establish that training code is available.

## Scene memory and entity hierarchies capture different dependencies

Scene-RAG organizes continuous scenes into visual/audio memory. Hierarchical audiovisual retrieval consolidates entities through speaker identity and builds global, scene, clip and entity indexes. Audio ablations in the former identify questions benefiting from otherwise omitted cues. In the latter, removing speakers changes 81.0 to 75.7, supporting the usefulness of identity cues in the tested dialogue scenes. Sampling density, task difficulty, transcription quality and model ability remain possible confounds in attributing long/short-task gaps to model memory forgetting alone.

SceneBench's six task categories are imbalanced. The six-task mean in Table 3 is not an example-weighted mean over 8,903 questions. Formal Table 3 gains for three backbones are 1.1, 1.7 and 1.3 points, distinct from the abstract's +2.50. Some Table 4 Overall/Avg/Gain entries do not align; use clearly defined cells. Many hierarchical audiovisual baselines come from prior papers. o3 planning/checking and GPT-4.1 offline descriptions differ from weaker baseline components. The 2-fps variant increases sampling and is not a fixed-sampling structural ablation.

## General graph interfaces and specialized higher-order structure

G-reasoner uses common node types across graph structures and learns a query-conditioned distribution over relevant nodes. TopoRAG explicitly models two-dimensional cycles and their boundaries, supplying subcomplex soft prompts and text. The first emphasizes a shared retrieval interface; the second emphasizes structure beyond nodes and edges. Neither a common interface nor a cycle establishes that the constructed relations are factually correct.

TopoRAG's frozen-LLM setting still trains its subcomplex encoder and projection. LoRA is a separate condition. Fundamental cycles depend on the spanning tree; a homology statement about tree contraction does not imply that adding 2-cells preserves every topological invariant. G-reasoner tests constructor transfer without extra fine-tuning, but its pretraining already includes multiple constructors. New queries, new corpus graphs and new construction-rule families should be evaluated separately.

## Costs and implementation scope

One fewer retrieval, model call, image or graph-message step represents a different resource saving. Hierarchies move work offline; G2F converts structure into visual tokens; G-reasoner amortizes some search into graph-model training; TopoRAG adds lifting and subcomplex computation. Full accounting includes indexing, node/image encoding, retrieval, tools, prefill and generation. Component timings on different hardware cannot define a common speed ratio.

G-reasoner and GFM-RAG share an author repository with model experiment paths.
