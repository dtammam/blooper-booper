# Architecture

<!-- This file is generated during onboarding by scanning the existing codebase. -->
<!-- If hydrating into a brownfield repo, the onboarding agent populates this. -->
<!-- If greenfield, fill this in as the project takes shape. -->

## Overview

blooper-booper is a fun test playground repo. The intended application shows a sprite of a Blooper and responds with "Booper" when clicked. Currently the repo contains only the handoff-harness (single-Architect SDLC workflow for Claude Code, v2.3.0) with no application code implemented yet. The harness provides the operating model, review-gate protocol, workflow commands, a session hook, and document-based work tracking.

## Components

- **`AGENTS.md`** -- Canonical entry point for any AI agent; the index of rules and where the depth lives (`CLAUDE.md` is a thin wrapper pointing here)
- **`.harness/`** -- Harness core: `harness.toml` (install stamp + defaults + cleanup), `flow.md` (the five phases), `scrutiny.toml` (which review seats a change needs), `manifest.lock` (installed footprint), and `lib/` (gate protocol, markers, region/marker checkers)
- **`.claude/agents/`** -- Review-gate seats: `adversary` (always), `qa`, `security-brief`
- **`.claude/commands/`** -- Workflow commands: `start`, `gate`, `handoff`, `release`, `seed`, `status`
- **`.claude/hooks/`** -- Claude session hooks (`session-start.sh`)
- **`.state/plans/`** -- Scaffold for `active/` / `completed/` / `legacy/` plan storage
- **`docs/`** -- Project documentation: architecture, contributing, reliability, and exec plans (`exec-plans/active/` → `completed/`)

## Data flow

Work runs as a single **Architect** (the main session) that orchestrates, designs, and implements — no persona hand-offs. The state lives in the plan document, not a state file. The five phases (see `.harness/flow.md`):

1. **Intake & anchor** -- read the request, do a blind-spot pass, pick the anchor (`outcome | spec | tdd`), and write a plan doc under `docs/exec-plans/active/` with a bound status block and acceptance
2. **Research** (when warranted) -- record cited findings inline in the plan
3. **Design & plan** -- depth set by the anchor; approval binds design/steps to a sha
4. **Build** -- the Architect implements, then commits before gating
5. **Gate** -- independent review seats (Adversary always; QA/Security per `scrutiny.toml`) refute the work and write verdicts bound to the sha; fix loop re-engages the same seats until all required seats approve
6. **Verify & close** -- verify against acceptance, set the plan to `Shipped`, move it to `completed/`, run `/release`, and check markers before push

## Key decisions

<!-- Record significant architectural decisions here. -->

## Constraints

- No application tech stack has been selected yet; the repo is greenfield
- The handoff-harness (v2.3.0) is the only infrastructure in place
- No git hooks are installed yet (the v1 `hooks/` were archived during the v2 migration; enforcement now lives in the harness workflow and review gate)
- No CI/CD pipeline is configured
