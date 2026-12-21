[Papers](../README.md)

# Where feedback acts: parameter injection, retrieval training, memory and evaluation

Retrieval augmentation can update model parameters, a query encoder, a memory graph or only evidence presentation. These seven works supply evidence at different levels. Scientific versions, formal publication and author statements retain separate records, as do training-time adaptation and deployment learning.

## State, feedback and test access

| Work | Updated/controlled object | Feedback | Test evidence | Interpretation boundary |
| --- | --- | --- | --- | --- |
| [RING](https://aclanthology.org/2026.findings-emnlp.1940/) | Staged memory up/down projections and router/search gate | CPT documents, SFT evidence/answers, GSPO matching/answer rewards | News-2025 injection with queries withheld from SFT/RL; ACC/TTFT and sequential injection | Unseen queries still concern injected documents; TTFT leaves full response/update costs separate |
| [BRIDGE retrieval credit](https://arxiv.org/abs/2609.36505v1) | Query LoRA and search agent, fixed document index | Candidate-local answer likelihood, terminal EM and retrieval proxies | Seven QA/five medical QA; order/objective/gradient/time controls | Likelihood credit leaves causal document truth unresolved; ideal convergence differs from exact practical hypergradients |
| [CoEvo-Mem](https://arxiv.org/abs/2608.01739v2) | Alternating training updates of residual router/relational memory | Scalar task reward, LLM contribution scores and TD-like propagation | Seven benchmarks; frozen testing; fixed-graph MC versus evolving OpenQA | Test-time adaptation needs feedback; MC-10 and free QA are distinct |
| [BRIDGE minimal memory](https://arxiv.org/abs/2611.22179v1) | Notes/original retrieval and temporal presentation | Rule/pattern probes without extra RL | Three memory benchmarks, five probes and presentation/retrieval diagnostics | Similar simple-system scores leave complex-memory utility task-dependent; retrieved rules may remain unused |
| [ORDER](https://aclanthology.org/2026.findings-emnlp.2026/) | Prebuilt-index policy, source routing and budgets | Training-query gold coverage/source labels | Same 437/438 split, recall/coverage, judged answers and combination controls | No query-time LLM still uses supervision; narrow-domain source cues bound transfer |
| [SynthWorlds](https://arxiv.org/abs/2510.24427v3) | Entity surface mapping with facts/document graph retained | KG/LLM-assisted construction, paired testing | RM/SM closed-book/RAG/IRCoT/gold evidence and navigation | Knowledge-advantage gaps retain lexical/tokenization/retrieval differences |
| [MC-Search](https://arxiv.org/abs/2603.00873v1) | Multimodal search planning/process SFT | HAVE evidence-deletion utility, navigation entities and gold traces | Five topologies; answers/no-retrieval differences/HPS/RD, human and top-k tests | RD measures length only; gold-chain coverage leaves alternative valid paths open |

## Generated parametric evidence still needs checking

RING injects a corpus into a knowledge expert, then learns retrieval-text and answer generation. CPT updates memory projections; SFT/RL update router/search gate. Parameter separation reduces stage interference while leaving document-level auditability a separate requirement. Like [MergePRAG](protocol-comparison.md), it changes the evidence interface, but generated memory passages and merged passage experts have different update/removal granularities.

News-2025 test-query documents are absent from SFT/RL yet present in CPT. The experiment measures use of injected knowledge and query generalization. Strong external RAG can be more accurate at 8B, revealing a quality/service/update tradeoff. Finite sequential-injection stability leaves unlimited capacity and independent fact deletion unestablished.

## Training credit and counterfactual evidence value

BRIDGE encodes retrieval-first improvement in bilevel training. Correct-answer likelihood supplies signals to more top-k candidates, and query LoRA avoids corpus re-encoding. Its at-most-two-search protocol has a different budget from five-/ten-round methods. Combined likelihood/outcome rewards help empirically while leaving deletion of an entire retrieval action and re-running its counterfactual trajectory unmeasured.

Single-state first-order updates reduce retriever-update memory/time by about 49.7%/55.8%. Equal approximate training-time comparisons with more policy rollouts add useful controls. Ideal convergence still assumes exact gradients and smoothness/flatness conditions that finite optimization with hard top-k does not automatically meet.

CoEvo-Mem links exposure and memory value: retrieval determines which memories get feedback, and values influence later rankings. Updates see generated trajectories and scalar outcomes, excluding gold answer text. Scalar rewards remain supervision. LLM contributions and semantic/lexical/temporal propagation are utility proxies.

Its v2 updates only training splits, selects on validation and freezes testing. LoCoMo OpenQA splits QA inside each conversation; MC-10 tests new conversations with fixed graphs. MC disables memory evolution. GPT-4 reader substitutions also change compute conditions.

## Recalled memory may remain unapplied

Minimal BRIDGE presents notes and original text as an explicit baseline. Many benchmark comparators are quoted; matching readers leaves retrieval budgets distinct. Including BEAM Event Ordering can reverse the mean direction, motivating the paper's cautious similarity claim.

Its probes require applying prior rules/patterns in new tasks. Relevant rule passages can already be retrieved and enter the reader verbatim while failure persists. Extracting and front-loading rules changes outcomes, implicating presentation/application. These probes check generated-text constraints without executing real tasks, and twenty-scenario results give limited support for small rankings.

ORDER acts before retrieval. Three source labels collapse operationally into whether to add the parliamentary corpus; both newspaper corpora are always searched. The 80.1% three-class accuracy and 98.9% actual binary-routing accuracy answer different questions. Hard source exclusion loses recall without later recovery; choosing a prebuilt index differs from rechunking a corpus per query.

## Controlled worlds and controlled reasoning chains

SynthWorlds creates type-consistent synthetic names and maps them back to real names while retaining facts, phrasing and graph structure. One-step RAG can raise both absolute scores yet widen RM–SM gaps; IRCoT reduces gaps for several models. Gold-document reading further isolates recall, while naming, tokenization and LLM graph-construction effects remain.

MC-Search adds step-level retrieval coverage. HPS uses gold steps as denominator with duplicates counted once. RD is chain-length difference, so equal lengths can still omit evidence or use wrong dependencies. HAVE combines F1 loss after evidence deletion with navigation-entity checks to filter redundant chains, leaving alternative paths possible.

Top-three/top-five, soft-HPS, human evaluation and alternative-model reference chains address some top-one/single-judge sensitivity. The inspected body/appendix/source did not clearly specify training/test separation; gains retain that uncertainty. Error labels can overlap, so category percentages cannot be summed as disjoint failures.

[Home](../README.md) · [Structured index](../data/papers.json) · [Knowledge units and verifiers](knowledge-units-and-verification.md)
