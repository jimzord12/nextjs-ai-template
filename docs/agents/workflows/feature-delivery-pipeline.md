# Feature Delivery Pipeline

A 7-step pipeline from roadmap milestone to verified feature. Each step produces a named artifact that the next step consumes. Every feature's artifacts live in one directory: `.scratch/features/<id>-<slug>/`.

`features-cli` is the single source of truth for pipeline state: it tracks the active feature, registers features, manages issue state and blockers, and reports project state. Skills read the active feature via `pnpm features-cli get-feature` and must never hand-edit the status JSON.

## Pipeline

| Step | Skill                 | Produces                                                                                                                                                  | Why                                                                                                                            | Lives at                                                   |
| ---- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| 1    | `milestone-to-briefs` | **Feature briefs** — one mini-PRD per feature (scope, acceptance criteria, in/out of scope); each feature registered in `features-status.json`            | Decomposes a roadmap milestone into independently-buildable features and sets the build order (type/phase/dependencies)       | `.scratch/features/<id>-<slug>/BRIEF.md`                   |
| 2    | `grill-with-docs`     | **Grilling session state** — decision tree (N1–Nn nodes), constraints, open leaves; plus inline `CONTEXT.md`/ADR updates                                  | Stress-tests the brief against the domain model. Machine-readable checkpoint a new session resumes from without prior context | `.scratch/features/<id>-<slug>/GRILL_SESSION.md`           |
| 3    | `to-prd`              | **PRD (HLD)** — problem statement, user stories, implementation and testing decisions, out-of-scope, plus a **feature registry** mapping to features      | Distills the resolved grilling session into the source of truth for _what_ we build and _why_. Keeps conclusions, drops Q&A   | `.scratch/features/<id>-<slug>/PRD.md`                     |
| 4    | `to-issues`           | **Vertical-slice issues** — each a slice through every layer (UI → logic → data), with acceptance criteria, complexity, blocked-by, HITL/AFK label        | Independently grabbable work units. The CLI regenerates `issues-status.json` from these files                                 | `.scratch/features/<id>-<slug>/issues/<NN>-<slug>.md`      |
| 5    | `do-issue`            | **Implemented code** — production code, tests, type definitions                                                                                           | The deliverable. Each issue's acceptance criteria are verifiable                                                              | `src/`, `scripts/`, test files                             |
| 6    | `review-feature`      | **Feature review report** — pass/fail per acceptance criterion, QA results, orphan detection, downstream impact                                           | Automated gate between implementation and sign-off. Catches integration gaps, dead code, and scope misses                     | `.scratch/features/<id>-<slug>/reviews/<NN>-review.md`     |
| 7    | _(manual)_            | **Human sign-off** — approval or required changes; feature transitioned to `archived` + `finalStatus: done` via the CLI                                   | Final authority. The human verifies the _experience_, not the plumbing                                                        | `features-status.json` (via `features-cli update-feature`) |

## Naming conventions

- **Feature directories**: `.scratch/features/<id>-<slug>/` — `<id>` is the 3-digit zero-padded feature ID; holds the brief, grilling session, PRD, issues, and reviews
- **Briefs**: `BRIEF.md`
- **Grilling session state**: `GRILL_SESSION.md` (per-branch responses, when used, go in `grill-responses/N<N>-response.md`)
- **PRD**: `PRD.md`
- **Issues**: `issues/<NN>-<slug>.md` — `<NN>` is the zero-padded sequential index and the issue ID; the CLI derives `issues-status.json` from these
- **Feature review reports**: `reviews/<NN>-review.md` — auto-incrementing (01, 02, …)
- **ADRs**: `docs/adr/<NNNN>-<topic>.md` — numbered, auto-incrementing
- **CONTEXT.md**: repo-root glossary, updated inline during grilling

## Lifecycle and flow

- All `.scratch/features/` artifacts are archival once the feature ships and is verified; `CONTEXT.md` and ADRs are permanent and accumulate across features.
- Steps 2–7 run once per feature. After sign-off, pick the next feature from the registry (`pnpm features-cli get-feature` / `status` shows what's actionable) and re-enter at step 2. Step 1 only repeats when starting a new milestone.

## Key rules

- Each step must produce its named artifact before the next begins.
- The feature directory is the unit of work — every artifact lives under `.scratch/features/<id>-<slug>/`.
- Never hand-edit `features-status.json` or `issues-status.json` — always go through `pnpm features-cli`.
- If step 5 reveals a bad decision, return to step 2 and re-run `to-prd` — don't patch around it silently.
- Step 6 reviews against the brief's acceptance criteria, not "does the code look nice".
- Step 7 is the final gate; never skipped.
