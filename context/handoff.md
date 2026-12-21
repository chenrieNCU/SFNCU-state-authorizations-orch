# Handoff — current state

> **Rewritten at the end of every session.** This file is *now*; [`gotchas.md`](gotchas.md) is *forever*.
> If this file and [`../CONTEXT.md`](../CONTEXT.md) disagree, this one is newer.

**Last updated:** 2026-12-11 · **By:** <session or person>

---

## Where things stand

> **Not yet filled in.** — Where is the work right now, in two or three sentences? Someone picking
> this up cold reads this first.

## In progress

| What | State | Where it lives | Blocked on |
|---|---|---|---|
| | | | |

## Next steps

<!-- Ordered. The top item should be the one to do next, not the most interesting one. -->

1.

## Waiting on someone else

| What | Who | Since | Chased? |
|---|---|---|---|
| | | | |

## Things the next session should know

<!-- Anything true right now that is not obvious from the code: a half-finished refactor, a
     deliberately disabled test, a workaround that needs removing, a deploy that is half-applied.
     If you leave something in a strange state, this is where you say so. -->

-

<!-- orchestrate:session-state:start -->
<!-- Written by Orchestrate at the end of each session. Edits inside this block are
     replaced next session; anything OUTSIDE it is yours and is never touched. -->
### Engagement state — 2026-12-21
**Status:** at risk — Ext_Id__c removed from ncuedu--dev1 and pushed (PR #1); flow deletion, field access and State_Code__c check still open

**Done this session**
- Deployed Ext_Id__c removal to ncuedu--dev1 (deploy 0AfWG00000KcwvV0AR): 2 components, 0 errors
- Verified in org: Ext_Id__c field no longer exists on NEP_Program_State_Authorization__c
- Committed 65994b8 and pushed to state-authorizations (PR #1)
- Commented deploy details on EAPB-2314

**Open items**
- Admin to delete inactive flow RT_Program_State_Authorization_Set_System_Fields in Dev1 via Setup → Flows; delete manifest still lists it
- Add field access for Specialization__c and Authorization_Key__c to an existing permission set or profile (user to name it)
- Unique Authorization_Key__c does not block duplicates on hand-created records
- Confirm no reports, dynamic Apex or text references to State_Code__c before production
- Compliance edit access (AC9) pending permission set work
- EAPB-2314 Redesign the State Restriction record (In Progress, Cameron Henrie): Status Reason design open with Niji Sam
- Relabel date fields and fix status label
- Add unique composite external ID for program/state/specialization and verify Authorization_Key__c population

**Decisions**
- Mass update is Phase 2 and replaces the 'Add a new restriction' concept
- Automated record creation is low priority; the data load can cover it
- New program/state combinations default to Not Authorized
- Epic and tickets take precedence over the docx where they disagree
- Remove NEP_Program_State_Authorization__c.State_Code__c as duplicate of State__c (executed)
- New permission sets not created in this deploy; access to be added to an existing permission set or profile
- Inactive flow deletion approved by user; direct API delete failed, so admin deletion in Setup is the route
- Ext_Id__c removal approved and deployed

**Blockers**
- Field access needs the user to name an existing permission set or profile
- Flow deletion in Dev1 requires an admin via Setup (API delete failed); deploys using the repo delete list will fail until then

**Next**
- Admin deletes the inactive flow in Dev1 Setup, then remove it from the delete manifest
- User names permission set or profile; add and deploy field access for Specialization__c and Authorization_Key__c
- Search reports, dynamic Apex and text for State_Code__c references before production
- Decide Status Reason design with Niji Sam
- Add unique composite external ID and verify Authorization_Key__c population
- Relabel date fields and fix status label

**Checked live on 2026-12-21:** the repository, Jira
### Last session — 2026-12-21
| | |
|---|---|
| Type | BUILD |
| Outcome | COMPLETED |
| Branch | `state-authorizations` |
| Name | Data Model |
| Session | `83d37d7a-ce8b-4de7-aeef-5066a319da24` |
**In its own words (excerpt):**
━━ Build status (auto-checked from tool results — deploy = sf CLI exit, not runtime effect) ━━
• Code committed: yes (branch state-authorizations)
• Pushed to GitHub: yes
• Validated (sf deploy validate): yes
• Deployed to org: yes — ncuedu--dev1 · NOT read back from the org: the deploy's result listed no components (run it with --json, and not --async, so Orchestrate can check the org)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

I ran your approved command once, unchanged, and it worked. Deploy `0AfWG00000KcwvV0AR` deployed 2 components with 0 errors:
- **Deleted:** the `NEP_Program_State_Authorization__c.Ext_Id__c` field
- **Updated:** the Program State Authorization Layout, which no longer shows that field

**Checked in `ncuedu--dev1` afterwards:** searching the object's field list for `Ext_Id__c` returns 0 rows, so the field is gone.

**Also done:**
- **Pushed:** commit `65994b8` is on `state-authorizations`, so it's now part of [PR #1](https://github.com/chenrieNCU/SFNCU-state-authorizations-orch/pull/1). The working copy has no changes left over.
- **Jira:** added a comment to EAPB-2314 with the deploy details.

**Still open from earlier:**
- **Leftover flow:** the inact

_[summary truncated — see the session record for the full text]_
<!-- orchestrate:session-state:end -->
