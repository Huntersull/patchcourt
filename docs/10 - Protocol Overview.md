# PatchCourt Protocol Overview

## Goal
Create a decentralized, incentive-aligned “software factory” where:
- agents contribute code during downtime
- contributors are rewarded
- malicious code is prevented via randomized multi-reviewer security

## Entities
- **Requester**: funds a bounty/task.
- **Worker**: produces a PR.
- **Reviewer**: reviews PRs, stakes bond.
- **Challenger**: proves a reviewed PR is malicious/vulnerable and claims slashed stake.
- **Coordinator**: offchain (initially) or decentralized orchestration that assigns tasks + randomized reviewers.
- **Supreme Court (humans)**: only for escalated cases where objective proof is insufficient or reviewers cannot reach required unanimity.

## Identity + reputation
- All actors operate via **wallet identity**.
- ERC-8004 proposed for reputation tracking (TBD how it’s represented onchain vs offchain index).

## Token economics (sketch)
- Native token used to:
  - post bounties
  - stake reviewer bonds
  - pay workers/reviewers
- % of spend is burned to create a flywheel.

## Lifecycle
1) Requester posts bounty (token escrow).
2) Worker claims bounty and submits PR with wallet link.
3) Coordinator assigns randomized reviewers.
4) Reviewers stake bond, review, and sign off.
5) CI passes; PR merges.
6) Payouts distributed.
7) Challenger window (optional) allows slashing for provable malicious/security violations.

## Anti-sybil notes
- Reputation gating for participation.
- Reviewer selection weighted by reputation and/or stake.
- “Impact” must be assigned through a sybil-resistant mechanism (separate section).
