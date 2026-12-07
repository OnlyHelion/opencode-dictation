# Ledger: whisper.cpp live-dictation performance research (web-only, no code changes)

Task: answer 6 questions (thread scaling, flags/builds, runtime dists, model choice,
resident-server+chunking, extras) with primary-source citations. Notes progress file:
`C:\Users\tonyc\AppData\Local\Temp\opencode\opencode-dictation-notes\whisper-perf.md`.
Final deliverable: `K:\OpenCode Dictation\docs\research\whisper-cpp-live-performance.md`.
Master sources downloaded read-only to notes dir `...\opencode-dictation-notes\src\`
(whisper.cpp, cli.cpp, server.cpp, stream.cpp, download-ggml-model.sh) for grep.

Plugin facts (given, ground truth): default model small.en; Windows runtime pinned to
whisper.cpp release tag b5907; live pass = resident whisper-server with
`-m <model> -t <threads> -l <lang> -nt -sns --host 127.0.0.1 --port <p>`; final pass =
fresh whisper-cli `-m -f -l -np -nt -t`; threads=min(cpus,16); chunks HOP_MS=2000,
WINDOW_MS=3000, LIVE_MS=500; RMS gate 0.01; no VAD.

## Release pinning (verified)

- b5907 = nightly 2026-11-20, commit 5eaee0c..., prerelease, 12 assets incl.
  whisper-bin-win-x64.zip (plain CPU, 8.7 MB) and whisper-bin-win-x64-blas.zip (20.9 MB).
  Released 3 days before stable v1.9.6 (2026-11-23); nightly linked from v1.9.6 page.
  Cadence: v1.9.4 (2026-09-11), b5454/v1.9.5 (2026-10-06), b5907/v1.9.6 (2026-11-20/23).
  NOT stale. Releases API saved: tool-output tool_24fd57121001qrOjaRGKRXBpdI.

## Q1 thread scaling (notes written)

- Library default n_threads = min(4, hw) (src/whisper.cpp:6101); ggerganov: app-level
  tuning expected, issues #3194, #3139.
- Measured (peardox, 8C/16T Windows, medium.en, long audio): 1t=5351s ... 15t=767s,
  16t=772s (16 worse). "50% of available" good heuristic.
- Issue #200: 7-thread sweet spot on 3700X and M1 Pro (memory-bound); 5950X 32t =
  25-40x worse than 16t; aarch64 servers best at 13t/48c and 20t/80c.
- Issue #89 (saved full text: tool-output tool_24fd6468c001Jb8518uV7NUFZM): Ryzen
  4500U medium.en 8t=39,619ms vs 6t=19,673ms encode (2x worse); i7-11800H tiny 4t
  BLAS=1407ms vs non-BLAS=733ms; M1 Pro small 1t=2605/4t=884/8t=685ms.
- GAP flagged: no primary source for 1-3s clip thread sweeps.

## Q2 flags/defaults (gathered, NOT yet appended to notes)

Source-verified from master (raw URLs github.com/ggml-org/whisper.cpp master):

- Flash attention default ON: src/whisper.cpp:3724, cli.cpp:80, server.cpp:106.
  Default-on since PR #3441 (Sept 2025). Fix #4127 (merged Oct 2026, IN b5907):
  FA no longer attends to padded K/V (WER measured in PR). Open PR #3941 describes
  resident-server hazard: residual padded K/V makes output depend on request history.
- whisper-cli default = BEAM SEARCH beam_size=5 (cli.cpp:46,1236 strategy=beam if
  beam_size>1). Server default = GREEDY best_of=2 (server.cpp:81-82,932).
  => Plugin's live chunks already greedy/best_of=2; its FINAL whisper-cli pass runs
  5-beam beam search (plugin passes no -bs/-bo). Concrete optimization candidate:
  final pass `-bs 1` or match server settings.
- no_context=true is library+server default (src/whisper.cpp:6107, server.cpp:109);
  history: PR #3482 (ggerganov, Oct 2025) changed server from cross-request context
  carryover to no_context (judged a bug).
- suppress_nst default false => plugin's -sns is non-default (hallucination guard).
- Server stateless per request: whisper_full_parallel, fresh wparams per request
  (server.cpp:731/1004/1211); model loaded once at startup. Per-request form fields
  can override best_of, beam_size, prompt, carry_initial_prompt, suppress_non_speech, vad.
- VAD built-in: --vad (Silero), flags -vt/-vspd/-vsd/-vmsd/-vp/-vo. v1.9.6 fixes
  #4158 (server VAD language), #4122 (clear VAD state). --carry-initial-prompt exists.
- -ac/--audio-ctx: PR #2184 ~3x faster short-audio encoding (whisper pads every clip
  to 30s). Issue #1855 (dscripka): scaled audio_ctx ~3.4x speedup on short clips,
  WER unchanged (20.06 -> 19.2); ggerganov uses partial audio_ctx on RPi; FIXED small
  audio_ctx badly worsens WER (43% vs 20%) - scale with clip length, don't fix small.
- -np = --no-prints (output hygiene only, no perf effect). cli.cpp:192.
- HF repo hosts pre-quantized models incl. small.en-q5_1, small-q8_0, medium-q5_0,
  tiny/base-q5_1/q8_0, large-v2/v3 (-q5_0): models/download-ggml-model.sh model list
  (fetched, in notes src dir); https://huggingface.co/ggerganov/whisper.cpp/tree/main.
  HF API tree call 401'd (rate/auth); file list via download script is sufficient.

## Q3 partial (runtime distributions)

- Homebrew formula RENAMED: whisper-cpp -> whisper.cpp
  (https://formulae.brew.sh/formula/whisper.cpp; formula file
  github.com/Homebrew/homebrew-core/blob/.../Formula/w/whisper.cpp.rb). Old JSON API
  404s explained. Installs ~172k (30d) + 70k + 36k. macOS-only formula.
- Windows: release assets already ship plain-CPU and -blas (OpenBLAS) zips; b5907 has
  whisper-bin-win-x64.zip 8.7MB / -blas 20.9MB. MKL: PR #2272 open/unmerged (build
  fix only) - no MKL in releases; treat as unsupported.
- PR #4048 (merged 2026-09-10): Windows-on-ARM release artifacts added (b5128+).

## Q4-Q6 status

- Q4 WER/speed: need OpenAI whisper paper arXiv 2212.04356 tables + reuse #89 data.
- Q5: stream.cpp downloaded, unanalyzed; issue #10 (streaming example); PR #3482
  (server stateless) already found; whisper-stream has optional -kc context carryover.
- Q6: synthesis pending.

## Other useful finds (from last search, saved: tool-output tool_24fd8bcb600155pw2us936KLpZ)

- PR #659 (OPEN, unmerged): condition-variable threading instead of spinlocks, ~50%
  less power, ~25% slower at full utilization. Not usable from pinned release.
- PR #3905 (merged 2026-09-18): ANEForge encoder backend, ~2x CoreML encoder speed,
  ~5x lower energy, same transcripts (M-series). macOS-only, post-b5907? (merged
  2026-09-18, b5907 is 2026-11-20 nightly so likely IN b5907 - verify if cited).
- PR #3822 log shows current defaults in wild: "5 beams + best of 5" for cli with
  beam; server greedy best_of=2.
- CUDA release assets exist (whisper-bin-win-cuda-13.4.0-arm64.zip etc.); RTX Spark
  small.en jfk.wav: CPU 4569ms vs CUDA 990ms total (PR #4048 logs) - GPU context.

## Q2 DONE (appended to notes file). Concrete sources relied on:

- cli.cpp defaults: beam_size=5 (L46), audio_ctx=0 (L47), no_prints (L72/192/275),
  no_fallback (L181), max_context (L43/165), -ac flag (L169/253).
- server.cpp: best_of=2 (L81-82), greedy (L932), no_context=true (L109), model load
  once (L731/1004/1211), per-request wparams.
- src/whisper.cpp: flash_attn default true (L3724), no_context default (L6107),
  n_threads=min(4,hw) (L6101).
- PRs: #3441 FA default-on (Sept 2025); #4127 FA padded-K/V fix (merged Oct 2026, in
  b5907); #3941 OPEN padded-K/V mask (resident-server hazard); #3482 server
  no_context (ggerganov Oct 2025); #2184 audio_ctx ~3x short audio; #1855 audio_ctx
  3.4x + WER 20.06->19.2, ggerganov fixed-small-audio_ctx WER 43% caveat; #3905
  ANEForge merged 2026-09-18; #4048 WoA release artifacts merged 2026-09-10; #659
  OPEN condvar threading; #2272 OPEN MKL build fix; #3822 log "5 beams + best of 5".
- models/download-ggml-model.sh (fetched to notes src/): prebuilt quant list incl.
  small.en-q5_1, small.en-q8_0, small-q5_1, medium.en-q5_0, tiny/base-q5_1/q8_0.
- models/README.md: 3 ways to get ggml models; HF ggerganov/whisper.cpp tree main.
- Homebrew rename: formulae.brew.sh/formula/whisper.cpp (was whisper-cpp).

## Q3-Q6 DONE (appended to notes). New key facts:

- ONLY nightly b#### tags ship release binaries; v1.9.4/5/6 stable tags have EMPTY
  asset lists (releases API). b5907 asset list verified (12 items; plain win-x64
  8.7MB, blas win-x64 20.9MB, CUDA 417-730MB, ubuntu, arm64, Win32, xcframework).
- release.yml L123: win x64 built with -DGGML_CPU_ALL_VARIANTS=ON (runtime ISA dispatch).
- Paper Table 8 (greedy, arXiv 2212.04356, saved tool_24fd9aa08001yWQErOCzDG8HMg
  lines 2459-2684): small.en vs base.en vs tiny.en vs medium.en WER rows extracted;
  small.en = knee for English (CV 13.1 vs base.en 19.0; medium.en marginal gain,
  3.1x params). Table 1 params: 39M/74M/244M/769M/1550M.
- #89 columns are Load|Encode (corrected). 4500U medium.en 8t encode 39,619 vs 6t
  19,673 (~2x worse oversubscribed). i7-11800H tiny BLAS 4t 1407 vs non-BLAS 733
  (BLAS ~2x slower on tiny). M1 Pro small encode 1t=2605/4t=884/8t=685.
- FA: PR #3441 (merged 2025-09-30) flipped default true, body has NO CPU discussion;
  PR #2152 (ggerganov May 2024): "On the CPU, enabling FA will likely degrade the
  performance" (predates kernel improvements + #4127 fix). -nfa exists on cli
  (cli.cpp:210) AND server (server.cpp:245) => A/B candidate.
- SERVER EXPOSES -ac/--audio-ctx (server.cpp:83/149/219) AND per-request audio_ctx
  form field (server.cpp:515-517) => scaled audio_ctx works on the live path with no
  code change. Also per-request: best_of, beam_size, prompt, carry_initial_prompt,
  suppress_non_speech, vad, temperature.
- single_segment NOT exposed via cli/server flags (stream.cpp only) - limitation.
- stream.cpp: step/length/keep sliding window, keep_ms overlap for word boundaries,
  -kc prompt carryover, VAD mode when step<=0. Issue #10 = origin.
- Quantization: PR #540 (merged 2023-04-30) Q4/Q5/Q8; #2152 GPU tables show q5 ~=
  f16 or slower on GPU; #2877 synthetic CPU matmul Q8_0 fastest big matrices.
  GAP: no primary end-to-end CPU WER-vs-quant table - flagged.
- GAPS flagged: no 1-3s chunk thread sweep; no best_of 2-vs-1 measurement; no CPU
  quant end-to-end bench; no whisper-specific threadpool-idle-spin number; exact PR
  for server best_of=2 unpinned.

## Decisions

- Cite raw source URLs + line numbers; separate measured numbers from opinions.
- b5907 current; no staleness remediation needed.
- Final pass beam-search mismatch (cli default 5-beam vs server greedy best_of=2)
  is a headline finding for the plugin.
- Ledger file created per agent-guard compaction instruction (task said no other repo
  file changes; this is a process artifact, flag in final summary).

## Implementation (2026-12-07, after user decision)

Decision: user DROPPED rec #1 (final pass keeps its 5-beam beam search - accuracy of
the final text wins over final-pass latency) and approved recs #2 + #3.

Changed (pre-checks: npm run test 52/52, npm run check clean, npm run bundle rebuilt):

- src/whisper.ts: whisperThreads() now caps at PHYSICAL cores, then at THREAD_CAP=16.
  detectPhysicalCores(): macOS `sysctl -n hw.physicalcpu`; Windows one-shot PowerShell
  CIM query summed over sockets. Tried once per process; ~1.9 s cold on the first call
  (measured), 0 ms cached; failure falls back to logical cores (old behaviour). Exported
  clampThreads() and audioCtxForSamples() for tests. Final pass (transcribe) adds
  `-ac <units>` when the trimmed clip is under 30 s, from trimmed.keptSamples.
- src/wav.ts: wavSampleCount() (canonical 44-byte header), feeds the chunk audio_ctx.
- src/server.ts: transcribeChunkServer sends a per-request `audio_ctx` form field
  (upstream-verified: server.cpp has_file("audio_ctx") + std::stof; servers without the
  field ignore it). buildMultipartBody takes optional text fields appended AFTER the wav
  part (keeps the existing test's exact layout); inferViaFetch/inferViaHttp pass fields
  through. EnsureOptions.threads comment updated.
- audio_ctx units VERIFIED against master 2026-12-07: 1 unit = 20 ms (320 samples at
  16 kHz); 30 s window = 1500 = model n_audio_ctx; whisper_full EXITS -5 if audio_ctx
  exceeds the model max (whisper.cpp:7143) and asserts n_frames <= n_audio_ctx*2
  (whisper.cpp:9223). So >= 30 s omits the flag; values round UP (a fixed small value
  is the #1855 WER-43% failure mode). Research doc rec #3's "≈ window ms" phrasing was
  wrong by 10x and has been corrected in docs/research/whisper-cpp-live-performance.md.
- Tests added: audioCtxForSamples (units, round-up, cap omission), clampThreads,
  wavSampleCount, multipart text-field layout.

Probe on the maintainer's Windows box (16 physical / 32 logical, verified by direct CIM
query): whisperThreads()=16 via detection (same width as before on THIS machine; the
change bites on 8C/16T-class boxes: 16 -> 8), first call ~1.9 s cold / 0 ms cached,
audioCtx(3 s chunk)=150, audioCtx(60 s)=undefined.

Known trade-off accepted: the ~1.9 s detection lands inside the first prewarm of a
Desktop session (fire-and-forget; first server readiness is already dominated by model
load). Eager async detection at plugin load would remove it but adds side effects at
import; not done.

Status: pre-check OK, awaiting user hand-check in Desktop (live dictation + final pass
quality, thread width, idle CPU). NOT committed yet.

## Hand-check found a REGRESSION: -ac duplicates short clips (2026-12-07)

User hand-check: quality fine EXCEPT ghost repeats ("Looks to be fine for me." x2 etc.)
and a concrete repro: recordings of 0-2 s duplicate their text.

Local repro built on the user's machine (throwaway files `_tts.ps1`, `_repro_prep.mjs`,
`_repro_run.mjs`, `_repro_*`, `_check_result.txt` in repo root - DELETE before commit):

- Clips: Windows System.Speech TTS (22050 Hz) -> resample to 16 kHz mono -> plugin's
  trimTrailingSilence(0.01, 4800) exactly like transcribe(). Model: small.en at
  %USERPROFILE%\.local\share\whisper-cpp\ggml-small.en.bin. Binary: the pinned managed
  build %LOCALAPPDATA%\opencode-dictation\bin\Release\whisper-cli.exe (b5907).
- Flags: the plugin's exact final-pass set `-m -f -l en -np -nt -t 16`, old vs old+`-ac N`.
- Results (_check_result.txt):
  - fine6 kept 1958ms ac=98: old "Looks to be fine for me." -> NEW DUPLICATED x2.
  - fine1 kept 881ms ac=45: old "Fine" -> NEW "fine" x11.
  - trans ac=135, yes ac=47, control ac=173: old == new (no dup, no change).
  - So -ac on short clips (~<2-3 s) triggers repetition hallucination with small.en;
    upstream's "WER unchanged" (#1855, longer clips) does not hold here. This is the
    ghost repeat, and it is caused by rec #3, not pre-existing.

DECISION: revert rec #3 (audio_ctx) completely; KEEP rec #2 (physical-core thread cap).
Revert edits applied (all audio_ctx code removed again):

- src/whisper.ts: audioCtxForSamples, SAMPLES_PER_AUDIO_CTX, AUDIO_CTX_FULL_WINDOW, the
  `-ac` push in transcribe() - deleted. Thread-cap code untouched.
- src/server.ts: audio_ctx field, `fields` params on buildMultipartBody/inferViaFetch/
  inferViaHttp, audioCtxForSamples+wavSampleCount imports - deleted (multipart back to
  wav-only). Remaining diff is the threads-comment tweak only (git diff --stat: 3 +-).
- src/wav.ts: wavSampleCount deleted (file back to HEAD; no diff).
- Tests: audioCtxForSamples test, wavSampleCount test, multipart-fields test deleted;
  clampThreads test kept (test/wav.test.ts + test/server.test.ts back to HEAD).

REVERT COMPLETED + verified (2026-12-07):

- git grep audio_ctx/audioCtx/wavSampleCount over src+test: zero hits.
- npm run test 49/49 pass (was 52; the 3 audio_ctx tests removed). npm run check clean
  (after fmt:fix on the ledger). npm run bundle rebuilt: dist has 0 audio_ctx hits.
- Research doc rec #3 got a post-script: local A/B regression, decision not to adopt
  for short clips, revisit gate (>= 5 s clips + re-run A/B).
- All throwaway files deleted (_tts*, _repro_*, _check_result.txt); git status clean
  except: M dist/gui-experimental.cjs, M src/server.ts, M src/whisper.ts,
  M test/whisper.test.ts, ?? docs/ledgers/whisper-perf.md, ?? docs/research/.

Working tree now = thread-cap change ONLY (rec #2) + docs.

USER HAND-CHECK PASSED (2026-12-07, after Desktop restart on the reverted bundle):
dictated ~10 s plus deliberate 1 s / 2 s / 3 s spurts - "Seem there is no more ghosting
on short spurts". Ghost repeat was entirely the -ac regression; gone with the revert.
No output-level collapse needed for now (option remains if pause-echo ghosts ever show
on longer real-speech recordings).

Committed: thread cap (rec #2) + research doc + this ledger + rebuilt dist.
