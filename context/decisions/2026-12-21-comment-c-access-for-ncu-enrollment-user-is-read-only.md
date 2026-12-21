# ADR-011 — Comment__c access for NCU Enrollment User is read-only

**Date:** 2026-12-21 · **Status:** Accepted
**Deciders:** Dalibor Hajdek · **Supersedes:** none

## Context

Person was asked whether the field should be read-only or also editable for the profile receiving access.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Read-only (Visible)** | Users see the comment without changing it | Users cannot edit the comment |
| **B — Read and Edit** | Users can update the comment | Broader access than the person asked for in this answer |

## Decision

NCU Enrollment User receives read-only access to Comment__c; editing is not granted.

## Why

The session assumed read-only from the person's answer; the person did not object and was offered the option to request edit before the build.

## Consequences

**Accepted costs:**
- Users who need to change the comment will need a further change

**What this forecloses:**
- Edit access for NCU Enrollment User unless the person requests it

**Revisit if:**
Users need to edit the comment

---

_Recorded automatically by Orchestrate when turn 2 of the session “Data model - Security” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"69dfa695-cb56-4fde-90d4-a6c6577a5199","turn":2,"from":"answer"} -->
