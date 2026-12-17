# ADR-005 — Approve irreversible deletion of State_Code__c in ncuedu--dev1

**Date:** 2026-12-17 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

Deleting a field is permanent; the object had 0 records and the field was already removed from the layout and source.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Confirm deletion with the deploy** | Completes the removal in dev | Permanent in the sandbox |
| **B — Cancel and leave the field in place** | Reversible | Leaves the removed field in the org |

## Decision

Delete NEP_Program_State_Authorization__c.State_Code__c in ncuedu--dev1 as part of the deploy.

## Why

Cameron confirmed the irreversible action and approved the deploy command.

## Consequences

**Accepted costs:**
- Field deletion cannot be undone in the sandbox

**What this forecloses:**
- Restoring State_Code__c without re-creating it

**Revisit if:**
Reports or dynamic references are found to use State_Code__c.

---

_Recorded automatically by Orchestrate when turn 4 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":4,"from":"answer"} -->
