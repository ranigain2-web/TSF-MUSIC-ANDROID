# TSF-MUSIC-ANDROID

Native **Kotlin + Jetpack Compose + AndroidX Media3 (ExoPlayer)** rebuild of
[TSF-MUSIC](https://github.com/mua47105-hue/TSF-MUSIC) — a full-featured,
offline-first music app. **Nothing is built yet.** This repository starts
with an honest checklist (`WHATS_NOT_BUILT.md`) and an autonomous
PM + QA loop that runs every night and cannot be lied to.

## Source of truth (read-only)

- Spec repo: https://github.com/mua47105-hue/TSF-MUSIC.git (v5.3.0)
- The nightly audit shallow-clones this repo to `/tmp/tsf-spec` and compares
  every module file-by-file. The spec is never modified from here.

## What the rebuild must deliver (spec contract)

- **Multi-source data layer** — Saavn / YouTube / Recording / iTunes APIs with
  per-source kill-switch isolation, timeouts, and honest row labels
  (`full song` vs `30 s preview`).
- **6-stage search engine** — SymSpell Hinglish typo tolerance, dedup, rescue
  ladder, LRCLIB lyric matching, closed reason codes on empty results.
- **MINDBEAT on-device AI** — zero backend, zero telemetry, p95 ≤150 ms
  inference budget (target ≤4 ms).
- **Media3 audio engine** — real dual-player crossfade, native
  ReplayGain/LoudnessEnhancer, a real `AudioProcessor` FFT visualizer (no
  fake pseudo-visualizer), stale-URL recovery, offline downloads, queue
  persistence, foreground `MediaSessionService`.
- **Room + SQLite FTS5 storage** with atomic ledger transactions.
- **PULSE brutalist Compose UI** — palette `#F4F1EA` / `#161513` /
  `#D9FF3D` / `#FF4D00`, Archivo Black / Archivo / Space Mono, zero-radius
  chrome, hard offset shadows, `Palette` artwork tinting, `WindowSizeClass`
  adaptive layouts — all 12 screens.

## The autonomous loop (zero manual intervention)

| Piece | File | Behavior |
| --- | --- | --- |
| Brutal audit brain | `.github/prompts/qa_pm_audit.md` | Prompt executed by OpenCode on every run |
| OpenCode config | `opencode.jsonc` | **Free OpenCode zen model** DeepSeek V4.1 Flash 1214 (`opencode/deepseek-v4.1-flash-free`) @ `max` reasoning effort, always-allow V1 permissions (no `ask` rules), non-interactive safe |
| Night audit workflow | `.github/workflows/opencode-qa-pm.yml` | Cron `30 18 * * *` (00:00 IST nightly) + `workflow_dispatch` + push to `main` (doc-only and `[skip ci]` commits ignored). Runs on the zen **free tier — no API key required**; the optional `OPENCODE_API_KEY` secret only upgrades rate limits. Uploads the full OpenCode JSONL event log + audit summary as a 90-day artifact on every run, success or failure |
| Android build workflow | `.github/workflows/android-build.yml` | Real `./gradlew test` + `assembleDebug` + APK artifact the moment the scaffold exists; reports "no scaffold yet" honestly until then |
| Master checklist | `WHATS_NOT_BUILT.md` | `[x]` only with real code + passing tests — the audit enforces this |
| Session handoff | `HANDOFF.md` | 5-part state for ~2h builder sessions |

Every audit run: inspects the last 15 commits, `HANDOFF.md`,
`WHATS_NOT_BUILT.md`, and all open issues; compares the repo against the
spec; hunts stubs, `TODO`s, dead buttons, empty catch blocks, fake tests and
lying labels; opens/closes real GitHub issues with
`P0-blocker` / `P1-bug` / `P2-gap` labels (closing only with a verification
comment citing the commit SHA); and pushes doc updates with `[skip ci]`.

## One-time setup

**None required.** The audit runs on the OpenCode zen **free tier** and needs
no API key — the free model (`DeepSeek V4.1 Flash 1214 Free`) was
live-verified to run anonymously at zero cost. The first real audit starts
on the next push to `main` or at 00:00 IST, whichever comes first.

Optional (only if anonymous free-tier rate limits ever bite): add the
`OPENCODE_API_KEY` repository secret (never committed):

```bash
gh secret set OPENCODE_API_KEY --repo <OWNER>/TSF-MUSIC-ANDROID
# paste an API key created at https://opencode.ai/console (API keys)
```

## Verified toolchain notes

- OpenCode CLI is pinned with `npm install -g opencode-ai@1.19.6` (the exact
  version every flag below was verified against; version printed in every
  run log).
- The audit engine is the **free OpenCode zen model**
  `opencode/deepseek-v4.1-flash-free` — "DeepSeek V4.1 Flash 1214 Free"
  (`release_date` 2026-12-14), cost 0, 200k context / 32k output,
  reasoning-capable, verified via `opencode models opencode --verbose` and a
  live run that returned reasoning tokens in the JSON event stream at cost 0.
  No API key is required (live-verified with 0 credentials and again with an
  empty `OPENCODE_API_KEY`).
- The VERIFIED non-interactive invocation on opencode 1.19.6 is:
  `opencode run --auto --format json --print-logs --model "opencode/deepseek-v4.1-flash-free" --variant "max" "<prompt>" < /dev/null`.
  Hard-won details, all verified live:
  - This version has **no** `--standalone` / `--archived` flags — `--auto` plus
    the always-allow V1 `permission` rules in `opencode.jsonc` provide the
    same guarantee. V2-style array permission rules are rejected by this
    binary ("V2 permissions are not supported by OpenCode V1").
  - The `#max` model-suffix is valid inside `opencode.jsonc` but rejected on
    the `-m` flag (ProviderModelNotFoundError); max reasoning effort on the
    CLI is selected with the native `--variant max` flag.
  - The prompt must be the positional message; `-f` only **attaches** a file
    and errors with "You must provide a message or a command" when used alone.
  - stdin must be closed (`< /dev/null`) or `opencode run` can block forever
    in non-interactive environments.
