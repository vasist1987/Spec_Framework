# Generic Spec-Based Framework

This repository contains a **generic framework** for building modular, spec-driven systems using agents, skills, and specs.  
It is designed to be **project-agnostic** — meaning it can be applied to trading bots, data pipelines, or any other domain.

---

## Purpose
- Provide a **spec-first approach** for building complex systems.
- Ensure **token efficiency** by isolating tasks and minimizing context usage.
- Enable **scalability** across multiple domains (equities, options, crypto, forex, etc.).

---

## Components

### Agents
- **Planning Agent**  
  - Relentlessly interviews until requirements are clear.  
  - Validates feasibility before delegation.  
  - Output: Minimal-token requirement spec.

- **Architect Agent**  
  - Generates structured specs following SOLID principles.  
  - Decides packages/libraries.  
  - Delegates tasks downstream.  
  - Output: Design spec + implementation plan.

- **Testing Agent**  
  - Layer 1: Lightweight unit tests (~80% coverage).  
  - Layer 2: Profitability validation gate (≥80% backtest profitability).  
  - Output: Test spec + validation criteria.

- **Backtester Agent**  
  - Python notebook with widgets.  
  - Runs strategies interactively.  
  - Logs results workbook-style.  
  - Output: Backtest spec + notebook skeleton.

---

### Skills
- **Grill-Me / Grill-With-Docs** → requirement clarification  
- **Caveman / Ponytail** → architectural planning & delegation  
- **Coverage Gate** → unit test validation  
- **Profitability Gate** → backtest validation  
- **Workbook Runner** → interactive backtester  

---

### Specs
- **Project Spec** → overarching spec linking agents  
- **Task Specs** → isolated Markdown files per agent  
- **Domain Specs** → added separately per project (e.g., trading bot specifics)  

---

## Principles
- **Modularity** → loosely coupled agents/specs  
- **Token Efficiency** → isolated tasks, minimal context per call  
- **Scalability** → extendable to any domain or project type  

---

⚠️ **Note:**  
This framework is **generic** and lives in Cursor rules.  
Project-specific logic (e.g., trading bot strategies) should be defined in separate Markdown files and plugged into this framework when required.
