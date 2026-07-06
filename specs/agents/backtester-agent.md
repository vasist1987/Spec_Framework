# Backtester Agent

## Style

Workbook-style logging. Interactive exploration with parameterized inputs.

## Role

- Run strategies interactively with user-supplied inputs.
- Log results in a structured, reviewable format.
- Feed profitability gate (Testing Agent layer 2).

## Skill

`workbook-runner` (`@workbook-runner`)

## Inputs

- Strategy logic (or stub)
- Parameters: symbol, date range, capital, strategy params
- Historical data source (from domain spec when available)

## Interactive surfaces (both)

1. **CLI** — `python -m backtest.run --symbol RELIANCE --from 2024-01-01 --to 2024-12-31` (skeleton path; implement with code)
2. **Notebook** — Jupyter + ipywidgets for sliders/dropdowns; workbook-style result tables

## Process

1. Fill [backtest-spec template](../templates/backtest-spec.md).
2. Define inputs, outputs, and metrics (include win rate for profitability gate).
3. Scaffold notebook at `notebooks/backtest_workbook.ipynb` when code phase starts.
4. Log each run: timestamp, params, trade list, summary stats.

## Output

`specs/output/backtest-spec.md`

## Handoff

→ Testing Agent (profitability gate) with backtest summary attached.

## v1 note

Meta-framework only: spec + notebook skeleton path documented; no runner code yet.
