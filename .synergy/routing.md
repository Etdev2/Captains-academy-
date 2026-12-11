<!-- Synced from Etdev2/synergy docs/routing.md by scripts/sync.sh. Do not hand-edit here. -->

# Model routing

Use the right model for the job so real work gets strong reasoning and small chores do not waste tokens. Every teammate runs models through their own official accounts in T3 Code ([ADR 0002](adr/0002-each-ai-signs-in-through-its-own-official-tool.md)).

## Default setup in T3 Code

| Job | Primary model | Fallback / notes |
| --- | --- | --- |
| Full tickets and beginner sessions | `gemini-pro-orchestrator-neon` | Fallback: `claude-opus-5-5` for teammates without Antigravity. Handles git, sub-routing, checks and PR creation. |
| Building, planning and architecture | `gemini-4-neon`, `claude-opus-5-5` | Use for multi-file features, UI work, refactors and design specs. |
| Everyday PR review (cross-family) | `gpt-6.1-sol` (Codex, `reasoningEffort`: medium) | Never use `gpt-6.2-sol`. If a Codex model built the change, review with `gemini-4-neon` or `claude-opus-5-5`. |
| High-stakes PRs and major plans | `gemini-4-neon` + `claude-opus-5-5` + `gpt-6.1-sol` (medium) | Run the full three-model panel via the `critic` skill for business plans, major architecture or launches. |
| Tiny 1-file tweaks and quick lookups | `claude-haiku-5-5`, `claude-sonnet-5-5`, `gemini-4-carbon`, or `gemini-4-neon` (low/medium) | Skip the orchestrator on tiny edits so you do not pay double context reads. |

## Cloud automation (Phase 2)

| Job | Engine | Why |
| --- | --- | --- |
| Issue triage, teammate match, PR leak and proof pre-gate | `gemini-decision-1` (external Google AI Studio API, Phase 2 proposal) | Single-pass structured decisions with zero output tokens (~$0 on free tier to ~$0.20/mo). Verified on Google AI Studio when wiring P2-1; not a local T3 Code provider model. |
| Stale-claim nudges and prototype link index | Plain GitHub Actions scripts | Deterministic work needs zero LLM tokens. |
| Ticket drafting from rough notes and weekly digest | `grok-4.7` (Et's Grok API secret) | Runs only when written prose is needed. |

## Escalation rule

Start at the cheapest adequate tier. After one or two failed attempts on the same issue, step up a tier instead of retrying the same loop.
