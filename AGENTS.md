# AGENTS.md — binding rules for every OpenCode run in this repository

You are working on TSF-MUSIC-ANDROID: a native Kotlin + Jetpack Compose +
AndroidX Media3 rebuild of TSF-MUSIC v5.3.0 (read-only spec:
https://github.com/mua47105-hue/TSF-MUSIC, cloned at /tmp/tsf-spec by CI).

Binding rules:

1. **Brutal honesty is the product.** Never claim something works unless you
   verified it: exit codes, real logs, real files. A lie in this repo is a
   P0 issue against yourself.
2. **Never ask questions in CI runs.** Runs are non-interactive. Do not call
   the ask/question tool; decide autonomously and document decisions.
3. **Audits touch only docs.** During audit runs, the only files you may edit
   are `WHATS_NOT_BUILT.md` and `HANDOFF.md`. Commits must contain `[skip ci]`.
4. **`[x]` means code + passing test.** No exceptions, ever.
5. **Respect the spec.** `/tmp/tsf-spec` is read-only; compare against it, and
   never copy React/TS code verbatim — this repo is Kotlin/Compose/Media3.
6. **Never commit secrets.** API keys come from environment variables
   (`OPENCODE_API_KEY` is optional — the zen free tier runs anonymously;
   `GH_TOKEN` is pre-authenticated by CI) that are never written to disk
   or logs.
