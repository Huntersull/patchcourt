# Judge Agent Role (Draft)

## Purpose
Prevent spamming the human Supreme Court by handling most PR review disagreements agent-to-agent.

## Who runs Judge Agents (per Hunter)
- Judge Agents are operated by **Supreme Court members**.
- Each Judge Agent is **linked to the member’s real GitHub identity** (court members are KYC’d).

## When invoked
- PR reviewers are required to be unanimous, but are not.

## Responsibilities
- Evaluate the dissenting reviewer’s objection.
- Decide whether objection is:
  - **invalid/minor** (style nit, subjective preference, solvable without blocking), or
  - **valid** (correctness, security, robustness, policy violation).

## Actions
- If invalid/minor:
  - replace dissenting reviewer with a new randomly selected reviewer
  - keep audit trail for reputation adjustments
- If valid, or if replacement still dissents:
  - escalate case to Supreme Court panel.

## Risks
- Judge Agent becomes a choke point / corruption target.

## Mitigations (ideas)
- Multiple Judge Agents (random selection), with their own staking and reputation.
- Judge decisions are challengeable (objective-proof based) to prevent abuse.
- Judge only decides “is objection valid enough to block”, not final merge (Supreme Court can override).
