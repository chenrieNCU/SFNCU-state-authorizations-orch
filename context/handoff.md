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
**Status:** on track — BUILD COMPLETED: Country/State rebuilt as ISO dependent picklists in dev1, pushed to PR #1; field access and flow deletion still open.

**Done this session**
- Stage 1 deletion of Country__c and State__c executed in ncuedu--dev1 (deploy 0AfWG00000Kd0Ss0AJ, 7 components, 0 errors)
- Stage 2 recreation of Country__c and State__c as ISO dependent picklists (deploy 0AfWG00000Kd1ju0AB, 7 components, 0 errors); verified 249 countries, 70 states, dependency and validation rule active
- Commit a81c955 pushed to state-authorizations and included in PR #1
- Comment added to EAPB-2314 with the details

**Open items**
- Field access for Country__c, State__c, Specialization__c and Authorization_Key__c not yet granted; no FieldPermissions exist for them
- Add field access for Specialization__c and Authorization_Key__c to an existing permission set or profile (user to name it)
- Grant Comment__c read-only FLS and object Read on NEP_Program_State_Authorization__c to NCU Enrollment User (read-only assumption not confirmed)
- Delete list in repo still names the inactive flow RT_Program_State_Authorization_Set_System_Fields and Ext_Id__c, both already gone from Dev1; not yet updated
- Admin to delete inactive flow in Dev1 via Setup; repo delete list still names it
- Unique Authorization_Key__c does not block duplicates on hand-created records
- Confirm no reports, dynamic Apex or text references to State_Code__c before production (not checked)
- Compliance edit access (AC9) pending permission set work

**Decisions**
- Mass update is Phase 2 and replaces the 'Add a new restriction' concept
- Automated record creation is low priority; the data load can cover it
- New program/state combinations default to Not Authorized
- Epic and tickets take precedence over the docx where they disagree
- Remove NEP_Program_State_Authorization__c.State_Code__c as duplicate of State__c (executed)
- New permission sets not created in this deploy; access to be added to an existing permission set or profile
- Inactive flow deletion approved; admin deletion in Setup is the route
- Ext_Id__c removal approved and deployed

**Blockers**
- Field access needs the user to name an existing permission set or profile
- Flow deletion in Dev1 requires an admin via Setup; repo delete list will fail until then

**Next**
- User names permission set or profile for field access on Country__c, State__c, Specialization__c and Authorization_Key__c; add and deploy
- Add Comment__c readable=true editable=false and object Read for NCU Enrollment User, deploy to ncuedu--dev1, re-check
- Admin deletes the inactive flow in Dev1 Setup, then remove it and Ext_Id__c from the delete manifest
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

Country and State are now ISO dependent picklists in `ncuedu--dev1`. I ran your approved command once, unchanged, and then ran stage 2, which was part of the plan you approved.

**Stage 1, delete (your command):** deploy `0AfWG00000Kd0Ss0AJ` succeeded with 7 components and 0 errors. It removed `Country__c` and `State__c` from the layout, the All list view and the validation rule, then deleted both fields. A query of the org afterwards found neither field.

**Stage 2, recreate:** the check-only run passed, then deploy `0AfWG00000Kd1ju0AB` succeeded with 7 components and 0 errors. Both fields were recreated under the same names, and the layout, list view and `StateMustBeUSJurisdiction` rule were put back.

**Checked in the org afterwards:**
- **Country:

_[summary truncated — see the session record for the full text]_
<!-- orchestrate:session-state:end -->
