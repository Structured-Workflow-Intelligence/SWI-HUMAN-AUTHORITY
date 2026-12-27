# SWI-HUMAN-AUTHORITY Architecture

## Responsibility

Models JOE human verification, approval, rejection, expiry, revocation and escalation.

## Component scope

Authority request; human decision record; scope checks; nonce and replay controls; revocation ledger.

## Processing discipline

1. Receive requests with explicit source and correlation identifiers.
2. Validate structure, version, scope and provenance.
3. Reference evidence by stable identifier and digest.
4. Apply only this repository's responsibility.
5. Return typed results with explicit reasons.
6. Preserve requests, decisions and outcomes as separate records.

## Integration rules

- Use versioned interfaces.
- Do not duplicate another repository's source of truth.
- Avoid circular dependencies.
- Preserve UNKNOWN as distinct from FALSE.
- Do not silently upgrade trust or authority.

## Explicit boundary

No automated component may impersonate JOE or manufacture human approval.

## Implementation status

Architecture documented. Executable implementation and interoperability tests remain to be built and reviewed.
