---
name: critic
description: Trigger this if the user says 'critic' or when a high-stakes pull request or business plan needs a three-model sequential review. Supports code pull requests, general business plans, and spirits or tequila plans. Adapted from Theo Browne's council skill (t3dotgg/tstack, MIT).
---

# Critic

Three critics review the target in a fixed order. Each critic reviews once.
After the third critic finishes and you apply its valid fixes, stop. Never start
a fourth review or a second round, even if scores are low. Report any remaining
gaps instead.

## Critics

Run them in this order, one at a time:

| Order | Critic | Provider instance | Model id | Effort option |
| --- | --- | --- | --- | --- |
| 1 | Claude Opus 5.5 | `claudeAgent` | `claude-opus-5-5` | `effort: high` |
| 2 | GPT Sol 6.1 | `codex` | `gpt-6.1-sol` | `reasoningEffort: medium` |
| 3 | Gemini Neon | `antigravity` | `gemini-4-neon` | `thought_level: high` |

Never select `gpt-6.2-sol`. In T3 Code, call `orchestrator_capabilities` to
confirm the models, then start each critic with `delegate_task`. If a critic is
unavailable, tell the user and skip it. Do not substitute another model.

## Choose the review mode

Pick one mode before critic 1 starts:

- **Code pull request:** use for high-stakes pull requests, architecture diffs,
  security or schema migrations, and any code review routed from `reviewer`.
- **General business plan:** use for non-spirits business plans, product plans,
  financial models, and strategy briefs.
- **Spirits and tequila plan:** use when the plan is for a tequila or spirits
  brand that needs bottle economics, alcohol permits, distributor margins, and a
  Casamigos shelf benchmark.

If the user does not name a target, review the current pull request diff (when
on a feature branch with code changes) or the newest plan files in the thread's
outputs folder. Fix any errors you already know about before critic 1 starts.

## The loop

1. Send critic 1 the target (diff + linked ticket for code, or plan files for a
   business plan) and the matching mode's rubric below. Critics are read-only
   and must never edit files, commit, or merge.
2. When critic 1 returns, check each finding yourself. Fix the ones that hold
   up. Reject the ones that are wrong and note why.
3. Send critic 2 the updated target plus a short list of what changed and why.
   Do not send critic 1's scores, so critic 2 grades independently.
4. Repeat for critic 3.
5. Stop and write the report.

Keep scope fixed. If a critic proposes a new feature, product, market, or
channel outside the ticket or plan scope, record it as a follow-up
recommendation instead of expanding scope mid-review.

---

## Mode 1: Code pull request review

Use this mode for all code pull requests and technical diffs. Do not apply
business-plan or spirits rubrics to code.

### Code review checks

Every critic reads `AGENTS.md`, the linked ticket or spec, the full diff from
the base branch, and any proof bundle or test output. Critics must cite exact
file paths and line numbers for every finding.

Severity levels:

- `Blocking`: correctness bug, data loss, security or privacy leak (secrets,
  real names, emails, unsafe permissions), broken contract, or missing
  required proof/tests on a risky change.
- `Important`: edge-case bug, missing validation, maintainability hazard, or
  spec gap that should be fixed before merge.
- `Minor`: small cleanup or clarity improvement that does not block merge.

### Code review rubric

Score each criterion from 1 to 10 (1-2 broken or unsafe, 3-4 major gaps, 5-6
workable with notable issues, 7-8 solid with minor gaps, 9-10 clean and ready
to merge):

| # | Criterion | Weight | What a 9-10 looks like |
| --- | --- | --- | --- |
| 1 | Spec and behavior | 30 | Meets every acceptance criterion, handles edge cases and error paths, and stays inside ticket scope. |
| 2 | Correctness and regressions | 25 | Logic is sound, callers stay intact, and no race conditions or data corruption risks exist. |
| 3 | Security and privacy | 20 | No secrets, real names, emails, or unsafe permissions; inputs and trust boundaries are validated. |
| 4 | Tests and proof | 15 | Automated tests cover the risk, and the proof bundle matches the actual diff and commands run. |
| 5 | Scope and maintainability | 10 | Diff is focused, readable, and matches repository conventions and language-lane rules. |

Overall score = sum of (score x weight) / 100, rounded to one decimal.

If any unresolved `Blocking` defect remains, the overall score is capped at 6.0.

### Code critic output

Ask each critic to return, in this order:

1. Findings grouped by `Blocking`, `Important`, and `Minor` with exact `file:line` references (or state clearly that no material defects were found and list what was verified).
2. The rubric table: criterion, score, one-line reason.
3. The overall score, whether the blocking cap applied, and merge verdict (`Ready to merge`, `Fix before merge`, or `Block`).
4. Top fixes to apply before handing to the next critic.

---

## Mode 2: General business plan review

Use this mode for non-spirits business plans, product strategies, and financial
models.

### Fact-check rules

Every number and factual claim must be checked. Each critic builds a claims
ledger with one row per claim:

| Claim | Where in plan | Status | Source | Correct value |
| --- | --- | --- | --- | --- |

Status is one of:

- `verified`: a primary or high-trust source confirms it (filings, official
  pricing, supplier quotes, regulations, or tested repo data). Link the source.
- `contradicted`: a source says otherwise. Give the correct value and the link.
- `unverified`: no source found. Say what would confirm it.
- `assumption`: the plan labels it as an estimate. Check that the label is
  present and the range is reasonable.

Prioritize claims that change the money: unit costs, pricing, conversion,
customer acquisition, staffing, permits, and runway.

### General plan rubric

Score each criterion from 1 to 10 (1-2 missing or contradicted, 3-4 major gaps,
5-6 plausible with key numbers unverified, 7-8 sourced and workable, 9-10 ready
for an investor, partner, or launch decision):

| # | Criterion | Weight | What a 9-10 looks like |
| --- | --- | --- | --- |
| 1 | Fact accuracy | 20 | Every material number is verified or labeled as an assumption. No contradicted claims remain. |
| 2 | Unit economics and pricing | 20 | Costs, margins, and break-even volume are explicit and contribution margin is positive. |
| 3 | Product and delivery feasibility | 15 | Clear scope, realistic build or operations timeline, and verified vendor or technical dependencies. |
| 4 | Legal, privacy and compliance | 10 | Required permits, licenses, privacy limits, and platform rules are listed with cost and timeline. |
| 5 | Go-to-market and distribution | 15 | Named acquisition channels, first-customer proof plan, and realistic ramp schedule. |
| 6 | Capital and cash flow | 10 | Startup cash needs, monthly burn, working capital float, and funding sources by stage. |
| 7 | Execution, risks and stop rules | 10 | Clear owners, top failure modes, and numeric kill or pivot triggers. |

Overall score = sum of (score x weight) / 100, rounded to one decimal.

If any `contradicted` claim changes the money and remains in the plan, the
overall score is capped at 6.0.

### Competitor benchmark

Compare each criterion against the closest named real competitor in the plan's
market using sourced facts. Mark each line `ahead`, `even`, or `behind`, then
give a one-paragraph verdict on what must improve to win customers.

### General plan critic output

Ask each critic to return, in this order:

1. The claims ledger.
2. The rubric table: criterion, score, one-line reason.
3. The overall score, and whether the accuracy cap applied.
4. The competitor comparison lines and verdict.
5. The top five fixes, most important first.

---

## Mode 3: Spirits and tequila plan review

Use this mode only for tequila or spirits brand plans. Apply the same
fact-check rules as Mode 2, prioritizing bottle costs, federal excise taxes,
importer and distributor margins, minimum order sizes, Costco terms, license
costs, and timelines. Check Casamigos facts the same way. Do not trust
remembered figures.

### Spirits rubric

Score each criterion from 1 to 10 (9-10 means ready to show a distributor,
Costco buyer, or investor):

| # | Criterion | Weight | What a 9-10 looks like |
| --- | --- | --- | --- |
| 1 | Fact accuracy | 20 | Every material number is verified or labeled as an assumption. No contradicted claims remain. |
| 2 | Unit economics and pricing | 15 | Cost per bottle from liquid to shelf, with federal excise tax, importer, distributor and retailer margins, and the Costco markup cap. Contribution per bottle is positive at each channel's price. |
| 3 | Product and production | 10 | Named NOM or shortlist with written quotes, minimum order sizes, lead times and a taste-test plan. |
| 4 | Regulatory and compliance | 10 | Federal importer permit, COLA label approval, CRT certification, state licenses and tied-house rules, each with cost and timeline. |
| 5 | Route to market and Costco path | 15 | Named importer and distributor targets, account goals by phase, the proof Costco needs and a realistic date for a first Costco test. |
| 6 | Brand and demand | 10 | A clear reason to buy over Casamigos at the same shelf, backed by test results or comparable brands. |
| 7 | Capital and cash flow | 10 | Monthly cash needs, NOM deposits and inventory float for a Costco order, with a funding source for each stage. |
| 8 | Execution and team | 5 | Named owner for each workstream and a plan for gaps. |
| 9 | Risks and stop rules | 5 | Top risks with numeric kill or pivot triggers. |

Overall score = sum of (score x weight) / 100, rounded to one decimal. If any
`contradicted` claim changes the money and remains in the plan, the overall
score is capped at 6.0.

### Casamigos benchmark

For each criterion, write one line comparing the plan with how Casamigos did it
or does it now, using sourced facts. Mark each line `ahead`, `even`, or
`behind`. Give a one-paragraph verdict on whether this plan can compete with
Casamigos on the shelf, noting which parts of Casamigos's path (celebrity
founders, Diageo distribution) cannot be copied.

---

## Final report

For plans, save the report as `critic-report.md` next to the plan. For pull
requests, include the summary in the review response or pull request comment.
Put the scorecard in the final reply:

```markdown
## Critic review

| Criterion | Weight | Opus 5.5 | GPT Sol 6.1 | Gemini Neon |
| --- | --- | --- | --- | --- |
| ... | ... | 7 | 8 | 9 |
| Overall | | 7.1 | 8.0 | 8.8 |
| Verdict / Benchmark | | Fix before merge | Fix before merge | Ready to merge |
```

Note under the table that critics review in order on updated versions, so scores
may rise from left to right.

After the table, list:

- the defects or contradicted claims you fixed (with file paths or sources)
- the open risks or unverified claims still remaining
- the recommendations you rejected or held back for scope, and why

If a critic gives no score, write `no score`. Never invent one.
