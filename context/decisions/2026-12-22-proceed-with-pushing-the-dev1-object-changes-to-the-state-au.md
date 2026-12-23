# ADR-017 — Proceed with pushing the Dev1 object changes to the state-authorizations branch

**Date:** 2026-12-22 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

The person asked whether org changes to the NEP Program State Authorization object sync down to the git repo. Orchestrate compared Dev1 with the branch and found 25 changed files, including the new Specialization_Code__c field and removed required flags.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Proceed** | Brings the repo in line with what is live in Dev1, so PR #1 reflects the org. | Commits org changes that have not yet been reviewed or deployed to main. |
| **B — Proceed, no Jira** | Pushes the code without adding a Jira comment. | Leaves EAPB-2314 without a record of what changed in the org. |
| **C — Don't proceed** | Keeps the repo unchanged until the differences are reviewed. | The repo stays out of sync with Dev1. |

## Decision

Commit the Dev1 version of NEP_Program_State_Authorization__c to the state-authorizations branch and push it (commit 3b0ff11), with a Jira comment on EAPB-2314. No change is made to the org.

## Why

The person answered Proceed to the push question, which asked to commit and push with no change to the org.

## Consequences

**Accepted costs:**
- Validation rules are switched off in Dev1 until someone re-enables them, which is flagged as an open question.
- Several field descriptions still say Required although those fields are no longer required; the org wording was kept.

**What this forecloses:**
- Repo and Dev1 are not reconciled in the other direction in this step.

**Revisit if:**
Review of PR #1 shows the Dev1 changes should not be merged, or the validation rules need to be restored before production.

---

_Recorded automatically by Orchestrate when turn 13 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":13,"from":"answer"} -->
