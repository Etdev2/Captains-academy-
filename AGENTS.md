# Captain's Academy

A sea-time log, Coast Guard license prep, navigation-light flashcards and a ship simulator for people working toward a U.S. Coast Guard captain's license. It is a standalone product with its own Supabase project, and it shares nothing with Fish Log Book.

This repository connects to [Synergy](https://github.com/Etdev2/synergy) (private home repository). Synergy owns shared team rules (`AGENTS.md`), model routing (synced to `.synergy/routing.md`), house rules (synced to `.synergy/house-rules.md`), language lanes (synced to `.synergy/strict-lanes.md`), the 5 core roles, and pinned skills synced via `scripts/sync.sh`. New teammates should start with [TOUR.md](TOUR.md). This file adds the project's own rules. Where the two disagree, the stricter rule wins.

## Registration

| Field | Value |
| --- | --- |
| Registry entry | `projects.json` in `Etdev2/synergy`, name `Captain's Academy` (`ocean-tech-and-academy` / `flying-fish`) |
| Trust stage | `stage-1-supervised`: one ticket at a time while Et watches each transition. Cross-family review (`gpt-6.1-sol` medium for Neon/Opus builds; never `gpt-6.2-sol`) runs before merge |
| Language lane | `typescript-web` for the web app. The Unity simulator has no lane yet and needs an ADR before simulator work starts |
| Verification command | `bash scripts/verify.sh`. The project-local verification skill is `.claude/skills/verify-captains-academy/` |
| Required checks | `verify` and `proof`, the GitHub Actions jobs in `.github/workflows/`. Merge only when both are green on the head commit |
| Merge authority | Et (`@Etdev2`) |

## Before work

- Read [TOUR.md](TOUR.md) if you are new to this repo.
- No time cards or worklogs are required. GitHub issue assignment and pull request history are the only record.
- Read `.synergy/house-rules.md` and `.synergy/routing.md`.
- Read `docs/product/DECISIONS.md`. Build only on settled decisions, never on parked ones.
- Before game work, look at `docs/prototypes/`: mockups, playable prototypes, wireframes and handoffs for the arcade game. They are design input, not decisions.
- Use the vocabulary in `GLOSSARY.md` and the decisions in `docs/adr/` once they exist. See `docs/agents/domain.md`.
- Framework docs for the pinned versions in `package.json`:
  - Phaser 4.2.1: the agent skill files in `node_modules/phaser/skills/` and the types in `node_modules/phaser/types/phaser.d.ts`, plus https://docs.phaser.io. Check skill advice against those types before relying on it.
  - Vite 7: https://vite.dev. Vitest 4: https://vitest.dev. Playwright 1.56: https://playwright.dev. Zod 4: https://zod.dev. typescript-eslint 8: https://typescript-eslint.io.
- Run `bash scripts/verify.sh` before every push. Install with `npm ci`. npm 10's `npm install` fails on this dependency tree with `Cannot read properties of null (reading 'edgesOut')`, so regenerate the lockfile with `npx npm@11.21.0 install`.

## Who the product is for

The hardest real user is a working mariner checking in to a sea-time entry on deck: often offline, in sun or spray, possibly wearing gloves, with one hand free. `ux-ui` designs for this person.

Proposed, awaiting Et: checking in or out of a sea-time entry takes under 10 seconds with one thumb, offline.

## Project rules

| Rule | Enforcement |
| --- | --- |
| The app says a user's logged sea time "appears to meet" a requirement and lists what is still needed. It never says "you qualify." | Soft rule: review |
| Backfilled sea time is always labeled as backfilled and never shown as GPS-verified. | Soft rule: review |
| Simulator time never counts as sea time. | Soft rule: review |
| A license's rules appear in the app only after `uscg-regs` checks them against the current 46 CFR text and they have tests. Every rule in code cites its CFR section. | Soft rule: review until the rules engine exists |
| The academy shares no code, database or accounts with Fish Log Book. | Soft rule: review |

## Team

Core roles (`architect`, `builder`, `reviewer`, `tester`, `ux-ui`) and shared docs (`.synergy/`) are synced from `Etdev2/synergy` via `scripts/sync.sh` into `.claude/agents/` and `.codex/agents/`. The academy's own `uscg-regs` specialist stays owned by this repository. Use the cheapest adequate role and spawn only bounded work.

## Skills

`.claude/skills/` holds the skills pinned in Synergy's `skills/registry.json`, synced via `scripts/sync.sh`. Do not edit Synergy-managed copies here; update them in `Etdev2/synergy` and sync.

The one exception is `verify-captains-academy/`, the project's own verification skill. It belongs to this repository and changes with the game: update its feature map in the same pull request as a change to what a player can do, and keep it honest with `/maintain-verification-skill`. Use it to drive the real build and capture proof before claiming a game change works.

- Prose follows `.claude/skills/unslop/SKILL.md`. That skill cannot be invoked as a tool, so read it before writing prose for this repository.
- The issue tracker is GitHub Issues. See `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md`.

## Proof

Every code pull request commits a proof bundle from `scripts/write-proof.sh`, and CI runs `scripts/check-proof.sh` on it (Synergy [ADR 0005](https://github.com/Etdev2/synergy/blob/main/docs/adr/0005-commit-a-proof-bundle-with-every-pull-request.md)).
