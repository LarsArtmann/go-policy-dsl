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

- **[T21] CI hardening: `govulncheck` job, coverage reporting + threshold gate, Go versions matrix, `actionlint` step — plus wiring `erraudit` and the docs-gates battery into CI as hard gates.**
  All four are absent from `.github/workflows/ci.yml` (only `quality-gate` and
  `fuzz` jobs exist). Stdlib-only today, but deps-of-deps matter downstream, and
  `actionlint` catches malformed workflow YAML before CI does. `erraudit` and
  docs-gates are currently verified by hand only; the battery's red gates went
  unnoticed until a session ran the tool manually (2026-12-19).
  Source: `docs/planning/2026-08-08_08-24_pareto-execution-plan.md` F18–F22 / M5 / M6 / M9 / M10; `docs/status/2026-12-19_18-42_docs-health-audit-v040-docs-sync.md` §f.17-18. (~40 min)

- **[T22] Release automation: tag-triggered `release.yml` that creates the GitHub Release from the CHANGELOG section and sets the Latest flag.**
  Fresh evidence (2026-12-19): the v0.4.0 GitHub Release shipped with an
  auto-generated dependabot-PR body that never mentioned `WhenAnyPresent`, was
  flagged `prerelease`, and left v0.3.0 as Latest — all three violate
  `docs/release-checklist.md` post-tag gates. Fixed manually; automation makes
  the failure class impossible. Consider a drift guard: fail if a tag is pushed
  while `[Unreleased]` is empty.
  Source: pareto plan M7 / F25–F30; `docs/release-checklist.md`. Re-verify
  `go get github.com/larsartmann/go-policy-dsl@v0.4.0` from a clean module while
  here (last clean-env verification was @v0.3.0). (~60 min)

- **[T23] Godoc examples: `ExampleSeverityBridge`, `ExampleSuggestExplicit`, and `ExampleWhenAnyPresent`.**
  The `Severity` → consumer-severity bridge exists only as README prose;
  `SuggestExplicit` has tests but no runnable example on pkg.go.dev; the v0.4.0
  `WhenAnyPresent` feature has tests (`spec_test.go`) but no godoc example.
  Evidence: `example_test.go` (5 examples, none of the three present);
  `library-policy` has bridged in practice — the examples document the
  known-good pattern.
  Source: pareto plan M4 / M11 / F12–F13; `docs/status/2026-12-19_18-42_docs-health-audit-v040-docs-sync.md` §f.9. (~25 min)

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
  14 live reports sit in `docs/status/` (incl. the 18-02 HTML retrospective,
  which needs a dated resolution notice); the oldest (2026-07-19) is ~5 months
  past the 21-day fleet cadence. The 2026-07-26 files carry Resolution
  appendices but their §f tables were never per-item annotated to
  archive-readiness (`docs-gates rows --strict` flags untouched tables). One
  sweep: per-item verdicts → `docs-gates rows --strict` + `bare-rows` →
  `git mv` to `docs/status/archived/` + manifest row. While striking, re-verify
  every appendix's "tracked in TODO_LIST/ROADMAP" claim against the CURRENT
  files (the aa08b95 rewrite silently lost the exclusive-bounds routing), and
  decide the docs/adr ghost-citation question (create real ADRs vs strip
  citations).
  Source: docs-health ritual (cadence gate); the 2026-07-26_16-01 pass annotated but never archived; `docs/status/2026-12-19_18-42_docs-health-audit-v040-docs-sync.md` §f.11-12,14. (~2h+)

- **[T27] Test-depth batch — 11 micro-items carried since 2026-07-26, re-verified absent 2026-12-19.**
  Property tests for `Version.Compare` (total order/antisymmetry/transitivity);
  `FuzzCVE` and `FuzzValidate` targets; golden-string test for
  `InvertedVersionRangeError.Error()`; nil `Min`/`Max` `.Error()` no-panic test;
  `ExampleInvertedVersionRangeError` (typed `err.Min`/`err.Max`) and
  `errors.AsType[*InvertedVersionRangeError]` examples; decide
  `InvertedVersionRangeError.Unwrap() error` (open since 09-40 §g.1); rename or
  comment `TestMode_DenyByDefaultContract` (pins preconditions, not
  enforcement — 16-31 §b.1 naming honesty); modernize `signum` in
  `version_test.go` to `cmp.Compare` (borderline); benchmark `Version.Compare`
  (confirm irrelevance cheaply).
  Evidence: `policy_test.go`, `version_test.go`, `builder_fuzz_test.go`,
  `example_test.go` — none of the above present (grepped 2026-12-19).
  Source: `docs/status/2026-07-26_07-47_todo-list-execution-self-critique.md` §f.20;
  `docs/status/2026-07-26_09-40_erraudit-findings-triage-typed-error.md` §f.9-13, §g.1;
  `docs/status/2026-12-19_18-42_docs-health-audit-v040-docs-sync.md` §f.22-32. (~2h)
