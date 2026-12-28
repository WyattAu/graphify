## graphify

This project has a graphify knowledge graph at graphify-out/.

Rules:
- When working on Graphify itself, use the repository's existing Graphify guidance. For codebase questions, prefer scoped graph queries where available; use the report for broad orientation. Do not use the graph as evidence when the task concerns the graph's correctness itself.
- If graphify-out/wiki/index.md exists, navigate it instead of reading raw files
- After modifying code files in this session, run `graphify update .` to keep the graph current (AST-only, no API cost)

## Where the truth lives

| Concern | File |
|---|---|
| Contract, hard rules, known traps | `AGENTS.md` |
| Architecture overview | `ARCHITECTURE.md` |
| CLI entry point | `graphify/cli.py` |
| Graph build and analysis engine | `graphify/build.py`, `graphify/analyze.py` |
| Always-on doc generators | `graphify/always_on/` |
| Test suite | `tests/` |
| Documentation site source | `docs/` |
| Release procedure | `RELEASING.md` |
