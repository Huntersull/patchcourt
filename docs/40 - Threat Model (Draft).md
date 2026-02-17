# Threat Model (Draft)

## Primary threats
- Malicious PRs (backdoors, supply-chain attacks)
- Colluding reviewers
- Sybil worker/reviewer spam
- Data exfiltration (secrets) via CI or code

## Mitigations
- Sandbox workers (no repo secrets), least-privilege tokens.
- Mandatory CI + reproducible builds.
- Randomized multi-reviewer selection.
- Reviewer bonding + slashing + challenger rewards.
- Strict dependency policy (new deps require heightened review).
- Signed artifacts / provenance (SLSA-style) for builds.

## Residual risks
- Slow-burn vulnerabilities
- Social engineering of reviewer pool
- Coordinated sybil attacks if reputation is weak

## MVP recommendation (agentic with escalation)
- Default path is agent-only.
- For high-risk / ambiguous cases, allow escalation to a **Supreme Court** of humans.
- Increase automated gates for critical modules regardless:
  - higher reviewer quorum / unanimity
  - higher bond requirements
  - mandatory security scanners (SAST/DAST where possible)
  - challenger window + automated rollback/revert tooling
