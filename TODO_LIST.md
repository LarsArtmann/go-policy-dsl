# TODO List — go-policy-dsl

Short- and mid-term actionable work, bounded and estimable. Each item cites
evidence (code path or source report). When an item ships, it is **removed**
from this file and recorded in `CHANGELOG.md` — completed work never lives
here. Vague or unbounded ideas belong in `ROADMAP.md`, not here.

> **Numbering note:** IDs T1–T16 (2026-07 era) are all closed — recorded in
> `CHANGELOG.md` and the 2026-07-26 status reports. Numbering continues at
> T20. Harvest basis: verified against code on 2026-12-19 from
> `docs/status/*2026-08-08_*` and `docs/planning/2026-08-08_08-24_pareto-execution-plan.md`.

---

- **[T20] Add `TestBuilder_WithAlternativeStrings` — the exported method has zero test coverage.**
  Test string→`Replacement` wrapping, empty input, and set/replace semantics.
  Evidence: `builder.go:165` (method), no matching test in any `*_test.go`.
  Source: `docs/status/2026-07-26_16-31_todo-list-execution-self-critique.md` §c.1 — re-verified still open 2026-12-19. (~15 min)

- **[T21] CI hardening: `govulncheck` job, coverage reporting + threshold gate, Go versions matrix, `actionlint` step.**
  All four are absent from `.github/workflows/ci.yml` (only `quality-gate` and
  `fuzz` jobs exist). Stdlib-only today, but deps-of-deps matter downstream, and
  `actionlint` catches malformed workflow YAML before CI does.
  Source: `docs/planning/2026-08-08_08-24_pareto-execution-plan.md` F18–F22 / M5 / M6 / M9 / M10. (~40 min)

- **[T22] Release automation: tag-triggered `release.yml` that creates the GitHub Release from the CHANGELOG section and sets the Latest flag.**
  Fresh evidence (2026-12-19): the v0.4.0 GitHub Release shipped with an
  auto-generated dependabot-PR body that never mentioned `WhenAnyPresent`, was
  flagged `prerelease`, and left v0.3.0 as Latest — all three violate
  `docs/release-checklist.md` post-tag gates. Fixed manually; automation makes
  the failure class impossible. Consider a drift guard: fail if a tag is pushed
  while `[Unreleased]` is empty.
  Source: pareto plan M7 / F25–F30; `docs/release-checklist.md`. (~60 min)

- **[T23] Godoc examples: `ExampleSeverityBridge` and `ExampleSuggestExplicit`.**
  The `Severity` → consumer-severity bridge exists only as README prose;
  `SuggestExplicit` has tests but no runnable example on pkg.go.dev.
  Evidence: `example_test.go` (5 examples, neither present);
  `library-policy` has bridged in practice — the examples document the
  known-good pattern.
  Source: pareto plan M4 / M11 / F12–F13. (~20 min)

- **[T24] Create `CODE_OF_CONDUCT.md`.**
  Public repo since 2026-08-08; the file still does not exist (Contributor
  Covenant is the fleet default).
  Source: pareto plan M13 / F31–F32; `docs/status/2026-08-08_06-57_public-launch-ci-fix-and-release-verification.md` §f.14. (~10 min)

- **[T25] Cache the fuzz corpus in CI so fuzzing accumulates coverage across runs.**
  The `fuzz` job (`.github/workflows/ci.yml`) runs both targets for 30s from
  the seed corpus every run; discovered inputs are lost between runs. Wire
  `actions/cache` on the fuzz cache directory (or upload/download-artifact).
  Source: `docs/status/2026-07-26_16-31_todo-list-execution-self-critique.md` §c.3. (~20 min)

- **[T26] Annotate + archive the 2026-07-26 status-report batch (docs-health cadence).**
  14 live reports sit in `docs/status/`; the oldest (2026-07-19) is ~5 months
  past the 21-day fleet cadence. The 2026-07-26 files carry Resolution
  appendices but their §f tables were never per-item annotated to
  archive-readiness (`docs-gates rows --strict` flags untouched tables). One
  sweep: per-item verdicts → `docs-gates rows --strict` + `bare-rows` →
  `git mv` to `docs/status/archived/` + manifest row.
  Source: docs-health ritual (cadence gate); the 2026-07-26_16-01 pass annotated but never archived. (~2h)
