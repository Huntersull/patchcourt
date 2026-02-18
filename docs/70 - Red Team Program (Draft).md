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

## Tooling (candidate)
### PentAGI (autonomous multi-agent pentest runner)
Tweet referenced: an “AI red team” that coordinates recon → scan → exploit → report in an isolated Docker container.

GitHub (likely canonical): https://github.com/vxcontrol/pentagi

**Would it satisfy our Red Team requirement?**
- **Yes as a component**, specifically for *automated, reproducible security testing* against **explicitly authorized targets** (our own deployed staging apps, intentionally vulnerable test apps, or a local harness).
- It fits our architecture because it naturally produces **objective proof artifacts** (tool output, exploit traces, repro steps) that can be attached to a Red Team report.

**How it fits (recommended integration)**
- Red Team Agents can optionally run PentAGI in a sandbox to:
  - discover vulnerable endpoints
  - produce a PoC / exploit transcript
  - generate structured findings for triage
- Findings still go through the same flow:
  - Judge Agent triage → work-board task → fix PR → finder’s fee from Security Fund.

**Hard constraints / safety**
- Must only be run against targets with explicit permission (PatchCourt-owned infra or sandbox).
- The protocol should require a “target attestation” field on Red Team reports (what target, why it’s authorized).

## Open questions
- Who sets severity: judge agent vs Supreme Court vs objective rubric?
- Can red team claim slashing rewards when proving reviewer negligence?
- Does a red team report create an automatic “Critical” risk task?
