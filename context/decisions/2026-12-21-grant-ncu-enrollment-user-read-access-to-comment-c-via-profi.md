# ADR-010 — Grant NCU Enrollment User read access to Comment__c via profile FLS

**Date:** 2026-12-21 · **Status:** Accepted
**Deciders:** Dalibor Hajdek · **Supersedes:** none

## Context

Person asked to set Comment__c on NEP_Program_State_Authorization__c visible. The field is currently visible only to System Administrator, and NCU Enrollment User has no object-level read on the object, per the session's org access check.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — New permission set** | Dedicated, easy to assign and audit | Not what the person chose |
| **B — Existing permission set** | Reuses an existing grant | Not what the person chose |
| **C — Profile(s)** | Applies directly to the profile the users hold | Profile metadata must be built in a Build session, not from a General session |

## Decision

Give NCU Enrollment User read access to Comment__c on NEP_Program_State_Authorization__c through the profile, delivered in a Build session.

## Why

Person chose a profile over a new or existing permission set when asked which should receive Read access.

## Consequences

**Accepted costs:**
- Field access is set on the profile, so other profiles get no access unless changed separately
- Object-level read must also be added to the profile for the field to show

**What this forecloses:**
- Granting the field through a new permission set for this change

**Revisit if:**
More profiles need the field and a permission set would be easier to manage

---

_Recorded automatically by Orchestrate when turn 2 of the session “Data model - Security” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"69dfa695-cb56-4fde-90d4-a6c6577a5199","turn":2,"from":"answer"} -->
