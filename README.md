# James H. Dawdy, JD

**Attorney & Legal Engineer · Founder, [Freecase AI, Inc.](https://app.freecase.ai) (NVIDIA Inception Member) · Chicago, IL**

Practicing trial attorney who designs, builds, and evaluates production legal AI systems. My focus is at the intersection of legal search, retrieval engineering, model evaluation, and real-world litigation judgment.

---

## Flagship Product — [Freecase AI](https://app.freecase.ai)

Active commercial legal-research SaaS built from the ground up on PostgreSQL 18.6:

- **National Legal Corpus:** 10.8M U.S. court opinions (9.4M canonical clusters, 74.1M citation edges) and 2.07M statute sections across all 51 U.S. jurisdictions (18.6M citation aliases) in a 447 GB PostgreSQL 18.6 database with 100% RAM residency.
- **NomoCite (LLM Citator):** Multi-model ensemble detecting negative treatment of cited authority; achieved 100% negative-treatment recall (0 missed bad law), 100% trap-case accuracy, and 90% exact-case attribution on a 31-opinion adversarial benchmark across 8 LLMs at <$0.001/opinion using open-source models.
- **Legal Search & Retrieval:** Retrieve-then-rerank combining BM25, Westlaw-style terms-and-connectors & proximity grammar, LLM query understanding, and a neutral 284-court authority model (reduced *Iqbal* 158K-citer queries from 60s timeout to <1s).
- **Agent Integration:** Published [`freecase-mcp`](https://github.com/jimdawdy-hub/freecase-mcp) on PyPI for programmatic case-law and statute search from MCP-compatible AI agents.

---

## Selected Open-Source Projects

| Repository | Description |
|---|---|
| [Local-LLM-Launcher-GUI](https://github.com/jimdawdy-hub/Local-LLM-Launcher-GUI) | Hardware-aware GUI for launching and tuning local models with vLLM and llama.cpp (51★, 7 forks) |
| [freecase-mcp](https://github.com/jimdawdy-hub/freecase-mcp) | PyPI MCP server for searching U.S. case law and statutes from AI agents |
| [legal-doc-processor](https://github.com/jimdawdy-hub/legal-doc-processor) | Local PII-redaction pipeline converting PDF, Word, email, and slide files into structured JSONL/PDF datasets |
| [moralitybench](https://github.com/jimdawdy-hub/moralitybench) | [MoralityBench.ai](https://moralitybench.ai) — Open benchmark evaluating 21 frontier LLMs across MFQ-2, EPQ, 440 operational dilemmas, and University of Alabama–scored DIT-2 |
| [tdd-guard](https://github.com/jimdawdy-hub/tdd-guard) & [vibecode-enforcer](https://github.com/jimdawdy-hub/vibecode-enforcer) | TDD enforcement hooks and tiered verification guardrails for AI coding agents |
| [typed-signal-networks](https://github.com/jimdawdy-hub/typed-signal-networks) | Diagnostic code, checkpoints, and evaluation suite for complex-valued capsule affine robustness (ICIPCN 2027) |

---

## Upstream Open-Source Contributions

| Project | Contributions |
|---|---|
| [gburd/pg_fts](https://github.com/gburd/pg_fts) | Credited co-author on v1.13.0 Westlaw-style proximity search (32.5× compound-phrase speedup, 3.55× overall vs. stock) and v1.15.2 fix for a silent wrong top-k Block-max WAND bug (`ROADMAP I26`) present since v1.3.0; upstream validated its wide parser byte-for-byte against my fork |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 5 merged PRs: silent model-substitution fix, CLI loading status, llama.cpp arg inheritance, editable-install path loading, evaluation robustness ([#5900](https://github.com/unslothai/unsloth/pull/5900), [#5901](https://github.com/unslothai/unsloth/pull/5901), [#5902](https://github.com/unslothai/unsloth/pull/5902), [#5909](https://github.com/unslothai/unsloth/pull/5909), [#6677](https://github.com/unslothai/unsloth/pull/6677)) |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 2 merged agent-runtime PRs: LLM idle-timeout fallback recovery and Xiaomi MiMo multi-turn tool-calling fix ([#80449](https://github.com/openclaw/openclaw/pull/80449), [#81589](https://github.com/openclaw/openclaw/pull/81589)) |
| [code-memory](https://github.com/kapillamba4/code-memory), [Cotal](https://github.com/Cotal-AI/Cotal), [openclaw-nerve](https://github.com/daggerhashimoto/openclaw-nerve), [basalt](https://github.com/jesdga95/basalt) | Merged fixes for multi-threaded SQLite/sqlite-vec indexing ([#11](https://github.com/kapillamba4/code-memory/pull/11)), agent CLI safety ([#4511](https://github.com/Cotal-AI/Cotal/pull/4511)), Linux Vulkan Whisper ([#319](https://github.com/daggerhashimoto/openclaw-nerve/pull/319)), and Blackwell dual-GPU runs ([#737](https://github.com/jesdga95/basalt/pull/737)) |
| [HazyResearch/legalbench](https://github.com/HazyResearch/legalbench) & [nvdriver](https://github.com/nvdriver/nvdriver) | Submitted 3 LegalBench scorer-bug PRs ([#50](https://github.com/HazyResearch/legalbench/pull/50), [#51](https://github.com/HazyResearch/legalbench/pull/51), [#52](https://github.com/HazyResearch/legalbench/pull/52)) and a Rust PCIe P2P / BAR1 DMA mapping PR ([#529](https://github.com/nvdriver/nvdriver/pull/529)) |

---

## Research & Legal Leadership

- **"When Learned Phase Is Not Enough: A Diagnostic Evaluation of Typed Neural Signals for Affine Robustness,"** accepted, *2027 IEEE 7th International Conference on Image Processing and Capsule Networks (ICIPCN 2027)*.
- **"Artificial Intelligence in Legal Practice: What Every Attorney Needs to Know,"** *ISBA Legal Technology* (June 2026); additional articles in *ABA International Law News*, *Illinois Bar Journal*, and *Illinois Trial Lawyers Association Journal*.
- **Illinois State Bar Association**, Standing Committee on Legal Technology (`2024 – Present`) · **ABA International Law Section**, Central/East Asia & China Steering Committee (`2026–2027`).

---

## Core Stack

`Python` · `SQL / PostgreSQL 18` · `C (PostgreSQL extensions)` · `BM25 / RAG` · `MCP` · `vLLM` · `llama.cpp` · `PyTorch` · `Linux` · `Docker` · `Proxmox`

---

## Contact

[jim@legalmed.pro](mailto:jim@legalmed.pro) · [app.freecase.ai](https://app.freecase.ai) · [linkedin.com/in/jamesdawdy](https://www.linkedin.com/in/jamesdawdy) · [moralitybench.ai](https://moralitybench.ai)
