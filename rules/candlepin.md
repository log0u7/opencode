# candlepin zone rules

Applies to: `~/projets/github/candlepin/candlepin` (fork, origin log0u7/candlepin,
upstream candlepin/candlepin) and `~/projets/gitlab/6admin.io/docker/candlepin`
(the docker image repo). Lane owner: `theforeman` (po). The family-wide rules =
rules/theforeman.md; this file adds candlepin specifics. Sources: fork AGENTS.md +
CONTRIBUTING + docker repo + transcripts 03-12.

## Scope and lane

- Fork upstream work = rule #5856 (theforeman + PO GO per write, drafts first).
- The docker image = NOT source-built (PO arbitration 23-11): consume
  `quay.io/candlepin/candlepin` digest-pinned, scanned, cosigned, GHCR mirrored.
  Bump = resolve the manifest digest, update `UPSTREAM_DIGEST` in `.gitlab-ci.yml`,
  tag `X.Y.Z-r1`.
- Interim image path (CVE eradication): built from the upstream
  `containers/release/Containerfile` (PR #5856 branch `fix/tomcat-10.1.62`), pushed
  `ghcr.io/log0u7/candlepin` + imported to GitLab. 16 Tomcat CVEs eradicated; the
  official WAR still carries Guava CVE-2026-102554 = documented in `.trivyignore`.
  cosign absent on aconitum = interim unsigned, local-keypair exception dated
  PO 27-11.

## Voice and writing style

- Commits: subject + blank line + body, past tense, wrapped at 72, the body
  explains what AND why, prefix the Jira card number, and
  `Assisted-By: <tool>` (NOT `Co-authored-by:`) for AI-assisted work.
- CONTRIBUTING: PR from the own fork; AI-generated code = the author reviews
  everything and explains every change (the accountability = human). CI "Jira
  Check": the PR's Jira ticket needs a valid Target Version.
- Fork convention observed: Conventional Commits also accepted on the fork
  (`fix(containers): bump Tomcat runtime to 10.1.62`).

## Cross-links

- Fork (`github/candlepin/candlepin`) = the upstream project; the image
  (`gitlab/6admin.io/docker/candlepin`) = what quartermaster deploys via
  `CANDLEPIN_VERSION` + `CANDLEPIN_IMAGE_DIGEST`. Consumer lane = quartermaster.
- Chart contract (memory f062c23b): the image = BARE tomcat+war (no candlepin.conf,
  no server.xml, no cpdb binary) - all mounted from the chart ConfigMap; Liquibase
  runs at WAR startup; dedicated oauth secret; `/candlepin/status` = unauthenticated
  readiness probe.

## Workspace

- Work temp: `github/candlepin/tmp/candlepin/` (persistent; never /tmp).
- Worktrees: `git worktree add <clone>/wt/<topic> -b <topic>` (the wt-layout
  migration target 03-12; before this repo migrates the old
  `~/projets/wt/<repo>/<topic>` still applies).

## Gotchas (load-bearing)

- Containerfile build: the root `.dockerignore` = an allowlist (`*` then
  `!patterns`); rename the war `candlepin-<ver>.war` and pass `WAR_FILE`; build
  with `--target production` (the last stage `development` needs
  `build/candlepin.conf` that the release does not ship).
- Tomcat tarball versions may be missing on archive.apache.org - check BEFORE
  picking a version.
- The fork carries the UPSTREAM `AGENTS.md` (sbakaj@redhat.com, "Unified AI agent
  instructions", 23-09) = the project's own file, DO NOT remove. Load this zone
  file alongside it via the per-repo `.opencode/opencode.json` instructions (the
  symlink pattern does not apply when a real upstream AGENTS.md exists).

## Watch (open items)

- PR #5856 CLOSED unmerged 25-11 (verified API, mergedAt null); successor =
  PR #5858 OPEN "Bump Tomcat runtime to 10.1.62 (16 CVE fixes)" (verified 03-12).
