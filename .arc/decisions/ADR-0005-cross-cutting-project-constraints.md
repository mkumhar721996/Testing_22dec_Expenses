---
id: ADR-0005
category: cross_cutting
title: 'Cross-cutting: Project constraints'
status: accepted
superseded_by: null
component_id: null
rule: All user-facing features are delivered through the Web App backed by the Expenses
  API.
decision: '- Clients: web app only; no mobile app and no background worker for now.

  - Integrations: no third-party integrations (no bank feeds, email, identity provider
  or currency rates) and no sign-in provider for now.'
evidence:
- type: human
  ref: None for now
  by: the project owner
  date: '2026-12-22'
- type: human
  ref: Web app only for now (my recommendation); background jobs can come later
  by: the project owner
  date: '2026-12-22'
basis: stated
draft_key: cross_cutting_concerns|project constraints
---

## Context

Grounded in the person's words ("None for now"), the person's words ("Web app only for now (my recommendation); background jobs can come later").

## Decision

**Rule.** All user-facing features are delivered through the Web App backed by the Expenses API.

- Clients: web app only; no mobile app and no background worker for now.
- Integrations: no third-party integrations (no bank feeds, email, identity provider or currency rates) and no sign-in provider for now.

## Revisit when

What this decision rests on, named under Evidence, changes.

## Evidence

Basis: stated.
- Stated by the project owner on 2026-12-22: "None for now"
- Stated by the project owner on 2026-12-22: "Web app only for now (my recommendation); background jobs can come later"
