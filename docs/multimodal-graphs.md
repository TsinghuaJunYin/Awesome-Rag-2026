[Papers](../README.md)

# From visual pages to video retrieval and structured evidence

Visual content enters RAG through direct image/video tokens, transcription, graph indexing or evaluation of evidence units and dependencies. These interfaces preserve different information, incur different indexing costs and offer different provenance. Their multimodal label alone does not define a common method.

[Home](../README.md) · [Papers](../README.md) · [Retrieval and cost comparison](protocol-comparison.md) · [Structured index](../data/papers.json)

## Read the two VideoRAG studies separately

| Dimension | Jeong et al.: VideoRAG over Video Corpus | Ren et al.: VideoRAG with Extreme Long-Context Videos |
| --- | --- | --- |
| Primary version | [arXiv2501.05874v3](https://arxiv.org/html/2501.05874v3); formal publication in Findings of ACL 2025 | [arXiv2502.01549v1](https://arxiv.org/html/2502.01549v1); later conference information stated in the author repository remains unconfirmed against formal proceedings |
| Retrieval unit | Query-relevant videos | Thirty-second segments, entities and text from transcripts/visual descriptions |
| Representation and generation | Visual/transcript representations; frames and text from selected videos feed an LVLM | Text-graph and ImageBind segment channels; query-specific detailed descriptions and text feed an LLM |
| Frame budget | Four retrieval frames and thirty-two generation frames; separately trained query-free retrieval and query-conditioned generation selectors | Few-frame initial descriptions, then more detailed re-description after retrieval; offline and query-time work separate |
| Evaluation | WikiHowQA/HowTo100M and synthetic QA; ROUGE-L, BLEU-4, BERTScore and G-Eval; random, retrieved and oracle videos | LongerVideos; pairwise wins and five-point quality relative to a baseline; swapped answer order and repeated judging |
| Boundary | Oracle access uses the associated gold video; selector supervision and sampling add cost | Transcript-assisted questions need separate visual-dependence checks; relative quality scores retain their own scale |

Jeong et al. section 2.3 and Appendix A.3 cluster candidate frames before subset selection: retrieval chooses four of eight candidates, while generation samples forty thirty-two-frame sets from sixty-four candidates. Retrieval similarity and answer ROUGE-L provide different training signals. The pipeline learns selective frame access with an explicit sampling budget.

Ren et al. section 3 constructs its graph from visual descriptions and ASR while retaining visual segment embeddings. Retrieved segments receive new fine-grained descriptions. Final answers primarily use this text, giving the pipeline a different information bottleneck, cost structure and error path from direct video-token LVLMs. Long-video-collection access still has compute, storage and time limits.

## Perception, organization and validation act on different objects

| Work | Object | Mechanism and experiments | Conditions |
| --- | --- | --- | --- |
| [VRAG-RL](https://proceedings.neurips.cc/paper_files/paper/2025/hash/529b876b5d87f997e98ed925a3ce9f01-Abstract-Conference.html) | Dense regions in retrieved images and later search | Section 2 crop/zoom/re-encoding; GRPO combines modified-NDCG retrieval and model-answer rewards; Table 2 separates actions/rewards | Cropping re-perceives an existing image. Gold relevant-image supervision, visual tokens and training costs remain |
| [RAS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2341b14df6b4f684a30eb4e99807bea6-Abstract-Conference.html) | A growing query-specific triple graph | Section 3 alternates planning/retrieval/structuring with graph encoding and multitask LoRA; Table 2 separates graph, triples, planning and retrieval | Some section 4 long-answer tests fix five documents and omit dynamic planning/retrieval; closed models use a different graph interface |
| [Youtu-GraphRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e8618f2038b0209705e4d5e3cd496e1d-Abstract-Conference.html) | Corpus schema, hierarchy and multi-route queries | Frozen-LLM schema extraction, topological/semantic communities and retrieval reflection; open/reject and build-cost tests | Unified design differs from joint gradient training. Open permits parametric completion; reject requires sufficient evidence |
| [TopoGraphRAG-Bench](https://arxiv.org/html/2610.09360v1) | Layout units and bridge/synthesis topology | Single-/two-hop bridge/multi-source questions with source, modality-replacement and deletion probes; answer/retrieval/step measures | Model/prompt filtering bounds shortcut exclusion. Different system families use different LLM/VLM backends |

## Specify the comparator for structural gains

RAS builds a problem graph after a query arrives; Youtu-GraphRAG prepares corpus schemas and knowledge trees; Ren VideoRAG indexes textual graphs and visual segments. They allocate compute to different stages. Separate preprocessing/graph building, calls per question, evidence length, reader and updates before comparing query-time tokens.

Youtu-GraphRAG's open/reject and anonymized-entity tests help distinguish retrieved evidence from parametric completion. Reject is a behavioral prompt condition; internal parametric knowledge remains available. Top-ten/top-twenty retrieval settings count candidates, leaving repeated-sampling pass@k a separate protocol.

## Topology coverage and correct answers have different denominators

TopoGraphRAG-Bench has 2,024 questions from 201 documents. Step Coverage uses 1,722 bridge/synthesis questions, excluding 302 single-hop questions. Full-set answer accuracy uses a different denominator. VisRAG consumes page images, so Context Precision/Recall and Faithfulness are unreported under the same textual protocol; missing entries retain that meaning.

Section 3.2 audits 303 constructed questions. Appendix B.2 separately checks judge/human agreement on 100 step/evidence-scoring units. These are different audit objects. Appendix A normalizes indexing costs by 201 documents; per-document graph-building time and per-query latency remain distinct.

## Testable questions for multimodal video RAG

1. **Frame selection or retrieval?** Fix corpus, reader and frame budget, then measure retrieval relevance and conditional generation under random, actual and oracle evidence access.
2. **Which visual information is lost in text graphs?** Compare original video, transcripts, descriptions and combined inputs. Test visual necessity alongside aggregate answer scores.
3. **When does graph construction pay off?** Report quality and amortized cost by independent query count, cross-segment dependency and update frequency. Query-level and corpus-level graphs have different cost denominators.
4. **Is the full chain used?** Separate final answers, temporal/segment localization, bridge evidence and step coverage. Static-layout necessity probes can inform video designs, whose transfer effects still need experiments.

These questions support controlled studies of cross-video evidence and temporal reasoning.
