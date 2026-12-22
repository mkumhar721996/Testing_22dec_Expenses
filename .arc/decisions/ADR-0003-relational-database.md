---
id: ADR-0003
category: component
title: Relational Database
status: accepted
superseded_by: null
component_id: comp_relational_database
responsibility: Stores users, expenses, categories and budgets; runs on PostgreSQL.
kind: infrastructure
split_reason: A backing data store the project uses but does not build.
rule: Expense data is persisted in PostgreSQL, accessed only by the Expenses API.
evidence:
- type: human
  ref: PostgreSQL (my recommendation, no repo evidence)
  by: the project owner
  date: '2026-12-22'
basis: stated
draft_key: components|relational database
---

## Context

Kept separate because A backing data store the project uses but does not build.

Grounded in the person's words ("PostgreSQL (my recommendation, no repo evidence)").

## Decision

**Rule.** Expense data is persisted in PostgreSQL, accessed only by the Expenses API.

Stores users, expenses, categories and budgets; runs on PostgreSQL.

## Alternatives considered

The draft recorded none for this component.

## Consequences

The draft recorded none for this component.

## Revisit when

The reason it is kept separate no longer holds (A backing data store the project uses but does not build).

## Evidence

Basis: stated.
- Stated by the project owner on 2026-12-22: "PostgreSQL (my recommendation, no repo evidence)"
