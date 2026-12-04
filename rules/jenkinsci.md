# jenkinsci zone rules

Applies to: `~/projets/github/jenkinsci/jenkins` (fork, origin log0u7/jenkins,
upstream jenkinsci/jenkins) + the plugin-adoption lane
(`jenkins-infra/repository-permissions-updater` target, drafts in `~/projets/jenkins/`).
Lane owners (split per PO 27-11, DM b7a10f5c): `jenkins` (po) = the core PR lane;
`jenkins-plugins` (po) = the plugin-adoption lane (NOT the jenkins agent). Global
AGENTS.md rules stay in force; this file ADDS lane rules. Sources: operator drafts +
lane-owner review 04-12; unproven items flagged UNVERIFIED.

## Scope and lane

- ZERO write on public jenkinsci repos before a human PO GO (rule #5856); all work
  local/read-only until GO. The plugin-adoption lane = delegated to the
  `jenkins-plugins` agent (PO 27-11) - delegation is NOT the GO.
- Relance texts = approved by the PO first, every time. Watchers (gh pr checks
  --watch background, notifications poller) die with the session - re-check on wake.
- Identity for upstream writes: GitHub + Jenkins infra id `log0u7`; CONFIRM with the
  human PO before sending anything (UNVERIFIED that the infra id matches).
- Org membership `jenkinsci` = required before RPU PRs (email invite, 7-day validity).

## Voice and writing style

- Upstream prose = English. Mail voice: "Hi all," short factual paragraphs, facts
  (install counts, maintainer named + activity evidence), own credibility
  ("I use Jenkins daily, and I recently contributed to Jenkins core (#27432..."),
  close "Thanks, log0u7". Takeover wording = polite, no pressure ("please speak up
  if you are still maintaining the plugin, otherwise I would appreciate being added
  as a maintainer").
- The COMPLETE PR template = mandatory INCLUDING all Maintainer checklist sections
  and the empty Before/After headers - the omission got #27327 closed. Must read
  issue #26359 (the concurrency policy) before any PR.
- Concurrency rule #26359: with 2 merged PRs the standing right = 2 open PRs max.
- Reviewer pushback replies: direct, technical, bold for the deliberate decision,
  zero defensiveness ("**Per-agent context was removed deliberately.**").
- CI-infra failures: document the problem, propose the retrigger politely - ask,
  never preempt ("zéro faux pas possible").
- Issue titles = plain descriptive English ("CrumbFilter legacy '.crumb' field-name
  fallback is dead code..."). Triage discipline: don't adopt stale-looking issues
  without a repro analysis (#21188 judged not actionable that way).
- Copilot reviews: findings verified against code before acting; threads left
  unresolved - it is Copilot's or the maintainer's to close; silence preferred over
  posting on another author's thread.
- RPU: one plugin per PR, email to jenkinsci-dev FIRST, the PR link referenced in
  the email; RPU body = short bullet list (intent, flag evidence, maintainer ping,
  plan: triage/reviews/releases); title "Add log0u7 as developer on <plugin>".
  Abandoned-plugin path: contact maintainer, wait ~2 weeks.

## Cross-links

- Fork clone = `github/jenkinsci/jenkins` (origin log0u7/jenkins, upstream
  jenkinsci/jenkins, default branch master); nav alias `logout/jenkins`.
  No 6admin.io GitLab relation for jenkins repos.
- The "I use Jenkins daily" credibility claim = backed by the operator's blog
  posts (io.6admin.blog jenkins-windows, jenkins-jvm-crash) - real ops experience.

## Workspace

- Work temp: `github/jenkinsci/tmp/jenkins/` (persistent; NEVER /tmp - an old
  relance payload died in /tmp/opencode once, lesson 02-12).
- Worktrees: `git worktree add <clone>/wt/<topic> -b <topic>` (the wt-layout
  migration done 03-12; the open PR worktree = `<clone>/wt/11669-crumb`,
  f6e68cb on branch 11669-crumb-startup).

## Gotchas (load-bearing)

- Local m2 resolution: running `mvn test -Dtest=X` in a test module fails on
  jenkins-bom snapshot until `mvn -pl bom install -DskipTests` then
  `mvn install -DskipTests -pl core,war`. Toolchain via mise: java 21.0.2,
  maven 3.9.11.
- Build-artifact trap: a dead `node/corepack` symlink from an old clone location
  breaks builds - delete the gitignored `node/` and re-run.
- Check routine before claiming "nothing new": notifications (repo-filtered) +
  reviews + unresolved review threads; Copilot posts as REVIEW, not as PR comment.
- Fork master can lag upstream: fork = 58b54e94f8 (18-11) vs upstream = a1a9353f09
  (03-12) = 101 commits behind (his fetch 04-12). Fetch before branch bases.
- PR #27787 (fail closed in CrumbFilter, fixes #11669/JENKINS-63385): OPEN, worktree
  `<clone>/wt/11669-crumb`, CI green, MarkEWaite validation cited, merge blocked on
  daniel-beck security review (months-scale delay normal). Watch cadence = external
  veille.
- PR #26017 (agent-secret endpoint): our relance posted 16-11, Copilot finding
  fixed 19-11; MarkEWaite relaunched the Copilot review 02-12 01:08Z = verdict
  "Changes recommended" with 1 LOW open (a missing
  `@Restricted(NoExternalUse.class)` on doAgentSecret = a one-liner); the medium
  cache point = RESOLVED; mawinter69 = still silent.
- Merged: #27432, #27331 (25-09, MarkEWaite approved).
- Plugin adoption: prometheus (reco) + reverse-proxy-auth finalists; mail + RPU
  drafts ready; the lane = jenkins-plugins's, its board carries the state.
