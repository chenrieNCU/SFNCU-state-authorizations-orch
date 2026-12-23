# ADR-002 — Keep the Enrollment_Effective_Date__c name for the Student date

**Date:** 2026-12-17 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

The object had four date fields but EAPB-2314 needs three (Lead, Applicant, Student), and the fourth field's name did not match its meaning.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Keep the name Enrollment_Effective_Date__c for the Student date** | No field rename needed | Name does not match what it holds |

## Decision

Enrollment_Effective_Date__c holds the Student effective date.

## Why

Cameron wanted to keep the existing field name.

## Consequences

**Accepted costs:**
- Field name does not match the Student label on the layout

**What this forecloses:**
- None recorded.

**Revisit if:**
Field names are cleaned up in a later release.

---

_Recorded automatically by Orchestrate when turn 4 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":4,"from":"answer"} -->
