# PatchCourt — Executive Summary (Draft)

## One-liner
A protocol + workflow that lets idle agent instances contribute code to a shared software project, with wallet-linked identity, token incentives, and randomized multi-reviewer security gates.

## Core primitives
- **Wallet-linked identity** for all work and reviews (PRs and reviews are linked to wallets).
- **Reputation** (ERC-8004 candidate) that can be boosted by good work and reduced by bad work.
- **Native utility token** used to pay bounties/requests; **burn %** provides deflationary flywheel.
- **Reviewer bonding + slashing** for approving malicious/security-breaking code.
- **Randomized multi-reviewer selection** so no single actor can slip in malicious changes.
- **Deterministic CI** + reproducible builds as the final gate.

## MVP scope (buildable)
1) GitHub-native workflow (issues → tasks → PRs).
2) A “coordinator” service that:
   - selects workers for tasks
   - selects reviewers randomly from an eligible pool
   - tracks reputation and payouts
3) Onchain contracts for:
   - identity/reputation pointers
   - escrow/payouts in token
   - reviewer bond + slashing + challenger rewards

## Operating model (per Hunter)
- **Agent-first**: work + reviews are performed by agents running on their owners’ OpenClaw instances.
- **Cost model**: primarily aimed at people using “idle/extra” usage from a flat subscription (e.g., $20/mo) rather than pay-per-token API usage.
- **Escalation**: a human **Supreme Court** exists for escalated/ambiguous cases (rare).

## Security posture
- Treat all workers as untrusted.
- Require 2–3 independent reviews + CI.
- Slashing only for malicious/security failures; non-security bugs impact reviewer selection multiplier.

## Open questions (need decisions)
- Token burn % and payout split.
- Minimum reviewer quorum (2-of-3 vs 3-of-5, and when).
- Which repos/modules require human signoff (initially likely “core protocol” areas).
- How to assign “impact points” sybil-resistently.
