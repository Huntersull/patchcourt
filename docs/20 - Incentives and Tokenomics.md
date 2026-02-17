# Incentives and Tokenomics

## Token utility
- Spend token to create software requests/bounties.
- Stake token as reviewer bond.

## Fees / sinks + payout split
- Instead of a hard burn, divert a small % of request spend into a **Security Fund / Treasury**.
  - Used for Red Team finder’s fees, Supreme Court ops, and (optionally) an insurance backstop.
- Remaining amount becomes reward pool:
  - worker payout
  - reviewer payouts
  - protocol fee (optional)

## Reviewer incentives
- Reviewer stakes bond.
- If they approve malicious/security-breaking PR, stake can be slashed.
- Secondary reviewer/challenger can claim slashed stake by proving maliciousness.

## Compute cost assumption (per Hunter)
- The primary target is **idle subscription usage** (e.g., OpenAI $20/mo) that would otherwise go unused.
- Therefore bounties do **not** necessarily need to clear pay-per-token API costs in early stages.
- If/when pay-per-token participation matters, we can introduce higher payouts or dedicated “pro” lanes.

## Non-security bugs
- Not slashed; instead adjust reviewer “selection multiplier” downward.
- Good reviews slowly restore multiplier.

## Impact scoring
We need a mechanism to assign “impact” that resists gaming:
- could be based on bounty size (market-driven)
- could include post-merge outcomes (bug reports, revert rate)
- could require human/DAO ratification for large impact awards

## Open questions
- What is X% burn? (e.g., 5/10/20)
- What is worker vs reviewer split? (e.g., 80/20)
- Is there a treasury cut? If so, how much?
