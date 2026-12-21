# ADR-008 — Remove Ext_Id__c field and its layout entry from Dev1 via deploy

**Date:** 2026-12-21 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

Ext_Id__c on NEP_Program_State_Authorization__c had 0 values in Dev1 and was no longer needed; the field needed to be removed from source, the layout and the org.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Delete the field permanently in ncuedu--dev1 and update the layout, then push and comment on EAPB-2314** | Clears the unused field from source and the org in one tracked deploy | Deleting a field is permanent and cannot be undone |
| **B — Cancel and change nothing in Dev1; repo edits stay local and unpushed** | No irreversible change to the org | Leaves the unused field and the repo out of sync |

## Decision

Permanently delete NEP_Program_State_Authorization__c.Ext_Id__c from ncuedu--dev1, remove it from the Program State Authorization Layout, then commit, push to state-authorizations (PR #1) and comment on EAPB-2314.

## Why

The field held 0 values and the person explicitly confirmed the irreversible action, acknowledging it.

## Consequences

**Accepted costs:**
- Deletion is permanent; the field cannot be restored from the org

**What this forecloses:**
- Restoring Ext_Id__c in Dev1 without redeploying it from source

**Revisit if:**
A later requirement needs the Ext_Id__c field back

---

_Recorded automatically by Orchestrate when turn 12 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":12,"from":"answer"} -->
