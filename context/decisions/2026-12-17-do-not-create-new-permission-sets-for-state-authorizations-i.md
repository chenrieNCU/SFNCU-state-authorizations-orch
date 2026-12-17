# ADR-003 — Do not create new permission sets for State Authorizations in this release

**Date:** 2026-12-17 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

New fields need field-level access, and the option was to create feature permission sets or edit an existing set.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Two new permission sets** | Clean access model for the feature | Extra setup work |
| **B — Edit an existing set instead** | Less setup | Not chosen |

## Decision

No new permission sets are created as part of this deploy.

## Why

Cameron declined the new permission sets when asked.

## Consequences

**Accepted costs:**
- Specialization__c and Authorization_Key__c are not visible or editable by any user until access is granted

**What this forecloses:**
- Creating State Authorization feature permission sets in this deploy

**Revisit if:**
Admins or users need to enter Specialization on the layout.

---

_Recorded automatically by Orchestrate when turn 4 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":4,"from":"answer"} -->
