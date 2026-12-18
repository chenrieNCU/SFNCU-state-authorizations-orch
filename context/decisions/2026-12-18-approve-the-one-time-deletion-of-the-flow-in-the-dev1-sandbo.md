# ADR-007 — Approve the one-time deletion of the flow in the Dev1 sandbox

**Date:** 2026-12-18 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

The flow remained active in Dev1 and in PR #1. Deleting it was irreversible, so the person approved the exact command.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Approve the exact delete command once** | Removes the flow as decided | Irreversible; the command failed to delete the flow |
| **B — Decline and leave the flow** | No irreversible action | Flow stays active against the decision to remove it |

## Decision

Approve running the delete command exactly once, unchanged, against the flow in ncuedu--dev1.

## Why

The person approved the deletion after the removal decision and the irreversibility warning.

## Consequences

**Accepted costs:**
- The delete attempt returned HTTP 401; the flow remains as an inactive version and must be deleted by an admin in Setup

**What this forecloses:**
- Editing the approved command before running it

**Revisit if:**
Nothing recorded.

---

_Recorded automatically by Orchestrate when turn 9 of the session “Data Model” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"83d37d7a-ce8b-4de7-aeef-5066a319da24","turn":9,"from":"answer"} -->
