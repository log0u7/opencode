# opencode-plugins zone rules

Applies to: `~/projets/logout/opencode-mesh`, `opencode-memory`, `opencode-guardtrail`,
`opencode-watt`, and the fork `~/projets/github/ultus-net/opencode-workflow-guard`.
Lane owner: `opencode-plugins` (po, team:opencode). Global AGENTS.md rules stay in force;
this file ADDS family-specific rules. Sources: repos + transcripts 03-12; unproven items
flagged UNVERIFIED.

## Scope and lane

- npm scope `@log0u7/`, license Apache-2.0, trunk-based on `main`, PRs required.
- Versions in flight: mesh 0.34.9, memory 0.26.3, guardtrail 0.2.0 (never published to
  npm), watt 0.7.0. Releases = PO GO before tag+publish.
- Workflow-guard fork: follow the UPSTREAM AGENTS.md there (the file = the guide);
  log0u7 PRs accepted upstream (#142, #143, #152).

## Voice and writing style

- Commits: Conventional Commits `type(scope): summary` + PR ref (feat/fix/docs/chore/
  refactor/test; scopes short: serve, discovery, tools, ci, plan-mode, tui). House voice =
  full sentence with article: `fix: the stream resilience train = delivered (0.34.9) (#178)`.
- CHANGELOG: Keep a Changelog; one bullet per fix, behavior first, why after colon,
  incident in parens. Load-bearing words in CAPS (STAGED, ONCE, REMOVED, YAGNI).
  `[Unreleased]` updated in the same commit as the feat/fix.
- Docs/README voice: second person, bold-lead Highlights bullets, version-tagged features,
  no filler (just/basically/actually). Never drop not/never/no/only.
- No em dash in new prose and UI strings (`–`/`—` avoided); older README em dashes =
  UNVERIFIED whether they get cleaned - do not mass-edit.
- UI grammar (single source = mesh `docs/conventions.md`): `entity` = bold title,
  `qualifier` = numbers, `value` = labels, `alert` = attention glyph; panel headers carry
  identity (`▼ Mesh: <name>`); 32-col sidebar budget, truncate at word boundary.

## Plugin shape (family-wide)

- `oc-plugin: ["server","tui"]` in package.json; dual entrypoint - v1 hosts call
  `server()`, v2 hosts call `setup()`. The V2 graph must never import the v1-only
  package `@opencode-ai/plugin`: the V1 `server()` shape uses it (mesh plugin.ts,
  memory, watt import it for their V1 half), the v2 file imports `@opencode/plugin`
  ONLY (the smoke script audits the V2 graph: a suite can pass and still ship
  `require()` calls the published ESM cannot run - smoke-dist catches it).
- guardtrail = V2-only exception (no `server()`).
- dataDir = `XDG_DATA_HOME || ~/.local/share` + plugin dir; config files honor
  `XDG_CONFIG_HOME || ~/.config`. Never build paths from unset HOME (0.x incident).
- Toolchain: pnpm 11, Node 22 via mise locally; `pnpm verify` = the canonical green gate
  (biome check, typecheck, vitest, build, smoke:dist). Coverage thresholds apply with
  `--coverage` only. Tests = real filesystem + real SQLite, no mocks except true
  network/tool boundaries. TDD mandatory (red-green-refactor).

## Cross-links

- `docs/conventions.md` in the MESH repo = the family's convention single source
  (the 0.26.0 audit's call). Memory README links it. Do not duplicate blocks; extend there.
- Releases ride the release ritual in mesh docs/conventions.md: date-stamp changelog,
  bump package.json, `chore(release): X.Y.Z`, tag `vX.Y.Z` on the exact merge commit on
  `main`, pushed one by one; the ci-gate job polls the CI green on the tag commit before
  publish; trusted publishing to npm.
- After publish: pin the new version in the host config, restart the session, verify the
  panel serves it.

## Workspace

- Work temp: `logout/tmp/<repo>/` (persistent; never /tmp - reboot loses it).
- Worktrees: one session = one worktree, `git worktree add <clone>/wt/<topic> -b <topic>`;
  main clone stays on `main` (convention moves off `~/projets/wt/` at the wt-layout
  migration; AGENTS.md rule updated then).

## Gotchas (load-bearing)

- npm release SUSPENDED (PO 02-12, the opencode npm account blocked by an agent):
  no publish until lifted; still suspended 03-12 (support silent). guardtrail
  recovery-3j ready but unpublished.
- A publish success line is not proof: re-verify the tarball on the official dist URL
  past the Fastly negative cache (~10 min) before announcing; the workflows fail loud on
  npm errors and never swallow them.
- A tag never publishes a version it does not name (v0.2.0 pointed at a 0.1.0
  package.json once): tag only on the release commit.
- A NEW package cannot be created by trusted publishing: the operator publishes the
  first version by hand, then the trusted publisher takes over.
- The BLOCK of a re-review suspends the release train: the blocked PR holds the
  tag, re-tag on the fixed commit (ref of the first incident UNVERIFIED - the
  0.34.6 fix = the fyi-kind T2 incident).
- mesh: wake resubscribes with backoff; revert tracking = event-based
  (session.revert.staged/cleared/committed); escalation by ROLE
  (escalateRole default "orchestrator"), disabled = EMPTY STRING ONLY.
- memory: fresh connection per search call (the 0.26.1 stale-WAL incident);
  node:sqlite strict bind rejects undefined (use `?? null`); negations never merge in
  lesson dedup (Jaccard 0.5).
- workflow-guard: `V2_EVENT_TYPES` parity trap (an unlisted compared type = dead code
  that type-checks); live override = `WORKFLOW_GUARD_ALLOW_LIVE=1` env ONLY, never an
  in-command `# allow-live` escape; `permission.ask` (not `asked`); never fabricate
  unsupported event types with `as any`.
- Zero personal data in committed artifacts (no hostname/username/address/mailbox).
- Dependabot (mesh): grouped weekly, 7-day cooldown, never auto-merges; `@types/node`
  never exceeds the max Node tested in CI; Babel 8 = ignore `@babel/*` semver-major
  bumps (babel-preset-solid blocks it).
- Merge discipline: `gh run watch <run-id> --exit-status` BEFORE merging, NEVER merge
  on UNSTABLE/pending checks (the marginal coverage gate broke the main behind #16).
- Lefthook pre-commit (gitleaks + biome): never `--no-verify` without PO OK.
- Squash merge subject = `type: summary (#N)`; delete the remote branch after the
  merge (squash orphans it).
- TUI tone grammar lives in BOTH layers: the formatter AND the renderer
  (`value` = theme.text.muted); a one-layer fix = verify the other (bug #20).
- guardtrail: closing a promotion = append `{"id": ...}` to `<dataDir>/enforced.jsonl`;
  the fold = no glyphs, the signals = omitted at rest.
- `copilot-instructions.md` = present on the 4 repos (merged 03-12) = the code
  review guidance source.
