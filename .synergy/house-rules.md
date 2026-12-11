<!-- Synced from Etdev2/synergy docs/house-rules.md by scripts/sync.sh. Do not hand-edit here. -->

# House rules

Shared by every teammate and agent across connected repositories. Read once before starting work. Link to this file rather than copying it.

## 1. Horizontal ideas, clear merge authority

Anyone may challenge any idea, across design, code or product. State disagreements clearly in the issue or pull request comment, then commit once the decision is made.

Et or the repository's named maintainer in `projects.json` authorizes `ready` work and merges pull requests to `main`.

## 2. Read pinned docs before coding

Before writing application code, read the documentation for the framework version the repository pins, not your memory of it.

## 3. Git and branches

- Never commit directly to `main`. Use a short branch such as `feat/button-contrast` or `docs/tour-guide`.
- Agents handle branch creation, commits, pushing and opening pull requests so teammates new to GitHub never fight git manually.
- Keep pull requests small and focused on one ticket.
- Use separate git worktrees for parallel write work. Never switch branches inside another active session's worktree or touch files owned by another active lane.
- **Push before stopping, finished or not:** run `git push -u origin HEAD && git status --short`. Unpushed local commits are lost if a session ends early.
- Never commit `.env*`, `*.local.*`, keys, tokens, webhook URLs, email addresses or real people's names. Always run `git diff --cached --name-only` before committing.

## 4. Definition of done

- **Code changes:** the repo's verification command and required lane checks pass, the pull request carries a `PASS` proof bundle from `scripts/write-proof.sh` ([ADR 0005](adr/0005-commit-a-proof-bundle-with-every-pull-request.md)), and a cross-family reviewer has checked the diff.
- **Non-code, docs or design changes:** include a screenshot, live preview URL or asset link in the pull request description. Say plainly if something was not tested in the real app.

## 5. Low-waste token discipline

- Do not read files you do not need, and do not re-read a file you just wrote.
- Search with `rg` or `grep` first, then read only the relevant lines.
- Keep `AGENTS.md` and `CLAUDE.md` short because they load on every turn.
- Follow [docs/routing.md](routing.md): skip the orchestrator for tiny 1-file tweaks; use Neon Orchestrator, Neon and Opus 5.5 for real work; review with Sol 6.1 (medium).
- Spawn subagents only when a separate context or cross-family review saves more than it costs.
