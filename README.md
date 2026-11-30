### Hi, I'm Alec

I study Computer Science and Mathematics (applied track) at the University of Maryland, College Park, and graduate in May 2027. This past summer I was a software engineer intern at M&T Bank, working on Java Spring Boot services in core banking.

I like building systems from the ground up: databases, LLM routing, and tools for coding agents.

**Projects**

| Project | What it is | Stack |
|---|---|---|
| [tagteam](https://github.com/azhou555/tagteam) | Cross-agent code review. When one coding agent finishes a change, a different agent reviews it read-only. Works with Claude Code, Codex, Copilot CLI, Antigravity, and OpenCode. | Python |
| [gatoway](https://github.com/azhou555/gatoway) | Cost-aware LLM gateway. Routes each request to the cheapest of eight model rungs, based on embedding similarity to past requests, with circuit breakers and an eval harness. | Python, FastAPI, Postgres + pgvector |
| [dbb](https://github.com/azhou555/dbb) | Relational database engine from scratch: page storage, B+ tree index, hand-written SQL parser, Volcano executor, cost-based optimizer. | Rust |
| [ccross](https://github.com/azhou555/CrosswordSolver) | Crossword solver in progress. A fine-tuned T5 clue encoder proposes answers (data: 7.5M clue pairs), and a parser builds slot-intersection graphs from .puz grids. Next: the GNN solver and support for the 86K-grid .xd corpus. | Python, PyTorch |
| [gritter](https://github.com/azhou555/gritter) | Ask questions about any codebase and get answers with file and line citations. AST-aware chunking and hybrid dense + BM25 retrieval. On [PyPI](https://pypi.org/project/gritter/). | Python |
| [zed-leetcode](https://github.com/azhou555/zed-leetcode) | Browse, test, and submit LeetCode problems inside the Zed editor, built on a language server. | Rust |

**Open source**

- [questdb/questdb#7295](https://github.com/questdb/questdb/pull/7295): enable partition pruning when the designated timestamp is wrapped in a same-type `CAST` (open)

**Elsewhere**

[aleczhou.dev](https://aleczhou.dev) · [LinkedIn](https://linkedin.com/in/alec-zhou-a59863286/)
