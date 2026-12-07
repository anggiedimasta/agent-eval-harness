# Agent Eval Harness

A framework for evaluating AI agent outputs against expected results.

## Status: Design phase (docs only)

## Vision

Evaluate AI agent outputs (code, text, decisions) against:
- Expected outputs (golden files)
- Behavioral invariants (tests pass, no regressions)
- Quality metrics (correctness, completeness, style)

## Architecture (planned)

- **Eval cases**: YAML/JSON definitions of input → expected output
- **Runners**: Execute agent on each case, capture output
- **Scorers**: Compare output to expected (exact match, semantic, test-based)
- **Reports**: Per-case results, aggregate metrics, regression tracking

## Docs

- [docs/DESIGN.md](docs/DESIGN.md) — architecture and design
- [docs/USAGE.md](docs/USAGE.md) — usage guide
- [artifacts/](artifacts/) — sample eval cases and results
