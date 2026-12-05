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

- 2026-12-05 20:18: user's turbo read-aloud test. Script read vs text received:
  script "I said check in it - not chicken in it..." -> received "I said, check in, in it.
  Not chicken, in it." (doubled "in" - likely their hesitation while reading, or seam);
  "July third, twenty twenty-six, forty-two" -> "July 3rd, 2026, 42" (whisper NORMALIZED
  spelled numbers to digits - good behavior); "jumps over the lazy dog" -> "jumped over
  the lace dog" (two mishears, or how it was said); "we will find out tomorrow" ->
  "you'll find out tomorrow". User verdict, quoted: "Live dication looks as bad as small
  but it cleaned up fine after" - i.e. turbo LIVE DRAFT quality ~= small.en live draft,
  but the FINAL PASS cleaned it up. Expectation gap to address: chunk isolation (~3 s
  windows, no cross-seam context) affects both models similarly; the final pass is where
  turbo's accuracy actually lands. Next: read the new info-level log lines to verify
  server path + per-chunk timings (first verification of Phase 2 routing).

- 2026-12-05 20:14/20:15: user: "I dont really remember what i said so you should just
  make one for me to read" - the turbo test's spoken content is unrecoverable. Log check:
  ZERO "chunk via" / "Transcribed " lines in opencode.log - their test ran under the
  debug-level build (filtered out); the info-level build (b483dbe, 20:14) postdates it,
  so past tests are unverifiable from logs. Composed a read-aloud passage stressing the
  "check in it"/"chicken" mishearing + numbers/dates + a 3 s mid-pause (silence gating);
  told user to Reload once (ensure new bundle) then dictate it. Awaiting the new test.

- 2026-12-05 20:13: user: "did one and you can do 2" - option 1 DONE by user (model
  switched to large-v3-turbo-q5_0 via the dropdown, their saved setting), option 2
  APPROVED for me: bump the chunk-path log lines debug->info with per-chunk timing so the
  next test verifiably shows "chunk via server in X ms" / "chunk via cli (reason)". Doing
  it myself (two-line change, not agent work). After the change: gate, commit, push, and
  user dictates once more so I can read the log lines and report real per-chunk timings.

- 2026-12-05 20:06: user: "with live dictation it wrote chicken it or something like
  that" - refines the 20:03 report: the misrecognition was "chicken it" (user had said
  "check in it"). Analysis for user: this is whisper's own acoustic mishearing (fast
  "check-in-it" -> "chicken it"), NOT the chunk plumbing - dedupeChunk can only drop
  repeated words, it can never morph one word into another. Live mode makes it likelier:
  each chunk has ~3 s of isolated context; the full-file final pass usually repairs edge
  errors but small.en can miss too. Whether the final text kept "chicken it" is still
  unconfirmed - do NOT re-ask (user answered partially). Recommendation offered: switch
  model to large-v3-turbo-q5_0 via the dropdown (resident server makes turbo chunks ~1 s
  instead of ~3 s, so the accuracy/speed trade shifted); plus optional bump of the
  "chunk via server/cli" log lines debug->info so the next test is verifiable. Awaiting
  user decision; no code changed yet.

- 2026-12-05 20:03: user testing Phase 2 live dictation (message itself is dictation
  output): "All right, let's try it. I'm speaking again, checking it. And I mean, it's all
  right. It wrote check in there, which isn't right. I said check in it. We'll see if that
  stays in after the. After the pass that it is at the end. Yeah, all right."
  Reading: overall OK; one word error observed - whisper wrote "check in" where the user
  said "check in it"/"checking it"; user is watching whether the FINAL pass repairs it
  (this message appears to be post-final text: "checking it" at the top is correct, but
  "the pass that it is at the end" is garbled - small.en accuracy on real conversational
  speech, not necessarily a plumbing bug). NOT a rejection; no action demanded. Possible
  follow-ups to offer: model swap to turbo/medium via dropdown for accuracy; seam-drop
  risk of dedupeChunk is covered by the final pass by design.

- 2026-12-05 19:31: user: "OK plan is this: You will supervise agents working in serial.
  It will be a toggle in the settings called \"Live dictation\" (img1 as ref)" + screenshot
  of the "Send automatically" settings row (toggle switch on the right). DECISION: Phase 1
  live dictation approved. Constraints: (a) I supervise subagents SERIALLY - one at a
  time, never two in this worktree at once; (b) feature is a Settings -> Dictation toggle
  named "Live dictation", styled like the "Send automatically" row (ui.Toggle); (c) off by
  default so current batch behavior is unchanged for everyone else.

- 2026-12-05 ~20:2x: serial agent chain progress. Spec written to
  %TEMP%\opencode\opencode-dictation-notes\live-dictation-spec.md (architecture fixed:
  PCM tap via ScriptProcessorNode, 3 s window / 2 s hop chunks, silence-gated, serial
  transcribe queue in main via new transcribeChunk Ipc, window-side draft + dedupeChunk,
  composer.setText(baseline+draft) live, final full-file pass replaces draft).
  Step 1 DONE commit 3215b1a: liveDictation schema+default false, toggle row under
  "Send automatically" (ui.Switch), README row. Step 2 DONE commit 27908dd: src/chunks.ts
  (resample, dedupeChunk, HOP_MS/WINDOW_MS), recorder.ts chunk() PCM tap, test/chunks.test.ts
  12 tests (19 total pass). Supervisor review notes: cursor gated on real sample arrival so
  no unbounded drift; late calls widen overlap or skip (final pass covers); blocks array
  holds full-recording PCM (worst case ~115 MB at 600 s cap, freed on stop) - accepted v1.
  Step 3 RUNNING (ses_db8813cddffebtWfvoDYjaEm5g): gui.tsx + Ipc wiring.

- 2026-12-05 ~19:5x: user: "yes send agents to do that" -> PHASE 2 APPROVED: resident
  whisper-server.exe for live dictation (kills the ~1-2 s per-chunk process start + model
  reload; hop may shrink). Serial agent chain again; supervisor verifies the server binary
  empirically first and writes the spec. Constraints carried over: toggle off = unchanged;
  graceful fallback to per-chunk whisper-cli if the server path fails; no new downloads
  (whisper-server.exe already ships inside the checksum-verified runtime zip; macOS brew
  ships it too per research).

- 2026-12-05 19:44: user hand-check of live dictation (supersedes "AWAITING USER
  HAND-CHECK" above - basic flow USER-CONFIRMED working): "Okay, this is me trying out the
  live dictation. It's working fine so far. I'm going to be quiet now for a couple of
  seconds. Yeah, there we have some things. Although I did kinda sigh and I did do a little
  chuckle kind of thing. So I guess it technically Even in the silence. Question is, can we
  make it faster? Now, after I turned it off, it looks like it's removed the sigh and the
  chuckle that I did. It happened between seconds and yeah. Interesting."
  Observations: (a) sigh/chuckle DID produce live text during "silence" (they pass the
  0.01 RMS gate - audible non-speech); (b) the final full-file pass REMOVED them - the
  replace-draft design working as intended; explanation for user: truncated near-silent
  chunk audio makes whisper hallucinate, the full pass has real context and doesn't.
  (c) OPEN QUESTION from user: "can we make it faster?" -> answer is Phase 2: resident
  whisper-server.exe (already inside the checksum-verified runtime zip we download) removes
  the ~1-2 s per-chunk process start + model reload; then hops can shrink. Not approved to
  build yet - proposed, awaiting user go-ahead.

- 2026-12-05 ~20:1x: supervisor verified whisper-server.exe EMPIRICALLY before specing
  Phase 2 (script %TEMP%\opencode\server-probe.mjs): binary present in the runtime
  Release dir; ready ~570 ms (GET / -> 200); POST /inference multipart field `file` ->
  200 JSON {text} with leading space + trailing newline (TRIM); warm ~530 ms for 8.1 s
  audio at -t 16 (3 s chunk should be ~300-400 ms vs ~2-3 s via CLI spawn); -t defaults
  to 4 so MUST pass min(cpus,16); -sns accepted (may cut sigh/chuckle hallucinations);
  --vad needs separate VAD model - skipped (window RMS gating stays). Phase 2 spec:
  %TEMP%\opencode\opencode-dictation-notes\phase2-server-spec.md. Serial steps: Step 4
  = src/server.ts lifecycle + tests (owns server.ts, whisper.ts, test/server.test.ts);
  Step 5 = gui.tsx Ipc wiring (startChunkServer/stopChunkServer, CLI fallback, poison).
  Timing constants unchanged this phase. No new downloads/deps. User approved: "yes send
  agents to do that" (19:5x, logged in User reports above).

- 2026-12-05 ~20:3x: Step 4 DONE, commit 8c897d4 (pushed, hook gate green). New
  src/server.ts: findWhisperServer (via new whisper.ts findWhisperBinary), ensureChunkServer
  (single slot keyed model+language, ephemeral free port, readiness poll GET / 250ms/30s
  deadline, DiedDuringStartup -> one fresh-port retry, log ring buffer 64 KB),
  transcribeChunkServer (fetch primary + manual node:http multipart fallback, 30 s timeout,
  parse {text} + TRIM, any failure -> killSlot + poison), stopChunkServer (kill + poison
  reset), ChunkServerUnavailable, 120 s idle auto-stop (unref'd), slot-generation guard
  against stop-mid-start. whisper.ts: exported IS_WINDOWS, findWhisperBinary(binary),
  whisperThreads(); transcribe() behavior identical. test/server.test.ts: 5 new (24 total
  pass; poison via bogus-binary ENOENT, no real binary needed). Node v26.12.1: fetch/
  FormData/Blob present. Supervisor review: clean. Step 5 RUNNING
  (ses_db8717c73ffevWq4vcm5iQsH58): gui.tsx Ipc wiring (startChunkServer/stopChunkServer,
  transcribeChunk server->CLI fallback, warm-up at session start, stop at endLive/discard).

- 2026-12-05 ~20:5x: Step 5 DONE, commit 6732475 (pushed, gate re-run by supervisor:
  check OK, 24 tests, bundle 28.06 kB). gui.tsx: startChunkServer/stopChunkServer Ipc
  (both Boolean, never throw); transcribeChunk resolves once then server->CLI fallback
  (transcribeViaCli extracted; final pass byte-identical); window warms server
  fire-and-forget at LiveSession start, stops it in endLive()/discard(). SUPERVISOR FIX
  on top of the agent's diff: removed the stopServer() call from the chunk-failure catch -
  it cleared the poison per chunk, so a persistently broken server would stall the serial
  queue on every chunk (worst case 30 s readiness timeout each). Now the poison holds for
  the session (server.ts already kills the slot on failure); endLive/discard reset it.
  Agent's observation that prompted the fix is recorded in
  %TEMP%\opencode\opencode-dictation-notes\step5-gui.md. PHASE 2 COMPLETE pending user
  hand-check: Reload Desktop, Live dictation ON, Ctrl+D - expect first text ~2-4 s in
  (model load) then updates every ~2 s with <1 s lag. Pre-check OK, awaiting user.

- 2026-12-05 ~20:4x: Step 3 DONE, commit cb7bdd1 (pushed). gui.tsx only; whisper.ts
  untouched. transcribeChunk Ipc (shared TranscribeInput struct + runTranscribe helper in
  main, debug log labels final/chunk). LiveSession in setup(): baseline=composer.text() at
  start, 500 ms tick, skips while busy (hop not consumed), dedupeChunk folds results,
  composer.setText(baseline+draft) live; finish() ends live first (done flag blocks late
  writes), ALWAYS runs full-file final pass, replaces draft via setText on the captured
  composer; empty final keeps non-empty draft; autoSend untouched; discard/onCleanup clear
  timer+state. Verified SDK: text()/insert()/setText() all exist in 2.2.5 host-apis.d.ts.
  Error choice: toast once per recording, keep going. Supervisor gate re-run: check OK,
  19 tests pass, bundle 22.36 kB. v1 limitation documented in code: setText overwrites
  mid-dictation user edits. AWAITING USER HAND-CHECK: Reload Desktop, Settings -> Dictation
  -> toggle "Live dictation" ON, Ctrl+D, speak - expect text to appear while talking and
  be replaced by the final pass on release. Pre-check OK, awaiting user.

- 2026-12-05 19:27: user: "\"One more try, one more try...\" that was me talking not a
  hallucination". REJECTS the earlier explanation (entries below at 18:58 and ~19:0x) that
  the repetition was a whisper silence/hallucination artifact: the user actually said it,
  so the transcript was faithful. The transcript at 18:58 contained no artifact at all.
  The silence-hallucination caveat for chunked live dictation still stands as a research
  finding, but it was NOT demonstrated in this user's session.

- 2026-12-05 18:58: "Hello. This is using dictation. / One more try, one more try. /
  this is me typing, its pretty slow?" - READ THIS AS DICTATION OUTPUT: the Windows port
  works end-to-end (record -> transcribe -> insert into prompt). Two observations:
  (a) transcription latency feels slow to the user; (b) whisper repetition artifact on
  trailing silence ("One more try, one more try.") - normal whisper behaviour, not a bug.
  [b) REJECTED by user at 19:27 - it was real speech, not an artifact.]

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
  whisper looping on trailing silence - normal, not a bug. [REJECTED by user at 19:27 -
  they said it; transcript was faithful.] Bench script kept at
  %TEMP%\opencode\dictation-bench.mjs, wav at dictation-bench.wav.

- 2026-12-05 ~19:1x: user decision "Id like to test small" -> test `small.en` (already
  downloaded: ggml-small.en.bin 465 MB in ~/.local/share/whisper-cpp). Bench on 8 s TTS
  wav, -t 16: base.en 0.35 s, small.en 0.89 s, turbo-q5_0 2.96 s, all three perfect on
  clean TTS. Win+H comparison discussed: streaming beats batch on latency; plugin's edge
  is privacy/push-to-talk/composer insert.

- 2026-12-05 19:06: user: "It opened Hugging Face when I clicked Apply. Is that because
  it's not installed or is it because that's just what it's coded to do?" Answer: coded
  that way - the Model row's description contains a Hugging Face anchor wired to
  system.openExternal (settings-page.tsx ~line 156-166); it is a browse affordance, not
  an install-state signal. small.en is already on disk. Caveat told to user: if the click
  landed on the link instead of Apply, the setting was never saved - retype and Apply.

- 2026-12-05 ~19:1x: user asked for a dropdown for Model "with the option of typing in
  your own". Installed SDK is 2.2.5: its `Ui` has NO `Select` (saved SDK docs were newer
  than the package - same trap as the SettingsLayout comment). Used `ui.Menu` with
  `trigger: "button"` instead: presets tiny.en/base.en/small.en/
  large-v3-turbo-q5_0/medium.en + separator + "Custom…" which reveals the free-text field.
  ModelRow in settings-page.tsx; custom mode also initializes when the saved value is not
  a preset. Lint/typecheck/test/bundle green.

- 2026-12-05 ~19:2x: user screenshots: host's native select (img1/img3: chevron field,
  checkmarked list) vs my ui.Menu trigger (img2/img4: plain button, no check). Fix:
  feature-detect `ui.Select` on the runtime ui object at render time (types are 2.2.5 and
  lack it; runtime comes from the Desktop app). Native select when present, Menu fallback
  otherwise. Commit after this line.

- 2026-12-05 ~19:3x: user on the reloaded settings page: "looks good" - the native
  ui.Select path renders (chevron field + checkmarked list). UI work accepted.
  Still open: DEFAULT_MODEL is large-v3-turbo-q5_0; user has not said whether to flip the
  fork's default to small.en (asked twice, no answer yet - do not ask a third time, just
  note it).

- 2026-12-05 ~19:4x: user decision: "I think i can settle on small right now for the
  port." -> flip DEFAULT_MODEL to small.en (supersedes the open item above). Watch:
  MODEL_SHA256 in whisper.ts is keyed by DEFAULT_MODEL and holds turbo's hash; re-key it
  to the literal "large-v3-turbo-q5_0" and pin small.en's sha256 from the HF API.
  Second request: investigate LIVE dictation (transcribe while speaking) via a subagent,
  notes at %TEMP%\opencode\opencode-dictation-notes\live-dictation.md.

- 2026-12-05 ~20:0x: live-dictation subagent finished. Notes:
  %TEMP%\opencode\opencode-dictation-notes\live-dictation.md (17.6 KB, sections 0-4).
  Findings: no true streaming in whisper.cpp; whisper-stream is a "quick-n-dirty" PoC that
  grabs the mic via SDL2 (conflicts with our recorder). Correction: the pinned
  whisper-bin-x64.zip (b5907) DOES ship whisper-stream.exe, whisper-server.exe,
  whisper-vad-speech-segments.exe + SDL2.dll - so a resident whisper-server.exe needs no
  new binary/build. Recommendation: Phase 1 = chunked-incremental (overlapping ~3 s chunks
  via recorder.ts, background queue in main reusing transcribe(), composer insert()+setText()
  for confirmed/pending UX; medium effort, zero new binaries). Phase 2 = resident
  whisper-server.exe only if per-chunk model-reload latency bites. Vosk/faster-whisper =
  large effort, not warranted. Key caveat: repetition/silence hallucination artifact must be
  gated (skip sub-threshold chunks, -sns, drop repeated phrases) or live feels worse than
  batch. Honest note: small.en batch is already near-live for short dictations; chunking
  mainly helps long monologues. Presented to user; decision pending - do not implement yet.

## Next moves (status)

1. DONE `359c536`: setup files committed (docs/agents/*, AGENTS.md block, this ledger).
2. DONE: branch pushed to origin (`windows-support`, tracks origin); plugin registered -
   `"K:\\OpenCode Dictation"` added to `plugins` in
   `C:\Users\tonyc\.config\opencode\opencode.jsonc`.
3. User restarts Desktop, Ctrl+D, live-test mic; first run downloads runtime + model
   (`large-v3-turbo-q5_0`, ~574 MB) behind confirm dialogs. Electron mic permission on
   Windows is the one untested unknown.
