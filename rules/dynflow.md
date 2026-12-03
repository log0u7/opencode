# dynflow zone rules

Applies to: `~/projets/github/Dynflow/dynflow` (fork, origin log0u7/dynflow, upstream
Dynflow/dynflow). Lane owner: `theforeman` (po). Family rules = rules/theforeman.md
(upstream write rule #5856, PO GO per write, Redmine staging via `upstream-prs/`);
this file adds dynflow specifics. Sources: fork git log + blog + transcripts 03-12.

## Scope and lane

- Upstream dynflow work rides the foreman-family lane (rule #5856 applies: drafts,
  GO OPER before each push).

## Voice and writing style

- Commits = plain conventional style, NO Redmine prefix (unlike foreman core):
  `Allow concurrent-ruby 1.3.x`, `Bats: allow more time for world termination under
  concurrent-ruby 1.3`.
- Scope discipline: a pin-only PR stays pin-only; the real fix = a separate PR by
  the maintainer, both acknowledged in the thread (the #473/#475 lesson: two PRs,
  two responsibilities, zero competition).
- CI flake handling: widen the window in the own PR WITH a documented diagnosis
  (60s -> 180s: the timeout watchdog and the completion callback shared one global
  IO executor, saturated under concurrent-ruby 1.3).

## Cross-links

- Dynflow = the foreman task engine: foreman/katello image bumps can force dynflow
  pin updates (concurrent-ruby 1.3.x wall documented in the docker/foreman README).
- Foreman-side users reference the upstream PRs in Redmine commits
  (`Refs #NNNNN`), not here.

## Workspace

- Work temp: `github/Dynflow/tmp/dynflow/` (persistent; never /tmp).
- Worktrees: `git worktree add <clone>/wt/<topic> -b <topic>` (the wt-layout
  migration target 03-12; before this repo migrates the old
  `~/projets/wt/<repo>/<topic>` still applies).

## Gotchas

- Bats world-termination tests under concurrent-ruby 1.3: the 60s window is too
  small by design pressure, not by bug. Upstream history: our window-widen PR #473
  (pin-only), the maintainer's structural fix = #475 "Ensure world termination
  completes under IO saturation" (012510a: the watchdog on a dedicated
  short-lived thread).
