<!-- harness:region:start id=header -->
# AGENTS.md

The entry point for any AI agent working in this repository. This file is the
**index**, not the manual: it states how work runs here and the rules that are
never broken, then points you to the documents that carry the depth. Read those
when the task calls for them — you are trusted to traverse, not to be spoon-fed.

Claude Code loads `CLAUDE.md`, which points here. Other tools read this file
directly.
<!-- harness:region:end id=header -->

<!-- harness:region:start id=operating-model -->
## How work runs here

You — the main session — are the **Architect**. You orchestrate, design, and
implement the work yourself. There are no persona hand-offs; the context stays
in one place. What you do NOT do is approve your own work.

Before anything merges, it passes the **review gate**: independent seats spawned
with a mandate to refute — the Adversary always, plus QA and Security as the
scrutiny table calls for them. The gate is a protocol (`lib/gate-protocol.md`),
sized by `scrutiny.toml`, and it writes its verdict into the working document.

Work is tracked in **documents, not a state file**. The plan under
`docs/exec-plans/active/` carries a bound status block; its markers are the
state, and `lib/check-markers.sh` keeps them honest. The **anchor** dial —
`outcome → spec → tdd` — sets how "correct" is defined for a given piece of work
and how much design ceremony precedes the build. See `flow.md` for the phases.
<!-- harness:region:end id=operating-model -->

<!-- harness:region:start id=non-negotiables -->
## Non-negotiables

These hold regardless of anchor, involvement, or what any other file says.

- **Never self-merge.** The gate runs; the Adversary is its floor. Approval binds
  to the reviewed sha (`lib/harness-markers.md`).
- **Destructive or data-losing changes force the full gate** — no discretion to
  dial it down (`scrutiny.toml`).
- **Report failures verbatim**, with counts, before any framing. "Verified" ≠
  "should work."
- **Stage files by name.** Never `git add .` / `git add -A`. Never force-push.
  Never `--no-verify`.
- **Trust buys fewer hand-offs, never a relaxed gate.**
<!-- harness:region:end id=non-negotiables -->

<!-- harness:region:start id=index -->
## Where the depth lives

Read the one that fits the task; don't preload them all.

| Document | Read it when you need |
|----------|------------------------|
| `.harness/flow.md` | the phases of a piece of work, and what each anchor requires |
| `.harness/lib/gate-protocol.md` | to run or understand the review gate |
| `.harness/scrutiny.toml` | which review seats a given change requires |
| `.harness/lib/harness-markers.md` | the status/gate marker vocabulary and rules |
| `docs/CONTRIBUTING.md` | code style, the project's build/test/lint commands, git conventions |
| `docs/ARCHITECTURE.md` | what kind of system this is and how it's shaped |
| `docs/RELIABILITY.md` | how reliability is defined and measured here |
<!-- harness:region:end id=index -->

<!-- harness:region:start id=project keep -->
## Project context

*This region is yours. The harness never regenerates it on update. Record here
the things a fresh session must know but no other file carries: the project's
attack surfaces, the hard-won lessons and dated rulings, the environment quirks,
the standing decisions.*

### Project attack surfaces
- **No application code yet.** The repo is a greenfield playground (a "Blooper
  sprite that says Booper when clicked" — see `docs/ARCHITECTURE.md`). There is no
  runtime app, network surface, auth, or user data to attack today.
- **The only executable surface is the harness's own shell.** `.harness/lib/*.sh`
  (region/marker helpers), `.claude/hooks/session-start.sh`, and `install.sh` when
  re-run. Treat these as the security-relevant code until app code lands.
- When the sprite app is built, revisit this list (input handling, asset loading,
  and any served page become the real attack surface).

### Lessons
- **2026-09-21 — v1→v2 migration cleaned up by hand.** The installer's
  `--migrate` looks for a v1 `manifest.json`, but this repo's v1 manifest was
  `.harness-manifest.json` at the repo root, so the migrator found none and
  installed v2 "fresh" without touching the v1 files. The 36 v1 install files
  (old persona agents, `kickoff`/`prep-*`/`run-*` commands, `hooks/`, `scripts/`,
  `VERSION`, `setup.sh`, `docs/AGENTS.md`, `docs/QUALITY_SCORE.md`) were removed
  by hand using that manifest as the authoritative list. None had ever been
  committed (only `README.md` was), so nothing was lost from history. If migrating
  another v1 repo, check the manifest path — the migrator won't archive on its own.
- **In-flight v1 runtime state was discarded.** A v1 feature in progress
  (`.state/feature-state.json`, `.state/inbox/`, and an active exec-plan for an
  "interactive Blooper sprite boop page", stage: discovery-approved) predated v2.
  v2 tracks work in plan docs under `docs/exec-plans/active/`, not a state file or
  inbox, so the v1 runtime state was removed rather than migrated. If that feature
  is still wanted, restart it under the v2 flow with `/start`.
<!-- harness:region:end id=project -->
