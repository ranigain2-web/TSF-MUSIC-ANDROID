# HANDOFF — TSF-MUSIC-ANDROID

Concise handoff for the ~2h Builder sessions. The night auditor
(`opencode-qa-pm.yml`) reads and updates this file. Update it after every
session — always with `[skip ci]` in the commit message.

## Last Completed

System setup, round 2: audit engine migrated to the **free OpenCode zen
model** `opencode/deepseek-v4.1-flash-free` ("DeepSeek V4.1 Flash 1214
Free") at `max` reasoning effort. No API key is required anymore — the
zen free tier runs anonymously (live-verified, cost 0, reasoning tokens
confirmed). The two earlier run failures (missing `DEEPSEEK_API_KEY` gate)
are closed by design: the gate is deleted; the optional
`OPENCODE_API_KEY` secret only upgrades rate limits.

First full audit (2026-12-19T15:49Z): confirmed the repo is docs/workflows
only — 0 Kotlin/Gradle files, no `gradlew`, all 104 checklist items `[ ]`.
Opened P2-gap issues #1–#8 (one per Wave 0–7) and P1-bug #9 (workflow
overwrites the auditor summary at `/tmp/audit/audit-summary.md`); #1
(Wave 0 scaffold) is the unblocker. Nothing was marked `[x]`.

Second audit (2026-12-19T15:57Z): ground truth unchanged — 9 tracked files,
0 `.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]`. Verified the
P1-bug #9 fix in commit `4ee7d72`: `opencode-qa-pm.yml` now writes its run
context to `/tmp/audit/run-context.md` (lines 159–208), only reads/checks
`/tmp/audit/audit-summary.md` (lines 210–214), and uploads the whole
`/tmp/audit/` directory (lines 223–226) — posted a verification comment on
#9 (auto-closed by the `fix #9` commit). No new issues created or closed.

Third audit (2026-12-19T21:34Z): HEAD still `253e208` (no commits since
round 2); ground truth unchanged — 9 tracked files, 0 `.kt/.kts/.gradle`,
no `gradlew`, all 104 items still `[ ]`. `android-build` run 50507680902
log re-verified as passing only via the honest "scaffold NOT created yet"
warning. #9 fix still intact. No new issues created or closed — #1–#8
remain open and accurate.

Fourth audit (2026-12-20T21:52Z): HEAD `6c74142` (round-3 audit commit; no
code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]`. Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `b2537e3` re-measured: 156 src files, 94
test files (90 `*.test.ts`), 25 files in `src/player` (not 27), 12 screens;
all spec files referenced by the checklist exist. Corrected those two stale
counts in `WHATS_NOT_BUILT.md` (Wave 4 heading 27→25; annotated the
bootstrap row's unverified "147 prod / 100+" estimate with 156/94).
`android-build` has no run for the audit commits because pushes made with
`GITHUB_TOKEN` do not trigger new workflow runs (documented GitHub
no-recursion behavior); latest real run is still 50507680902 (head
`4ee7d72`). No issues created or closed — #1–#8 remain open, #9 stays
closed/verified.

Fifth audit (2026-12-22T00:57Z): HEAD `cc25ead` (round-4 audit commit; no
code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]`. Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-measured: 156 src files, 94
test files, 25 files in `src/player`, 12 screens + `navigation.ts`; every
spec file referenced by the checklist exists. `opencode-qa-pm` run
50684548234 (round 4, head `6c74142`) completed success; round 5 is run
50939625303. Latest real `android-build` run is still 50507680902 (head
`4ee7d72`, honest "no scaffold" warning path); audit doc commits pushed
with `GITHUB_TOKEN` do not trigger new workflow runs. P1-bug #9 fix still
intact in `opencode-qa-pm.yml` (run context → `/tmp/audit/run-context.md`,
auditor summary only read/preserved, whole `/tmp/audit/` uploaded). Labels
P0-blocker/P1-bug/P2-gap all exist. Lie-hunt grep: 0 app-code hits (no app
code exists). No issues created or closed — #1–#8 remain open and accurate;
#9 remains closed and verified.

Sixth audit (2026-12-22T23:26Z): HEAD `7f5fc1b` (round-5 audit commit; no
code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-measured: 156 src files, 94
test files, 25 files in `src/player`, 12 screens + `navigation.ts`; all 45
spot-checked spec paths referenced by the checklist exist. `opencode-qa-pm`
round 5 run 50939625303 (head `cc25ead`) completed success; round 6 is run
51197238008 (head `7f5fc1b`). Latest real `android-build` run remains
50507680902 (head `4ee7d72`, success via the honest "Android scaffold NOT
created yet" warning path; log re-verified). P1-bug #9 fix still intact in
`opencode-qa-pm.yml` (run context → `/tmp/audit/run-context.md`, auditor
summary only read/preserved, whole `/tmp/audit/` uploaded). Labels
P0-blocker/P1-bug/P2-gap all exist. Lie-hunt grep: 0 app-code hits (no app
code exists); empty-catch + no-op-onClick greps found nothing in app code.
All open issues #1–#8 re-checked against code and remain accurate; #9
remains closed and verified. No issues created or closed — #1–#8 remain
open. Added a clarifying comment on #5 correcting its stale "27 files in
src/player" to the measured 25.

Seventh audit (2026-12-23T23:23Z): HEAD `2ddf1ad` (round-6 audit commit; no
code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-measured: 156 src files, 94 test
files (90 `*.test.ts`), 25 files in `src/player`, 12 screens + `navigation.ts`;
all 72 concrete spec paths referenced by this checklist exist. `opencode-qa-pm`
round 6 run 51197238008 (head `7f5fc1b`) completed success; round 7 is run
51462548602 (head `2ddf1ad`). Latest real `android-build` run remains
50507680902 (head `4ee7d72`, success via log-verified honest "Android scaffold
NOT created yet" `::warning::`); doc-only audit commits do not trigger new
runs. P1-bug #9 fix still intact in `opencode-qa-pm.yml` (run context →
`/tmp/audit/run-context.md`, auditor summary only read/preserved, whole
`/tmp/audit/` uploaded); #9 stays closed/verified. Labels P0-blocker/P1-bug/
P2-gap all exist. Lie-hunt grep: 0 app-code hits (no app code exists); no
empty catch blocks, dead `onClick = {}`, fake tests, or Thread.sleep in repo
code. All open issues #1–#8 re-checked against code and remain accurate; added
a clarifying comment on #8 correcting its "100+ test files" figure to the
measured 94 (90 `*.test.ts`). No issues created or closed — #1–#8 remain open.

Eighth audit (2026-12-24T23:10Z): HEAD `6458445` (round-7 audit commit; no
code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-measured: 156 src files, 94 test
files (90 `*.test.ts`), 25 files in `src/player`, 12 screens + `navigation.ts`;
all 94 unique spec path refs in `WHATS_NOT_BUILT.md` resolve (prose ref
`PseudoVisualizer.tsx` exists at `src/player/PseudoVisualizer.tsx`). Round 7
`opencode-qa-pm` run 51462548602 (head `2ddf1ad`) completed success; its
uploaded `opencode-audit-logs` artifact verified to contain both
`audit/audit-summary.md` (4915 bytes) and `audit/run-context.md` (9028 bytes),
live-confirming the #9 fix end-to-end. Round 8 is run 51683787178 (head
`6458445`, in progress at audit time). Latest real `android-build` run remains
50507680902 (head `4ee7d72`, success via log-verified honest "Android scaffold
NOT created yet" `::warning::`); doc-only audit commits do not trigger new
runs. P1-bug #9 fix still intact in `opencode-qa-pm.yml` (run context →
`/tmp/audit/run-context.md` lines 159–208, auditor summary only read/preserved
lines 210–214, whole `/tmp/audit/` uploaded lines 223–226); #9 stays
closed/verified. Labels P0-blocker/P1-bug/P2-gap all exist. Lie-hunt grep: 0
app-code hits (no app code exists); no empty catch blocks, dead `onClick = {}`,
fake tests, or Thread.sleep in repo code. All open issues #1–#8 re-checked
against code and remain accurate. No issues created or closed — #1–#8 remain
open.

Ninth audit (2026-12-25T23:07Z): HEAD `984aa3e` (round-8 audit commit; no
code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: 156 src files, 94 test
files (90 `*.test.ts`), 25 files in `src/player`, 12 screens + `navigation.ts`;
all 60 spot-checked spec paths referenced by the checklist exist. Round 8
`opencode-qa-pm` run 51683787178 (head `6458445`) completed success (artifact
`opencode-audit-logs` present); round 9 is run 51861801334 (head `984aa3e`,
in progress at audit time). Latest real `android-build` run remains
50507680902 (head `4ee7d72`, success via log-verified honest "Android scaffold
NOT created yet" `::warning::`); doc-only audit commits do not trigger new
runs. P1-bug #9 fix still intact in `opencode-qa-pm.yml` (run context →
`/tmp/audit/run-context.md` lines 159–208, auditor summary only read/preserved
lines 210–214, whole `/tmp/audit/` uploaded lines 218–226); #9 remains
closed/verified. Labels P0-blocker/P1-bug/P2-gap all exist. Lie-hunt grep: 0
app-code hits (no app code exists); no empty catch blocks, dead `onClick = {}`,
fake tests, or Thread.sleep in repo code. All open issues #1–#8 re-checked
against code and remain accurate. No issues created or closed — #1–#8 remain
open.

Tenth audit (2026-12-26T22:14Z): HEAD `4e5e8ac` (round-9 audit commit; no
code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: 156 src files, 94 test
files (90 `*.test.ts`), 25 files in `src/player`, 12 screens + `navigation.ts`;
all 94 unique concrete spec paths plus 24 glob patterns referenced by the
checklist resolve. Round 9 `opencode-qa-pm` run 51861801334 (head `984aa3e`)
completed success, artifact `opencode-audit-logs` (35829 bytes) present;
round 10 is run 52016364746 (head `4e5e8ac`, in progress at audit time).
Latest real `android-build` run remains 50507680902 (head `4ee7d72`, success
via log-verified honest "Android scaffold NOT created yet" `::warning::`);
doc-only audit commits do not trigger new runs. P1-bug #9 fix still intact in
`opencode-qa-pm.yml` (run context → `/tmp/audit/run-context.md` line 173,
auditor summary only read/preserved lines 210–214, whole `/tmp/audit/`
uploaded line 218); #9 remains closed/verified. Labels P0-blocker/P1-bug/
P2-gap all exist. Lie-hunt grep: 0 app-code hits (no app code exists); no
empty catch blocks, dead `onClick = {}`, fake tests, or Thread.sleep in repo
code. All open issues #1–#8 re-checked against code and remain accurate;
clarifying comments on #5 (27→25 player files) and #8 (100+→94 tests) already
present. No issues created or closed — #1–#8 remain open.

Eleventh audit (2026-12-27T22:35Z): HEAD `32d30b2` (round-10 audit commit;
no code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: 156 src files, 94 test
files (90 `*.test.ts`), 25 files in `src/player`, 12 screens + `navigation.ts`.
Round 10 `opencode-qa-pm` run 52016364746 (head `4e5e8ac`) completed success,
artifact `opencode-audit-logs` (43362 bytes) present; round 11 is run
52181817168 (head `32d30b2`, in progress at audit time). Latest real
`android-build` run remains 50507680902 (head `4ee7d72`, success via
log-verified honest "Android scaffold NOT created yet" `::warning::`); doc-only
audit commits do not trigger new runs. P1-bug #9 fix still intact in
`opencode-qa-pm.yml` (run context → `/tmp/audit/run-context.md` line 173,
auditor summary only read/preserved lines 210–214, whole `/tmp/audit/`
uploaded lines 218–226); #9 remains closed/verified. Labels P0-blocker/P1-bug/
P2-gap all exist. Lie-hunt grep: 0 app-code hits (no app code exists); no
empty catch blocks, dead `onClick = {}`, fake tests, or Thread.sleep in repo
code. All open issues #1–#8 re-checked against code and remain accurate. No
issues created or closed — #1–#8 remain open.

Twelfth audit (2026-12-29T02:02Z): HEAD `3d1cae5` (round-11 audit commit;
no code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: 156 src files, 94 test
files, 25 files in `src/player`, 12 screens + `navigation.ts`. Round 11
`opencode-qa-pm` run 52181817168 (head `32d30b2`) completed success; round 12
is run 52429713807 (head `3d1cae5`, in progress at audit time). Latest real
`android-build` run remains 50507680902 (head `4ee7d72`, success via
log-verified honest "Android scaffold NOT created yet" `::warning::`);
doc-only audit commits do not trigger new runs. P1-bug #9 fix still intact in
`opencode-qa-pm.yml` (run context → `/tmp/audit/run-context.md` line 173,
auditor summary only read/preserved lines 210–214, whole `/tmp/audit/`
uploaded lines 218–226); #9 remains closed/verified. Labels P0-blocker/
P1-bug/P2-gap all exist. Lie-hunt grep: 0 app-code hits (no app code exists);
no empty catch blocks, dead `onClick = {}`, fake tests, or Thread.sleep in repo
code. All open issues #1–#8 re-checked against code and remain accurate. No
issues created or closed — #1–#8 remain open.

Thirteenth audit (2026-12-29T23:50Z): HEAD `dea8ff9` (round-12 audit commit;
no code commits since). Ground truth unchanged — 9 tracked files, 0
`.kt/.kts/.gradle`, no `gradlew`, all 104 items still `[ ]` (0 `[x]`). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: 156 src files, 94 test
files, 25 files in `src/player`, 12 screens + `navigation.ts`. Round 12
`opencode-qa-pm` run 52429713807 (head `3d1cae5`) completed success, artifact
`opencode-audit-logs` (30017 bytes) present; round 13 is run 52640213305 (head
`dea8ff9`, in progress at audit time). Latest real `android-build` run remains
50507680902 (head `4ee7d72`, success via log-verified honest "Android scaffold
NOT created yet" `::warning::`); doc-only audit commits do not trigger new
runs. P1-bug #9 fix still intact in `opencode-qa-pm.yml` (run context →
`/tmp/audit/run-context.md`, auditor summary only read/preserved, whole
`/tmp/audit/` uploaded); #9 remains closed/verified. Labels P0-blocker/
P1-bug/P2-gap all exist. Lie-hunt grep: 0 app-code hits (no app code exists);
no empty catch blocks, dead `onClick = {}`, fake tests, or Thread.sleep in repo
code. All open issues #1–#8 re-checked against code and remain accurate. No
issues created or closed — #1–#8 remain open.

Fourteenth audit (2026-12-30T23:54Z): HEAD `69eb524` (round-13 audit commit;
no code commits since). Ground truth unchanged — 9 tracked doc/workflow/config
files, 0 `.kt/.kts/.gradle`, no `gradlew`, clean tree, all 104 items still
`[ ]` (0 `[x]`, independently recounted 6+13+9+12+17+8+21+18). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: 156 src files, 94 test
files, 25 files in `src/player`, 12 screens + `navigation.ts`; all 73 concrete
spec paths and 21 glob patterns referenced by the checklist resolve. Round 13
`opencode-qa-pm` run 52640213305 (head `dea8ff9`) completed success; round 14
is run 52865567749 (head `69eb524`, in progress at audit time). Latest real
`android-build` run remains 50507680902 (head `4ee7d72`, success via
log-verified honest "Android scaffold NOT created yet" `::warning::`);
doc-only audit commits do not trigger new runs. P1-bug #9 fix still intact in
`opencode-qa-pm.yml` (run context → `/tmp/audit/run-context.md`, auditor
summary only read/preserved, whole `/tmp/audit/` uploaded); #9 remains
closed/verified. Labels P0-blocker/P1-bug/P2-gap all exist. Lie-hunt grep: 0
app-code hits (no app code exists); no empty catch blocks, dead `onClick = {}`,
fake tests, or Thread.sleep in repo code. All open issues #1–#8 re-checked
against code and remain accurate (cosmetic body count nits only: #4 says 13
Wave 3 items vs 12 actual, #8 says 17 Wave 7 items vs 18 actual; line ranges
and substance correct). No issues created or closed — #1–#8 remain open.

Fifteenth audit (2026-12-31T23:50Z): HEAD `9c146a6` (round-14 audit commit;
no code commits since). Ground truth unchanged — 9 tracked doc/workflow/config
files, 0 `.kt/.kts/.gradle`, no `gradlew`, clean tree, all 104 items still
`[ ]` (0 `[x]`, independently recounted per wave: 6+13+9+12+17+8+21+18=104).
Spec `/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: 156 src files, 94
test files (90 `*.test.ts`), 25 files in `src/player`, 12 screens +
`navigation.ts`; all concrete spec paths and glob patterns referenced by the
checklist resolve (`fix_v521_waveA-D.test.ts` is shorthand for the four
existing `fix_v521_wave{A..D}_locks.test.ts`). Round 14 `opencode-qa-pm` run
52865567749 (head `69eb524`) completed success; round 15 is run 53057683256
(head `9c146a6`, in progress at audit time). Latest real `android-build` run
remains 50507680902 (head `4ee7d72`, success via log-reverified honest
"Android scaffold NOT created yet" `::warning::`); doc-only audit commits do
not trigger new runs. P1-bug #9 fix still intact in `opencode-qa-pm.yml` (run
context → `/tmp/audit/run-context.md` line 173, auditor summary only
read/preserved lines 210–213, whole `/tmp/audit/` uploaded line 218); #9
remains closed/verified. Labels P0-blocker/P1-bug/P2-gap all exist. Lie-hunt
grep: 0 app-code hits (no app code exists); no empty catch blocks, dead
`onClick = {}`, fake tests, or Thread.sleep in repo code. All open issues
#1–#8 re-checked against code and remain accurate. No issues created or
closed — #1–#8 remain open.

Sixteenth audit (2027-01-01T23:57Z): HEAD `9d82ead` (round-15 audit commit;
no code commits since). Ground truth unchanged — 9 tracked doc/workflow/config
files, 0 `.kt/.kts/.gradle`, no `gradlew`, clean tree, all 104 items still
`[ ]` (0 `[x]`, recounted per wave: 6+13+9+12+17+8+21+18=104). Spec
`/tmp/tsf-spec` v5.3.0 at HEAD `27bdc1f` re-verified: package.json version
5.3.0, 156 src files, 94 test files (90 `*.test.ts`), 25 files in
`src/player`, 12 screens + `navigation.ts`; sampled contract files
(`src/ai/mindbeat.ts`, `src/ai/core/hindiLexicon.ts`, `src/search/lexicon.ts`,
`src/storage/noteIndex.ts`, `src/player/PseudoVisualizer.tsx`,
`tests/ai/perf.test.ts`, `tests/fix_a_ledger_atomicity.test.ts`) all exist.
Round 15 `opencode-qa-pm` run 53057683256 (head `9c146a6`) completed success,
artifact `opencode-audit-logs` present (46198 bytes); round 16 is run
53219385557 (head `9d82ead`, in progress at audit time). Latest real
`android-build` run remains 50507680902 (head `4ee7d72`, success via
log-reverified honest "Android scaffold NOT created yet" `::warning::`);
doc-only audit commits do not trigger new runs. P1-bug #9 fix still intact in
`opencode-qa-pm.yml` (run context → `/tmp/audit/run-context.md` line 173,
auditor summary only read/preserved lines 209–214, whole `/tmp/audit/`
uploaded lines 216–226 with path line 226); #9 remains closed/verified.
Labels P0-blocker/P1-bug/P2-gap all exist. Lie-hunt grep: 0 app-code hits
(no app code exists); all TODO/FIXME/stub/fake/mock hits are docs/prompt/
workflow text; no empty catch blocks, dead `onClick = {}`, fake tests, or
Thread.sleep. All open issues #1–#8 re-checked against code and remain
accurate. No issues created or closed — #1–#8 remain open.

## Build/Test Status

- `./gradlew test` — NOT RUNNABLE YET: no Android scaffold (no `gradlew`,
  verified 2027-01-01T23:57Z).
- `./gradlew assembleDebug` — NOT RUNNABLE YET.
- `android-build.yml` — active on every push/PR; latest real run 50507680902
  (head `4ee7d72`) passed only via the honest "Android scaffold NOT created
  yet" warning path (log-verified). No run exists for the round-2/3/4/5/6/7/8/9/10/11/12/13/14/15
  audit commits (`253e208`, `6c74142`, `cc25ead`, `7f5fc1b`, `2ddf1ad`, `6458445`,
  `984aa3e`, `4e5e8ac`, `32d30b2`, `3d1cae5`, `dea8ff9`, `69eb524`, `9c146a6`, this run)
  because pushes made with `GITHUB_TOKEN` do not trigger new workflow
  runs (documented GitHub no-recursion behavior); the audit workflow also
  `paths-ignore`s its own doc-only commits.
- `opencode-qa-pm.yml` — active nightly (00:00 IST) + on push + manual;
  runs keyless on the zen free tier. First full audit 50506859409 completed
  2026-12-19; rounds 4–15 (50684548234, 50939625303, 51197238008, 51462548602,
  51683787178, 51861801334, 52016364746, 52181817168, 52429713807, 52640213305,
  52865567749, 53057683256) completed success; round 7 artifact verified to contain the
  auditor summary + run context; round 9 artifact `opencode-audit-logs` present (35829 bytes);
  round 10 artifact `opencode-audit-logs` present (43362 bytes);
  round 11 run 52181817168 completed success; round 12 run 52429713807
  completed success (`opencode-audit-logs`, 30017 bytes); round 13 run
  52640213305 completed success; round 14 run 52865567749 completed success;
  round 15 run 53057683256 completed success (`opencode-audit-logs`, 46198 bytes);
  round 16 is run 53219385557 (head `9d82ead`).

## Open Blockers

- No Android project exists yet — Wave 0 (Gradle scaffold) is the first build task (issue #1).
- Spec-parity gaps tracked as P2-gap issues #1–#8 (Waves 0–7), matching `WHATS_NOT_BUILT.md`.
- Watch for anonymous free-tier rate limits on very long audit sessions;
  if they ever bite, set the optional `OPENCODE_API_KEY` repo secret
  (create the key at https://opencode.ai/console).

## Exact Next Task

Build **Wave 0** from `WHATS_NOT_BUILT.md` (issue #1):
create the Gradle Kotlin DSL Android scaffold (`settings.gradle.kts`,
`build.gradle.kts`, `gradlew`, app module with Compose + Media3 + Room deps)
so `android-build.yml` flips from "no scaffold" to a real
`./gradlew test` + `./gradlew assembleDebug` run.
Then close issue #1 and mark Wave 0 items `[x]` only after the CI build passes.

## Last Updated UTC

2027-01-01T23:57:31Z
