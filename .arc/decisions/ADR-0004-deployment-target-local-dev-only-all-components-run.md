---
id: ADR-0004
category: deployment_target
title: 'Deployment target: Local / dev-only: all components run on a developer machine;
  no cloud provider'
status: accepted
superseded_by: null
component_id: null
rule: All components run in a local development environment with no cloud-specific
  services.
decision: 'Local / dev-only: all components run on a developer machine; no cloud provider,
  region or production environment chosen yet, and region topology is open.'
evidence:
- type: human
  ref: "Not chosen yet \u2014 run locally or dev-only for now"
  by: the project owner
  date: '2026-12-22'
basis: stated
draft_key: deployment_target|
---

## Context

Grounded in the person's words ("Not chosen yet — run locally or dev-only for now").

## Decision

**Rule.** All components run in a local development environment with no cloud-specific services.

Local / dev-only: all components run on a developer machine; no cloud provider, region or production environment chosen yet, and region topology is open.

## Revisit when

The deployment target or its hosting constraints change.

## Evidence

Basis: stated.
- Stated by the project owner on 2026-12-22: "Not chosen yet — run locally or dev-only for now"
