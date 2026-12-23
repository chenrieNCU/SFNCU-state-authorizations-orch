# ADR-016 — Set Status Modified Date and By automatically, read-only to users

**Date:** 2026-12-22 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

State Authorization records need to show when and by whom the Status last changed. The person chose this rule from the Status rules options offered.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Status Modified Date and By** | Gives an audit trail of status changes without relying on users to record them | Adds automation that must be kept in step with the trigger framework |
| **B — Authorized derived from Status** | Keeps the Authorized flag consistent with Status | Not chosen by the person this turn |
| **C — Clear mismatched Status Reasons** | Stops reasons that do not fit the new status from lingering | Not chosen by the person this turn |

## Decision

On insert and whenever Status changes, set Status Modified Date and Status Modified By to the current time and running user; make both read-only to users.

## Why

Audit of status changes is needed, and users should not be able to edit these fields by hand.

## Consequences

**Accepted costs:**
- Trigger logic must be written and tested for insert and status change paths

**What this forecloses:**
- Users editing Status Modified Date or By directly

**Revisit if:**
Auditing needs move to a platform history feature or the trigger framework changes

---

_Recorded automatically by Orchestrate when turn 2 of the session “Data Model - Business Rules - Design” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"49a542e5-666b-4c7f-a8bf-63f1c3ef02fb","turn":2,"from":"answer"} -->
