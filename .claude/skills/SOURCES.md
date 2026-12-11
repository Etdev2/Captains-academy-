# Skill sources

Synergy holds the single copy of pinned upstream skills and team-owned skills. Connected repositories receive copies via pull requests opened by `scripts/sync.sh` (see [ADR 0003](../docs/adr/0003-pin-and-compose-upstream-skills.md)). Do not hand-edit synced copies in product repos; update them here and sync.

## Pinned upstream collections

Exact commit pins and file hashes live in [registry.json](registry.json) and [skills.lock.json](skills.lock.json).

- **matt-pocock** (`https://github.com/mattpocock/skills`, MIT, see [LICENSE-matt-pocock](LICENSE-matt-pocock))
- **pstack** (`https://github.com/backnotprop/pstack`, MIT, see [LICENSE-pstack](LICENSE-pstack))

## Team-owned skills

- `critic/`: three-model review panel (`gemini-4-neon`, `claude-opus-5-5`, `gpt-6.1-sol` medium) for high-stakes plans and pull requests.
- `prompt-wizard/`: guided prompt drafting and review workflow.
