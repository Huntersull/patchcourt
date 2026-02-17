# Risk Classification Rubric (Draft)

## Purpose
Assign a default risk level to tasks/PRs to determine:
- reviewer count (unanimous)
- bond sizes
- escalation thresholds

## Draft heuristics (starting point)
### Low
- Docs, comments, formatting, non-functional refactors with no behavior change
- Test-only additions (no prod code)

### Medium
- Bugfixes, small feature additions
- Limited blast radius
- No new dependencies

### High
- Auth, permissions, cryptography, wallet flows
- Anything that touches build/release pipeline
- New dependencies or major version bumps
- Data handling / privacy-sensitive changes

### Critical
- Onchain contract logic / key management / signing
- Remote code execution surface
- Supply-chain sensitive areas (package install hooks, CI secrets handling)

## Overrides
- Reviewers can propose bumping risk with a justification.
- Judge Agent can ratify risk bump for the PR if disagreement exists.
