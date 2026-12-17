# ADR-004 — Deploy EAPB-2314 data model changes to ncuedu--dev1 and open a PR to main

**Date:** 2026-12-17 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

The data model work for EAPB-2314 was validated and was ready to go to the dev sandbox.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Proceed** | Delivers the data model to dev and opens review | Commits the changes to the shared branch and sandbox |
| **B — Don't proceed** | No changes to the sandbox | Work stays unreviewed |

## Decision

Build, validate and deploy the EAPB-2314 data model to ncuedu--dev1, push to branch state-authorizations, open a PR to main and comment on EAPB-2314.

## Why

Cameron approved the delivery steps.

## Consequences

**Accepted costs:**
- The sandbox holds the change before production review

**What this forecloses:**
- None recorded.

**Revisit if:**
Production deployment is planned.

---

_Recorded automatically by Orchestrate when turn 4 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":4,"from":"answer"} -->
