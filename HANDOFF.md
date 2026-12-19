# HANDOFF — TSF-MUSIC-ANDROID

Concise handoff for the ~2h Builder sessions. The night auditor
(`opencode-qa-pm.yml`) reads and updates this file. Update it after every
session — always with `[skip ci]` in the commit message.

## Last Completed

Nothing yet. This is the very first handoff after system setup
(repo scaffold, autonomous audit loop, and Android CI wired).

## Build/Test Status

- `./gradlew test` — NOT RUNNABLE YET: no Android scaffold (no `gradlew`).
- `./gradlew assembleDebug` — NOT RUNNABLE YET.
- `android-build.yml` — active on every push/PR; currently reports
  "Android scaffold NOT created yet" honestly and passes with a warning.
- `opencode-qa-pm.yml` — active nightly (00:00 IST) + on push + manual;
  requires the `DEEPSEEK_API_KEY` repo secret to run the audit.

## Open Blockers

- `DEEPSEEK_API_KEY` GitHub Actions secret must be set for the night audit
  (`gh secret set DEEPSEEK_API_KEY --repo <owner>/<repo>`).
- No Android project exists yet — Wave 0 (Gradle scaffold) is the first build task.

## Exact Next Task

Build **Wave 0** from `WHATS_NOT_BUILT.md`:
create the Gradle Kotlin DSL Android scaffold (`settings.gradle.kts`,
`build.gradle.kts`, `gradlew`, app module with Compose + Media3 + Room deps)
so `android-build.yml` flips from "no scaffold" to a real
`./gradlew test` + `./gradlew assembleDebug` run.
Then mark Wave 0 items `[x]` only after the CI build passes.

## Last Updated UTC

2026-12-19T00:00:00Z
