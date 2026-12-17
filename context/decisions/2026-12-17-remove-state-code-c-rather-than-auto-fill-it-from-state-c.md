# ADR-001 — Remove State_Code__c rather than auto-fill it from State__c

**Date:** 2026-12-17 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

The object needed a 2-letter state code alongside the full state name; the earlier request had been to remove the field, so the question was whether to keep it as a read-only auto-filled field.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Keep it, auto-fill the code from State__c** | Record holds both full name and code | Extra field to maintain |
| **B — Remove it** | Simpler object; no duplicate state data | No 2-letter code stored on the record |

## Decision

Remove State_Code__c from the object.

## Why

Cameron chose removal when asked.

## Consequences

**Accepted costs:**
- Records no longer hold a 2-letter state code

**What this forecloses:**
- Auto-filling a state code from State__c

**Revisit if:**
A report, integration or compliance need requires the 2-letter code on the record.

---

_Recorded automatically by Orchestrate when turn 4 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":4,"from":"answer"} -->
