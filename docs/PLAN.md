# Agent Eval Harness — Plan

## v1 scope (2 weeks)

### Week 1 — Core engine
- Day 1-2: Eval case loader (YAML parsing + validation)
- Day 2-3: Sandbox runner (git worktree creation/cleanup)
- Day 3-4: Agent execution (subprocess, timeout, capture output + diff)
- Day 4-5: Scorers (test_pass, contains, diff_size, exact_match)
- Day 5: JSON report generation

### Week 2 — Polish + testing
- Day 6-7: CLI (run, report, init commands)
- Day 7: Regression tracking (compare runs)
- Day 8: Error handling (timeout, crash, unparseable output)
- Day 8-9: Tests (unit + integration)
- Day 9-10: Documentation + first 5 eval cases
- Day 10: Playtest + kill criteria check

## Tech stack

- **Language:** TypeScript (Bun) — matches geo-auditor
- **Storage:** JSON files (no DB)
- **Dependencies:** js-yaml, (no LLM SDK for v1)
- **CLI:** Bun with shebang

## Kill criteria

If after 5 real eval runs, test_pass scorer has > 20% flaky rate → kill or fix eval cases.
EOF