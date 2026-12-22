---
id: ADR-0002
category: component
title: Expenses API
status: accepted
superseded_by: null
component_id: comp_expenses_api
responsibility: Serves expense, category, budget and report operations to clients
  and owns all writes to the expense data.
kind: api_service
split_reason: Central backend holding business rules and data access for every client.
talks_to:
- component_id: comp_relational_database
  interaction: sync
  evidence: API persists data
rule: Only the Expenses API reads and writes the Relational Database.
evidence:
- type: human
  ref: I want to build Advanced expenses tracker system
  by: the project owner
  date: '2026-12-22'
basis: stated
draft_key: components|expenses api
---

## Context

Kept separate because Central backend holding business rules and data access for every client.

Grounded in the person's words ("I want to build Advanced expenses tracker system").

## Decision

**Rule.** Only the Expenses API reads and writes the Relational Database.

Serves expense, category, budget and report operations to clients and owns all writes to the expense data.

## Talks to

- **Relational Database** (sync) — API persists data

## Alternatives considered

The draft recorded none for this component.

## Consequences

The draft recorded none for this component.

## Revisit when

The reason it is kept separate no longer holds (Central backend holding business rules and data access for every client).

## Evidence

Basis: stated.
- Stated by the project owner on 2026-12-22: "I want to build Advanced expenses tracker system"
