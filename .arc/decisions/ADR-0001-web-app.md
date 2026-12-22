---
id: ADR-0001
category: component
title: Web App
status: accepted
superseded_by: null
component_id: comp_web_app
responsibility: Browser UI where people record, categorise and review their expenses,
  budgets and reports.
kind: web_ui
split_reason: The system needs a user-facing client, which is a different runtime
  from the API.
talks_to:
- component_id: comp_expenses_api
  interaction: sync
  evidence: web client calls backend API
rule: The Web App reaches expense data only through the Expenses API.
evidence:
- type: human
  ref: I want to build Advanced expenses tracker system
  by: the project owner
  date: '2026-12-22'
basis: stated
draft_key: components|web app
---

## Context

Kept separate because The system needs a user-facing client, which is a different runtime from the API.

Grounded in the person's words ("I want to build Advanced expenses tracker system").

## Decision

**Rule.** The Web App reaches expense data only through the Expenses API.

Browser UI where people record, categorise and review their expenses, budgets and reports.

## Talks to

- **Expenses API** (sync) — web client calls backend API

## Alternatives considered

The draft recorded none for this component.

## Consequences

The draft recorded none for this component.

## Revisit when

The reason it is kept separate no longer holds (The system needs a user-facing client, which is a different runtime from the API).

## Evidence

Basis: stated.
- Stated by the project owner on 2026-12-22: "I want to build Advanced expenses tracker system"
