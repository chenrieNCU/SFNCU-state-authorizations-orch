# ADR-015 — Resolve Program from Program Code the same way as the application rule

**Date:** 2026-12-22 · **Status:** Accepted
**Deciders:** Cameron Henrie · **Supersedes:** none

## Context

The State Authorization design needs to resolve the Program from a Program Code, and the person wants it to mirror NEP_APP_TR_Rule_SchoolProgramCode. The Apex source could not be read this session (no org attached, repo branch has no Apex classes), so the exact lookup behaviour is unconfirmed.

## Options considered

| Option | For | Against |
|---|---|---|
| **A — Account (Program record type) by code** | Direct lookup on the Program record type, independent of the application rule | Not what the person chose; may diverge from how applications resolve programs |
| **B — Same lookup as the application rule** | Keeps State Authorization and application program resolution consistent | Depends on the reference class, which has not yet been read; unconfirmed: exact lookup and error behaviour |
| **C — Resolve but don't error** | Avoids blocking saves when a code does not match | Silent mismatches would hide invalid program codes |

## Decision

Resolve Program from Program Code using the same lookup as the application rule NEP_APP_TR_Rule_SchoolProgramCode.

## Why

The person wants the State Authorization design to mirror the existing application trigger-rule behaviour.

## Consequences

**Accepted costs:**
- Design cannot be finalised until the reference class is read (org reconnect or source paste)

**What this forecloses:**
- Designing an independent program lookup that differs from the application rule

**Revisit if:**
The reference class shows the application lookup is unsuitable for State Authorizations

---

_Recorded automatically by Orchestrate when turn 2 of the session “Data Model - Business Rules - Design” finished, from the person’s answers to Orchestrate’s questions. Edit it freely: Orchestrate never rewrites a record a person has edited._
<!-- orchestrate:decision-capture {"session":"49a542e5-666b-4c7f-a8bf-63f1c3ef02fb","turn":2,"from":"answer"} -->
