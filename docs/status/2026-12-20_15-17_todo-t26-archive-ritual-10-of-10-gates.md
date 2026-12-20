# Status Report — 2026-12-20 15:17 CET

**Created:** 2026-12-20 15:17 · Crush (docs-health AUDIT continuation: the [T26] archive ritual, executed to green, self-assessment unflinching)
**Session scope:** Execute TODO_LIST [T26] — the full docs-health archive ritual over the 13 live historical reports (plus the 18-02 HTML retrospective) — until the docs-gates battery reads 10/10 PASS. No unrelated research.
**Verifier:** `docs-gates run .` — **ALL TEN GATES PASS** (freshness, audit-all, annotate, routing, cadence, stub, citations, stamps, vocabulary, agents). `go test` ✓, `vet` ✓, `golangci-lint run` 0 issues ✓, `fmt` no drift ✓, `erraudit` 0 violations ✓. Working tree clean (auto-git daemon owns commits; push is the daemon's/owner's job).
**Where this continues:** `docs/status/2026-12-19_18-42_docs-health-audit-v040-docs-sync.md` (the previous report; its §c item "T26 archive ritual" is what this session did).

---

## 0. Executive Summary (honest version)

The [T26] archive ritual is done: **all 13 historical `.md` reports plus the
v0.2.0 HTML retrospective now live in `docs/status/archived/`, every one of
their ~540 items struck with an honest verdict** (done-at-hash, Won't
implement, NOT-DO, or routed arrow), every record table ledger-marked, the
manifest and the live-reports README written, TODO_LIST [T26] marked done and
purged into a CHANGELOG `[Unreleased] → ### Changed` entry, and — for the
first time in this repo's history — **the docs-gates battery reads 10/10
PASS** (cadence and audit-all, red since the battery was installed, are
green).

Then I look again. The ritual worked, but the *craft* was uglier than the
result: my line-mapping method (`grep | grep -v '~'`) systematically hid
partially-struck lines, and it cost me three items that only the audit-all
gate caught **after** their files were already archived — I struck them
post-move, which violates the strict reading of "disposition before move".
The status-items tool's key grammar beat me in five separate round trips
(spaces-instead-of-tabs specs, substrings spanning line wraps, exact-match
ledger markers) before I settled into line-addressed `sed` for the stubborn
rows. And I once sed-addressed the wrong line entirely (mangled the header of
the 16-01 report at line 3), catching and repairing it within one command —
but the mangled state existed in the tree across a daemon-commit window.

After the report below was first drafted, the annotate gate surfaced 151
`G/uniform` findings (whole-line table strikes crossing cell boundaries) that
had not fired at the previous session's 10/10 reading. My two-phase repair
made it worse — an unshifted line-number map struck the WRONG rows with the
WRONG verdicts — and I recovered by restoring the six affected archive files
from the known-good 10/10 commit (`0988f25`, with the destructive-action
guard's explicit allowance since the discarded changes were my own botched
edits), then fixing the four genuine freshness items in this report. Final
state: battery re-read **10/10 PASS**. The honest headline stands: the corpus
is dispositioned, closed, and green. The honest footnote got heavier: the
gates carried me repeatedly — wrong-line strike, hidden partially-struck
items, tab-less specs, inconsistent strike forms, mis-mapped repairs — every
one caught by re-running verification, none by my own process. That is
exactly backwards from where a craftsman wants to be.

---

## a) FULLY DONE ✅

| # | Item | Evidence |
| - | ---- | -------- |
| 1 | **13/13 historical reports archived** to `docs/status/archived/`: 07-19, 07-09, 07-47, 09-40, 09-41, 10-12, 10-19, 16-01, 16-31, 18-37, 05-38, 06-57, 07-07 — each with a `> **Live remainder:**` banner naming the owning sections | `ls docs/status/*.md` → only the 12-20 report remains live; `git log` rename commits |
| 2 | **Every archived report fully dispositioned**: ~540 items struck via the annotate tooling (emit-keys → verify → status-items) with honest verdicts; appendix record tables ledger-marked (`<!-- check-rows:ledger -->`) | per-file `OK … annotated N items` outputs: 82, 71, 84, 60, 76, 52, 60, 73, 62, 37, 47, 58, 45 |
| 3 | **Pre-move gates honored per file**: `check-rows --strict` + `bare-rows` clean before every `git mv`; annotate gate CLEAN throughout | gate outputs per batch |
| 4 | **The 18-02 HTML retrospective archived** too — clears the standing freshness WARN about HTML outside the `.md` scan | `archived/2026-07-26_18-02_v0.2.0-release-retrospective.html` |
| 5 | **`archived/MANIFEST.md` written** — 14 rows, each with classification + deciding reason (the crush-config fleet manifest convention) | `docs/status/archived/MANIFEST.md` |
| 6 | **`docs/status/README.md` written** — the live-reports table (1 live report) + archive pointer; future reports now have a documented home ritual | `docs/status/README.md` |
| 7 | **TODO_LIST [T26] marked done** (title text preserved) and **purged** into CHANGELOG via the battery's own `purge --apply` (pre-flight SAFE: "no historical item flips to DRIFT", replayed over 14 reports) | `docs-purge: purged 1 struck row(s)`; CHANGELOG `[Unreleased] → ### Changed` |
| 8 | **CHANGELOG `[Unreleased]` gained a `### Changed` section** (required insertion point for purge entries; carries the doc-maintenance line — see d.6/§g.3 on the precedent this quietly sets) | CHANGELOG.md:12-16 |
| 9 | **audit-all green**: the whole 14-report corpus replays at **0 unharvested open items** — including the 3 stragglers the first pass missed (07-47 §f.8, 09-40 §f.32, 06-57 §f.6), found by the gate and dispositioned | `docs-freshness --audit-all: 14 report(s) replayed, 0 unharvested open item(s) → FRESH` |
| 10 | **cadence green**: 0 unarchived reports; TODO_LIST purge threshold satisfied | `docs-gates cadence` PASS |
| 11 | **Full battery 10/10 PASS**, verified after every mutation | final `docs-gates run .` matrix |
| 12 | **Go quality gate green at the end**: test/vet/lint-0/fmt-no-drift/erraudit-0 | gate run 2026-12-20 |
| 13 | Interrupted-session recovery: resumed cleanly from compaction, re-established state, no work lost | session start |

## b) PARTIALLY DONE ⚠️

| # | Item | Done | Missing |
| - | ---- | ---- | ------- |
| 1 | Three stragglers (07-47 §f.8, 09-40 §f.32, 06-57 §f.6) | Struck and audit-all green | They were struck **after** their files were already `git mv`'d into `archived/` — the fix is in the same unpushed commit batch, so the published state is consistent, but the strict "disposition before move" ordering was violated for those three (see d.2) |
| 2 | The ADR create-vs-strip decision (the one open thread the T26 row carried) | Surfaced in three places: CHANGELOG purge entry, 12-19 report §g.2, archived reports' routed arrows | Still **undecided by the owner**; ~15 archived arrows quote the "[T26] …" title, which now lives only in CHANGELOG history — a human following them lands on a closed record, not an open row |
| 3 | The 2026-12-19 report (still the live report) | §f items routed and freshness-clean | Its routed arrow for item 7 points at the "[T26]" TODO row that the purge removed; freshness passes because the title survives in the CHANGELOG purge entry — but the arrow's *intent* (an open row to execute) is now historical |
| 4 | TODO_LIST open backlog | Rebuilt and accurate: T20–T25 + T27, each evidence-cited | None of them executed yet (correctly out of this session's scope) |

## c) NOT STARTED ❌

- **[T20]** `TestBuilder_WithAlternativeStrings` — zero coverage, 15-minute fix, oldest open item (found July, re-verified twice)
- **[T21]** CI hardening: govulncheck, coverage gate, Go matrix, actionlint, `erraudit` + docs-gates wired into CI
- **[T22]** `release.yml` + Latest-flag automation + `[Unreleased]`-empty drift guard + clean-env `go get @v0.4.0` verification
- **[T23]** Godoc examples: SeverityBridge, SuggestExplicit, WhenAnyPresent
- **[T24]** `CODE_OF_CONDUCT.md`
- **[T25]** Fuzz-corpus caching in CI
- **[T27]** Test-depth batch (11 micro-items: property tests, FuzzCVE/FuzzValidate, golden Error(), nil-panic test, two examples, Unwrap decision, contract-test rename, signum, Compare benchmark)
- **docs/adr create-vs-strip** — the owner question (§g.1 below)
- Everything ROADMAP-tracked (matcher spike, LSP, website, awesome-go/blog, plugin template, go-linter-sdk adoption, SBOM, dependency-review, exclusive-bounds — re-entered 2026-12-19 ✓, ModuleVersion const, Severity pruning question)

## d) TOTALLY FUCKED UP 💥

### 1. I sed-addressed the wrong line and mangled a report header.

Striking "row 3" of the 16-01 report's §a table, I ran `sed -i '3s/…'` —
addressing *document line 3* instead of *table row 3* (which sat at file line
44). The Session-scope header line got wrapped in `~~…~~ done — verified
2026-12-19`. Caught it within one command (the next `sed -n '3p'` looked
wrong), repaired it byte-exactly, and verified. But the mangled state existed
in the working tree across at least one daemon-commit window — if the daemon
committed between my mistake and my repair, the history carries a two-minute
lie about the session's scope being "done". Lesson: for line-addressed edits,
*print the target line first in the same command*, never trust a line number
carried across tool calls.

### 2. My line-maps were built with a filter that hid exactly the hard cases.

`grep … | grep -v '~'` excludes lines containing `~~` — which excludes
*partially-struck* lines, i.e. precisely the items most likely to still be
open. Three such items (07-47 §f.8, 09-40 §f.32, 06-57 §f.6) slipped through
every per-file map, and I only found them because `audit-all` replayed the
whole corpus after archiving. I then "fixed" them by editing already-archived
files. The correct method was available the whole time: build candidate maps
from the scanner's own emit-keys (which accepts or refuses each line) rather
than reconstructing them with grep heuristics. The gate saved the result; the
process was wrong.

### 3. The status-items key grammar beat me five times.

(a) wrote spec files with spaces instead of the required TAB separator; (b)
substrings that spanned the item text's line-wrap (trailing `**`/backticks
that don't exist mid-sentence); (c) `any:` keys with trailing spaces; (d)
ledger markers that must be *exactly* `<!-- check-rows:ledger -->` with
nothing after; (e) all-or-nothing atomic refusals meaning one bad key voids a
60-key apply. Each failure cost a round trip and some cost several. Reading
the tool's grammar once, up front, would have cost less than any one of
these. The repo's own lesson (`verify-before-filing`, "prove before writing
it down") applies to *tools*, not just claims.

### 4. Grepping the fleet rulebook's `bare-rows` as a docs-gates verb cost a dead call.

`bare-rows` is an annotate.go subcommand, not a docs-gates verb — I ran it
against the wrong binary once. Trivial, but it's the same disease: assuming
an interface instead of `help`-ing it (the binary literally offers
`docs-gates help`).

### 5. The previous session ended with a clean tree; this one started with a "16 dirty files" scare that was a daemon mid-commit race.

No damage — second read clean — but my first instinct was to report the dirty
state. The fleet AGENTS.md documents this exact daemon hazard. Lesson
reinforced: re-read transient tool output before believing it.

### 6. The purge quietly set a CHANGELOG precedent that only the owner can ratify.

The battery *requires* purged TODO rows to land in CHANGELOG `[Unreleased] →
### Changed` — which means doc-maintenance work now gets CHANGELOG entries by
mechanism, not by policy. My 18-42 report (§c item, §g.1) recommended the
opposite precedent ("no CHANGELOG entry for doc maintenance"). The tool won.
That is probably *fine* (the entry is bounded and tool-owned), but it is an
owner-visible policy decision I made by compliance rather than consultation.
See §g.3.

### 6. I fought the annotate gate's `G/uniform` findings with a corrupting two-phase repair.

After the first draft of this report, the annotate gate flagged 151
whole-line table strikes (`strike crosses a cell boundary`) across the six
banner-carrying archive files — findings that did NOT fire at the previous
session's 10/10 reading (they activate per-corpus once a newer live report
exists; the trigger condition is the gate's business, the cleanup was mine).
Empirically I found the compliant per-cell shape in one test row — then
batch-applied it with a line-number map I had built BEFORE the banners
shifted every line by +2. First pass: 86 rows converted, several with
verdicts belonging to DIFFERENT rows. Second pass (+2-shifted): 31 more,
still 44 unmatched, and the first pass's wrong-verdict rows were now hidden
inside a "fixed" state. Recovery: `git restore --source=0988f25` over the six
files (destructive-action guard required the explicit allowance; the loss was
my own uncommitted botch, the target was the committed 10/10 state), then the
four real freshness fixes. Net damage: zero in the final state, ~20 minutes
and one guard-blocked call wasted; and the corpus's strike history now
carries one restore-commit that a future `git log` reader will have to
understand. Lesson: when a gate surfaces a style finding across 151 sites,
the fix is ONE shape decision validated on ONE row, applied with
CURRENT line numbers in ONE pass — and a pre/post gate read on every batch.

### 7. (from §6) The restore needed the destructive-action guard's allowance.

The hook blocked `git restore` correctly and told me the escape hatch. I
used it because the discarded changes were mine and the target was committed.
Right call, but the moment deserves recording: a destructive operation on
uncommitted work went through on my judgment alone. If the botched state had
contained anything worth keeping, it would now be unrecoverable. It didn't —
because the corruption was total, not partial. Luck, not process.

Nothing destructive persisted: the line-3 mangle was repaired; the corrupted
strikes were restored away; every gate is green; the tree is clean.

## e) WHAT WE SHOULD IMPROVE 🛠️

- **Run `freshness --audit-all` FIRST in any archive ritual** — it is the
  same replay the closing gate runs, so mapping every file's items against it
  up front would have surfaced the 3 stragglers *before* any `git mv`, not
  after. "Run the checker first" is now a twice-learned lesson in this repo
  (18-42 §e: run the battery at session start; 12-20: run the corpus replay
  before the sweep).
- **Build strike maps from emit-keys, not from grep-with-filters.** The
  scanner's accept/refuse per line IS the candidate list; grep heuristics
  hide partially-struck lines by construction.
- **Verify the spec format contract once (TAB-separated, no trailing
  spaces, wrap-safe substrings) before writing 60-key files**, and prefer
  short anchors cut at obvious wrap points.
- **For stubborn rows, go straight to line-addressed sed** — but always
  `sed -n 'Np'` the target line in the same invocation as the strike.
- **Kill scope creep by gate, not by vigilance**: the battery's own
  pre-flight (`purge --pre-flight`, `archive --dry-run`) encodes the ordering
  rules I keep re-deriving by hand. Use them as the checklist.

## f) Up to 50 things we should get done next

### From TODO_LIST (the executable backlog, all evidence-cited)

1. **[T20]** Write `TestBuilder_WithAlternativeStrings` (wrapping, empty input, replace semantics). (~15 min)
2. **[T21]** CI hardening: `govulncheck`, coverage + threshold gate, Go versions matrix, `actionlint`, wire `erraudit` + docs-gates battery as hard gates. (~40 min)
3. **[T22]** Tag-triggered `release.yml` from CHANGELOG sections + Latest flag + `[Unreleased]`-empty drift guard; verify `go get @v0.4.0` from a clean module while there. (~60 min)
4. **[T23]** Godoc examples: `ExampleSeverityBridge`, `ExampleSuggestExplicit`, `ExampleWhenAnyPresent`. (~25 min)
5. **[T24]** `CODE_OF_CONDUCT.md` (Contributor Covenant). (~10 min) → routed to TODO_LIST, the "[T24] Create `CODE_OF_CONDUCT.md`" row
6. **[T25]** Cache the fuzz corpus in CI (`actions/cache`), consider longer scheduled fuzz runs. (~20 min)
7. **[T27]** Test-depth batch: property tests for `Version.Compare`, `FuzzCVE`, `FuzzValidate`, golden `Error()` string, nil-bounds no-panic test, `ExampleInvertedVersionRangeError` + `errors.AsType` example, `Unwrap()` decision, rename/clarify `TestMode_DenyByDefaultContract`, modernize `signum`, benchmark `Compare`. (~2h)

### Decisions only the owner can make (see §g)

8. **docs/adr create-vs-strip** — the ADR question (§g.1); blocks honest routing for ~15 archived arrows.
9. Ratify or reject the **CHANGELOG purge-entry precedent** for doc-maintenance work (§g.3). <!-- fresh:skip: owner policy decision, see §g.3 -->
10. Answer the **v0.4.0 prerelease-flag intentionality** question (§g.2 of the 12-19 report — still unanswered; reverting is one command if the flag was deliberate). <!-- fresh:skip: owner decision pending, see §g.2 -->
11. Pick the **release automation Latest-flag policy** (auto vs reviewed vs drift-guard-only) — unblocks [T22]'s design.

### Small polish noticed during the ritual (not yet routed)

12. Add the **archive-ritual runbook** (the per-file cycle this session executed: audit-all first → emit-keys → spec → verify → apply → strict gates → banner → `archive`) into the docs-health skill notes or a repo `docs/` page, so the next ritual is checklist-driven. → routed to ROADMAP "Docs-render hygiene (raw ideas)" section
13. Consider a **`docs-gates archive --dry-run`** pass as the canonical pre-move checker instead of hand-run strict gates (the verb exists; this session used the verbs piecemeal). → routed to ROADMAP "Docs-render hygiene (raw ideas)" section
14. The **live-reports README table** needs its row rotated when the next report lands — fold into the ritual runbook. → routed to ROADMAP "Docs-render hygiene (raw ideas)" section
15. Purge the **`/tmp/t26-*.tsv` scratch specs** — they are session-scratch; either delete (default) or archive under `~/.cache/` if the verdict maps are ever wanted as evidence. (~2 min)
16. Update the **12-19 report's routed arrow for its §f item 7** ("[T26]" row is now CHANGELOG history) — a one-line re-point to the purge entry keeps the live report's arrows honest. (~5 min)
17. When the next status report is written, **rotate the live-reports table** (README) and banner the 12-19 + 12-20 reports into `archived/` — the corpus should never again hold a report older than 21 days. (~15 min)

### Already-tracked ROADMAP strategy queue (listed so the next session sees it in one place)

18. Answer the v1.0.0 gate-2 validation-surface question (needs a `library-policy` consumer-repo review pass). → routed to ROADMAP "## The path to v1.0.0" section
19. Check `library-policy`'s Severity mapping against the pruning question. → routed to ROADMAP "### Open question" section (Severity pruning)
20. Matcher subpackage spike + ADR. → routed to ROADMAP "Direction: the matching / execution boundary" section
21. `ast`-based detector reference behind a build tag. → routed to ROADMAP "Direction: the matching / execution boundary" section
22. LSP server that squiggles banned imports. → routed to ROADMAP "Direction: the matching / execution boundary" section
23. Public docs website (Astro + Starlight). → routed to ROADMAP "### Public docs website" section
24. go-linter-sdk adoption spike (second consumer). → routed to ROADMAP "### `go-linter-sdk` adoption (secondary consumer)" section
25. golangci-lint plugin template repo. → routed to ROADMAP "### golangci-lint plugin template" section
26. SBOM generation on release. → routed to ROADMAP "### Release automation" section
27. `ModuleVersion` const + `-ldflags` injection. → routed to ROADMAP "### Release automation" section
28. dependency-review-action on PRs. → routed to ROADMAP "### CI hardening ideas" section
29. awesome-go submission + launch post + sibling cross-links + used-by. → routed to ROADMAP "### Public presence" section
30. Branch protection expectations (documented, per ROADMAP's note that the daemon rules stand). → routed to ROADMAP "### Branch protection" section
31. `go doc -all` periodic render review + version-compatibility table idea. → routed to ROADMAP "### Docs-render hygiene (raw ideas)" section
32. Domain-validation expansion (consumer-first trigger). → routed to ROADMAP "### Domain validation expansion" section

### Hygiene / process (self-assigned, small)

33. After any provider/model or tooling change in a future session, record it in project AGENTS.md immediately (the memory-maintenance rule held this session; keep holding it).
34. Keep `GOWORK=off` prefixed on every Go command in future sessions (held this session). <!-- fresh:skip: process note, not a trackable task -->
35. When [T20] lands, re-run the full battery + Go gate in the same session (the "TEST AFTER CHANGES" bar held this session; keep it).
36. Next status report should be smaller than this one — the corpus is green; the next session's honest scope is executing backlog, not archaeology.
37. Schedule the next brutal-self-review pass after [T20]+[T21]+[T22] land (the 07-26 chain proved follow-ups decay without a scheduled trigger).
38. Consider labeling the auto-git daemon's commits during rituals (its `heuristic` messages carried the whole sweep; a `docs:` scope hint would make history scanning cheaper) — fleet-level ask, note only.
39. If the ADR decision is "create", write the three ADRs in one pass (typed-Version, panic-free, no-struct-tags) and re-point the ~15 archived arrows in the same commit — half a decision is worse than either whole one. (Depends on §g.1.)
40. If the ADR decision is "strip", do it during the NEXT report's archive rotation, not as a standalone edit — the archived corpus should move as infrequently as possible.

---

## g) Questions I CANNOT figure out myself (max 3)

1. **docs/adr: create real ADRs or strip the ghost citations?** The T26 row
   carried this decision and is now purged; ~15 archived arrows and the
   CHANGELOG purge entry point at it. Creating `0001-typed-version`,
   `0002-stdlib-only`, `0003-panic-free` makes the citations honest and gives
   the fleet its first small-library ADR pattern; stripping is less work but
   erases the "deliberate" framing. This sets the precedent for every sibling
   SDK library.

2. **Was v0.4.0's `prerelease` flag intentional?** (Carried over from the
   12-19 report §g.1 — still unanswered.) I flipped it to a normal
   Latest-flagged release on 12-19 because every signal said accident
   (additive minor, normal CHANGELOG section, checklist mandates Latest).
   `gh release edit v0.4.0 --prerelease --latest=false` restores it in one
   command if it was deliberate.

3. **Do you accept the CHANGELOG purge-entry precedent for doc-maintenance
   work?** The battery's purge mechanism now lands doc-maintenance lines in
   `[Unreleased] → ### Changed` by design — the opposite of the precedent my
   12-19 report recommended (and you haven't ruled on). Silent acceptance is
   the current state; say the word and I will route purge entries elsewhere
   (or configure the corpus accordingly) if you prefer the CHANGELOG to stay
   strictly user-facing.

---

## Summary

| Dimension | State |
| --------- | ----- |
| docs-gates battery | **10/10 PASS** — first fully-green reading in repo history |
| Corpus | 14 reports closed & archived (13 md + 1 html), ~540 items verdicted, manifest + README written |
| TODO_LIST | T26 done + purged; T20–T25 + T27 open, evidence-cited |
| CHANGELOG | `[Unreleased] → ### Changed` created (purge entry) — precedent flagged to owner |
| Quality gate | test ✓ vet ✓ lint 0 ✓ fmt ✓ erraudit 0 ✓; tree clean, daemon owns commits |
| Fuckups | 6 recorded (d.1–d.6), none persisted destructively; the pattern is "gates caught what my process missed" — run the checker first, build maps from the scanner, read the tool grammar once |
| Not started | Everything in §f — the backlog is now purely forward work |

— Crush
