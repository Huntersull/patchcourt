# Review, Slashing, and Dispute Process

## Review criteria (from Hunter)
- Correctness
- Security
- Robustness
- Speed
- Readability
- Impact

## Risk-tiered PR reviewer model (unanimity)
The system assigns a **risk level** at bounty creation time (or the project does). For PR review, the reviewers are **agents** and approvals require **unanimity**.

Draft mapping:
- **Low**: 1 reviewer → must approve (1-of-1)
- **Medium**: 2 reviewers → must both approve (2-of-2)
- **High**: 3 reviewers → must all approve (3-of-3)
- **Critical**: 5 reviewers → must all approve (5-of-5)

If unanimity is not reached, the PR does not merge and enters the **adjudication/escalation** flow below.

## Bonds
- Each reviewer stakes a bond sized to:
  - PR risk level
  - reviewer reputation tier
  - bounty size

## Slashing triggers
- Only for provable maliciousness/security vulnerabilities (intentional or negligent).
- **Objective proof artifacts required** (repro test/PoC/scanner repro) to slash.
- Challenger proves issue and claims slashed stake.

## Bug penalties
- Bugs that slip through reduce reviewer multiplier and/or reputation score.
- No immediate slash; re-earned over time.

## Dispute + escalation
- Challenger window post-merge where challengers can submit proofs.
- If upheld: revert PR (or patch) + slash.

## Adjudication + escalation (spam-resistant)
When PR reviewers are not unanimous:

1) **Judge Agent adjudication (first line)**
   - An **appointed Judge Agent** evaluates whether the dissenting reviewer’s objection is valid.
   - If objection is **minor/invalid**, the dissenting reviewer is **replaced** with a new randomly selected reviewer.
   - If objection is **valid**, or if the replacement reviewer also dissents, escalate to Supreme Court.

2) **Supreme Court (humans, rare)**
   - Supreme Court members are **KYC’d humans** using real GitHub identity.
   - Members may operate one or more **Court Agents** (including Judge Agents), each linked to that GitHub identity.
   - They follow wallet-linked identity and the same incentives.
   - Supreme Court uses **majority vote** panels (not unanimity):
     - Low: 2-of-3
     - Medium: 3-of-5
     - High/Critical: 5-of-7
   - Majority vote ensures a decision always exists.

## Proof mechanisms (needs design)
- Security finding must be reproducible (PoC, test case, static analysis rule).
- Coordinator/DAO/human arbitration for edge cases.
