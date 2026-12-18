# KPI-Architecture-Labs

Laboratory works for the **Software Requirements Modeling and Analysis** course (KPI).  
All five assignments follow a single domain — a **Gaming Items Marketplace** — building a traceable set of artifacts from data modeling to system architecture.

## Overview

Each lab was developed in a separate feature branch and merged via Pull Request. Models are maintained declaratively using **Mermaid** and documented in **Markdown**, keeping specifications, diagrams, and architectural decisions aligned across stages.

### Core Workflow

1. **Specification (`spec.md`)** — domain rules, actors, requirements, and acceptance criteria.
2. **Declarative Modeling (`*.mmd`)** — Mermaid sources rendered directly in each lab's `README.md`.
3. **Audit & Refinement (`ai/`)** — initial generation notes, gap analysis, and cross-model consistency checks.
4. **Architecture Decisions (`adr/` / `ADR-01.md`)** — rationale for structural, notation, and edge-case choices.
5. **Defense (`DEFENSE.md`)** — justification of scope boundaries, trade-offs, and traceability across models.

## Labs & Results

| # | Topic | Key Artifacts & Focus | Directory | Score |
| :- | :--- | :--- | :--- | :-: |
| 1 | Domain & Data Model (ER) | `erDiagram`, entities, attributes, cardinalities, normalization, [`ADR-01.md`](./lab1/ADR-01.md) | [`lab1/`](./lab1) | 16/16 |
| 2 | Requirements & Use Cases | Use Case diagram (`include`/`extend`), Gherkin scenarios, EARS, NFRs, traceability matrix | [`lab2/`](./lab2) | 16/16 |
| 3 | Interaction Modeling (Sequence) | `sequenceDiagram` per scenario (item purchase), activation bars, `alt`/`opt`/`loop`, [payment top-up ADR](./lab3/adr/0001-payment-topup-in-opt.md) | [`lab3/`](./lab3) | 16/16 |
| 4 | Process & Behavior (Activity) | Activity diagram (`flowchart`), branching, `fork`/`join` parallelism, [payment timeout ADR](./lab4/adr/0001-activity-diagram-and-payment-timeout.md) | [`lab4/`](./lab4) | 16/16 |
| 5 | System Architecture (Component) | Layered component diagram, provided/required interfaces, system boundary, [architecture ADR](./lab5/adr/0001-layered-component-architecture.md) | [`lab5/`](./lab5) | 16/16 |

## Repository Structure

```text
.
├── lab1/
│   ├── ai/
│   │   └── 01_initial_generation.md
│   ├── ADR-01.md
│   ├── DEFENSE.md
│   ├── README.md
│   ├── model.mmd
│   └── spec.md
├── lab2/
│   ├── ai/
│   │   └── 01_initial_generation.md
│   ├── DEFENSE.md
│   ├── README.md
│   ├── spec.md
│   └── use_cases.mmd
├── lab3/
│   ├── adr/
│   │   └── 0001-payment-topup-in-opt.md
│   ├── ai/
│   │   ├── 01_initial_generation.md
│   │   └── 02_audit_and_refinement.md
│   ├── DEFENSE.md
│   ├── README.md
│   ├── diagrams.md
│   ├── sequence.mmd
│   └── spec.md
├── lab4/
│   ├── adr/
│   │   └── 0001-activity-diagram-and-payment-timeout.md
│   ├── ai/
│   │   ├── 01_initial_generation.md
│   │   └── 02_audit_and_refinement.md
│   ├── DEFENSE.md
│   ├── README.md
│   ├── process.mmd
│   └── spec.md
├── lab5/
│   ├── adr/
│   │   └── 0001-layered-component-architecture.md
│   ├── ai/
│   │   ├── 01_initial_generation.md
│   │   └── 02_audit_and_refinement.md
│   ├── DEFENSE.md
│   ├── README.md
│   ├── architecture.mmd
│   └── spec.md
└── README.md
```

## Tools & Standards

- **Diagramming:** Mermaid (`erDiagram`, `flowchart`, `sequenceDiagram`)
- **Documentation:** Markdown, Gherkin (`Given/When/Then`), EARS, Architecture Decision Records (ADR)
- **Version Control:** Git / GitHub (feature branches and PR workflow per lab)

## Course Summary

- **Laboratory Works (1–5):** 80/80
- **Module Control Work (MKR):** 20/20 — 5 case-study tasks covering requirements analysis, ER, Use Case, Sequence, BPMN, and Component modeling
- **Final Result:** 100/100 (course completed)
