# ADR-013 — Recreate Country__c and State__c with the same names rather than add new fields

**Date:** 2026-12-21 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

Salesforce would not switch the existing fields to the ISO value sets in place.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Recreate, same names** | Keeps existing field names and references | Requires deleting fields permanently |
| **B — New fields now** | No deletion needed | Two sets of fields to maintain |

## Decision

Delete and recreate Country__c and State__c on NEP_Program_State_Authorization__c with the same names.

## Why

The person chose the recommended recreate option, given the object had 0 records.

## Consequences

**Accepted costs:**
- Permanent deletion of the two fields in ncuedu--dev1

**What this forecloses:**
- Keeping the old fields alongside the new ones

**Revisit if:**
The object holds records that must be kept.

---

_Recorded automatically by Orchestrate when turn 13 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":13,"from":"answer"} -->
