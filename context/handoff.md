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
### Engagement state — 2026-12-22
**Status:** blocked — ━━ Build status (auto-checked from tool results — deploy = sf CLI exit, not runtime effect) ━━ • Code committed: yes (branch state-authoriz…

**Done this session**
- ━━ Build status (auto-checked from tool results — deploy = sf CLI exit, not runtime effect) ━━ • Code committed: yes (branch state-authorizations) • Pushed to GitHub: yes • Validated (sf deploy validate): NOT verified • Deployed to org: no…

**Open items**
- Field access for Country__c, State__c, Specialization__c, Authorization_Key__c and Status_Reason__c not yet granted (only one permission set has Status_Reason__c access)
- Grant Comment__c read-only FLS and object Read on NEP_Program_State_Authorization__c to NCU Enrollment User (read-only assumption not confirmed)
- Delete list in repo still names inactive flow RT_Program_State_Authorization_Set_System_Fields and Ext_Id__c, both already gone from Dev1
- Admin to delete inactive flow in Dev1 via Setup
- Unique Authorization_Key__c does not block duplicates on hand-created records
- Confirm no reports, dynamic Apex or text references to State_Code__c before production (not checked)
- Compliance edit access (AC9) pending permission set work
- Lightning record pages not checked (only classic layout)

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
- Apex source for NEP_APP_TR_Rule_SchoolProgramCode unreachable: no default Salesforce org in this session and class absent from repo branch
- Field access needs the user to name an existing permission set or profile
- Flow deletion in Dev1 requires an admin via Setup; repo delete list will fail until then

**Next**
- Reconnect the org (Connectors → Salesforce orgs), confirm connected and approved, then start a new Design session with the org selected; or paste the class source, its base class/interface, handler and registration config into chat
- Once source is available, write the Status Modified Date/By and Program resolution design
- User names permission set or profile for field access; add and deploy
- Add Comment__c readable=true editable=false and object Read for NCU Enrollment User, deploy to ncuedu--dev1, re-check
- Admin deletes the inactive flow in Dev1 Setup, then remove it and Ext_Id__c from the delete manifest
- Search reports, dynamic Apex and text for State_Code__c references before production
- Decide Status Reason design with Niji Sam if different mappings are wanted
- Add unique composite external ID and verify Authorization_Key__c population

**Checked live on 2026-12-22:** the repository, Jira
### Last session — 2026-12-22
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
• Validated (sf deploy validate): NOT verified
• Deployed to org: no deploy in this session run — if an earlier run deployed, verify in the target org
Next: open/refresh the PR → review → merge to main → run a Deploy session to ship. This work is NOT live yet.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

I pushed the Dev1 changes to the repo. The org itself wasn't touched.

- **Pushed:** commit `3b0ff11` is on `state-authorizations`. It changes 25 files: the new `Specialization_Code__c` field, 19 changed fields, the 3 validation rules, the layout, the object, the `ISO_Country` value set (formatting only) and the deploy manifest. The branch on GitHub now points to that commit and my local copy has nothing left uncommitted, so [PR #1](https://github.com/chenrieNCU/SFNCU-state-authorizations-orch/pull/1) includes it.
- **Jira:** I added a comment to EAPB-2314 listing what changed in the org.

**Needs a decision:**
- **Validation rules:** all 3 rules on the object are switched off in Dev1. Until someone turns them

_[summary truncated — see the session record for the full text]_
<!-- orchestrate:session-state:end -->
