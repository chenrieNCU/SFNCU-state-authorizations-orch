# ADR-006 — No Flow automation unless explicitly requested

- **Status:** Accepted
- **Date:** 2026-12-17
- **Deciders:** Cameron Henrie

## Context
For EAPB-2314 (data model) the build session added a before-save record-triggered flow, `RT_Program_State_Authorization_Set_System_Fields`, which filled Authorization_Key__c, Authorized__c, Program_Type__c, Status_by__c and Status_DateTime__c. The ticket asked for the data model only and did not ask for any automation.

## Decision
Remove all flows created for this work. Do not use a Flow for automation on this project unless the person explicitly asks for one.

## Consequences
- The flow is removed from the repo (branch `state-authorizations`) and is to be deactivated and deleted in ncuedu--dev1.
- The five fields it filled are now filled by the data load or by hand. They are editable on the layout, and their descriptions say no automation sets them.
- Duplicate prevention (unique Authorization_Key__c) applies only to records where the key is filled, such as loaded records. Records created by hand without a key are not checked.
- Pre-existing flows owned by other people (e.g. `NEP_State_Restriction_Check`, a screen flow by Dalibor Hajdek) are out of scope and untouched.
