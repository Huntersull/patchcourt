# Economy Design Notes — MMO sinks/sources (Fees/Treasury guidance)

## Why MMO studies matter here
This protocol is an economy:
- **Sources**: token issuance/rewards
- **Sinks**: fees, treasury diversion, bonding that can be destroyed, etc.

MMO economies tend to fail when:
- currency supply grows faster than useful sinks → inflation → rewards feel meaningless
- sinks are too aggressive → deflation/illiquidity → participation drops

## Relevance to fees/treasury diversion
A fee/diversion is a **universal sink** on all demand (“spend token to request work”). Because it hits every transaction, it should be conservative.

## Practical heuristic (proposal)
- Start low (e.g., **1–5% diversion**) and make it adjustable by governance.
- Use the diversion to fund:
  - **Security Fund** (Red Team finder’s fees, court ops)
  - optional insurance pool
- Additional sinks:
  - reviewer bonds that can be slashed (sink only when bad things happen)
  - optional “priority fee” markets for faster assignment

## Key requirement
Sinks should scale with economic activity without punishing honest participation.

## Open questions
- What is token issuance schedule? (emissions vs fixed supply)
- Is burn the only sink, or do we want an insurance pool instead of burning?
