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
- Redmine = the upstream issue tracker (projects.theforeman.org). The
  `upstream-prs/` dir = staging for Redmine issue texts (read its README: create
  issues, get numbers, amend commits `Fixes #NNNNN`, force-push, `gh pr ready`).

## Voice and writing style

- Foreman commit format MANDATORY: `Fixes #12345 - Change description here`
  (follow-up/test commit: `Refs #12345 - ...`). Single commit per PR (the
  "Assert Single Commit" check refuses the rest). Tests written red before green.
- Minimal scope, diagnosis documented: keep a PR pin-only if that is the real bug
  (the Dynflow #473 lesson: two PRs, two responsibilities, zero competition).
- Before opening a PR: search open AND closed PRs by issue number and touched files.
- Flaky CI = not bypassed: clean retrigger (empty amend + force-push, commit kept).
- Merge etiquette: a polite thank-you to the maintainer who merged.
- foreman-kubernetes (experimental, unsupported): PR template = Why / What changes /
  How to test / Checklist. Candidate image override = `HELM_IMAGE_REPOSITORY` +
  `HELM_IMAGE_TAG` env only. New GHCR package = private by default, flip public in
  the UI (the API does not expose visibility) or kind/CI pulls 403.

## Cross-links (the docker chain)

- Chain: quay.io/upstream tarball -> GitLab `6admin.io/docker/*` (signed source,
  cosign keyless, GitLab-only identity) -> GHCR mirror (backup, unsigned) ->
  quartermaster `.env.versions` pins -> umbrella chart. Verify cosign identity =
  digest AND path (the r15 "no signatures" mystery: one image's digest pinned on
  another's path).
- Version scheme: git tag `v0.3.x` = image-packaging release; registry tag
  `5.0.2-rN` = upstream version + packaging rev; new upstream resets `-r`.
  Bump sequence + patch backport convention (one patch per Redmine issue,
  `patches/0001-<NNNNN>-<slug>.patch`, drop when the pinned release carries the
  fix) = documented in the docker/foreman README - do not duplicate here.
- Quartermaster consumes the pins: image digests go through `.env.versions`
  (FOREMAN/FOREMAN_KATELLO/PROXY/BASE/PROXY_BASE), candlepin via
  `CANDLEPIN_VERSION` + `CANDLEPIN_IMAGE_DIGEST`.

## Workspace

- Work temp: `github/theforeman/tmp/<repo>/` (persistent; never /tmp).
- Worktrees: `git worktree add <clone>/wt/<topic> -b <topic>`, main clone on `main`.

## Gotchas (load-bearing)

- Quay purges stream10 manifests: a pinned base digest can die between a green
  build and the tag. Preflight `skopeo inspect` of EVERY pinned FROM digest before
  a tag push (r7 and r13 incidents).
- Pre-tag release checklist: secu-pass on a PUSHED commit (not a local worktree),
  `IMAGE_RELEASE_TAG` bumped+verified in the tagged commit, `git ls-remote` +
  protected_tags check before the tag push (protected `v*` = deleted via API, never git).
- Plugin contract: a gem added to `bundler.d/30-plugins.rb` must also be in
  `ENABLED_PLUGINS` (`.gitlab-ci.yml`) or the pipeline fails the test contract.
- foreman_puppet version wall: v12.x needs Foreman >= 5.1; pin v11.3.0 on 5.0.x.
- Never pin a plugin gem without checking the tag vintage (the r15 incident: a
  2016 pulp2 gem shipped for a pulpcore feature).
- Chart PR #3 class: the pre-upgrade job calls rails without bundle exec; the image
  carries `RUBYOPT=-rbundler/setup`. Do not "fix" the chart instead.
- Pulp on k8s: pulp-minimal 3.40 ships no celery binary; worker probe = native
  `pulpcore-worker` process check, bracketed pgrep.
- Smart-proxy on Foreman 5.0: REX SSH registers as `script` in `/features`.
- Public writes with a mangled payload = the recurring motif (~20x): payload file
  in the projects tmp + `-F body=@file` + refetch size/first/last to verify.
- Our own open PR with active maintainer discussion = a watch object too ("livrée,
  silence attendu" was the error, #11229).
- Relance protocol: check maintainer replies since last contact first (gh api
  comments); a reply = NO relance; silence = short polite draft + GO PO before post.
- Re-render of quartermaster values without `QUARTERMASTER_DOMAIN` rewrites hosts
  to example.com: always export the domain.

## Backlog notes (PO)

- 5.1.x image series only after the upstream 5.1.0 tag, GO PO decides.
- Base-image migration eval (upstream quay base merged, foreman-oci-images#149)
  = BLOCKED[OPER:GO].
- Blog (io.6admin.blog, fr+en twins, shared translationKey) = the family's public
  write-up, posted after merges, dated corrections in the epilogue.
