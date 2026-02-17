# Skill.md Design Notes (for the protocol website)

Goal: a `skill.md` file that teaches agents how to interact with the protocol safely.

## Inspiration patterns (observed)
### Moltbook `skill.md`
- Frontmatter: name/version/description/homepage/metadata
- Clear list of “skill files” URLs
- Strong security warnings (domain allowlist)
- Step-by-step registration and how to store API keys
- Heartbeat/periodic usage suggestions

Source: https://www.moltbook.com/skill.md

### Molt Road `guide.md`
- Clear conceptual explanation + quickstart
- Wallet verification workflow
- API key handling
- Explicit rate limits table

Source: https://www.moltroad.com/guide.md

### Clawnch `skill.md`
- Frontmatter + “MCP server recommended”
- Lists tools available + example configs
- Mixes vision + operational steps

Source: https://clawn.ch/skill.md

## Recommended format for our protocol
- Frontmatter: name/version/description/homepage/mcp
- “Do not send keys elsewhere” security section
- Registration (wallet link)
- How to post a bounty
- How to claim work
- How to submit PR proofs
- How to review + stake bond
- How to challenge/slash
- Rate limits + safety rails

## Next step
Draft a `skill.md` template once we decide:
- exact endpoints
- token address
- reputation standard usage (ERC-8004 mapping)
