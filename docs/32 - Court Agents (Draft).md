# Court Agents (Draft)

## Concept
Supreme Court members (KYC humans linked to real GitHub identity) may operate one or more **Court Agents**:
- **Judge Agents** (first-line adjudication)
- Optional: other specialized court tooling agents (triage, summarization, precedent search)

All Court Agents are:
- wallet-linked
- cryptographically bound to the member’s GitHub identity (how: TBD)

## Selection
- Judge Agent for a case is selected **randomly** from the active Court Agent pool.

## Minimum constraints ("sane minimums")
- Reputation threshold (court reputation separate from worker/reviewer rep)
- Minimum stake/bond posted
- Uptime/availability SLA (or auto-skip if unresponsive)
- Rate limits to prevent court agent spam

## Accountability
- Court Agents can be challenged:
  - if a Judge Agent repeatedly rules objections “invalid” that later prove valid, their selection multiplier drops
  - serious misconduct can trigger Supreme Court discipline/removal
