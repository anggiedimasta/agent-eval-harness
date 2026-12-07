# Agent Eval Harness

Evaluate AI agent outputs against expected results. CLI-only, JSON reports, git-versioned eval cases.

## Status: Design phase (docs only, v1 not yet built)

## Vision

Evaluate AI agent outputs (code, text, decisions) against:
- Expected outputs (golden files)
- Behavioral invariants (tests pass, no regressions)
- Quality metrics (correctness, completeness, style)

## Architecture

- **Eval cases**: YAML definitions of input → expected output + scorers
- **Runner**: Executes agent in isolated git worktree
- **Scorers**: 4 built-in (test_pass, contains, diff_size, exact_match)
- **Reports**: Per-case + aggregate JSON

## Docs

- [docs/DESIGN.md](docs/DESIGN.md) — architecture and design
- [docs/USAGE.md](docs/USAGE.md) — usage guide
- [docs/PLAN.md](docs/PLAN.md) — build plan
- [docs/TASKS.md](docs/TASKS.md) — task list
EOF
echo "updated"