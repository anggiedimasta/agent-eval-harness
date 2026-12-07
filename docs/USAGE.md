# Agent Eval Harness — Usage Guide

## Status: Design phase (no code yet)

## Concept

Define eval cases in YAML, run agents against them, score results.

## Example workflow

```bash
# 1. Define eval cases
mkdir evals/
cat > evals/refactor.yaml << 'EOF'
id: refactor-extract-method
input:
  repo: ./fixtures/checkout
  instruction: "Extract discount calculation into calculateDiscount method"
expected:
  tests_pass: true
  method_name: calculateDiscount
scorers:
  - type: test_pass
    weight: 0.5
  - type: contains
    pattern: "calculateDiscount"
    weight: 0.3
  - type: diff_size
    max_lines: 20
    weight: 0.2
EOF

# 2. Run eval
agent-eval run --cases ./evals/ --agent claude-code --model claude-sonnet-4

# 3. View report
agent-eval report --run latest
```

## Eval case types

### Code generation
- Input: repo + instruction
- Expected: tests pass, diff size, patterns present
- Scorers: test_pass, diff_size, contains, exact_match

### Text generation
- Input: prompt
- Expected: semantic similarity, keyword presence
- Scorers: semantic, contains, llm_judge

### Decision making
- Input: scenario + options
- Expected: correct decision
- Scorers: exact_match, llm_judge

## CI integration

```yaml
# .github/workflows/eval.yml
name: Agent Eval
on: [push, pull_request]
jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: agent-eval run --cases ./evals/ --agent claude-code
      - run: agent-eval report --format github-comment
```

## Regression tracking

Each run is stored with a timestamp. Compare runs to detect:
- Pass rate changes
- Score regressions per case
- New failures
- Performance (duration) changes
EOF