# Agent Eval Harness — Design

## Problem

AI agents (Claude Code, Codex, Cursor) produce code and text that varies between runs. There's no systematic way to:
1. Define expected agent behavior
2. Run agents against a test suite
3. Score and compare results across runs/models
4. Detect regressions

## Solution

An eval harness that:
- Defines **eval cases** (input + expected output + scoring criteria)
- **Runs** agents on each case in isolated environments
- **Scores** outputs using pluggable scorers (exact match, test-based, LLM-as-judge, semantic similarity)
- **Reports** per-case and aggregate results with regression tracking

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│ Eval Cases  │ ──► │   Runner     │ ──► │   Scorer    │
│ (YAML/JSON) │     │ (agent exec) │     │ (pluggable) │
└─────────────┘     └──────────────┘     └──────┬──────┘
                                                │
                                                ▼
                                         ┌─────────────┐
                                         │   Report    │
                                         │ (JSON/HTML) │
                                         └─────────────┘
```

## Eval Case Format

```yaml
id: refactor-extract-method
description: "Agent should extract a method from a long function"
input:
  file: src/checkout.ts
  instruction: "Extract the discount calculation into a separate method"
expected:
  tests_pass: true
  diff_max_lines: 20
  method_name: "calculateDiscount"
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

## Scorers

| Scorer | Description | Use case |
|--------|-------------|----------|
| `exact_match` | Output exactly matches expected | Deterministic tasks |
| `contains` | Output contains expected pattern | Flexible matching |
| `test_pass` | Run tests, check pass/fail | Code generation |
| `diff_size` | Score by diff size (smaller = better) | Refactoring tasks |
| `llm_judge` | LLM evaluates quality | Open-ended tasks |
| `semantic` | Embedding similarity | Text generation |

## Runners

| Runner | Description |
|--------|-------------|
| `claude-code` | Run via Claude Code CLI |
| `codex` | Run via OpenAI Codex CLI |
| `cursor` | Run via Cursor |
| `custom` | Custom command/script |

## Report Format

```json
{
  "run_id": "2026-12-07T10:00:00Z",
  "model": "claude-sonnet-4",
  "agent": "claude-code",
  "cases": [
    {
      "id": "refactor-extract-method",
      "score": 0.85,
      "scorers": {
        "test_pass": 1.0,
        "diff_size": 0.8,
        "contains": 1.0
      },
      "passed": true,
      "duration_ms": 12340
    }
  ],
  "aggregate": {
    "total_cases": 50,
    "passed": 42,
    "failed": 8,
    "avg_score": 0.84,
    "pass_rate": 0.84
  }
}
```

## Tech Stack (planned)

- **Language:** TypeScript (Bun) or Go
- **Storage:** JSON files (no DB for v1)
- **UI:** CLI + optional web dashboard
- **CI integration:** GitHub Actions workflow

## Non-goals (v1)

- No multi-agent orchestration
- No real-time streaming eval
- No custom model training
- No SaaS/hosted version
EOF