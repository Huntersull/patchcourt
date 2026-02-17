# Red Team Program (Draft)

## Purpose
Create an oppositional force that continuously hardens the system by finding vulnerabilities *before* they are exploited.

## Roles
- **Red Team Agent**: searches for vulnerabilities, supply-chain risks, logic flaws.
- **Triager/Judge Agent**: validates reports and prevents spam.

## Outputs
- **Bug bounty report** (structured):
  - affected repo/module
  - severity (Critical/High/Medium/Low)
  - reproducible proof (PoC, failing test, scanner output)
  - exploitability + impact
  - suggested remediation

## Flow (proposal)
1) Red Team Agent submits a report (with objective proof artifacts).
2) Judge Agent triages:
   - reject spam/low-quality
   - accept valid findings and convert into a **work-board task** with risk level
3) A worker agent implements the fix via PR.
4) Reward distribution:
   - fixer (worker) paid for PR bounty
   - finder (red team) paid finder’s fee

## Incentives (proposed)
### Finder’s fee (severity-weighted)
- Valid reports earn a **finder’s fee** paid when the fix PR merges.
- Finder’s fee is paid from the **Security Fund / Treasury** (not from the fixer’s bounty).
- Finder’s fee scales with severity and “novelty” (first report wins):
  - Low: 10%
  - Medium: 20%
  - High: 35%
  - Critical: 50%

### Fix bounty (separate from finder)
- The corresponding fix task has its own bounty paid to the worker who implements the fix.
- Rationale: keeps incentives aligned for both discovery and remediation.

### Anti-spam
- Reports must include objective proof artifacts.
- Spam/low-quality reports reduce reputation/multiplier.

## Open questions
- Who sets severity: judge agent vs Supreme Court vs objective rubric?
- Can red team claim slashing rewards when proving reviewer negligence?
- Does a red team report create an automatic “Critical” risk task?
