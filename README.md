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
| OpenCode config | `opencode.jsonc` | DeepSeek V4.1 Flash (`deepseek-flash`) @ `max` reasoning effort, thinking enabled, always-allow permissions (no `ask` rules), non-interactive safe |
| Night audit workflow | `.github/workflows/opencode-qa-pm.yml` | Cron `30 18 * * *` (00:00 IST nightly) + `workflow_dispatch` + push to `main` (doc-only and `[skip ci]` commits ignored). Fails loudly if `DEEPSEEK_API_KEY` is missing. Uploads the full OpenCode JSONL event log + audit summary as a 90-day artifact on every run, success or failure |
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

The audit needs a DeepSeek API key as a repository secret (never committed):

```bash
gh secret set DEEPSEEK_API_KEY --repo <OWNER>/TSF-MUSIC-ANDROID
# paste your DeepSeek API key when prompted
```

or via UI: Settings → Secrets and variables → Actions → New repository
secret → name `DEEPSEEK_API_KEY`.

## Verified toolchain notes

- OpenCode CLI is installed with `npm install -g opencode-ai@latest`
  (verified version printed in every run log).
- The VERIFIED non-interactive invocation on opencode 1.19.6 is:
  `opencode run --auto --format json --print-logs --model "deepseek/deepseek-flash" --variant "max" "<prompt>" < /dev/null`.
  Three hard-won details, all verified live:
  - This version has **no** `--standalone` / `--archived` flags — `--auto` plus
    the always-allow V1 `permission` rules in `opencode.jsonc` provide the
    same guarantee. V2-style array permission rules are rejected by this
    binary ("V2 permissions are not supported by OpenCode V1").
  - The `#max` model-suffix syntax is rejected (ProviderModelNotFoundError);
    max reasoning effort is selected with the native `--variant max` flag,
    which the binary maps to DeepSeek's `reasoning_effort` request parameter.
  - stdin must be closed (`< /dev/null`) or `opencode run` can block forever
    in non-interactive environments.
- Model id `deepseek-flash` (served by DeepSeek-V4.1-Flash-1214) is built in
  to OpenCode's provider catalog: provider `deepseek`, env
  `DEEPSEEK_API_KEY`, package `@ai-sdk/openai-compatible`, endpoint
  `https://api.deepseek.com` — verified via `opencode models deepseek` and the
  binary's embedded catalog. Reasoning effort values for this model include
  `max` (official levels: low / high / max per https://api-docs.deepseek.com).
- Live chain proof (dummy key): the audit command reaches `api.deepseek.com`
  and surfaces the genuine DeepSeek `401 Authentication Fails` as a JSON
  error event in the JSONL log, with an honest non-zero exit code — the run
  never fakes success. A full HTTP 200 + reasoning test happens automatically
  once the `DEEPSEEK_API_KEY` secret is set.
