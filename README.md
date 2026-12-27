# SWI-HUMAN-AUTHORITY

Structured Workflow Intelligence (SWI).

## Purpose

Models JOE human verification, approval, rejection, expiry, revocation and escalation.

## Initial component scope

Authority request; human decision record; scope checks; nonce and replay controls; revocation ledger.

## Authority boundary

No automated component may impersonate JOE or manufacture human approval.

## System-wide invariants

- DATA != EVIDENCE != ADMISSION != AUTHORIZATION != ACTION.
- UNKNOWN != FALSE.
- MATCH != PERMIT != EXECUTE.
- TESTED != PROVEN.
- PROVEN != SEALED.
- SEALED != PRODUCTION_AUTHORIZED.
- CI_GREEN != SWI_AUTHORIZED.

## SWI governance roles

- JOE: human verification and authority decisions.
- ALITA: execution preconditions and integrity safeguards.
- KERNEL: controlled state transitions.
- CEK: evidence reconciliation only.
- Commonsense: lessons and memory, without authority.
- Firefly: alerts only.

## Current assurance posture

PROVEN=NOT_ESTABLISHED
SEALED=NO
PRODUCTION_AUTHORIZED=NO
LIVE_SIM_OPERATION=NOT_AUTHORIZED

This repository foundation is documentation, not a completed implementation or production release.
