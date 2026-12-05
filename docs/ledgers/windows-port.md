# Ledger: Windows port + agent-skills setup

## State as of 2026-12-05

### Windows port (committed, `f346b14` on branch `windows-support`)

- `src/whisper.ts`: `IS_WINDOWS`, `WHISPER_BIN = whisper-cli.exe`, pinned release
  `RUNTIME_RELEASE = "b5907"` (ggml-org/whisper.cpp CI tag; v1.9.6 latest has NO assets),
  `RUNTIME_ASSET = whisper-bin-x64.zip` (~9.2 MB) or `whisper-bin-win-cpu-arm64.zip`
  (~4.4 MB) by `process.arch`, `MAX_RUNTIME_BYTES = 100e6`,
  `RUNTIME_DIR = %LOCALAPPDATA%\opencode-dictation\bin` (fallback `~\AppData\Local\...`).
  `findWhisper()` checks RUNTIME_DIR first (one dir deep via `findWhisperIn`), then
  Homebrew dirs + PATH. `downloadRuntime()` fetches the release JSON
  (`api.github.com/repos/ggml-org/whisper.cpp/releases/tags/b5907`), parses the asset's
  `digest` (`sha256:...`), downloads, verifies via existing `writeVerified`, extracts with
  `%SystemRoot%\System32\tar.exe -xf`, re-checks `findWhisper()`. `fetchRuntimeAsset()` is
  memoized; failure clears the cache.
- `src/gui.tsx`: `os: ["macos", "windows"]`; Ipc `check` output gained `platform`;
  new Ipc `downloadRuntime` (output Schema.String); Status downloading now `{ what: string }`;
  `ready()` on non-darwin offers a confirm dialog to download the runtime (brew error path
  kept for macOS).
- README/AGENTS/package.json updated; version 0.3.1 -> 0.4.0; settings-page description
  de-Mac'd. Bundle rebuilt: dist/gui-experimental.cjs 17.48 kB. check (lint+typecheck) and
  7/7 tests pass; pre-commit hook ran green.
- Remotes: origin = OnlyHelion/opencode-dictation (fork), upstream = qonto/opencode-dictation.
  Nothing pushed yet. Hooks enabled (`core.hooksPath = .githooks`).

### Agent-skills setup (this step)

- `gh repo set-default OnlyHelion/opencode-dictation` done; `gh repo view` now resolves to fork.
  Still pass `--repo OnlyHelion/opencode-dictation` explicitly per docs.
- Files written: `docs/agents/issue-tracker.md` (GitHub, fork-pinned),
  `docs/agents/triage-labels.md` (five defaults), `docs/agents/domain.md` (single-context).
- `## Agent skills` block appended to AGENTS.md (line 47).
- Labels on fork: created needs-triage (FBCA04), needs-info (C2E0C6), ready-for-agent
  (1D76DB), ready-for-human (0052CC); wontfix already existed. Verified all five present.
- No CLAUDE.md, no GLOSSARY/CONTEXT legacy files, no docs/adr yet (skills proceed silently).

## User reports

- 2026-12-05 18:58: "Hello. This is using dictation. / One more try, one more try. /
  this is me typing, its pretty slow?" - READ THIS AS DICTATION OUTPUT: the Windows port
  works end-to-end (record -> transcribe -> insert into prompt). Two observations:
  (a) transcription latency feels slow to the user; (b) whisper repetition artifact on
  trailing silence ("One more try, one more try.") - normal whisper behaviour, not a bug.

- 2026-12-05 (post-restart Desktop test): "opencode-dictation Failed -
  ReferenceError: process is not defined" at eval in `oc://renderer/assets/main-C44VjLUd.js`
  (screenshot). Diagnosis: the window/renderer bundle evaluates `dist/gui-experimental.cjs`,
  and my top-level `process.platform` / `process.arch` / `process.env` constants in
  `src/whisper.ts` run at module load. The renderer shim provides `node:` modules (upstream's
  top-level `os.homedir()` works) but NOT the `process` global. Fix: guard with
  `typeof process` and compute lazily; keep main-process-only uses inside functions.
  Fix committed `3d61762` (pushed): `proc` guarded const in whisper.ts; bundle verified -
  top level only mentions process inside `typeof process>"u"?void 0:process`; the two
  `process.platform` reads live in the main-only Ipc handler. Awaiting user Reload retest.

- 2026-12-05 ~19:0x (after Reload): port WORKS end-to-end on Windows; user: "its pretty
  slow?". Bench (8 s TTS wav, large-v3-turbo-q5_0, 32-core box, whisper-cli.exe from
  %LOCALAPPDATA%\opencode-dictation\bin\Release): default threads 7.96 s, -t 8 4.37 s,
  -t 16 2.93 s, -t 32 2.78 s. whisper-cli default is ~4 threads. Fix: transcribe() now
  passes `-t min(cpus, 16)`. Also noted: "One more try, one more try." repetition is
  whisper looping on trailing silence - normal, not a bug. Bench script kept at
  %TEMP%\opencode\dictation-bench.mjs, wav at dictation-bench.wav.

## Next moves (status)

1. DONE `359c536`: setup files committed (docs/agents/*, AGENTS.md block, this ledger).
2. DONE: branch pushed to origin (`windows-support`, tracks origin); plugin registered -
   `"K:\\OpenCode Dictation"` added to `plugins` in
   `C:\Users\tonyc\.config\opencode\opencode.jsonc`.
3. User restarts Desktop, Ctrl+D, live-test mic; first run downloads runtime + model
   (`large-v3-turbo-q5_0`, ~574 MB) behind confirm dialogs. Electron mic permission on
   Windows is the one untested unknown.
