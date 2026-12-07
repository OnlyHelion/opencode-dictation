# Ledger: Windows port + live dictation

Finished entries (initial port through Phase 2 step 5, 2026-12-05):
`docs/ledgers/archive/windows-port-archive-2026-12-05.md` (frozen snapshot; grep it,
don't expect it to grow).
Completed user reports and their resolutions, 2026-12-05 ~20:28-21:5x:
`docs/ledgers/archive/windows-port-reports-2026-12-05.md` (frozen; grep it).

Policy (2026-12-06): ledgers record SUMMARIES only - never the user's messages verbatim.
Existing verbatim quotes were scrubbed from this file and both archives.

> Finished entries (State as of 2026-12-05 + user reports through 2026-12-06):
> `docs/ledgers/archive/windows-port-archive-2026-12-07.md` (frozen; grep it).

- 2026-12-07: filed qonto/opencode-dictation#3 (DRAFT) as a successor/optional PR to #2.
  Branch `windows-live-dictation-v2` (fork origin) = PR #2 head `6fad55c` + curated delta
  from fork main: `f5d2a67` (mic picker, trailing-silence trim w/ 300 ms pad, m:ss
  Listening pill, physical-core thread cap, .gitattributes LF, docs/debugging.md,
  docs/research/whisper-cpp-live-performance.md, version 0.4.2, rebuilt dist) and
  `dc1dbc5` (README Input device row, found by standards review). Same curation policy
  as #2: no docs/ledgers, no docs/agents, README install line -> qonto, fork-only
  AGENTS.md "Agent skills" section stripped. Both commits DCO signed-off. Gates green
  (oxlint 0/0, oxfmt, tsc, 49/49 tests, bundle reproduces dist). No OnlyHelion refs in
  tree. Standards review (delta only): zero hard violations; six judgement calls left
  unfixed (notes: %TEMP%\opencode\dictation-pr-notes\standards-review-v2.md) - notable:
  SOUND_LEVEL is an RMS gate but trimTrailingSilence compares peak; duplicated Select
  cast in settings-page.tsx. PR #3 body flags macOS as preserved-but-untested and says
  to close #2 in favour of #3 if merged.

## Next moves (status)

1. PR #2 still OPEN (awaiting review, dormant repo). PR #3 is the draft successor the
   user prefers; do not update #2 unless asked. If #3 gets merged, close #2.
2. If the user wants better live-draft quality: propose WINDOW_MS overlap increase
   (e.g. 4000 window / 2000 hop) - one constant + gate + commit. Deferred until asked.
3. Optional follow-up if #3 gets traction: address the six review judgement calls
   (threshold naming, SelectOrMenu helper, mic-choice type, recorder dedupe,
   resolveInputDeviceId validation, WAV knowledge consolidation).
4. Nothing else pending. Do not start unrequested work. Do NOT attempt the DOM
   injection for the question-dialog dictation gap - the user chose the upstream route
   (#68580); the workaround stands until it lands.
