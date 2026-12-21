# ADR-012 — Country__c and State__c become ISO dependent picklists with US and Canada states

**Date:** 2026-12-21 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

Country__c and State__c used shared name-based value sets that store full names and no codes, and at least 54 other fields depend on them. ISO 3166-2 has 5,046 subdivisions but a value set holds at most 1,000, so the state list had to be limited. Salesforce would not switch the fields to new value sets in place.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — All US (57)** | Covers every US jurisdiction | Excludes Canada |
| **B — US + Canada (70)** | Covers US jurisdictions and Canadian provinces | Larger list to maintain |
| **C — US core only (53)** | Smallest list | Excludes DC, Puerto Rico, Virgin Islands variants and Canada |

## Decision

Country__c and State__c on NEP_Program_State_Authorization__c are dependent picklists built on two new global value sets: ISO_Country (249 ISO 3166-1 alpha-2 codes, default US) and ISO_State_Province (70 codes: 57 US jurisdictions and 13 Canadian provinces). The validation rule still limits the object to US jurisdictions.

## Why

The person chose US + Canada (70) and to recreate the fields with the same names.

## Consequences

**Accepted costs:**
- Shared name-based value sets are left alone, so the old lists remain in use elsewhere
- Fields were deleted and recreated, so existing data on them was lost (the object had 0 records)
- Field access was not yet granted to any profile or permission set

**What this forecloses:**
- Using the full ISO 3166-2 subdivision list on this object

**Revisit if:**
Canadian provinces or other countries are needed beyond the 70 codes, or the value set limit changes.

---

_Recorded automatically by Orchestrate when turn 13 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":13,"from":"answer"} -->
