# Agent Eval Harness — Design

## Problem

AI agents (Claude Code, Codex, Cursor) produce code and text that varies between runs. There's no systematic way to:
1. Define expected agent behavior
2. Run agents against a test suite
3. Score and compare results across runs/models
4. Detect regressions

## Solution

An eval harness that:
- Defines **eval cases** (input + expected output + scoring criteria) in YAML
- **Runs** agents on each case in isolated git worktrees
- **Scores** outputs using pluggable scorers (exact match, test-based, diff size, contains)
- **Reports** per-case and aggregate results with regression tracking

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│ Eval Cases  │ ──► │   Runner     │ ──► │   Scorer    │
│ (YAML)      │     │ (git worktree│     │ (pluggable) │
└─────────────┘     │  + agent CLI)│     └──────┬──────┘
                    └──────────────┘            │
                                                ▼
                                         ┌─────────────┐
                                         │   Report    │
                                         │ (JSON)      │
                                         └─────────────┘
```

## Eval Case Format (YAML)

```yaml
id: refactor-extract-method
description: "Agent should extract a method from a long function"
input:
  repo: ./fixtures/checkout
  instruction: "Extract the discount calculation into a separate method"
expected:
  tests_pass: true
  diff_max_lines: 20
  method_name: calculateDiscount
scorers:
  - type: test_pass
    weight: 0.5
  - type: diff_size
    weight: 0.2
    max_lines: 20
  - type: contains
    weight: 0.3
    pattern: "calculateDiscount"
```

## Scorers (v1 — 4 built-in)

| Scorer | Description | Use case |
|--------|-------------|----------|
| `test_pass` | Run tests, check pass/fail | Code generation |
| `contains` | Output contains expected pattern | Flexible matching |
| `diff_size` | Score by diff size (smaller = better) | Refactoring tasks |
| `exact_match` | Output exactly matches expected | Deterministic tasks |

Deferred to v2: `llm_judge`, `semantic` (embedding similarity).

## Runners (v1)

| Runner | Description |
|--------|-------------|
| `claude-code` | Run via Claude Code CLI |
| `custom` | Custom command/script |

Deferred to v2: `codex`, `cursor`.

## Sandbox (non-negotiable)

Each eval case runs in an isolated git worktree:
1. Create worktree from the eval repo's HEAD
2. Run agent in worktree (agent can modify files)
3. Run tests in worktree
4. Capture diff
5. Score
6. Remove worktree

Agent output is treated as untrusted. Never run outside sandbox.

## Cost control (kill switches)

- Spend cap per run (default $5)
- Max concurrent cases (default 3)
- Timeout per case (default 5 min)
- All configurable via CLI flags

## Security

- Agent runs in isolated git worktree (no access to user's working tree)
- No network access for agent (firewall/container)
- API keys sourced from environment, never logged
- Agent output treated as untrusted (run tests, don't execute)

## Observability

- Structured logs per case (run ID, case ID, duration, score)
- Progress indicator (X/Y cases complete)
- Silent stall detection (timeout per case)
- Failed case trace (full agent output + diff)

## Non-goals (v1)

- No multi-agent orchestration
- No real-time streaming eval
- No custom model training
- No SaaS/hosted version
- No LLM-as-judge scorer (v2)
- No semantic similarity scorer (v2)
- No web dashboard (v2)
- No plugin system for custom scorers (v2)

## Failure statement

The harness must say "I could not determine this" when:
- Agent times out
- Agent crashes
- Output is unparseable
- Tests fail to run

Never fabricate a score. A case that cannot be scored is marked as `error`, not `fail`.

## Kill criteria

If after 5 real eval runs, the test_pass scorer has > 20% flaky rate → kill or fix eval cases. Do not ship a flaky scorer.
