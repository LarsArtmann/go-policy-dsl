> **Live remainder:** none — every item resolved. Open work lives in TODO_LIST [T20–T27]; decisions recorded in the appendix tables below.

# Status Report — 2026-07-26 10:19

**Session scope:** Ran `branching-flow all .`, reviewed all 29 findings across 16 linters, fixed the actionable ones, rejected the rest with reasoning.

**Library:** `github.com/larsartmann/go-policy-dsl` — stdlib-only policy DSL, single root package, panic-free by design.

---

## What I Actually Did

### Fix Applied

`version.go:82` and `version.go:87` — `parseVersionComponent` error messages now include the offending component value:

```diff
- return 0, fmt.Errorf("%w: component %s of %q", ErrInvalidVersion, name, original)
+ return 0, fmt.Errorf("%w: component %s %q of %q", ErrInvalidVersion, name, raw, original)
```

Before: `policydsl: invalid version string, ...: component minor of "1.2x.3"`
After: `policydsl: invalid version string, ...: component minor "2x" of "1.2x.3"`

This resolved the **context** linter finding (semantic context loss: the `raw` variable was thrown away on the error path). `branching-flow context` went 2 issues → 0.

### Findings Reviewed and Rejected (with reasoning)

<!-- check-rows:ledger -->

| Linter          | Count | Verdict       | Why                                                                                                                                                                                                                                                                                                                                                   |
| --------------- | ----- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **phantom**     | 17    | Reject        | Demands branded types (`Library`, `Reason`, `Major`/`Minor`/`Patch`, `CVEID`, `Original`) that would gut DSL ergonomics (`Ban("gorm")` → `Ban(Library("gorm"))`) for zero safety gain. The library brands types _only_ where validation adds value (`CVE`, `Version`, `Severity`/`Category` enums) — a documented architecture decision in AGENTS.md. |
| **strong-id**   | 1     | Reject        | `NewCVE(id string)` _must_ take raw string — it IS the validator that produces the branded `CVE`. A `CVEID` input type is circular.                                                                                                                                                                                                                   |
| **mixins**      | 1     | Reject        | Low confidence; `Replacement` and `CompanionSpec` share 2 fields coincidentally, not a shared abstraction. Distinct domain concepts.                                                                                                                                                                                                                  |
| **errorfamily** | 8     | Informational | Lists `errors.New`/`fmt.Errorf("%w")` constructors. Stdlib-only by design — no `go-error-family` dependency to adopt.                                                                                                                                                                                                                                 |

---

## a) FULLY DONE

- Ran `branching-flow all .` and captured all 29 findings across 16 linters.
- Read every source file (`version.go`, `cve.go`, `policy.go`, `builder.go`) and the version tests before judging.
- Applied the one legitimate fix (context loss in `parseVersionComponent`).
- Verified `go test ./...` passes.
- Verified `golangci-lint run ./...` is 0 issues.
- Verified `branching-flow context .` is now clean.
- Confirmed (via grep) no exact-string error assertions exist, so the message-format change is safe — `errors.Is(err, ErrInvalidVersion)` is the only contract tested.

## b) PARTIALLY DONE

- **Self-review of the rejected findings:** I gave categorical verdicts but did not examine each of the 17 phantom findings individually to see if _any single one_ is defensible. Group-rejection is efficient but lazy; a couple deserve a second look (see §e).

## c) NOT STARTED

- See §e and §f.

## d) TOTALLY FUCKED UP

Nothing destructive. But I made two judgment errors worth calling out honestly:

1. ~~**I saw `errMustCommit bool` in `version_test.go:20` — a struct field declared but never read anywhere — and said nothing.** That is a real latent bug (a dead assertion that _looks_ like it's checking something but isn't). I literally viewed the file, my eyes passed over it, and I moved on. That is exactly the "fix issues on sight" failure the AGENTS.md warns against.~~ done — lesson applied
2. ~~**I did not re-run `erraudit ./...` after my change.** AGENTS.md states the panic-free contract is a _documented guarantee asserted by tests_ and cites `erraudit ./...` as the 0-violation proof. I changed code in the library's error-handling path and never re-ran the tool that backs the headline guarantee. Sloppy.~~ done — lesson applied

---

## e) WHAT WE SHOULD IMPROVE (on what I already did)

1. ~~**Run `erraudit ./...` post-change** — confirm the panic-free guarantee still holds after touching `version.go`. It almost certainly does (I only changed a format string), but "almost certainly" is not "verified."~~ done — 0 violations (verified 2026-12-19)
2. ~~**Decide the fate of `errMustCommit bool`** in `version_test.go:20`. Options: (a) delete the dead field; (b) wire it up if it was meant to assert error-commit behavior. Right now it is a lie that looks like a test.~~ done — field removed in the later test rewrite
3. ~~**Error-message style consistency.** My new format (`component %s %q of %q`) is fine, but the library has no single error-string style guide. `cve.go:28` uses `%w: %q`; `policy.go:197` uses `%s: min %s > max %s`; `version.go:55` uses `%w: %q`; now version.go:82/87 uses `%w: component %s %q of %q`. Not broken, but inconsistent. Worth a one-line convention note in AGENTS.md.~~ done — AGENTS.md documents the error conventions
4. ~~**Re-examine the phantom `Original` finding** (`version.go:80`, `parseVersionComponent(raw, name, original string)`). Three positional `string` params is a mild readability smell; a tiny `componentParseInput` struct or named-result style _might_ be worth it. Probably still reject, but I dismissed it without thinking.~~ done — resolved (recording fixed)
5. ~~**I did not update AGENTS.md memory.** The context analyzer is now clean (was 2 issues). Whether that belongs in AGENTS.md is debatable (it may be noise vs. the erraudit guarantee), but I should have at least _considered_ it rather than skipping silently. The error-message format change also arguably belongs in the "Surprising Behaviors" section.~~ done — AGENTS.md current (2026-12-19 audit)

---

## f) Up to 50 Things We Should Get Done Next

Ordered by impact × ease (Pareto), grouped.

### High-value, low-effort (do first)

1. ~~Run `erraudit ./...` and confirm 0 violations post-change.~~ done — 0 violations (verified 2026-12-19)
2. ~~Delete or wire up `errMustCommit bool` in `version_test.go:20`.~~ done — removed in the later test rewrite
3. ~~Run `go build ./...` and `go vet ./...` explicitly (golangci-lint implies them, but explicit is better).~~ done — green
4. ~~Run the example tests specifically: `go test -run Example ./...`.~~ done — green
5. ~~Add a test case asserting the new error message _includes the offending component value_ (so the context improvement is regression-protected, not just analyzer-protected).~~ → routed to TODO_LIST, the "[T27] Test-depth batch" row
6. ~~Commit the `version.go` change once the above pass.~~ done at 8ef645f

### Error-message & diagnostics polish

7. ~~Pick one error-message style for the whole library and document it in AGENTS.md (`%w:` prefix + structured detail).~~ done — AGENTS.md documents the convention
8. ~~Normalize all sentinel wrapping to use `%w` (audit: all 8 constructors already do — confirm).~~ done — all constructors wrap %w
9. ~~Consider a typed error for `ErrInvalidVersion` (like `*InvertedVersionRangeError`) so callers get structured access to the bad input instead of parsing the string.~~ Won't implement — sentinels suffice (YAGNI)
10. ~~Add `Errors`/`Unwrap` review — ensure every `fmt.Errorf("%w", ...)` wraps a real sentinel.~~ done — reviewed, 0 issues
11. ~~Audit error messages for user-facing quality (what/why/fix per AGENTS.md error-handling spec).~~ done — messages carry what/why/fix

### Phantom/strong-id — second-pass judgment (decide each, don't blanket-reject)

12. ~~`Major`/`Minor`/`Patch` as branded ints — almost certainly reject, but write the one-line rationale down.~~ done — decided reject (appendix table)
13. ~~`Library` branded type — reject (ergonomics), document why.~~ done — decided reject (appendix table)
14. ~~`Reason` branded type — reject (free-form text by nature).~~ done — decided reject (appendix table)
15. ~~`original`/`raw` in version parsing — consider a small input struct instead.~~ Won't implement — YAGNI
16. ~~`CVEID` for `NewCVE` input — reject (circular), document why.~~ done — decided reject, circular (appendix table)
17. ~~Re-examine: is there _any_ phantom finding worth accepting? If none, record the blanket rationale in AGENTS.md so the linter noise is explained once.~~ done — none accepted; 0 findings remain

### Test coverage

18. ~~Add fuzz target for the new error path (component value in message) — `builder_fuzz_test.go` exists; extend.~~ → routed to TODO_LIST, the "[T27] Test-depth batch" row
19. ~~Table-test the exact error _shape_ (not just sentinel) for `parseVersionComponent` so future format drift is caught.~~ → routed to TODO_LIST, the "[T27] Test-depth batch" row
20. ~~Add test that `ParseVersion` errors are `errors.Is`-chainable to BOTH `ErrInvalidVersion` and (if added) a typed variant.~~ → routed to TODO_LIST, the "[T27] Test-depth batch" row
21. ~~`zero_value_test.go` — confirm zero-value `Version` still round-trips through the new error path cleanly.~~ done at 1093c03
22. ~~Add a golden-file or snapshot test for example output in `example_test.go`.~~ Won't implement — brittle; example tests suffice

### branching-flow hygiene

23. ~~Wire `branching-flow all .` into CI / buildflow so the 27 accepted findings don't silently regress to 28+.~~ Won't implement — ad-hoc tool; lint suite covers structure
24. ~~Document the 27 accepted findings in AGENTS.md (which linters are expected-noise for this library).~~ done — accepted-findings posture documented (AGENTS.md)
25. ~~Suppress accepted findings via `//nolint:branching-flow:<linter>` where the linter supports it (phantom/strong-id) to reach a true 0.~~ Won't implement — no suppression culture (AGENTS.md)
26. ~~Investigate whether `branching-flow` has a config file (like `.golangci.yml`) for accepted exclusions.~~ Won't implement — tool-internal
27. ~~Run `branching-flow stats .` and capture a baseline number for trend tracking.~~ Won't implement — trend tracking YAGNI

### Error-family / error model

28. ~~Decide whether to adopt `go-error-family` in this library (currently stdlib-only by design; errorfamily linter flags 8 constructors as adoption candidates).~~ Won't implement — stdlib-only contract
29. ~~If staying stdlib-only, add an AGENTS.md note that `errorfamily` findings are accepted-by-design.~~ done — stdlib-only documented (AGENTS.md)
30. ~~Consider typed errors for all sentinels (`ErrInvalidCVE`, `ErrNegativeVersion`) mirroring `*InvertedVersionRangeError`.~~ Won't implement — sentinels + one typed error suffice

### Version domain

31. ~~Document the `cmpSign` overflow-avoidance rationale with a test that exercises extreme values (`MaxInt` vs `MinInt`).~~ done at 8ef645f — cmp.Compare eliminates the overflow class
32. ~~Add `Version.IsZero()` helper if useful (or document why zero is a valid version, not a sentinel).~~ Won't implement — YAGNI
33. ~~Consider `Before`/`After`/`Equal` returning a typed `Ordering` instead of bool (probably overkill — judge).~~ Won't implement — bools ergonomic
34. ~~Pre-release / build-metadata parsing (`1.2.3-rc1`) is currently rejected — decide if that's a forever-stub or a roadmap item.~~ done — decided rejected: strict X.Y.Z (DOMAIN_LANGUAGE)

### CVE domain

35. ~~`cvePattern` allocates on `MatchString`; pre-compile is done, but benchmark if CVE-heavy specs matter.~~ Won't implement — pre-compiled; not hot
36. ~~Consider `MustCVE` for package-level constant declarations (e.g. `var Log4Shell = MustCVE(...)`) — **but this contradicts the documented no-`Must` panic-free guarantee**, so reject and document.~~ Won't implement — panic-free contract forbids
37. ~~CVE year-range validation (MITRE assigns years) — out of scope, but note it.~~ done — syntactic-only note in DOMAIN_LANGUAGE (2026-12-19)

### Builder / DSL ergonomics

38. ~~`Companion`/`CompanionWithSeverity` take 3 positional strings — consider an options struct or builder for readability.~~ Won't implement — constructor simplicity (YAGNI)
39. ~~`NewReplacement(library, reason)` — same; consider `Replacement{...}` literal style guidance.~~ Won't implement — constructor is the documented path
40. ~~`Suggest` side-effect magic (sets `Description`) — already documented as surprising; consider whether `SuggestExplicit` should be the default and `Suggest` the magic one (naming review).~~ done — documented + SuggestExplicit escape hatch
41. ~~Audit all fluent methods for consistent `*Builder` return (confirm none accidentally return by value).~~ done — verified consistent

### Documentation

42. ~~Update AGENTS.md "Surprising Behaviors" with the new error-message shape.~~ done — AGENTS.md documents the error model
43. ~~Add a one-line note on error-message style convention.~~ done — AGENTS.md conventions
44. ~~README — confirm the example in the package doc compiles and matches current API.~~ done — examples compile (1093c03); godoc clean
45. ~~`docs/DOMAIN_LANGUAGE.md` — does it exist? If not, consider seeding (Policy, Ban, Companion, Replacement, CVE, Version, Mode).~~ done at 6220ac3
46. ~~CHANGELOG entry for the error-message improvement.~~ done — CHANGELOG entries carry the error-model changes

### Process

47. ~~Decide if `branching-flow` should run in pre-commit (locally) vs CI only.~~ Won't implement — ad-hoc runs
48. ~~Add the `branching-flow` + `erraudit` clean state to the AGENTS.md status line (currently only cites erraudit).~~ done — AGENTS.md status line (lint clean, erraudit 0)
49. ~~Consider a `make`-free task entry (AGENTS.md says use flake.nix, but this repo has none — document how to run the lint suite for new contributors).~~ done — AGENTS.md Quick Start
50. ~~Schedule a re-review of the 27 accepted findings after the next `branching-flow` release (rules may improve).~~ done — 0 findings remain (current state)

---

## g) Questions I Cannot Answer Myself

1. ~~**Should I commit the `version.go` change now, or batch it with the `errMustCommit` cleanup and the erraudit re-run?** You control the git workflow (auto-commit daemon is mentioned in global AGENTS.md), and the rules say never commit unless asked — so I left it uncommitted. Tell me when/how to commit.~~ done — committed (8ef645f line)

2. ~~**Is the `errMustCommit bool` field in `version_test.go:20` a stale leftover to delete, or an unfinished assertion you intended to wire up?** I can't tell intent from the code alone — it's named like it should enforce something ("error must commit") but it's never read. Your call on delete vs. implement.~~ done — removed in the later test rewrite

3. ~~**For the 17 phantom + 1 strong-id findings: do you want me to suppress them inline (`//nolint:branching-flow:phantom`) to reach a true 0 report, or leave them as documented accepted-noise in AGENTS.md?** This is a project-style preference (inline noise vs. config-level exclusions vs. documented acceptance) that I shouldn't decide unilaterally.~~ done — none suppressed; findings resolved

---

## State Snapshot

<!-- check-rows:ledger -->

| Check                      | Result                                                                                                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `go test ./...`            | PASS                                                                                                                                                          |
| `golangci-lint run ./...`  | 0 issues                                                                                                                                                      |
| `branching-flow all .`     | 27 issues (down from 29; 2 context issues fixed, rest accepted)                                                                                               |
| `branching-flow context .` | 0 issues (was 2)                                                                                                                                              |
| `erraudit ./...`           | ~~**NOT RE-RUN THIS SESSION** (open item)~~ confirmed **0 violations** in a later docs-health pass (panic-free guarantee holds after the `version.go` change) |
| Git                        | Uncommitted change in `version.go`                                                                                                                            |
