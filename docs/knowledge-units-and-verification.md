[Papers](../README.md)

# Knowledge units and verifiers: retrieval as a generation constraint

Protein, motion, image generation, modality completion, reaction prediction and secure-code systems retrieve more than passages. Compare retrieved units, generation interfaces and verification objects together: similarity, reference overlap and passing a check evaluate different reliability properties.

## Retrieval units and verification access

| Work | Knowledge unit | Generation interface | Evaluation | Verification boundary |
| --- | --- | --- | --- | --- |
| [PRISM](https://arxiv.org/abs/2510.11750v2) | Per-residue neighborhood structure/sequence vectors | Base-estimated sequence queries and mixed-attention decoding | AAR/PPL, predicted-fold RMSD/sc-TM/pLDDT and component time | Latent motifs and computational folding need experimental functional validation |
| [DualFlow](https://arxiv.org/abs/2509.24099v3) | Spatial/body/rhythm/music-matched motion | Multi-route cross-attention and rectified flow | Semantics, distributions, beat/synchrony, diversity and matched-hardware generation time | Default reaction sees ten future frames; L=0 supplies causal access |
| [ImageRAG](https://arxiv.org/abs/2502.09411v2) | Reference images after missing-concept diagnosis | Existing OmniGen/IP-Adapter/OminiControl interfaces | Feature similarity, GPTScore, conditional human ratings and retrieval removals | Diagnosis, reference coverage and generator capability bound gains |
| [RAG4DMC](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d1b4076ae067dd23bad5ac2693547a01-Abstract-Conference.html) | Complete internal samples and aligned/filtered external image–text pairs | Pseudo-embedding reranking, candidate generation and completion selection | Downstream-trained-model R@k/caption scores | Utility differs from per-completion truth; domain shift can hurt ordinary RAG |
| [Reaction-Thinker](https://proceedings.iclr.cc/paper_files/paper/2026/hash/788eacd23404e97282e465be89cf7a99-Abstract-Conference.html) | Same-prediction-type reaction neighbors | Case-based RAG branch or separate no-neighbor reasoning branch | Whole/subset EM, molecular validity, fingerprints and Retro* | Valid SMILES, similarity, retrosynthesis and observed products are distinct |
| [RESCUE](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7eb9349690db0925a9fb09dbe2ee7cf0-Abstract-Conference.html) | CWE guides, causes and repair slices | Draft/API/cause retrieval then prompted code generation | Function, CodeQL security and joint SecurePass | Passing within tool coverage leaves other vulnerabilities separate |
| [FHE-Coder](https://proceedings.iclr.cc/paper_files/paper/2026/hash/837bc5db12f3d394d220815a7687340c-Abstract-Conference.html) | Expert-augmented cryptographic API docs/examples | Parameter constraints, retrieval, generation/check/revision and subroutine composition | Compilation/function/security and generated-program runtime | Parameter estimation/rules leave whole-program general security unproven |
| [TTS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cba5f2c37ed6599fb9338e470a05e05a-Abstract-Conference.html) | Source support/refute/abstain on atomic claims | Self-excluded claim construction, peer filtering and summary | Answers/claims, stance flips and uninformative coordination | Incentives depend on independence, positive information margins and extraction consistency |

## What fine-grained retrieval changes

PRISM retrieves joint local-neighborhood representations per residue and learns aggregation. Main settings use deterministic top-thirty-five and a fixed CATH training library. The more general trainable latent-retrieval description is distinct from mechanisms implemented in individual tables. AAR assesses natural-sequence agreement; predicted folding adds structural evidence. Main-library, expanded-PDB and pretrained-knowledge access remain separate from biological function.

DualFlow retrieves text-decomposition/music-matched motion. Flow architecture, contrastive loss and synchrony constraints also shape quality; removing retrieval tests its contribution inside that model. Default ten-frame look-ahead permits anticipation, while L=0 UC is the history-only comparison. Text–motion R-Precision, beat synchronization and motion naturalness each need their own outcome.

ImageRAG diagnoses a missing concept in an initial image before fetching references. Existing image-conditioned generators avoid training a dedicated RAG model, yet initial generation, diagnosis and regeneration cost compute. Absolute human evaluation selects cases already judged as initial failures; some comparisons use figures published by prior systems. Rare-concept benefits retain that conditional sample and budget.

## Data completion and evidence answers have different denominators

RAG4DMC produces completed training data. Complete-sample tests evaluate retrained CLIP/LLaVA models, so R@1/5 or CIDEr gains assess data utility. The generator is frozen while cross-modal mappings and downstream models are trained. External samples need clustering/filtering and alignment; ordinary RAG can underperform direct generation on RSICD. BLEU against retrieved captions and image NIQE are candidate-selection proxies. ImageRAG repairs a single generated concept; RAG4DMC repairs training data.

Reaction-Thinker's RAG branch covers 81.7% of examples and gives 94.70% conditional EM. The 18.3% no-neighbor reasoning branch gives 68.24%; weighted overall EM is 89.86%. Same-base RAG ablation is 83.13 versus 77.35, a 7.5% relative gain. Reasoning-branch SFT-to-GRPO +13.9% is also relative.

Fingerprint reward produces a concrete proxy failure: copying reactants raises reward while reducing EM. Similarity therefore needs independent answer evaluation. CoT synthesis sees target products and filters by answers, so fluent explanations leave mechanism validation separate. Retro* retrosynthetic success supplies plausibility evidence; observed reaction products still require experiments.

## Combine security and function

RESCUE derives guidance/causes from real fixes and uses slices to reduce irrelevant logic. Hierarchical multi-view retrieval matches needed CWE/code evidence. SecureRate checks security alone, which a no-op may pass; SecurePass@1 requires the same output to pass functional tests and CodeQL. Functional coding benchmarks supply no standalone security conclusion. Some original models retain higher functional scores, bounding claims of universal no-harm.

FHE-Coder separates parameter/API/input-encryption checks and allows at most ten revision rounds. Dafny-style pseudocode constrains generation; Lattice Estimator supports parameters. These checks leave full C++ formal proof separate. Figure 8 incremental components focus on Vector Addition; complex tasks add subroutine composition. Latency chiefly compares generated-program execution with expert code, leaving agent request-to-completion time separate.

## Conditions for informative peer agreement

TTS excludes each source from claims used to score itself and subtracts agreement on mismatched claims. A/B groups reuse claim sets to reduce leave-one-out construction. Incentive arguments assume independent claim blocks, conditional source independence given truth, positive average information margins and consistency between text strategies and extracted stances. Shared copied errors/correlated manipulation can violate those assumptions.

The main reference-conditioned synthetic pool has four reliable, one low-quality and two unreliable sources; natural-web cases are small and separate. Across calls, seven-source evaluation uses about 174k input, 12.7k output and 116.9k reasoning tokens. Absence of truth labels and low compute are different properties. Incentive theory, synthetic adversarial tests and real source ecosystems retain distinct evidence levels.

[Home](../README.md) · [Structured index](../data/papers.json) · [Feedback and evaluation](feedback-and-evaluation.md)
