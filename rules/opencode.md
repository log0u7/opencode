# opencode zone rules

Applies to: `~/projets/github/anomalyco/opencode` (fork, origin log0u7/opencode,
upstream anomalyco/opencode) and the `~/projets/wt/opencode/` worktree area for
open upstream PRs. Lane owner: `opencode` (po, team:opencode). Global AGENTS.md
rules stay in force; this file ADDS lane-specific rules. Sources: memory lessons
+ fork files + live gh checks 03-12; unproven items flagged UNVERIFIED.

## Scope and lane

- The fork dev = fully synced with upstream/dev as of 2026-12-03 (0/0 divergence).
  Pull upstream first, rebase work on top (history reviewed by the bot = preserved;
  merge policy, never rebase, never force push).
- EVERY upstream write (comment, reaction, issue, PR open/close) = explicit PO GO
  first. No exception. The write-upstream rule (#5856) is PO-gated for this lane too.
- Default branch = `dev`, NOT `main`: always `gh pr create --base dev`.
- Workflow for a bug/feature (PO-validated): verify the bug -> check existing issues
  -> open the issue (template) -> check existing PRs -> open the PR (template).
  Issue FIRST if the PR needs a `Closes #`.
- New providers rarely need opencode changes: add the provider to models.dev first.

## Voice and writing style

- Upstream prose = English, human-sized, no AI-summary walls ("a large clearly AI
  generated description may be IGNORED or CLOSED"). PO pref: prose, no em dash,
  `:` for separation.
- PR template headers EXACTLY (compliance bot): `### Issue for this PR` (Closes #),
  `### Type of change`, `### What does this PR do?`, `### How did you verify your
  code works?`, `### Screenshots / recordings`, `### Checklist`. Missing Closes # =
  bot warning with 72h auto-close.
- Comments on own PRs: check under 24h (sending is not done); never ping maintainers
  on THEIR own PRs; a relance = shown to the user before sending, only when justified.
- Bug reports use the bug-report.yml fields (Description, Plugins, OpenCode version,
  Steps to reproduce); blank issues disabled; Discord = support channel, not issues.

## Cross-links

- Config repo (aconitum = REF committer) pins opencode versions; fork branch state
  and the open-PR tracking live in memory (see ledger entries c37eb15e, 3b718988).
- The opencode-plugins family = separate zone (rules/opencode-plugins.md): plugin
  lane work does NOT ride this fork's repo.

## Workspace

- Work temp: `github/anomalyco/tmp/opencode/` (persistent; never /tmp).
- Open-PR worktrees live in `~/projets/wt/opencode/` - PO ledger 02-12: NOTHING to
  purge there, untouched by the wt-layout migration.

## Gotchas (load-bearing)

- The `packageManager` bun pin moves with upstream (1.4.2 -> 1.4.4): husky pre-push
  enforces the exact bun + `bun run check`; push with
  `mise x bun@<pin> -- git push`. Local `bun run lint` can be broken (oxlint dir-walk
  bug, reports nothing on a clean tree); `git push --no-verify` is legitimate, the
  CI check-standards = the real gate.
- PR auto-close bot (`triage-close-prs.yml` cron 0 22 * * *): closes PRs older than
  one month with fewer than 2 positive reactions (THUMBS_UP/HEART/HOORAY/ROCKET),
  counted from createdAt only. A closed PR can be reopened with the
  `automated-pr-cleanup` label as protection.
- GitHub pagination trap: per_page=N returns the OLDEST N; paginate from the end,
  verify by fetching the object by id.
- Reactions via `rtk proxy gh api` (plain rtk wiped one).
- Payloads for external writes (gh/rtk/API) = a file in the projects tmp, NEVER
  /tmp (the body-file lesson).
- Issue #62634/#62638 lane (plugin storage segment): pings bi-weekly alternating
  jlongster / adamdotdevin; last adamdotdevin 19-11, next jlongster ~03-12
  (UNVERIFIED whether done today). Arbitration 23-11: NO fork, the PR stays the
  only path; escalation triggers = PR closed upstream or the workaround broken.
- The `#4665` shell-hook issue = rtk-ai/rtk#4665, NOT anomalyco/opencode#4665
  (the AGENTS.md citation is bare - context matters).
- Upstream releases: bot-driven from dev every ~48h; a release shipping without the
  fix = normal, do not chase.
- Fork-clone hygiene: the 34 upstream-shipped `.opencode/*` fixtures were once
  deleted by unknown local changes - they are restored, do not clean them again.
