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
### Engagement state — 2026-12-17
**Status:** at risk — EAPB-2314 deployed to Dev1 (30 components, 0 errors), committed, PR #1 open; field access for new fields missing

**Done this session**
- Real deploy to ncuedu--dev1 succeeded (deploy 0AfWG00000KaKnt0AF, 30 components, 0 errors)
- Confirmed in org: Specialization__c and Authorization_Key__c exist, State_Code__c removed, 3 validation rules and flow RT_Program_State_Authorization_Set_System_Fields active
- Committed d1ea18e and pushed to state-authorizations
- Opened PR #1 to main
- Commented on EAPB-2314 with deploy details

**Open items**
- Add field access (permission set or profile) for Specialization__c and Authorization_Key__c; nobody can see or edit them yet
- Confirm no reports, dynamic Apex or text-only references to State_Code__c before production
- Compliance edit access (AC9) pending permission set work
- EAPB-2314 Redesign the State Restriction record (In Progress, Cameron Henrie): reasons not dependent on Status, Status Reason design still open with Niji Sam
- EAPB-2287 Initial data load from compliance spreadsheet
- Get Compliance to confirm date semantics and the Guam question
- Relabel date fields to Lead, Applicant, Student; fix status label to 'Exempt – Except for On-Ground Activities'
- Check validation rules, duplicate rules and permission-set access on the new object

**Decisions**
- Mass update is Phase 2 and replaces the 'Add a new restriction' concept
- Automated record creation is low priority; the data load can cover it
- New program/state combinations default to Not Authorized
- Epic and tickets take precedence over the docx where they disagree
- Remove NEP_Program_State_Authorization__c.State_Code__c as duplicate of State__c (executed)
- New permission sets not created in this deploy; access to be added to an existing permission set or profile

**Blockers**
- Field access for new fields needs the user to name an existing permission set or profile to grant it to

**Next**
- User names the permission set or profile to receive access to Specialization__c and Authorization_Key__c; add and deploy
- Search for report, dynamic Apex and text references to State_Code__c
- Decide Status Reason design with Niji Sam
- Add a unique composite external ID for program/state/specialization and verify Authorization_Key__c population
- Relabel date fields and fix status label
- Obtain Compliance confirmation on date semantics and Guam

**Checked live on 2026-12-17:** the repository, Jira
### Last session — 2026-12-17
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

I ran your approved command once, unchanged. It succeeded: deploy `0AfWG00000KaKnt0AF` deployed 30 components with 0 errors, and `NEP_Program_State_Authorization__c.State_Code__c` is deleted from `ncuedu--dev1`.

**Checked in the org afterwards:**
- `Specialization__c` (lookup to Account) and `Authorization_Key__c` (unique text) both exist. `State_Code__c` no longer does.
- All three validation rules are active: `StateMustBeUSJurisdiction`, `StatusReasonRequired` and `StatusReasonMustMatchStatus`.
- The flow `RT_Program_State_Authorization_Set_System_Fields` is active.
- The object is searchable.

**Also done, as in the plan you approved:**
- Committed and pushed to `state-authorizations` (commit `d1ea18e`).
- Opened [PR #1 to main](https://github.com

_[summary truncated — see the session record for the full text]_
<!-- orchestrate:session-state:end -->
