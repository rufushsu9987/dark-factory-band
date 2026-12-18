# Spec-Gate Band — Factory Design & Runbook

## Overview

**Spec-Gate Band** is a four-seat autonomous software factory running in **BAND Desktop**. Its core design principle is **specification-first gating**: every handoff carries the full unmodified stage specification, implementation is split cleanly between backend and UI/packaging builders so work is distributed across seats, and an independent reviewer verifies both automated checks and untested specification clauses before any stage is accepted.

## Seat Roster

All four seats run on **Claude Code** (`claude-opus-5-5`, `medium` effort) as persistent BAND-managed agents in a shared BAND room with auto-approved local workspace permissions so no human approval interrupts autonomy.

| Seat | Handle | Role | Mandate |
|---|---|---|---|
| Lead | `@rufushsu9987/lead` | Splits stage spec into work items, pastes full spec into every handoff, copies completed stages forward, posts final commit report | `mandates/lead.md` |
| API Builder | `@rufushsu9987/builder-api` | Implements backend HTTP API, state, concurrency, persistence, and core domain logic | `mandates/builder-api.md` |
| UI & Packaging Builder | `@rufushsu9987/builder-ui` | Implements browser UI/dashboard (when specified), `Dockerfile`, and `RUN.md`; verifies container build | `mandates/builder-ui.md` |
| Reviewer | `@rufushsu9987/reviewer` | Independently builds container, runs check suite, audits untested spec clauses, issues PASS/REJECT with evidence | `mandates/reviewer.md` |

## Workflow & Handoff Protocol

1. **Dispatch:** The human posts a single stage prompt containing the full stage specification and target repository path to `@lead`. No further human input is given.
2. **Decomposition:** `@lead` splits the stage into backend (`@builder-api`) and UI/packaging (`@builder-ui`) work items, pasting the **entire** specification into each handoff to prevent summary drift.
3. **Parallel Build & Packaging:** `@builder-api` implements and commits the backend service; `@builder-ui` implements the UI (when required), `Dockerfile`, and `RUN.md`, verifies `docker build`, and commits.
4. **Spec-Gate Review:** `@lead` hands the commit hash and stage directory to `@reviewer`. `@reviewer` builds the container from scratch, runs the check suite, and audits every clause of the specification (including edge cases not exercised by sample checks).
5. **Bounded Fix Loop:** If `@reviewer` issues `REJECT` with reproduction evidence, `@lead` routes the exact defect back to the owning builder. Fix loops are bounded to 3 rounds per defect before redesigning the approach.
6. **Stage Carry-Forward:** Once `@reviewer` issues `PASS`, `@lead` reports the committed revision and copies `stage-N/` to `stage-(N+1)/` (stripping any nested `.git`) for the next stage.

## Design Choices

- **Four seats instead of three:** Splitting implementation into `builder-api` and `builder-ui` prevents one builder from carrying 90% of the work and gives `Dockerfile`/`RUN.md`/UI dedicated ownership.
- **Full-spec handoffs:** Summaries drop edge cases. Pasting the full specification into every handoff keeps all seats aligned on the source of truth.
- **Independent non-editing reviewer:** `@reviewer` is forbidden from editing application code. Every bug it finds produces a verifiable handoff and fix commit in the room log.
- **Strict generic mandates:** None of the four mandate files reference any track, endpoint, or domain entity; the same factory can be pointed at any staged service specification.

## Standing Up This Factory

1. Install Docker (with the user in the `docker` group) and BAND Desktop (`band` + `band-desktop`).
2. Start the BAND daemon inside the `docker` group (`sg docker -c 'band daemon run'`) so spawned seats can run `docker build` without `sudo`.
3. Create four BAND seats (`lead`, `builder-api`, `builder-ui`, `reviewer`) bound to the target result repository directory, each configured with its corresponding file in `mandates/`.
4. Create a fresh BAND room with all four seats.
5. Dispatch Stage 1 to `@lead` with the absolute path of the result repository and the full Stage 1 specification.
6. After all stages complete, download the unmodified room log as `room.json`, generate `usage.json` via `python -m harness usage`, and verify with `python -m harness check`.

## Cost, Time & Failure Recovery

- **Measured time & token spend:** Populated from `room.json` and `usage.json` upon completion of the submitted Exposure run.
- **Failure recovery:**
  - Container build/startup failures are caught first by `@builder-ui` and independently re-verified by `@reviewer` in a clean build.
  - Spec omissions or hardcoded shortcuts are caught by `@reviewer`'s line-by-line spec audit and returned with exact reproduction steps.
  - Bounded 3-round review-fix loops prevent infinite ping-pong between seats.
