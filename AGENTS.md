# Trade Bot — Agent Router

Spec-driven, manually routed workflow. Jump phases when appropriate; run validation gates before live trading.

## Agents

| Agent | Spec | Skill | Output |
|-------|------|-------|--------|
| Planning | [planning-agent](specs/agents/planning-agent.md) | `grill-me` (personal) | `specs/output/requirement-spec.md` |
| Architect | [architect-agent](specs/agents/architect-agent.md) | `caveman-ponytail` (personal) | `specs/output/design-spec.md`, `specs/output/implementation-plan.md` |
| Testing | [testing-agent](specs/agents/testing-agent.md) | `coverage-gate` | `specs/output/test-spec.md` |
| Backtester | [backtester-agent](specs/agents/backtester-agent.md) | `workbook-runner` | `specs/output/backtest-spec.md` |

## Typical flow

```
Planning → Architect → [implement] → Testing → Backtester → [live]
              ↑___________________________________|  (iterate on failure)
```

## How to invoke

1. Read [project-spec](specs/project-spec.md) for principles and links.
2. Open the agent spec for the current phase.
3. Use the matching skill (`@grill-me`, `@caveman-ponytail`, etc.).
4. Write outputs to `specs/output/` using templates in `specs/templates/`.

## Gates (before live)

- **Coverage Gate**: ≥80% line coverage, single test file per module (see Testing agent).
- **Profitability Gate**: ≥80% win rate on backtest trades (see Testing agent).

## Domain specs

Trading-specific specs (NSE, FYERS, options, crypto) live in `specs/domain/`. Framework stays domain-agnostic.
