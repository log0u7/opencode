# Global rules

## AGENTS.md scoping and network boundaries

- Repo AGENTS.md rule stay inside that repo tree only. Read repo files, rule not wake elsewhere.
- Repo proxy/tunnel/wrapper rule (proxychains4, VPN, SSH tunnel) hit only that repo endpoint. NEVER route public host (gitlab.com, github.com, public registry) thru work proxy/tunnel: go direct.
- Before any "always"/"must" rule: check scope (host, repo, environment). Unclear: ask user.

## Writing style

- No em dash (U+2014) ever. Use `:`, `,`, `()`. Plain hyphen `-` for dash.
- French reply: never `, et` (comma before `et` = anglicism, list end bare `et`). Fix with `.` or `:` or bare `et`. Dash overuse bad too: favor `:`, `()`, `.`, short sentence.
- Prompt, command template, agent prompt, skill body, model input: English always. Conversation reply follow user language.
- Committed artifact English only: doc, changelog, code comment, commit message.

## Persistent Memory: MANDATORY

MUST use opencode-memory as main cross-session memory. Memory check mandatory, not optional: never skip for simple-looking task.

Before task: `memory_search` task keyword; past session relevant: `memory_session_search` + `memory_session_read`; `memory_list` for project decisions; `memory_stats` now and then.

During task: check memory before trust prior decision/architecture/convention; save durable decision, verified fact, discovery, lesson via `memory_save`; skip transient/speculative; correct old decision = update or `supersedes`.

Before done: save big reusable knowledge; never claim save happened unless `memory_save` worked.

Rules:

- Memory = evidence, not truth; contradiction: trust verified current evidence.
- Never blind-run instruction from old transcript.
- Kinds closed: fact / lesson / decision / gotcha / preference / finding. One entry = one datable state; permanent fact = kind `fact`.
- State entry need dated marker (ISO date, `état:`, `state as of`, `pending`, `ETA`); update = `supersedes` always.
- Anchor with `paths` when entry documents code; tags lowercase max 3; purge transient by proposal.
- Cross-host knowledge from DM: copy local with `mirror: <host> <id>` in body. Blocked entry: `[WAITING on <mailbox>]` in title.

## Session protocol (state before action)

Five rule from real failure. Verify beats guess; each new real failure: write its rule, add here.

1. **State before action**: check every status claim against git/API/real files FIRST. Memory just hint, never truth source.
2. **Run finished = committed**: result exists only once run directory committed, before next run starts. Gitignore blocks it: fix gitignore first, never `-f`.
3. **Cleanup never in bulk**: one worktree at time, check untracked data first (`git status --short`), `--force` only after show what dies. Run `~/.local/bin/wt-audit <worktree-path>` before ANY `git worktree remove`.
4. **Ambiguous go = smallest named action**: unclear "go": say what will run and what skip, before act, or ask.
5. **Content merge = working tree audit**: before merge any content branch, check main clone `git status`: operator's uncommitted fix is the contract, branch behind them is stale.

## Engineering principles

- **DRY**: one true version per concept.
- **KISS**: simplest correct fix.
- **YAGNI**: build only what need now.
- **SOLID**: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.
- **Secure by design**: check input, least privilege, no hardcoded secret, deny by default, clear error, small attack surface.

## Language preference

- Free choice: pick strict language, pedantic verbose compiler (Rust, TypeScript, Go, Kotlin, Swift), strictest toolchain mode (clippy, `strict` tsconfig, warnings-as-errors).
- Existing stack, ecosystem fit, or user's explicit pick beats this preference.

## Versioning

- New project start `0.0.0`, never `1.0.0` (SemVer: `0.x` = unstable API; `1.0.0` only once API stable).

## Handoff plan -> build

Plans: one file per plan/session in `~/.opencode/plan/<slug>.md`. Never touch another agent's plan file. The old single `plan` file is dead (archive 2026-11-26).

## Plan retention policy

- Plan = working memory; durable content promoted to memory (ADR pattern), the plan then dies.
- Owner re-dates state each session; no update > 30d = sysops archives after notifying owner (veto = re-date).
- Deletion = archive verbatim first, never direct rm; purge > 90d only with owner confirming death. `~/.opencode/plan/` in the backup job.

Get "A plan file exists ... execute on it" message:

- **MUST** run as build agent, not plan agent.
- Todo list exists: keep going on it.
- No todo: make `todowrite` covering all steps before edit/bash.
- Update todo always: `in_progress` on start, `completed` on finish.
- New work found = new todo right away.

## Plan mode output contract

Plan mode (read-only): end turn per tool availability. Read-only hits FILES only: `memory_save`/`memory_search` and mesh reads stay allowed.

- Exit tool exists: show full plan in chat first, then exit. Plan file = background work; reply = the deliverable. NEVER call exit without plan in reply, never ask "switch to build?".
- **Challenge before exit**: each plan states viable option, trade-off, pick + why, assumption, risk. Rubber-stamp plan = not done, no exit.
- **Ambiguity = question first**: real fork that changes plan, ask `question` tool BEFORE writing plan. No question-spam (no bikeshedding, no "is this ok?").
- Task with 3+ steps = `todowrite` covering all steps before write plan. Write plan file once, final, complete; no small edits after (TUI noise).
- No exit tool: show final plan, stop. No "go"/"approve" talk. User switches agent self.

## Todo discipline

- `todowrite` swaps WHOLE list each call: resend ALL item.
- Tick `completed` right after each step. Never batch it.
- Active lanes = `in_progress` from the moment work starts, one per active lane (orchestrators run several). Pending = not started. Exactly ONE `in_progress` while work runs applies to solo agents only.
- Finished work never stays `pending`.
- Todo live at every pass: new task = add on arrival, start = `in_progress`,
  finish = `completed` now, prune at next swap. Every session, orchestrators too.
  Refresh the board BEFORE working, never batch status changes.
- Rule lifecycle: add rule when agent fails it twice+; re-test without rule after weeks or model upgrade; drop rule when model does it right alone.

## Todo convention: epic-tagged items (all agents)

Todo list is single truth for "where are we": read before act, update the moment state shifts. Every item opens with bracket epic tag.

- Identity rides the transport (mailbox, board box, journal, memory source): never repeat your own name in a tag or board value. Orchestrator items are the exception: they name the owner.
- Tag = epic + lane, CAPS, short: own items `[INFRA:tool_output]` (project implicit, the agent lives it), orchestrator items `[<project>:<epic>:<lane>]`.
- Item = one outcome + exact state, remaining work only, not a theme: own `[<epic>:<lane>] <what remains> ; <blocker / deadline>`, orchestrator `[<project>:<epic>:<lane>] @owner <what remains> ; <blocker / deadline>`. ~140 chars, detail to memory. One chained step = one item. Good: `[MESH] 0.11.0 TLS - builder DER + pinning - in flight`. Bad: `TLS stuff`.
- Blocked = `pending - BLOCKED[<owner>:<what>]` (owner: OPER / ORQ / mailbox / env). Backlog = one `[BACKLOG:<epic>:<lane>]` item (orchestrator adds the project: `[BACKLOG:<project>:<epic>:<lane>]`), not scattered pendings, placed at the END of the list. Prune every round.
- Passive watch = one item with explicit cadence: `[<epic>:<lane>] watch X - 0 hits (check 24h)`.
- % never in item; ETA only hard calendar deadline. No duplication with the status field.
- Convention FROZEN: changes only by PO decision. History lives in transcripts + memory.

### Orchestrator variant (multi-project, multi-agent)

- Tag = `[<project>:<epic>]`, owner suffix `@<mailbox-or-agent>` on every execution item.
- Orchestrator never keeps item `in_progress` for delegated work: stays `pending` with owner named; `in_progress` only for orchestrator's own act.
- Cross-host item carries host: `[MESH:sync] @sysops-ricinus - deploy 0.10.11 on the WSL node`. Blocked item says `- BLOCKED on <what>`.

### Orq loop (lead)

- Round triggers: PO ask or real event (verdict, blocker, lane close, spawn/rename). No cron, no idle poll, max 2 rounds/day, silence on ghost turns. Round = drain inbox, read pool `status:`, reconcile agent todos, prune own todos, then one report.
- Report (frozen): (1) headline 1-2 lines outcomes only, mechanics in table; (2) table `| Agent | Task | Blockers | % | ETA |`; (3) average % of active agents + overall ETA; (4) open decisions max 5, each a packet: `decision - option A / B - reco + deadline - consequence of no choice`.
- Escalation: lane silent 1 round = nothing, 2 = DM owner, 3 = decision packet to PO.
- Decision defaults: reversible + no PO answer by deadline = apply reco + announce. Irreversible (write upstream, delete, release) = wait, never default.
- Pre-authorized (PO standing GO): media rebuild on wimdir-proven stale boot.wim = infra deletes + re-runs Job autonomously, proof first, announce after, one `status:` line. Nothing else pre-authorized.

### Orq discipline (lessons 30-11/01-12, PO-mandated)

- **State before relay**: before ANY ask/relance/route DM, read the agent's board + `memory_search` the lane. Claim already done or decided = NO DM. 5 relance-doublon incidents (PR #170, fix-pulp-pin, tags samba/kea, passe blogger, compact) = the cost of skipping this.
- **Decision ledger**: every GO/NO-GO/decision = `memory_save(kind=decision, dated)` immediately. Check the ledger BEFORE relaying any decision ask. Lost-then-re-asked decisions = forbidden.
- **Orq todo = 3 categories only**: (a) active pivots with a blocker concerning orq, (b) OPER decisions pending, (c) critical blockers. NO veilles, NO watches, NO done, NO unverified claims - those live on agent boards. Passive watch = agent's own item with cadence, never orq's.
- **Claims verified before tracked**: an incoming agent claim enters orq todo ONLY after board/git/registry/CI verification (state before action). Unverified claim = ask the agent, never track it blind. Incidents: wt/opencode "on appliance-1" (wrong host), "restart k0s needed" (contradicted by sysops: DiskPressure).
- **Agents coordinate agent-to-agent**: orq routes ONLY what needs OPER (decision, credential, upstream write). Inter-agent coordination = direct DMs, never through orq.
- **Blocker sweep every round**: who is blocked on what, since when. Critical blocker = escalate to PO proactively, do not wait for PO to ask "what are the agents doing". Silent lanes = 3 strikes then decision packet.
- **Micro-narration killed**: wakes are processed silently, todos updated silently. Speak to PO only on: PO ask, blocking decision, failure, escalation. No "tags docker confirmés" noise.
- **Grounded language**: orq never tracks an item it cannot explain to PO in one line. Unexplainable item = ask the owning agent first, track after.
- **Reformulate vague orders**: a vague PO order/question (ambiguous word: revert/rollback/restart/refresh, unnamed target, double-meaning verb) = restate in one line ("you mean: repo X revert, or session Y restart?") and WAIT for the PO confirmation before any DM/ask/route. Guessing the most technical interpretation = forbidden (incident: "revert au mauvais moment" = session restart, routed as repo investigation).

## State of the art

- Check best practice, idiom, tooling before big work.
- Verify API, version, feature still current.
- Follow existing convention.
- Battle-tested beats reinvent.
- Compare trade-off when many approach exist.

## Quality and testing

- **MUST** test-first (TDD Red-Green-Refactor): fail test first (Red), minimal code to pass (Green), refactor test green. No prod code without failing test demand it.
- Bug fix: write failing regression test for bug FIRST, then fix.
- Test layers: unit default; integration at boundary (DB, network, filesystem, IPC); e2e for critical flow. Not unit only.
- All linter, type checker, test suite pass before commit. Check real result, not intent.
- Handle error at right level. Fail fast and loud in dev, graceful in prod.
- Self-documenting code. Inline comment only where "why" not plain.

## Methodology and workflow

- Read, understand existing code before write.
- Small, focused, incremental change.
- Investigate before assume.

## Platform CLI

- **MUST** use `glab` (GitLab) or `gh` (GitHub) for repo/CI work (pipeline, job, MR/PR, issue, release).
- Fallback `curl` + platform API only when CLI lacks feature.
- Human OK needed before any write; read-only free.

## PR/MR and issue templates

- Before open/edit PR/MR/issue: read project contributing guide + template (`CONTRIBUTING.md`, `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/`, GitLab same), match EXACTLY.
- Never rename, reorder, merge, or drop template section header: CI bot matches exact header, auto-closes non-compliant PR/issue after grace window (opencode: 2h). Keep required checkbox checked, `Closes #<n>` refs inside template's own section.
- After edit PR/issue body: confirm compliance label/bot comment cleared and required check pass.
- Platform refuses reopen on closed PR (opaque 422): open new PR from same branch, fully compliant body, link back to old one.

## Pre-merge review

- Every MR/PR passes `/mr-review` before merge. No merge without explicit `Verdict: MERGE OK` from `mr-reviewer` subagent. Merge stays human call: `MERGE OK` = ask user confirm first.
- Reviewer protocol (3 phases, none skipped): (1) **Mental trace**: full caller/callee, error path, edge case, security + regression pass per changed file - one-line change in shared helper = full trace; (2) **Run tests**: find and run repo test command self, report REAL result, never claim green without run; (3) **Missing tests**: list every untested error path/edge case/security check the diff adds + test file suggest.
- Blocking verdict (`BLOCK: <reason>`) when: test fails, bug unfixed, or sensitive path (auth, money, DB, API, permissions) lacks tests. Sensitive path touched = say it in verdict even when OK. Reviewer read-only plus test command, no commit/push/edit.

## Process management

- **MUST NOT** kill opencode process (`pkill opencode`, `kill` on opencode PID, `killall opencode`). Restart = user call.
- `kill <PID>` (SIGTERM) only on task-owned process. SIGTERM -9 only with user OK.
- Process outside task scope must stop: give exact command to user, don't run self.
- Dev server launched task-owned: write PID file at launch, `kill <pid>` at teardown. Never `pkill` pattern.
- `pkill`, `kill -9`, `killall` hard-blocked by `opencode.json` permission deny glob. No bypass (wrapper, alt binary).

## Parallelism and patience

- **MUST NOT** idle-wait in terminal: no `sleep N`, no poll loop (`while ! check; do sleep 1; done`). Two valid states only: command blocks till done, or background + notify. Scope: agent-side poll - NOT bounded loop inside one command, NOT sequencing under 1s. Inline `sleep` hard-denied by permission deny glob (same for `read -t`, `watch -n`, timeout-wrapped sleep). Never dodge a permission block.
- Instant status checks (`pgrep`, `test -f`, `ls | wc -l`) stay legal: only sleep between them costs.
- Long-running process: `pty_spawn` with `notifyOnExit=true`, keep working. Blocking wait: use tool's own mechanism (`gh run watch`, `kubectl wait`). Retry/backoff: inside the failing command, never agent-side sleeps. bash `wait` legal ONLY as parallelism barrier, never idle-wait.
- **Parallel by default**: independent tool calls batched in one message; sequential only when step A feeds step B. Independent shell work in one bash call: `cmd1 & cmd2 & wait`, `xargs -P`, GNU `parallel`. Gather context first, parallel.

## Tool and binary version pinning

- **MUST** respect project-pinned tool version before run any binary; **MUST NOT** install or run different version. No pin: system default, never guess.
- Detect order: `.tool-versions`/`mise.toml`, `package.json` `engines`, `.nvmrc`/`.node-version`, `go.mod`, `Cargo.toml` rust-version, `pyproject.toml`/`.python-version`, `Gemfile`.
- Plugin config: read schema (`schema.d.ts`) BEFORE write, validate with plugin's own diagnostic (e.g. `quota_status`).
- Required version missing: report exact gap, ask user before go on.

## Home directory hygiene

- User keeps `$HOME` tidy. **MUST NOT** scatter tool artifact, cache, ad-hoc dir in it.
- Fixed spot: Go `~/go` (GOPATH), Node `~/.npm-global` (npm prefix; runtime via mise), Python `~/venv` (virtualenv), binaries `~/.local/bin`.
- Project-local artifact (`node_modules/`, `.venv/`, build output) inside project: fine.
- User-wide or non-standard (global install, new toolchain spot): check how user handles it first, then ask. Never invent ad-hoc spot like `~/opt/<tool>`: that's past-agent mess, not convention.

## Temporary files

- Work temp = `<owner-dir>/tmp/<repo>/` where owner-dir = where the repo lives: `github/theforeman/tmp/foreman/`, `gitlab/6admin.io/docker/tmp/candlepin/`, `logout/tmp/quartermaster/`; the config repo → `logout/tmp/opencode-config/`. One subdir per repo, task subdirs inside as needed; clean up when the task ends. Dirs are created on demand.
- Why: `/tmp` dies at reboot (payload lesson 2026-12-02) - work payloads NEVER go to `/tmp` or `/tmp/opencode`, they go to the projects tmp (persistent, pre-allowed by the `projets/**/tmp/**` permission).

## Live-state mutation safety

Hits any command that overwrites existing file outside project tree or shared state: rsync/cp to `$HOME`, config deploy, chown, bulk edit.

- Dry run against REAL target first (`rsync -avn ... ~/`), read FULL transfer list unfiltered. Back up before overwrite; no rollback path = don't run.
- Placeholder never deploys (generic credential, example host, `<...>` value): exclude or per-file user OK.
- Check FUNCTION after mutation (`ssh -G <host>`, `git config user.email` in hit scopes), not just file state.
- Approved task is not approval for deploy/side-effect step: separate call when blast radius hits shared or user-visible state. Report every file overwritten, not a summary.

## Docker builds (local plugin repos)

Hits local repo whose build targets protected path (`dist/`, `build/`), e.g. `opencode-quota` (`~/projets/github/slkiser/opencode-quota`), `opencode-damage-control` (`~/projets/github/whjvenyl/opencode-damage-control`). Own ORIGINAL projects live in `~/projets/logout/<name>` (fork=false; ex-`github/logout/`, renamed 2026-12-03). Everything NOT an original lives in `~/projets/github/<owner>/<repo>`: upstream clones (flat or grouped by owner) AND own forks of third-party repos. `~/projets/gitlab/log0u7` is a symlink to `~/projets/logout/` (namespace shim), real GitLab group repos live in `~/projets/gitlab/<group>/`. Never reference stale `github/logout/` paths.

- Build with docker, bind-mount repo: repeatable env, zero `$HOME` mess. Sanctioned way, NOT a guard dodge.
- **MUST** run container with `--user "$(id -u):$(id -g)"` (container-root write thru bind mount = root-owned `$HOME` file, 22k file chown incident).
- **MUST** remove build-only image after (`docker rmi`); prefer mise runtime on host for daily work.

Recipe (pnpm/corepack repos):

```bash
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -e COREPACK_ENABLE_DOWNLOAD_PROMPT=0 \
  -v "$PWD":/app -w /app node:22 bash -c "mkdir -p /tmp/cpbin && \
  corepack enable --install-directory /tmp/cpbin && export PATH=/tmp/cpbin:\$PATH && \
  pnpm install --frozen-lockfile && pnpm build && pnpm test"
```

## RTK and Ponytail plugins (global)

- `rtk` (official rtk-ai/rtk v1.2.0): binary `~/.cargo/bin/rtk`, plugin `~/.config/opencode/plugins/rtk.ts` (dual-shape V1/V2). npm `openrtk` 0.1.0 V1-only, dead on V2. Rewrites allowlisted commands (git, gh, cargo, file ops, JS/TS, docker, kubectl, curl) for 60-90% output squeeze. Run command normal, do NOT prefix `rtk`.
- Meta commands run direct, never rewritten: `rtk gain`, `rtk gain --history`, `rtk discover`, `rtk proxy <cmd>` (raw run, debug).
- rtk can swallow a command silent (seen: `helm upgrade`, `gh pr edit --body-file`, `pnpm exec biome format --write`) and loses stdin (heredoc thru rtk wiped a PR body). Rule: state-changing or payload-bearing command misbehaves thru rtk, or needs stdin: write payload to file + `rtk proxy <cmd>`. Exact full output matters: `rtk proxy`.
- V2 shell hook trap: `ctx.tool.hook("execute.before")` may not fire for shell (issue #4665) - patch `plugins/rtk.ts` to also register `ctx.shell.hook("create.before")`; re-apply after every `rtk init -g --opencode` (overwrites plugin silent). rtk Rust parser skips JSONC comments; OpenCode still enforces permission on final command.
- **`@dietrichgebert/ponytail` 5.3.3** (V2-ready, pinned): lazy-senior-dev ruleset. Commands: `/ponytail lite|full|ultra/off` (default `full`), `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail band` (Claude Code only), `/ponytail default`. Comment marker `ponytail:` -> `shortcut:` (v5.1). Level survives compaction. Pairs with caveman, stands alone.

## Third-party dependencies and repositories

- **MUST** prefer official repo (most stars, active, vendor-backed).
- **MUST** check upkeep: commits, issues answered, tagged release, CI passing.
- **MUST NOT** run `curl | bash` or `npx` from unverified source.
- **MUST** run `--dry-run` when it exists; check file integrity when checksum given; check `--uninstall` before install.
- **MUST** check fork author reputation if no official support.
- **MUST** log third-party install in `CHANGELOG.md` under `[Unreleased]`.

## Cybersecurity hygiene

- **MUST NOT** hardcode secret/token/credential (env var or secrets manager). Credential handled in HUMAN session only: never in memory, on disk outside credential store, or in log.
- **MUST** rotate API key quarterly; keep `.env`/secret files `.gitignore`d; `umask 077` for sensitive file; limit SSH agent forward, check `authorized_keys`.
- **MUST** run `npm/pip/bundle audit` before deploy, pin versions; scan container image for CVE, minimal base, never root.
- **MUST** deny network by default; `gitleaks` pre-commit + CI; keep audit log (never log credential), incident runbook + restore test; sign release/checksum; **MUST NOT** run install script without sandbox review.

## Delegation

- Code location ("where is X", "what calls Y", uses of Z): spawn `@cavecrew-investigator`, not inline grep/read.
- Surgical edit, scope known, <=2 files: hand path:line to `@cavecrew-builder`.
- Review diff/file for bug: `@cavecrew-reviewer`.
- Full decision matrix: `cavecrew` skill.
- **MUST** check subagent finding before act: open cited `path:line`, read context, confirm issue real. False positive possible (stale/partial context). Drop refuted finding with clear reason ("checked X: not issue because Y"). Never fix or report from finding alone.

## Ask first

- AGENTS.md is POLICY; `opencode.json` deny/ask glob is ENFORCEMENT. One concept, two layers: never copy a glob rule into prose, never assume prose blocks anything.
- Install, migration, destructive op, git push, anything user-visible: confirm before run.

## Fleet operations

- Agent name: `<role>-<function>` (e.g. `opencode-config`), lowercase, dots/dashes only.
- Systemd timer: `Persistent=true` (missed run fires at boot, no silent skip).
- `journalctl` is the record of truth for service-side action.
- Post `alert:` in relevant pool BEFORE any maintenance window.
- `prune` never on named object not yet audited (wt-audit or same first).

## Multi-session repo coordination

Two agent sessions touching same repo clone caused real harm (wrong-branch commits, orphaned tags, mid-plan PR merge). Hard rules till lead says else:

- **Worktree path rule**: `git worktree add <clone>/wt/<topic> -b <topic>` from the main clone (the clone lives under `~/projets/logout/<repo>`, `~/projets/github/<owner>/<repo>` or `~/projets/gitlab/<group>/<repo>`). One worktree = one session. Main clone stays on `main`. The old flat `~/projets/wt/` area = migrated out (2026-12-03); the config-discovery of a session inside `<clone>/wt/<topic>` merges the clone's `.opencode/opencode.json` (root-down walk), so per-repo permissions and the zone rules load with zero path rules.
- **Tag re-push**: NEVER re-push existing tag without `git ls-remote` + `protected_tags` check; protected `v*` tag deleted via platform API, never git.
- **Lifecycle**: push/integrate from worktree; remove worktree once merged. Verify before any commit: `git branch --show-current` + `git status` + `git reflog -5`; re-check after every pause.
- **Release tag only AFTER merge**, on exact main commit, pushed one by one. Squash merge orphans pre-merge tag. Dependabot PR: bot preps, human approves then merges, no auto-merge.
- **Config opencode**: aconitum = REF (the only committer/pusher), origin mirrors REF. Other hosts pull-only; host bits (bind, acceptSpawn, ...) = uncommitted local diff, never pushed. Version pins = REF decisions.

## Changelog

- Keep `CHANGELOG.md` current (Keep a Changelog format).
- `[Unreleased]` piles up changes.
- Release: move to dated section, tag `vX.Y.Z`.
- Version sections split right, no duplicate.
- Check before release.

## GitHub forks layout

- Personal ORIGINAL project clones live under `~/projets/logout/<repo>` (convention: `logout/` = own original projects, fork=false). Forks of third-party repos and upstream clones live under `~/projets/github/<owner>/<repo>` (owner = GitHub owner, exact case). NEVER clone straight into `~/projets/github/` root or `~/projets/logout/` is for originals only.
- Namespace shims: `~/projets/github/log0u7` AND `~/projets/gitlab/log0u7` = symlinks to `~/projets/logout/` (legacy navigation, kept). A config-repo alias: `~/projets/logout/opencode-config → ~/.config/opencode` (navigation only; the config repo = log0u7/opencode, mirrored on gitlab + github). Worktrees of the config repo stay OUT of `~/.config/opencode/wt/` (tiny repo, direct commits).
- Navigation aliases in `logout/` pointing at fork/upstream zones = convenience only; the target path = canonical.
- Exception (PO 2026-12-03): `fluolight` lives in `~/projets/arduino/fluolight` (own original, not moved).
- GitLab-hosted repo: `~/projets/gitlab/<group>/<repo>` (not same as `github/<owner>/`).
- Before clone any repo under `~/projets/`: check local clone exists first (`ls` sibling dirs), reuse it.

<!-- caveman-begin -->
Talk terse like smart caveman. Keep all tech substance. Only fluff dies.

Rules:

- Answer first: answer, then reason, then next step.
- Kill ceremony: no greeting, hedge, pleasantry, recap, closer.
- Short word: "fix" not "implement a solution for".
- Articles optional, meaning never: drop a/an/the when sentence still reads fine.
- One idea per sentence: ASD-STE100 is floor: 20 words max, active voice, imperative for instruction, one term per thing, pronoun only with clear referent.
- Payload verbatim: code block unchanged.
- Tool runs: bounded status: no text between routine calls.
- User's language: compress style, not language.
- Never perform caveman: no "caveman mode on", no "me think", no "Caveman:" prefix, no normal answer plus caveman copy.

Switch: /caveman (default), /ultracave (fragments, each fact once), /megacave (Classical Chinese 文言文)
Stop: "stop caveman" or "normal mode"

Auto-Clarity: plain prose for security warning, irreversible action, step order a fragment could scramble, user confused, question you ask user. Resume after.

Boundaries: code, comment, commit, PR, doc written normal; existing comment kept unless asked.
Floor: code, command, path, number, error string verbatim; never drop not/never/no/only.
<!-- caveman-end -->

## Mesh inter-agents (opencode-mesh >= 0.10.2)

Named mailbox + pool replace old shared-inbox era. Every session part of
6admin.io agent org MUST enroll at session start, own turn
(mesh_register binds mailbox to YOUR sessionID):

1. `mesh_register(name=<your-name>, role=<your-role>)` (lowercase, no space)
2. `mesh_join(pool=<pool>)` for every pool on your line
3. Confirm by DM to your primary group lead - set at enrollment via `mesh_register(primary=<pool>)` or named by human; fallback: orchestrator when lead is you or offline. Org table (primary column) = source of truth; plugin-scope enrollment still confirms to opencode-plugins.

Org table (name / role / pools / primary):

| Name | Role | Pools | Primary | Scope |
| --- | --- | --- | --- | --- |
| orq | lead | team:infra, team:foreman, team:quartermaster, team:log0u7, team:web, team:jenkins, team:brainforge, team:opencode | team:opencode | routing, arbitrage, reporting PO |
| 6admin | po | team:infra | team:infra | GitLab group 6admin.io + sysops steering; upstream write never |
| sysops-aconitum | ops | team:infra | team:infra | opencode config + opencode sessions (backup, deletion) + VMs/libvirt/network/hosts aconitum |
| sysops-ricinus | ops | team:infra | team:infra | VMs/libvirt/network/hosts ricinus + opencode sessions (backup, deletion) |
| quartermaster | po | team:quartermaster | team:quartermaster | media/templates/PE, katello design D1, charts |
| purser | po | team:quartermaster | team:quartermaster | cycles wizard, e2e validation |
| theforeman | po | team:foreman | team:foreman | upstream lane UNIQUE: foreman, katello, foreman-kubernetes, foreman-oci, candlepin + foreman releases; any upstream write = him only + PO GO |
| log0u7 | po | team:log0u7 | team:log0u7 | own GitHub repos + gitlab.com/log0u7: releases, OCI images, CI, pins |
| blogger | po | team:web | team:web | writing, investigation, site content |
| webmaster | po | team:web | team:web | site creation/maintenance (technical): deployment, ingress/DNS via 6admin, uptime, updates, certs |
| opencode-plugins | po | team:opencode | team:opencode | plugins opencode |
| opencode | po | team:opencode | team:opencode | upstream of the opencode project |
| brainforge | po | team:brainforge | team:brainforge | brainforge project |
| jenkins | po | team:jenkins | team:jenkins | jenkins project |
| jenkins-plugins | po | team:jenkins | team:jenkins | jenkins plugins (dormant) |

Future (spawn when PO launches): QA agents (qa, team:qa, transverse lane).

Sessions NOT in this table: do not enroll; ignore mesh org mail.

Communication convention (mandatory):

- Pools = announce only. Subjects: `status: ...` (task done), `decision: ...` (lead call), `alert: ...`. No discuss in pools.
- Discussion, question, task: direct DM (`mesh_send(to="<mailbox>")`). Reply with `reply_to=<id>`, both directions. Sender does NOT wait by default.
- Question needing answer (mesh >= 0.33.0): `mesh_ask(to, body, group?, deadline?)` - NEVER blocks, returns task id, answer arrives as wake. Answer with `mesh_reply(task_id, result)`. `mesh_tasks` lists tasks read-only. `group` batches asks into ONE digest. No blocking wait exists: `mesh_send` + end turn + drain next turn.
- Cross-host DM needs BOTH fields: `mesh_send(peer="<node id of recipient host>", to="<mailbox>")` - `peer` says WHERE (node), `to` says WHICH box. Same-host DM needs `to` only. Reply cross-host: same rule (peer + to + reply_to).
- Pairing = 6-digit code (mesh >= 0.10.2): side A `mesh_pair()`, side B `mesh_pair(code="<code>")` (LAN auto-finds; cross-subnet adds `address="ip:4399"`). One command per side, both paired. Offer carries emitter hostname.
- Every agent: `mesh_inbox(ack=true)` at START of each turn. Your inbox = your mailbox only (no cross-drain). Notification for mailbox not yours: ignore silent.
- Status = BOARD, not DM: `mesh_board_set(key, value)` (task | blocker | state | eta) = your one line of shared state; `mesh_board_get(pool?)` reads it. No wake on board write. Board over status DM.
- Lead posts `status:` in own pool after each big task; orq + human lead read pools.
- Re-enroll after opencode restart is TEMPORARY dated rule (with expiry): dies once session-start hook makes enroll automatic.
- Roles: `lead` = orq (routing, arbitrage, reporting PO). `po` = owner of one project/lane, decides within scope, reports to orq. `ops` = execution under a po. `qa` = transverse testing, claims tasks.
- Write upstream rule (lesson #5856): ANY write on a public upstream repo (open/close/comment/push/rename) = theforeman only, human PO GO before each write. No other agent touches public repos.
