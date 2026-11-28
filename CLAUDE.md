# CLAUDE.md — working guide for intraclass

`intraclass` computes interrater-reliability **intraclass correlation
coefficients** within the generalizability-theory framework using
**modern mixed-model variance-component estimation** (not classical
ANOVA mean squares), with boundary-aware Monte-Carlo confidence
intervals and guidance on choosing the right coefficient.

This file is deliberately lean — it is paid for on every turn. Detail
lives in `cairn/`, loaded on demand.

## Read these first

- **`cairn/PRINCIPLES.md`** — the constitution (`#1`–`#19`,
  strength-tagged \[IP\]/\[GP\]; \#14–#17 retired into cairn, D-003).
  Change-controlled; when it conflicts with instinct, it wins.
- **`cairn/DESIGN.md`** — purpose, contract boundary, architecture, and
  the interview-derived principles IP1–IP3 / GP1–GP7 (design interview
  2026-07-12).
- **`cairn/DECISIONS.md`** — live decisions (D-001…); the full ADR log
  (ADR-001..058) is entombed at `cairn/legacy/DECISIONS.md` and still
  cited by id.
- **`cairn/references/ORACLES.md`** — the oracle registry every test
  value traces to; `BIBLIOGRAPHY.md` + the `<citekey>.md` source notes
  carry the sources.
- **`cairn/estimand-specs/`** — the precise population definition per
  estimator.
- **Status & the task board:** `cairn/ROADMAP.md` + the active
  `cairn/milestones/` file — cairn owns status now (see the Project
  tracking section below).

## Non-negotiable rules (see PRINCIPLES.md for the full text)

- **Oracle-first (#1):** correctness is *established* by numerical
  agreement with ≥2 independent oracles, never by a formula “looking
  right”.
- **Name the estimand before coding (#2):** plan before code; respect
  milestone gates; thin vertical slices (process owned by cairn, D-003).
- **Intervals are Monte-Carlo and boundary-aware (#3):** never a point
  estimate without an interval; report the method.
- **No fabricated reference values (#4):** cited source or committed
  seeded script.
- **Fail loudly on ill-posed designs (#5)** via the classed `abort_*()`
  layer.
- **All user messaging via `cli`; all errors via
  [`rlang::abort()`](https://rlang.r-lib.org/reference/abort.html)
  classed (#8).** No bare
  [`stop()`](https://rdrr.io/r/base/stop.html)/[`warning()`](https://rdrr.io/r/base/warning.html)/[`cat()`](https://rdrr.io/r/base/cat.html)/[`print()`](https://rdrr.io/r/base/print.html).
- **Tracking files update in the same commit as the work** (cairn
  tracking rules).
- **Format with `air` before committing** (`air format .`); CI enforces
  `air format --check`. `lintr` owns the semantic linters only. See
  ADR-004.

## Model routing (§6 of the brief)

| Work type | Model |
|----|----|
| Main session, architecture, public API, statistical code, code review | **Opus** (default) |
| Mechanical: roxygen tidying, NEWS, lint fixes, boilerplate, search | **Sonnet** (e.g. the `doc-polisher` agent) |
| High-stakes statistical *review* (derivations, unpinnable results) | **Fable — manual only, after explicit maintainer approval** (#19); never a subagent, never auto-delegated |
| Anything | **Never Haiku** |

Fable is a gated escalation, not an agent. `verify-estimator` may
*recommend* a Fable review and must then stop and wait.

## Skills

Project tracking is handled by the **cairn plugin** (`/milestone-plan` →
`/milestone-implement` → `/milestone-review`, plus `/milestone`,
`/hotfix`, `/cairn-release`, `/design-interview`) — see the Project
tracking section below. The former repo-local skills (`status`,
`start-task`, `finish-task`, `add-decision`, `new-estimator`,
`verify-estimator`) are entombed at `cairn/legacy/skills/` — superseded
by the plugin. Their domain value (estimator scaffolding,
oracle-verification workflow) is not yet re-expressed in cairn terms.

## Engines & install

- Default engine **glmmTMB** (Imports); **lme4** (Suggests) is an
  alternate engine and an independent oracle. See ADR-002.
- Light-install path: this package’s own non-base Imports are `glmmTMB`,
  `cli`, `generics`, `lifecycle`, `rlang`, `tibble` — their own
  dependencies still come along (`glmmTMB` imports `lme4`). Optional
  engines (Bayesian/SEM, M5) live in `Suggests` behind
  [`rlang::check_installed()`](https://rlang.r-lib.org/reference/is_installed.html)
  — never `Imports`.

## Project tracking (cairn)

This repo uses the cairn plugin. Work goes through its `/cairn` skill:

- **Any request**: `/cairn start`. It handles a trivial edit itself (no
  runtime surface: a typo, a comment, a ROADMAP row), and it plans
  anything else on a branch and takes it to review.
- **Work in flight**: `/cairn resume` picks it up, and `/cairn review`
  ships it.
- **Status or “what’s next”**: `/cairn status`.

Never build on the default branch. Nothing reaches it without the user’s
approval at the merge question, or for a trivial edit their request.

Candidates are in `cairn/ROADMAP.md`, and the toolchain commands are in
`cairn/PROFILE.md`. Plans live outside the repo, in the home folder that
`/cairn status` prints. Never record status or TODOs in this file.
