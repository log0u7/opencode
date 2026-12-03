# opencode zone rules

Applies to: `~/projets/github/anomalyco/opencode` (fork, origin log0u7/opencode,
upstream anomalyco/opencode) and the `~/projets/wt/opencode/` worktree area for
open upstream PRs. Lane owner: `opencode` (po, team:opencode). Global AGENTS.md
rules stay in force; this file ADDS lane-specific rules. Sources: memory lessons
+ fork files + live gh checks 03-12; unproven items flagged UNVERIFIED.

## Scope and lane

- The fork dev = last synced with upstream/dev 2026-11-30 (8e3106aed6); upstream
  moved on (ahead 212 as of 03-12, v2.4.4 published 03-12). Re-sync = merge
  upstream/dev before any new PR work, verify by the compare API. Sync = MERGE
  upstream/dev, NEVER rebase, NEVER force-push (the 23-11 arbitration, the fork
  dev AND the PR branches).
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
- Comments on our own PRs: after posting, verify the comment posted intact within
  24h (the rtk mangling lesson). Never ping maintainers on THEIR own PRs. Every
  relance text = user-approved before send.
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

- The `packageManager` bun pin moves with upstream (1.4.2 -> 1.4.4, currently
  bun@1.4.4): husky pre-push enforces the exact bun + `bun run check`; push with
  `mise x bun@<pin> -- git push`. Local `bun run lint` can be broken (oxlint
  dir-walk bug, reports nothing on a clean tree); `git push --no-verify` is
  legitimate, the CI check-standards = the real gate.
- PR auto-close bot (`triage-close-prs.yml` cron 0 22 * * *): closes PRs older than
  one month with fewer than 2 positive reactions (THUMBS_UP/HEART/HOORAY/ROCKET),
  counted from createdAt only. A closed PR can be reopened with the
  `automated-pr-cleanup` label as protection.
- GitHub pagination trap: per_page=N returns the OLDEST N; paginate from the end,
  verify by fetching the object by id.
- Reactions via `rtk proxy gh api` (plain rtk wiped one).
- Payloads for external writes (gh/rtk/API) = a file in the projects tmp, NEVER
  /tmp (the body-file lesson).
- Issue #62634/#62638 lane (plugin storage segment): the PING cadence lives on the
  PR only - 16-11 jlongster, 19-11 adamdotdevin, 23-11 status, 27-11 ping #4
  (@jlongster @hearnadam + the thumbs-up request to @tomwangcn), ping #5
  (Tarquinen + rekram1-node) = validated text awaiting GO. Issue #62634 = no ping
  cadence (last human activity 07-11). No ping done as of 03-12: ping #5 =
  BLOCKED[OPER]. Arbitration 23-11: NO fork, the PR stays the only path;
  escalation triggers = PR closed upstream or the workaround broken.
- The `#4665` shell-hook issue = rtk-ai/rtk#4665, NOT anomalyco/opencode#4665
  (the AGENTS.md citation is bare - context matters).
- Upstream releases: bot-driven from dev, recent cadence 3-4 days (v2.4.0/2.4.1
  23-11, v2.4.2 26-11, v2.4.3 29-11, v2.4.4 03-12); a release shipping without the
  fix = normal, do not chase.
- `triage-slop.yml`: a PR flagged with the `slop` label = closed AND scrubbed
  (title/body replaced by "ai slop", the comment left). Do not fight the scrub.
- Fork-clone hygiene: the `.opencode/*` fixtures (45 files) were once deleted by
  unknown local changes - they are restored, do not clean them again.
- Post-comment ritual: after EVERY upstream comment posted = verify the body
  char-exact + 3 style greps (0 em dash, 0 ": " in prose, 0 ", and|or").
- Fork-clone hygiene: the `.opencode/*` fixtures (45 files as of 03-12) were once
  deleted by unknown local changes - they are restored, do not clean them again.
