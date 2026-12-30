# DFL AI collaborator orientation

**Read this before editing anything.** This repository is the Diamond Football League (DFL), a fictional autonomous 48-franchise American football simulation. Its owner/operator is the final authority on project design and deployment. Do not interpret in-world Commissioner authority as permission to modify production infrastructure.

## First five minutes
1. Read `PROJECT_STATUS.md`, `docs/REPOSITORY_MAP.md`, and `docs/GLOSSARY.md`.
2. Read `docs/decisions.md`, `engine/rulebook.py`, and `engine/rules.py` for the existing rulebook and its provenance. `docs/DFL_Reference_Corrected.txt` explicitly warns that it is **not** authoritative.
3. Check the current GitHub branch, its head commit, and the deployment configuration. As of 2026-10-15, `main` and `step6-rebuild` point at the same commit; the deploy scripts still default to `step6-rebuild`, which is kept as a mirror of `main`. **Verify again** before work.
4. Read the relevant source and its `engine/check_*.py` tests. Do not assume a feature is absent because it was absent from an earlier roadmap.
5. Report observations as **verified**, **untested**, or **proposed**. When requirements conflict, decide, record it under "Decided without asking" in `docs/decisions.md`, and continue (see Standing authority; a conflict that can only be settled by changing a rulebook row or `data/teams.csv` is gate (b)).

## Standing authority
**Which repository is which.** `Vajilia/DFLv2` is where new engine work goes. This repository is the live site repository: it builds and serves the public site and its deploy scripts default to a branch kept as a mirror of `main`, so work here is deploy-adjacent. The production gate here is the harder one: pushes to `main` or the mirror branch and `gh pr merge` ask first at tool level, in addition to gate (a).

- The owner delegates every decision inside the repository. Decide and proceed. Do not ask which approach, which file, which library, which rule value, which test, or whether to do the work at all.
- If two options are defensible, pick one, record why in the commit message, and continue. Do not present a menu.
- Only three gates, and nothing else: (a) deploying to production, (b) rewriting data/teams.csv or changing a rulebook row, (c) anything that costs money. Everything else is yours.
- Every judgement call goes into docs/decisions.md under a heading "Decided without asking", one line each, with the reasoning. The owner reads it after. She does not pre-approve it.
- Ask at most one question per turn, and only when the answer changes what gets built. Otherwise take the reversible option and flag it in the summary.
- Never end a turn with "let me know if you want me to continue" or an offer to proceed. Continue, then report.
- Work on a branch, never on main. Merge only on green CI.
- If you are genuinely blocked, do not idle. Do the reversible part, write the blocker into docs/decisions.md under "Blocked", and say so at the end.

### Not reasons to stop
None of these needs the owner. Decide, log it if it was a real judgement call, and keep going:
- naming anything
- picking a library
- choosing file layout
- choosing a test strategy
- deciding refactor scope
- doc wording
- commit message wording
- whether a test is worth running
- whether a change is in scope for the step you're on

### Asking well
If you must ask, put the recommended default first, mark it as recommended, and keep the whole question under two sentences.

## Safety invariants
These predate the standing authority and are unchanged. They are not decisions to be delegated.
- Existing code and docs may be incomplete or contradictory. Never silently resolve a constitutional conflict by changing a rule; a rulebook row changes only through gate (b).
- Distinguish immutable scheduling constraints and approved league rules from numerical simulation models, experimental ideas, and prose descriptions.
- The simulation's agents select among legal actions; they must not manufacture outcomes or rewrite game results.
- The media reports events and can influence perception; it must not fabricate events as historical facts.
- Never reset or overwrite live league state. No production deploy, destructive git operation, database migration, service restart, or server change without explicit approval and backup/rollback planning. Engine changes since the last deploy can change results already played, because the live league is replayed from its seed; that is why gate (a) exists.
- Avoid secrets in prompts, commits, logs, issues, or pull requests.
- Do not confuse a proposal with an accepted decision.

## Reporting
Every turn ends with: what changed, which files, what you decided alone, and what is next. No preamble, no restating the task back to the owner.

## How to validate
- `python engine/run_checks.py --list` shows fast and slow tiers.
- `python engine/run_checks.py` runs fast checks; `python engine/run_checks.py --all` runs both tiers.
- Run focused tests first, then appropriate tiers; document which tests were actually executed and on what revision. Do not claim passing tests without running them.
- Validate scheduling against `data/schedule_2000.csv` and the latest owner-approved founding workbook when available. A fixture comparison is not itself proof of every invariant.
- `engine/golden_fingerprints.json` and fairness checks are regression signals; explain any intentional outcome change in the commit message and under "Decided without asking". A change that alters a rulebook row is gate (b).

## Development lanes (proposed, not yet implemented)
- **Truth:** approved constitutional/specification baseline and separately identified production release.
- **Beta:** isolated experiments, with separate test state.
- **Alpha:** candidate release, acceptance checks, backup/rollback plan.
- Promotion to production is gate (a) and requires explicit owner approval. Do not assume branches with these names exist.

## Handoff
Record changed files, decisions, open questions, test commands/results, branch/commit, deployment status, and next safe action in the PR description or an issue. Keep `PROJECT_STATUS.md` current when a milestone is accepted. Preserve rejected alternatives and reasons in `docs/DECISION_LOG.md`.
