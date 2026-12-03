# theforeman zone rules

Applies to: `~/projets/github/theforeman/{foreman, smart-proxy, foreman-kubernetes,
foreman-oci-images, upstream-prs}` and the docker chain repos in
`~/projets/gitlab/6admin.io/docker/{foreman, foreman-proxy, ...}`.
Lane owner: `theforeman` (po, team:foreman) - upstream lane UNIQUE: foreman, katello,
foreman-kubernetes, foreman-oci, candlepin + foreman releases. Global AGENTS.md rules
stay in force; this file ADDS family rules. Sources: repos + blog + transcripts 03-12.

## Scope and lane

- ANY write on a public upstream repo (open/close/comment/push/rename) = theforeman
  only, human PO GO before EACH write. Drafts first ("draft d'abord, GO OPER avant
  chaque push", rule #5856). Automations = watch/skip only, posting always behind GO.
- Redmine = the upstream issue tracker (projects.theforeman.org), protected by the
  Anubis anti-bot: unreadable via API/curl (verified 03-12 on #40127). Track issues
  via the community thread endpoint (.json works) + GitHub activity. The
  `upstream-prs/` dir = staging for Redmine issue texts (read its README: create
  issues, get numbers, amend commits `Fixes #NNNNN`, force-push, `gh pr ready`).

## Voice and writing style

- Foreman commit format MANDATORY: `Fixes #12345 - Change description here`
  (follow-up/test commit: `Refs #12345 - ...`). Single commit per PR = OUR staging
  convention (upstream-prs: amend + force-push + `gh pr ready`), not a CI check.
  Tests written red before green.
- Upstream comment voice: NEVER open with `Thanks -`, no dash, direct question over
  veiled nudge (`gentle nudge` = banned, passive-aggressive; PO feedback 03-12 on
  the PR #7 relance). Committed artifacts = English.
- Minimal scope, diagnosis documented: keep a PR pin-only if that is the real bug
  (the Dynflow #473 lesson: two PRs, two responsibilities, zero competition).
- Before opening a PR: search open AND closed PRs by issue number and touched files.
- Flaky CI = not bypassed: clean retrigger (empty amend + force-push, commit kept).
- Merge etiquette: a polite thank-you to the maintainer who merged (UNVERIFIED -
  no memory trace; PO confirms or drops).
- foreman-kubernetes (experimental, unsupported): PR template = Why / What changes /
  How to test / Checklist. Candidate image override = `HELM_IMAGE_REPOSITORY` +
  `HELM_IMAGE_TAG` env only. New GHCR package = private by default, flip public in
  the UI (the API does not expose visibility) or kind/CI pulls 403.

## foreman-kubernetes (repo specifics)

- Build and test: `make lint`, `make setup-test-env` + `make setup-kind` +
  `make test`, diagnostics `make diagnostics`, cleanup `make teardown-kind`.
  Integration = native Linux AMD64, defaults to Podman (see docs/quick-start.md).
- Test deps = `pip install -r tests/requirements.txt` ALWAYS (pytest-helm-charts:
  the `kube_cluster` fixture comes from that package); a plain
  `pip install pytest` fails the suite with a missing-fixture error.
- Pointers: `README.md` = scope/boundaries/status (experimental, unsupported);
  `CONTRIBUTING.md` + `.github/PULL_REQUEST_TEMPLATE.md` = contribution guidance;
  `docs/roadmap.md` = intended high-level sequence (not a live tracker; the linked
  issues + project board = current status).
- Work happens on the `develop` branch (not main).

## The k8s companion strategy (decision 03-12)

- The #4/#6/#7 chart series = COMPANION reshape after the #3 merge: our chart
  `charts/foreman` (commit dc6ef2a) = the socle. Contract: existingSecret (the
  chart creates NO secret), default image = nightly, single-replica, migration
  hook pre-install/pre-upgrade (db:migrate + db:seed in ONE job), readiness
  `/api/v2/ping` + Host header, `SEED_*` knobs already in values (check the delta
  seed-env-knobs before any PR).
- PING quartermaster at the companion branch opening. Cutover = a named GO OPER
  (live-apply convention).

## Cross-links (the docker chain)

- Chain: quay.io/upstream tarball -> GitLab `6admin.io/docker/*` (signed source,
  cosign keyless, GitLab-only identity) -> GHCR mirror (backup, unsigned) ->
  quartermaster `.env.versions` pins -> umbrella chart. Verify cosign identity =
  digest AND path (the r15 "no signatures" mystery: one image's digest pinned on
  another's path).
- Version scheme: git tag `v0.3.x` = image-packaging release; registry tag
  `5.0.2-rN` = upstream version + packaging rev; new upstream resets `-r`.
  The concurrent-ruby 1.3.x wall lives in `base/foreman/Dockerfile:63` (comment) +
  `CHANGELOG.md:222`, NOT the README. The patch backport convention (one patch per
  Redmine issue, `patches/0001-<NNNNN>-<slug>.patch`, `COPY patches/` at
  Dockerfile:55, drop when the pinned release carries the fix) = real on disk but
  NOT documented in the README - do not cite the README for it.
- Quartermaster consumes image pins through its `.env.versions` (UNVERIFIED var
  names: the docker README sample = `FOREMAN_VERSION`/`FOREMAN_IMAGE`/
  `FOREMAN_PROXY_IMAGE`; QM proves the real ones - his platform repo is not on
  this host). Candlepin side = `CANDLEPIN_VERSION` + `CANDLEPIN_IMAGE_DIGEST`
  (UNVERIFIED here, same QM lane).

## Workspace

- Work temp: `github/theforeman/tmp/<repo>/` (persistent; never /tmp).
- Worktrees: `git worktree add <clone>/wt/<topic> -b <topic>`, main clone on `main`
  (the wt-layout migration target 03-12; before a repo migrates the old
  `~/projets/wt/<repo>/<topic>` still applies).

## Gotchas (load-bearing)

- Quay purges stream10 manifests: a pinned base digest can die between a green
  build and the tag. Preflight `skopeo inspect` of EVERY pinned FROM digest before
  a tag push (r7 and r13 incidents).
- Pre-tag release checklist: secu-pass on a PUSHED commit (not a local worktree),
  `IMAGE_RELEASE_TAG` bumped+verified in the tagged commit, `git ls-remote` +
  protected_tags check before the tag push (protected `v*` = deleted via API, never git).
- Plugin contract: a gem added to `bundler.d/30-plugins.rb` must also be in
  `ENABLED_PLUGINS` (`.gitlab-ci.yml`) or the pipeline fails the test contract.
- foreman_puppet version wall: v12.x needs Foreman >= 5.1; pin v11.3.0 on 5.0.x
  (UNVERIFIED on disk - no Gemfile.lock at the docker repo; provenance = the bump
  work, verify against the constraint pins).
- Never pin a plugin gem without checking the tag vintage (the r15 incident: a
  2016 pulp2 gem shipped for a pulpcore feature).
- sassc EOL: the source-build assets pipeline breaks on modern bases
  (`libsass.so: cannot open shared object file (LoadError)`) until Redmine #40127
  lands. Impacts the base OS choice - infra-maintainers discussion (lzap on #11229
  03-12, community thread 48434).
- Chart PR #3 class (PROVEN 03-12): the pre-upgrade migration job calls
  `bin/rails` without bundle exec; the thin image fix = `ENV RUBYOPT=-rbundler/setup`
  posed AFTER the build RUNs (Dockerfile:75,81, fix 632b1e9). Do not "fix" the
  chart instead.
- Pulp on k8s: pulp-minimal 3.40 ships no celery binary; worker probe = native
  `pulpcore-worker` process check, bracketed pgrep.
- Smart-proxy on Foreman 5.0: REX SSH registers as `script` in `/features`
  (UNVERIFIED - prove at the next live /features check).
- Public writes with a mangled payload = the recurring motif (~20x): payload file
  in the projects tmp + `-F body=@file` + refetch size/first/last to verify.
- Our own open PR with active maintainer discussion = a watch object too ("livrée,
  silence attendu" was the error, #11229).
- Relance protocol: check maintainer replies since last contact first (gh api
  comments); a reply = NO relance; silence = short polite draft + GO PO before post.
- Re-render of quartermaster values without `QUARTERMASTER_DOMAIN` rewrites hosts
  to example.com (QM lane - the rule lives in the quartermaster repo
  render-versions.sh; verify against his repo, not here).

## Backlog notes (PO)

- 5.1.x image series only after the upstream 5.1.0 tag, GO PO decides.
- Base-image migration eval (upstream quay base merged, foreman-oci-images#149)
  = BLOCKED[OPER:GO].
