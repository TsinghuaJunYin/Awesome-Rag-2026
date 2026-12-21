[Papers](../README.md)

# Coverage and related methods

Core studies address retrieval control, evidence organization, compression/caching, generation-side grounding, RAG privacy or direct RAG evaluation. The related works below help explain retrieval and application interfaces; their measured tasks remain explicit.

- [GQR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/015d6a156390d23c19d17651d60b3db6-Abstract-Conference.html)：Visual-document ranking and query refinement; no answer-generation evaluation.
- [RGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8c194e385f1d116710e24c30315dd2f-Abstract-Conference.html)：Graph navigation evaluates ranking/scan budgets without downstream RAG generation.
- [Tool-REX](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e54a9889f1048526365ed8fb56c8c8cd-Abstract-Conference.html)：Tool-description retrieval/reranking; no tool execution or RAG-answer evaluation.
- [TTS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cba5f2c37ed6599fb9338e470a05e05a-Abstract-Conference.html)：Peer scoring and summarization of provided sources; document-retrieval control is outside the study.
- [DualFlow](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a783b0bba6aaa9dec34aca6500d853cd-Abstract-Conference.html)：The main contribution is rectified-flow motion generation with an auxiliary retrieval interface.
- [FHE-Coder](https://proceedings.iclr.cc/paper_files/paper/2026/hash/837bc5db12f3d394d220815a7687340c-Abstract-Conference.html)：A secure FHE-agent framework; RAG is one component with an isolated ablation on a single task.
- [Aria](https://proceedings.iclr.cc/paper_files/paper/2026/hash/13d08d8dee96cacff8ccac07d512bf2e-Abstract-Conference.html)：Lean-statement autoformalization and semantic checking use retrieval as auxiliary definition grounding.

- [RRK](https://aclanthology.org/2026.emnlp-main.1336/): listwise reranking of compressed documents, evaluated on BEIR/TREC with nDCG@10; final RAG answer quality is outside its experiments.
