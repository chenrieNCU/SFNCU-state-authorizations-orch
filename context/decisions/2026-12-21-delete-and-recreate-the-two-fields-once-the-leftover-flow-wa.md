# ADR-014 — Delete and recreate the two fields once the leftover flow was gone

**Date:** 2026-12-21 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

An inactive flow still referenced State__c and this connection could not delete it, so the swap could not proceed.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Wait, then swap both** | Clean sequence once the flow is removed |  |
| **B — Swap Country__c now** | Partial progress sooner |  |
| **C — Admin already deleted it** | The flow had already been removed by an admin |  |

## Decision

Proceed with the swap of both fields after confirming the flow was already deleted by an admin.

## Why

The person said the admin had already deleted the flow; the org showed no flow definition or versions.

## Consequences

**Accepted costs:**
- Relied on an admin's manual deletion rather than a deploy

**What this forecloses:**
- Swapping only Country__c while State__c stays on the old list

**Revisit if:**
A reference to the old fields is found later.

---

_Recorded automatically by Orchestrate when turn 13 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":13,"from":"answer"} -->
