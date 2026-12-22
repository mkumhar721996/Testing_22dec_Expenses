# ADR Index

One line per decision — the rule, not the reasoning. Read the full ADR (`.arc/decisions/ADR-NNNN-*.md`) for context and rationale.

## Accepted — binding rules

| ADR | Category | Status | Rule |
|---|---|---|---|
| ADR-0001 | component | accepted | The Web App reaches expense data only through the Expenses API. |
| ADR-0002 | component | accepted | Only the Expenses API reads and writes the Relational Database. |
| ADR-0003 | component | accepted | Expense data is persisted in PostgreSQL, accessed only by the Expenses API. |
| ADR-0004 | deployment_target | accepted | All components run in a local development environment with no cloud-specific services. |
| ADR-0005 | cross_cutting | accepted | All user-facing features are delivered through the Web App backed by the Expenses API. |
