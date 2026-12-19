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

## Build/Test Status

- `./gradlew test` — NOT RUNNABLE YET: no Android scaffold (no `gradlew`).
- `./gradlew assembleDebug` — NOT RUNNABLE YET.
- `android-build.yml` — active on every push/PR; currently reports
  "Android scaffold NOT created yet" honestly and passes with a warning.
- `opencode-qa-pm.yml` — active nightly (00:00 IST) + on push + manual;
  runs keyless on the zen free tier. First full real audit pending after
  this commit lands.

## Open Blockers

- No Android project exists yet — Wave 0 (Gradle scaffold) is the first build task.
- Watch for anonymous free-tier rate limits on very long audit sessions;
  if they ever bite, set the optional `OPENCODE_API_KEY` repo secret
  (create the key at https://opencode.ai/console).

## Exact Next Task

Build **Wave 0** from `WHATS_NOT_BUILT.md`:
create the Gradle Kotlin DSL Android scaffold (`settings.gradle.kts`,
`build.gradle.kts`, `gradlew`, app module with Compose + Media3 + Room deps)
so `android-build.yml` flips from "no scaffold" to a real
`./gradlew test` + `./gradlew assembleDebug` run.
Then mark Wave 0 items `[x]` only after the CI build passes.

## Last Updated UTC

2026-12-19T15:45:00Z
