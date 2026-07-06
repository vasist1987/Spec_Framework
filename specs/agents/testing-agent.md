# Testing Agent

## Layers

### Layer 1 — Unit tests

- One test file per module under test.
- Target ≥80% line coverage.
- Lightweight: test behavior, not implementation details.

### Layer 2 — Profitability validation gate

- Backtest must show ≥80% **win rate** (profitable trades / total trades).
- Runs after unit tests pass; uses Backtester outputs or inline backtest.

## Skill

- Layer 1: `coverage-gate` (`@coverage-gate`)
- Layer 2: `profitability-gate` (`@profitability-gate`)

## Inputs

- `specs/output/design-spec.md`
- Implemented code
- `specs/output/backtest-spec.md` (for layer 2)

## Process

1. Write [test-spec](../templates/test-spec.md): what to test, coverage target, gate criteria.
2. Layer 1: single `test_<module>.py` per module; run coverage (pytest-cov when wired).
3. Layer 2: verify win rate ≥80% from backtest results.
4. Report pass/fail per gate.

## Output

`specs/output/test-spec.md`

## Handoff

- Pass both gates → eligible for live (with human approval).
- Fail → back to implementation or Backtester.

## Tooling note

Coverage tooling not wired in v1 framework. Test spec defines criteria; wire `pytest` + `pytest-cov` when code lands.
