# Ledger: Windows port + live dictation

Finished entries (initial port through Phase 2 step 5, 2026-12-05):
`docs/ledgers/archive/windows-port-archive-2026-12-05.md` (frozen snapshot; grep it,
don't expect it to grow).

## State as of 2026-12-05 ~20:25

- Branch `windows-support`, everything pushed. Last code commit `b483dbe` (info-level
  chunk logging + ledger).
- Windows port complete: runtime auto-download (pinned b5907 zip, sha256-verified),
  whisper-cli `-t min(cpus,16)`, model dropdown (native ui.Select + Menu fallback +
  Custom…), `DEFAULT_MODEL` = small.en. User's saved model setting: large-v3-turbo-q5_0
  (they switched it at 20:13).
- Live dictation Phase 1 complete + USER-CONFIRMED (19:44): toggle (default off),
  3 s window / 2 s hop silence-gated chunks, dedupeChunk, composer live draft via
  setText(baseline+draft), final full-file pass always replaces the draft.
- Phase 2 complete + code user-tested (20:18): resident whisper-server.exe chunk path
  (src/server.ts: warm-up at session start, serial queue, CLI fallback, session poison,
  120 s idle auto-kill). Info-level logs since b483dbe: `chunk via server in X ms`,
  `chunk via cli (<reason>)`, `Transcribed final/chunk: N bytes in X ms`.
- 24 tests pass; bundle 28.09 kB; gate green.

## User reports

- 2026-12-05 ~21:5x: user (dictated): "It's a bit fucked, uh, visually. But the
  underlying logic works, as it should, I believe. img4 is how it looked in the
  prototype, dont mind the color thats just a opencode theme difference" + 4 screenshots:
  img1 preset row (clean), img2 custom-no-folder (field+Apply under control row), img3
  custom-with-panel (field+Apply orphaned BELOW the panel), img4 the prototype's variant C
  (control row, panel with highlighted+checked row, right-aligned "saved: ..." line, no
  stray field). Reading: logic confirmed working by user; VISUAL alignment to the
  prototype is the task - notably the custom field+Apply must not dangle below the panel,
  and states should match img4's structure. Colors ignored (theme difference).

- 2026-12-05 ~21:4x: prototype agent delivered K:\OpenCode Dictation\prototype-model-row.html
  (untracked throwaway; 3 variants A single-control / B combobox / C master-detail,
  ?variant= + floating switcher; agent recommends A; notes in
  %TEMP%\opencode\opencode-dictation-notes\model-row-prototypes.md). AWAITING USER PICK
  or mix before any src change.
  RESOLVED 21:47: user picked variant C, with one mandated behavior change (transient
  folder panel); see next report.

- 2026-12-05 ~21:47: user (dictated): "Send an agent to implement option C, but with the
  folder detail box only appearing when having picked browse and chosen a folder. if a
  user doesn't pick one of the options and leaves the option menu. it goes away to how
  it was before clicking browse." + screenshot of prototype variant C. Reading: variant C
  wins; the folder panel must be transient - shown only after a confirmed Browse+folder,
  dismissed (Escape/outside click) back to the pre-Browse row when nothing is picked, and
  closed after a pick with toast+check as confirmation. Agent ses_db808cde3ffeteKzek3jO4FqyL
  implemented; supervisor verifying, gating, committing; prototype to be captured on a
  throwaway branch per the prototype skill afterwards.
  CAPTURED: prototype-model-row.html (all 3 variants) committed on branch
  prototype/model-row-variants and pushed; the file is removed from the windows-support
  working tree (main keeps only the validated decision). Re-open it with
  `git switch prototype/model-row-variants` if ever needed.

- 2026-12-05 ~21:35: user (dictated): "Looks good. with the toast and row length cap.
  But i dont really like how the row is setup when choosing a custom folder. img1 feels
  very clean and img2 seems very haphazardly. Can you send an agent to give me three
  prototypes using the prototype skill. With the aim to improve how this row looks, in
  html." Reading: toast + row cap are USER-CONFIRMED. New task: three throwaway HTML
  prototypes of the Model row's custom-folder state (img1 = clean preset row, img2 =
  current stacked custom state); agent uses the prototype skill; no src changes until the
  user picks a direction.

- 2026-12-05 ~21:27: user (dictated): "Also, when the name of the transcriber module is
  very long, like the turbo one is, the whole row pretty much grows infinitely. So there
  should probably be a stop somewhere where things start getting omitted or truncated."
  Screenshot evidence (21:26): the top dropdown rendered the FULL turbo path and stretched
  the row. Fix in the same commit as the Apply toast: display labels collapse paths to
  their file name via a new pure displayName() helper; the full path stays in the field
  and the saved value.

- 2026-12-05 ~21:3x: user (dictated): "The toast did not come up. And I am not sure if
  it is applied or not. This is me dictating again." Reading: the toast-on-Apply was not
  in the tested build (it was still being implemented when they clicked); the row-pick
  build (987c769) had no Apply toast by design. "Applied or not": the 21:26 screenshot
  already proved the turbo pick applied (check icon + Using note + path in field); the
  redundant Apply changed nothing. Shipping the toast now.
  SHIPPED same commit: toast "Model changed / <file name>" (variant success) on Apply,
  preset pick and row pick, via a notify prop into SettingsView/ModelRow wired to
  ctx.toast in gui.tsx; new pure displayName() helper (+test) collapses saved paths to
  the file name in the top dropdown label so the row stops stretching (full path stays
  in the field and the saved value). Gate: 36 tests, typecheck clean, bundle 32.25 kB.
  USER-CONFIRMED 21:35 ("Looks good. with the toast and row length cap").

- 2026-12-05 ~21:26: user: "Right, this is me trying to use turbo. Don't know if it is
  yet, because there's still no acknowledgement of changing. Maybe there should be like
  a toast. Or some kind of sign that this has changed. When I click apply." + screenshot
  where the inline panel works: check icon on ggml-large-v3-turbo-q5_0.bin, field = full
  path, note "Using ggml-large-v3-turbo-q5_0.bin", top dropdown = full path. Reading: the
  row pick applies and acknowledges (note + check prove turbo IS active right now); the
  gap is Apply - clicking it gives no sign, and saveDraft clears the Using note, erasing
  the last trace of the change. Fix: toast on every model save (Apply, preset, row pick).

- 2026-12-05 ~21:00: user (dictated): "send an agent to fox this, the ui here is a
  mess. this is me dictating I don't know if it applied or not I picked the small one.
  from browse. You tell me if it actually applied or not, cause I did not because I did
  not get a confirmation on that." + screenshot of the Model row: Custom... dropdown,
  field showing "small.en", Apply + Browse... buttons, a floating chevron trigger and
  the folder-list popup open with the three .bin files (base 148 MB, turbo 574 MB,
  small 488 MB). Reading: Browse + folder listing works; the user believes they picked
  small.en from it but got NO confirmation and the field does not show a path, so the
  pick may not have applied/saved. UI is messy (floating trigger, popup placement, no
  pick feedback). Tasks: (1) verify from plugin storage whether the model setting is
  the picked path or an old value and tell the user; (2) agent fixes the UI mess and
  adds a visible confirmation on pick.
  VERDICT 21:05: NOT applied. Evidence: (a) the field would show the full .bin path if
  pickFile had run (setDraft(path) is unconditional) but shows the preset "small.en";
  (b) no persisted settings value with a path exists in opencode.db / db-wal (scanned
  copies for autoSend"/liveDictation"/plugin.opencode-dictation: zero hits; the host
  store is not file-visible) nor in the Desktop leveldb dirs; (c) the popup sat open in
  the screenshot => the click never reached the handler. The plumbing itself works
  (listModels returned the 3 files). Agent ses_db831e25cffeqCOyCmhWoRgNlP launched to
  redesign the pick inline (clickable rows, no floating popup) plus a visible
  "Using <file>" confirmation and draft/value sync.
  AGENT DONE 21:1x (ses_db831e25cffeqCOyCmhWoRgNlP): new src/model-row.ts pure
  helpers (BrowsedFolder, folderBaseName, modelFileLabel, pickConfirmation) + 4 tests;
  ModelRow now renders an inline bordered panel "Models in <folder>" with one
  ui.Button row per .bin file, check icon on the saved one, click -> setDraft + save +
  "Using <name>" note; createEffect syncs draft to props.value (reads only props.value);
  gui.tsx browse returns {folder, files}. Gate re-verified by supervisor: 35 tests,
  typecheck clean, bundle 31.94 kB. Committing now; user to reload and hand-check.

- 2026-12-05 ~20:55: user + toast screenshot: "Could not list the folder / Ipc
  'opencode-dictation.whisper' is unavailable: no method 'listModels'". Mechanism
  confirmed from opencode.log: bundle written 20:54:32 (window hot-reloads to the new
  client), but the server-side plugin instance was still the pre-commit one (loaded at
  the c97da74 commit) whose method set lacked listModels. The NEXT commit's .git/HEAD
  write made the watcher reload the server at 20:56:50 with a NEW run id (2bda513f),
  so the provider now has listModels without any manual restart. Lesson: window-side
  and server-side plugin reloads are decoupled; after a commit that ADDS an Ipc method
  the server self-heals via the watcher, but a click in the gap toasts "no method".
  Mitigation shipped: the listing-failure toast now appends "Restart Desktop if this
  persists." for the gap case.

- 2026-12-05 ~20:5x: user (message itself dictated through the plugin, so voice input
  worked): "Hello, hello, hello. Checking in again. Couldn't open it as we expected, but
  I'm sure you'll be able to find out why now." Reading: the Browse repro ran on the
  diagnostic build (c97da74) and the picker failed again as expected; renderer.log should
  now hold the flattened cause chain. Read it and fix/file accordingly.
  RESOLVED 20:52: renderer.log cause = "Selected attachments exceed the 20 MB limit"
  (i18n key desktop.picker.error.sizeLimit in the Desktop asar). Desktop's desktop.pick
  is attachment-oriented and refuses selected files over 20 MB; EVERY whisper model
  exceeds that (tiny.en 75 MB+), so the native file dialog can never return a model.
  Not fixable plugin-side via pick(). Redesign shipped: Browse... now picks a FOLDER
  (pick({directory:true}), no size limit), then a new main-process Ipc listModels
  (whisper.listModelFiles: .bin files directly in the folder, sorted, with sizes)
  populates a "Model file" dropdown in the custom block; picking saves the path (the
  path model support from c9ea651). Empty folder -> inline note; listing error -> toast
  - console.error(dumpError). Tests +1 (31 pass), bundle 31.29 kB. AWAITING USER:
    reload, Custom..., Browse..., choose the models folder, pick a file, dictate once.

- 2026-12-05 ~20:45: user: "new err toast Popped up. You can check the logs now. There's
  also some weird thing that happened right now where it wasn't listening to my
  microphone for some reason. But restarting it seemed to have worked." Two events:
  (a) the diagnostic Browse repro ran and the new toast appeared (expected - it is the
  diagnostic build; renderer.log should now hold the real defect via console.error);
  (b) NEW, separate symptom: during some dictation the mic was not being listened to
  (no audio captured?), and "restarting it" fixed it - restart target unstated (Desktop
  or the dictation session). Investigate both from renderer.log + opencode.log before
  concluding.
  Diagnosis (20:44-20:50): renderer.log shows the picker console.error at 20:42:05 but
  the cause serialized as "[object Object]" (Electron log is shallow). Two ScriptProcessor
  warnings at 20:42:27/20:42:52 = two record() sessions, yet ZERO [dictation] lines in
  opencode.log = the transcribe Ipc never arrived. Root cause candidate found in OUR code:
  recorder.stop() calls decodeAudioData on the recorded bytes; a mic that delivers nothing
  (device glitch / exclusive-mode hold) yields an empty buffer and decodeAudioData THROWS
  -> finish() (try/finally, no catch) propagates -> toggle() toasts the raw message and
  discards: no live text, no final text, no server log line, next session fine. Matches
  "wasn't listening to my microphone... restarting worked". Fixes shipped: (1) stop()
  returns a header-only silence WAV when the recording is empty or undecodable (console.error
  first), so the final pass runs and the user gets "No speech detected"; (2) new dumpError()
  flattens the err.cause chain to a string for renderer.log (picker catch, final-pass catch,
  toggle catch all log now) so the next Desktop-side IPC defect is readable. Gate: 30 tests,
  bundle 29.60 kB. STILL OPEN: the picker defect itself (needs one more Browse click after
  reload to capture the flattened cause).

- 2026-12-05 ~20:36-20:40: user: "got this error" + toast screenshot "Desktop IPC
  handler failed", then (answering my question) "clicked browse file browser opened up
  went to where models stashed picked one and the error toast appeared". So: Browse ->
  native dialog opened -> file picked -> RPC died. Traced the string in the Desktop
  2.4.5 asar: it is the IPC client's generic error for a handler DEFECT (Die), and our
  browse catch re-notifies it as the toast title (screenshot has title only, no
  description - consistent with our notify). opencode.log has NO dictation/chunk/
  download lines at 20:36, so it is not the transcribe path. The dying chain is
  Desktop-internal: FilesOpenFilePicker -> DesktopFiles.openFilePicker -> after
  showOpenDialog: stat(each picked path) / grant / release. Likely a Desktop bug
  (or an out-of-workspace stat defect). Workaround that works today: type/paste the
  full .bin path into the Custom field (isModelPath accepts it). Websearch: known bug
  family #50153/#50599 (renderer sent undefined picker fields, codec rejected BEFORE
  the dialog) fixed in 2.0.14+/2.2.4 - user is on 2.4.5 and their dialog DID open, so
  this is a DIFFERENT, post-selection defect; the IPC layer hides it on err.cause.
  Fix shipped: browse catch now console.error("[dictation] model picker failed", err,
  err.cause) (renderer console -> Desktop renderer.log) and toasts "Could not pick a
  model file" + "type the path in the field instead" instead of the raw generic
  message. Gate: 30 tests, bundle 29.06 kB. NEXT: user reloads, clicks Browse once
  more, picks a file; read renderer.log for the real defect, then fix precisely.

- 2026-12-05 20:28: user (with screenshot of Settings -> Dictation): "send an agent to do
  one last thing. Change the description text for live dictation to this 'The transcript
  updates as you talk, a final pass cleans it up' and then to add a button option when
  users pick 'custom' to select a file from the file browser" - two small UI changes,
  delegated to ONE subagent (serial supervision; user said "send an agent"): (1) Live
  dictation row description text; (2) when Model = Custom… is picked, offer a button to
  browse for a model file instead of typing the name. Note: the Phase 2 routing proof
  (info-log dictation) is still outstanding; this new task takes priority per the user.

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

- 2026-12-05 ~20:25: log verification attempt after the 20:18 test: ZERO "[dictation]"
  lines in opencode.log (14 MB, last write 20:18:43 local). Log timestamps are UTC,
  local = UTC+1. Last "loading plugin" burst for K:\OpenCode Dictation at 19:18:43Z =
  local 20:18:43 - Desktop loaded the b483dbe bundle right about when the user messaged;
  their read-aloud test ran just BEFORE that reload (on the earlier load = 6ec7b5e Phase
  2 bundle with debug-level logs) -> routing unverifiable from logs, but the test itself
  is valid (turbo was the saved model; live draft + final pass both ran). Analysis sent
  to user: check/chicken all survived correctly in the final text (turbo beat the small
  "chicken it" error), numbers normalized to digits (whisper ITN - good), residual errors
  "jumped"/"lace dog"/"you'll find out" are small or reflect how it was read. Explanation
  given for their verdict: chunk isolation caps live-draft quality for ANY model; the
  final pass is where turbo lands - and it did ("cleaned up fine"). Asked for ONE more
  short dictation (one sentence) now that the info-logging bundle is loaded, to capture
  `chunk via server in X ms` lines and close Phase 2 routing verification. Optional
  tuning if they want smarter live drafts: raise WINDOW_MS overlap (one constant).

- 2026-12-05 ~20:3x: agent (ses_db8509f9fffe) completed the 20:28 UI task. Diff reviewed
  by supervisor: settings.ts adds isModelPath (pure string, both OS forms, .bin suffix) +
  isModelSetting; resolveModel accepts paths; whisper.ts findModel returns an existing
  absolute path as-is (never searches/downloads for it); gui.tsx check handler throws
  "Model file not found: <path>" for a missing path (caught -> toast, no bogus HF
  download offer); browse wired via ctx.desktop.pick({extensions:["bin"]}) captured in
  an IIFE local (narrowing doesn't survive the closure), picker rejection toasts;
  settings-page.tsx ModelRow gains "Browse..." button (hidden when browse undefined),
  picked path saved immediately + shown in field, valid() uses isModelSetting; live
  dictation description swapped to user's exact text. New tests: test/settings.test.ts
  (5) + findModel path test in whisper.test.ts (1) = 30 pass. Supervisor added one
  defensive guard beyond the agent's work: download Ipc throws
  "Cannot download a local model file: <path>" (resolveModel now accepts paths, so a
  direct download call would have built a bogus HF URL; unreachable from the UI but
  cheap). Supervisor gate re-run: fmt+check+30 tests+bundle 28.87 kB, all green.
  PRE-CHECK OK, AWAITING USER: Desktop reload needed to see the copy change and the
  Browse button (Settings -> Dictation -> Model -> Custom...).

## Next moves (status)

1. User hand-check of the inline Browse redesign (reload Desktop; Custom...; Browse...
   picks a FOLDER; an inline panel lists the .bin files as clickable rows with a check
   icon on the saved one; clicking a row saves the path AND shows "Using <name>"; a
   deleted path toasts "Model file not found").
2. Still outstanding: the Phase 2 routing proof - one short dictation with the
   info-level build loaded, then read `[dictation]` lines in
   %USERPROFILE%\.local\share\opencode\log\opencode.log; verify `chunk via server in
   X ms` + report first-chunk (model load) vs steady-state timings on turbo.
3. If the user wants better live-draft quality: propose WINDOW_MS overlap increase
   (e.g. 4000 window / 2000 hop) - one constant + gate + commit.
4. Nothing else pending. Do not start unrequested work (no PR, no upstream sync).
