# Agent Eval Harness — Task List

## Phase 0 — Setup
- [ ] T0.1 Scaffold Bun + TS project
- [ ] T0.2 Add js-yaml dependency
- [ ] T0.3 Define eval case TypeScript types
- [ ] T0.4 Create eval case JSON schema

## Phase 1 — Core engine
- [ ] T1.1 Eval case loader (YAML → typed object)
- [ ] T1.2 Case validation (required fields, scorer types)
- [ ] T1.3 Sandbox runner (git worktree create/cleanup)
- [ ] T1.4 Agent execution (subprocess, timeout, capture stdout/stderr)
- [ ] T1.5 Diff capture (git diff in worktree)
- [ ] T1.6 Test execution (run test command, capture pass/fail)
- [ ] T1.7 Scorer: test_pass
- [ ] T1.8 Scorer: contains
- [ ] T1.9 Scorer: diff_size
- [ ] T1.10 Scorer: exact_match
- [ ] T1.11 Score aggregation (weighted sum)
- [ ] T1.12 JSON report generation

## Phase 2 — CLI
- [ ] T2.1 `agent-eval run` command
- [ ] T2.2 `agent-eval report` command (latest + specific run)
- [ ] T2.3 `agent-eval init` command (scaffold eval dir)
- [ ] T2.4 Progress indicator (X/Y cases)
- [ ] T2.5 Error handling (timeout, crash, unparseable)
- [ ] T2.6 Exit codes (0=all pass, 1=some fail, 2=error)

## Phase 3 — Regression tracking
- [ ] T3.1 Store run results (timestamped JSON)
- [ ] T3.2 Compare runs (pass rate, score, duration)
- [ ] T3.3 Report regression (new failures, score drops)

## Phase 4 — Testing
- [ ] T4.1 Unit tests for each scorer
- [ ] T4.2 Integration test: full eval run on sample case
- [ ] T4.3 Test: agent timeout handling
- [ ] T4.4 Test: agent crash handling
- [ ] T4.5 Test: worktree cleanup on failure

## Phase 5 — First eval cases
- [ ] T5.1 5 sample eval cases (refactor, bug fix, feature, test, docs)
- [ ] T5.2 Run against claude-code, verify results
- [ ] T5.3 Kill criteria check (flaky rate < 20%)

## v2 (gated)
- [ ] llm_judge scorer
- [ ] semantic scorer
- [ ] codex/cursor runners
- [ ] Web dashboard
- [ ] Plugin system for custom scorers
EOF