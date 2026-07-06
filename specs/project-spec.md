# Project Spec — Trade Bot

## Goal

Python trading bot for NSE equity/options (FYERS) and later crypto (CoinSwitch). This document links the spec-driven agent framework; it does not define trading logic.

## Principles

1. **Modularity** — Agents and specs are loosely coupled. Each agent reads only its spec + prior outputs.
2. **Token efficiency** — Minimal context per call. Use isolated task specs; avoid loading full project history.
3. **Scalability** — Framework extends to any market (equities, options, crypto, forex) via domain specs in `specs/domain/`.

## Stack (decided)

| Layer | Choice |
|-------|--------|
| Language | Python |
| Broker (NSE) | FYERS API |
| Backtest (interactive) | CLI args + Jupyter notebook (ipywidgets) |
| Unit tests | pytest (tooling wired when code exists) |

## Agent chain

```
Planning Agent  →  requirement-spec.md
Architect Agent →  design-spec.md + implementation-plan.md
[Implementation — human or coding agent]
Testing Agent   →  test-spec.md (+ coverage gate)
Backtester Agent → backtest-spec.md (+ profitability gate)
```

Workflow is **flexible** — skip or revisit phases as needed. Gates apply before live orders.

## Spec layout

```
specs/
├── project-spec.md          ← you are here
├── agents/                  ← per-agent instructions
├── templates/               ← output formats
├── output/                  ← generated artifacts (gitignored or committed per choice)
└── domain/                  ← NSE, FYERS, crypto specs (added separately)
```

## Validation gates

| Gate | Skill | Criterion |
|------|-------|-----------|
| Coverage | `coverage-gate` | ≥80% line coverage, one test file per module |
| Profitability | `profitability-gate` | ≥80% win rate on backtest trades |

## References

- Agent router: [AGENTS.md](../AGENTS.md)
- Cursor rule: `.cursor/rules/spec-framework.mdc`
