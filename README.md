# Pharmacovigilance Intake Triage Assistant

AI-assisted triage of safety and product quality reports, with people in control of the decisions.

> **Status: design stage, rebuilding from scratch.** This repository shows the idea and roadmap. Implementation is private while under development.

## Problem

Incoming reports arrive as free text. Each must be checked for an **adverse event (AE)**, a **product quality complaint (PQC)**, or both, then sent to the right team quickly and traceably.

## Approach

```mermaid
flowchart LR
    A[Incoming report] --> B[Extract text]
    B --> C[Redact personal data]
    C --> D[AI assessment]
    D --> E[Rule-based routing]
    E --> F[Human review]
    E --> G[Safety or quality team]
    F --> G
    F --> H[Close]
    E --> H
```

## Design principles

- **Privacy first:** personal data is redacted before any AI model sees the text.
- **AI suggests, rules route:** routing follows explicit, testable business rules.
- **Human in the loop:** serious and uncertain cases go to a person.
- **Auditable:** actions are recorded in an append-only audit trail.
- **Role-based access:** users see and do only what their role allows.

## Planned stack

React, FastAPI, SQLite for the prototype, and a configurable LLM provider

## Roadmap

| Milestone | Scope | Status |
|---|---|---|
| 1. Design | Workflow and principles | Drafted |
| 2. Intake | Text extraction and redaction | Planned |
| 3. Triage | AI assessment and routing | Planned |
| 4. Review | Human review and audit trail | Planned |
| 5. Evaluation | Accuracy on synthetic test cases, especially missed serious events | Planned |

## Disclaimer

A personal learning project using synthetic data only. Not for clinical or regulatory use.
