# Ledger: Windows port + live dictation

Finished entries (initial port through Phase 2 step 5, 2026-12-05):
`docs/ledgers/archive/windows-port-archive-2026-12-05.md` (frozen snapshot; grep it,
don't expect it to grow).
Completed user reports and their resolutions, 2026-12-05 ~20:28-21:5x:
`docs/ledgers/archive/windows-port-reports-2026-12-05.md` (frozen; grep it).

Policy (2026-12-06): ledgers record SUMMARIES only - never the user's messages verbatim.
Existing verbatim quotes were scrubbed from this file and both archives.

## State as of 2026-12-05 ~22:3x

- Branch `windows-support`, pushed through the 22:28-fix commit (chevron pin + legacy
  row retirement).
- Model row = prototype variant C ("Aligned master-detail"): fixed-width control column
  with a right-anchored preset select (chevron locked next to Browse…, long names grow
  the control leftward) + compact Browse…; folder panel (Browse → confirm
  folder → full-width .bin rows, check on the saved one). The panel is NOT dismissible
  while mounted: it stays open through outside clicks, Escape and picks, and closes only
  when the settings menu is left (row unmount). The row's title+description column is
  top-pinned via the host's own data-align=start hook so the panel is the only thing
  that grows.
- The legacy typed-name row (Custom… field + Apply) is RETIRED per the user's 22:28
  lean. The one real loss: download-on-first-use for exotic names outside the presets -
  recoverable as a one-line preset addition on request, or a manual download into the
  folder + Browse. Row copy updated to match ("A preset - downloaded on first use from
  Hugging Face - or a .bin file picked with Browse…").
- Live dictation Phase 1+2 code complete. The routing proof via `[dictation]` log lines
  was retired 2026-12-06 (ctx.log never reaches opencode.log) - see the 00:0x entry.
- Gate green at the 00:0x diagnostics cleanup: 37 tests, lint+typecheck clean, bundle
  33.09 kB. Branch `windows-support`, everything pushed through c7e5aeb plus the
  cleanup commit.

## User reports

- 2026-12-05 ~22:28: user (dictated) reported the Model row mostly works but flagged two
  issues (+ 4 screenshots: img1/2 preset and panel states where the chevron slides with
  label length; img3/4 custom field+Apply clutter above/beside the panel): (1) the
  dropdown chevron moves with the selected model's name length - it should stay parked
  next to Browse… in every state; (2) the legacy typed-name row (type a model + Apply)
  feels unnecessary and breaks the new UI now that presets and folder picks cover
  selection - leaning to retire it. Reading: (1) pin the select's width so the chevron
  never moves between states (host Select sizes to its label; fix with scoped CSS
  full-width on the wrapper); (2) retire the legacy typed-name row per the user's lean -
  the one real loss is download-on-first-use for exotic names outside the presets,
  recoverable via a one-line preset addition on request or a manual download + Browse.
  Row copy updated to match.
  SHIPPED: select wrapper gets class dictation-model-select-wrap plus a scoped <style>
  pinning it (and its button child) to 100% width !important, so the chevron sits at a
  constant spot next to Browse…; the Custom… entry, field, Apply, draft/custom/valid/
  saveDraft/editDraft signals and the CUSTOM const are all gone; pickFile no longer
  touches a draft; options() drops the CUSTOM option; row copy rewritten. If the host
  Select still renders intrinsic (inline style beating the scoped CSS), next step is
  inspecting its DOM in the Desktop asar. AWAITING USER hand-check.

- 2026-12-05 ~22:5x: user follow-up after the f7e37f5 hand-check: chevron pin and legacy
  retirement not re-flagged (their screenshot shows the chevron parked next to Browse…
  with the long turbo label). Two panel behaviors corrected and shipped: (1) the Model
  title/description column must stay stuck to the row's top while the folder panel is
  open - only the panel grows - done with the host's own hook (data-align=start on
  settings-row; host CSS then aligns items flex-start), no scoped-CSS hack needed; (2)
  the panel must not close on outside clicks or Escape and must not close on a pick -
  it stays open until the settings menu is left; the document keydown/pointerdown
  listeners and the pick's setFolder(undefined) are gone, so a pick's confirmation is
  the toast + label + check moving in place. Pre-check OK (36 tests, typecheck clean,
  33.01 kB), AWAITING USER hand-check.

- 2026-12-05 ~23:1x: user reports the f7e37f5 width pin did NOT hold - the chevron still
  slides with label length - and asks for the chevron locked next to Browse… with the
  model name growing leftward. Asar inspection found the real mechanism: the host's
  settings CSS forces `[data-component=select-v2-root] { width: fit-content;
  max-width: 100% }` inside the settings dialog, so the Select hugs its label; the
  scoped `width: 100% !important` never took effect (cause not fully identified). New
  approach implements the user's spec directly and works WITH the host CSS: the select
  wrapper is a right-aligned flex row (`flex justify-end`), so the Select's right edge -
  and the chevron - is fixed next to Browse… in every state and a longer name grows the
  control leftward. The scoped width CSS and its wrapper class are removed. Pre-check OK
  (36 tests, typecheck clean), AWAITING USER hand-check.

- 2026-12-05 ~23:2x: user asked which end of a very long model name gets hidden in the
  right-anchored select (left head or right end under the chevron). Asar inspection: the
  host's select-v2 ships NO ellipsis/nowrap rule on the value text (value slot shrinks via
  min-width:0, chevron is flex:none), so an overlong label wraps or overflows the
  fixed-height trigger - neither end is cleanly clipped today. Made it deterministic
  instead, following the grow-leftward geometry: new pure clipLabel() in src/model-row.ts
  (+1 test) caps the trigger label at 32 chars with a LEADING ellipsis - the tail (the
  identifying suffix, sitting against the chevron) is kept, the head dropped; the dropdown
  list still carries the full label. Applied to the saved-path option label and the Menu
  fallback. Pre-check OK, AWAITING USER hand-check.

- 2026-12-05 ~23:3x: user picked the other clip direction: hide the END, keep the head.
  clipLabel now keeps label.slice(0, max-1) +
  trailing ellipsis (32-char cap unchanged); test flipped to match. Pre-check OK,
  AWAITING USER hand-check.

- 2026-12-05 ~23:4x: user asked for Custom… back, with a new layout: the typed field
  under the dropdown and Apply under Browse…; the fields disappear when a preset is
  picked from the dropdown or when Browse confirms a folder. Implemented as a two-column
  grid inside the control column (left = select + field, right = Browse + Apply, right
  column auto-sized by the wider button, both right-aligned so Apply sits under Browse).
  Mechanics restored from edfa083 per the user's pointer: custom/draft signals, valid()
  via isModelSetting, draft<-props.value createEffect sync, saveDraft (save + toast +
  clear picked), editDraft (clears picked), CUSTOM option in options() and the Menu
  fallback, Select value = custom() ? CUSTOM : props.value, setCustom(false) in browse()
  on confirmed folder. Row copy now mentions Custom…. Pre-check OK, AWAITING USER
  hand-check.

- 2026-12-05 ~23:4x: user polish pass on the Model row, three asks. (1) Description too
  long and stale: now "A preset or Custom name (downloads on first use from Hugging
  Face), or a .bin from a picked folder. small.en is the CPU sweet spot." (2) Drop the
  ellipsis characters from the Custom and Browse labels: Browse button reads "Browse",
  the Custom option/trigger label reads "Custom" (CUSTOM_LABEL); the saved option VALUE
  keeps "Custom…" on purpose so it can never collide with a real model name. (3) Browse
  and Apply looked mismatched stacked: the host sizes settings buttons to their text
  (button-v2 width:fit-content in the settings dialog), and the host's Button spreads
  rest props onto the native button, so an inline width (EQUAL_BUTTON_WIDTH = 72px) on
  both buttons beats that rule and makes them identical. Pre-check OK, AWAITING USER
  hand-check.

- 2026-12-05 ~23:5x: user hand-check: Browse and Apply still not equal width (inline
  style attempt in 30336cf did nothing). Diagnosis: the runtime Button does not forward
  a style prop (the SDK types were right), so the inline width never reached the DOM.
  Fix: both buttons carry class dictation-equal-btn and the module injects one
  stylesheet into document.head at load (`width: 72px !important`), which beats the
  host's non-important settings rule button-v2 { width: fit-content }. Class forwarding
  verified in the compiled button-v2 (class is merged into its classList); no app CSP
  blocks <style> elements (asar hits were Chromium i18n strings only). Pre-check OK,
  AWAITING USER hand-check.

- 2026-12-05 ~23:5x: user hand-check confirmed the equal-width buttons and caught a bug
  in the same pass: a plain Enter while dictating sends the
  composer as-is, skipping the final cleanup pass. User's call: Enter should stop the
  session like the shortcut does. Implemented in the setup window keydown capture
  handler (gui.tsx onKeyDown): plain Enter (no modifiers, not Shift, not IME composing)
  while recording calls toggle() - same stop path as the shortcut, final pass included -
  and while busy (final pass still running) Enter is swallowed so nothing sends before
  the cleanup write lands. Capture phase + stopPropagation keeps the host's own Enter
  handler off the composer. ComposerPill hint now says "or Enter to stop". Pre-check OK,
  AWAITING USER hand-check.

- 2026-12-06 00:0x: user hand-check confirmed c7e5aeb (Enter stops dictation, final pass
  runs, second Enter sends after cleanup). Asked whether the `[dictation]` log is
  necessary. Finding: opencode.log is healthy (~92k INFO lines, INFO/WARN only) but has
  ZERO `[dictation]` lines despite many dictations - main-process `ctx.log.write` never
  reaches that file, so the routing proof via opencode.log is dead. User decision:
  clean up any diagnostic left behind. Removal inventory (pre-edit
  line numbers, branch at c7e5aeb, tree clean):
  - src/gui.tsx: dumpError helper (64-81); console.error sites in finish() (377),
    toggle() (426), browse() folder pick (541) + folder listing (555); `log` helper
    (617-618, ctx.log.write); routing lines log("info", chunk via server/cli) (735, 741)
    - `const started` timing (724). Typecheck then caught three more log("info") sites
      the first grep missed (different wording): "Transcribed X: N bytes in T ms" in
      transcribeViaCli (its `what` param existed only to label that line - removed, with
      the param, from transcribeViaCli/runTranscribe and both call sites), "Installed the
      whisper.cpp runtime" in downloadRuntime, and "Downloaded model X" in download()'s
      .then(). downloadRuntime now just returns downloadRuntime(); download() drops the
      .then(). finish()'s catch became try/finally (the rethrow-only catch is gone);
      toggle()/browse() catches keep their toasts, minus the console.error.
  - src/recorder.ts: console.error "could not decode the recording" (132); behavior
    (return silence) unchanged.
  - KEPT: server.ts createLog ring buffer (functional - quotes the server's log tail in
    startup-failure error messages, not a leftover); all toast notifications (user-
    facing, not diagnostic).
    Routing-proof Next-move item retired; if it ever matters again, use a temporary
    marker file from the main process, not ctx.log.

- 2026-12-06 00:2x: user chose to merge into main and clean out the prototype variants,
  the "tie rows" and other leftovers (paraphrased). DONE: main fast-forwarded to 1d32c6d and pushed
  (71e71fe..1d32c6d); prototype/model-row-variants deleted local+remote; windows-support
  deleted local+remote after the merge (main == its tip); TEMP scratch deleted (old-
  settings-page.tsx, model-row.diff, prototype-model-row.html, dictation-bench*.{mjs,
  wav}, server-probe.mjs, probe-bundle*.cjs, step3/step5-gui.diff, whisper-bin zip).
  Repo tree was already clean (every src file in use; all settings rows live). "tie
  rows" unintelligible from dictation - ASKED the user what it meant. Upstream PR not
  chosen; fork's main is now the working branch.

- 2026-12-06 00:2x: NEW BUG (user-reported, dictated): when the agent asks a question
  (question tool) and the user picks "Type your own answer", dictation does NOT appear
  in that field, unlike the normal composer. Investigation: the plugin SDK's only text
  write surface is SessionScreen.composer (host-apis.d.ts: text/insert/setText/focus);
  the question answer field is a host component (app.asar i18n keys ui.question.*) the
  plugin API does not expose, so live text lands in the composer behind the question
  part (the user's dictated message did arrive once they dismissed the dialog and sent
  from the composer - the workaround works but is not what they want). Options put to
  the user: (a) keep the workaround; (b) DOM-injection experiment - detect a focused
  non-composer input/textarea and write via the native value setter + input event
  (works with React-controlled inputs but is fragile across Desktop updates); (c) file
  an upstream SDK feature request.

- 2026-12-06 00:3x: user picked (c), upstream feature request, with a duplicate check
  first. Searched anomalyco/opencode ("question tool", "type your own answer", "plugin
  focused input", "gui plugin question", "voice dictation plugin", "dictation"): no
  duplicate. Nearest neighbors, all distinct: #51209 (open; V2 TUI composer exposure -
  TUI surface, not GUI), #59469 (merged; the GUI Composer API we already use - no
  question-field coverage), #33300 (open; native Desktop voice input - much larger
  feature), question-tool issues #45230/#34476/#65823/#67933 (custom-answer UX/bugs,
  unrelated). qonto/opencode-dictation has zero issues. FILED:
  https://github.com/anomalyco/opencode/issues/68580 "[FEATURE]: GUI plugin API:
  expose the question tool's custom-answer field (or the focused text input) to
  plugins", labels type/feature + area/plugins, filed as OnlyHelion. Body: problem
  (Composer is the only plugin text-write surface; question answer field is host-only),
  real-world case (whisper.cpp dictation plugin fork link, Desktop 2.4.5 /
  @opencode/plugin 2.2.5), two proposals (question-answer handle or focused-editable
  handle), alternatives considered. Temp body file deleted after filing. "tie rows"
  still unanswered.

- 2026-12-06 00:4x: user clarified "tie rows" meant the RETIRED row (legacy typed-name
  row) - already gone; the restored Custom option is the user-approved design. Then:
  Mac question answered (code is cross-platform by design - Homebrew dirs, brew hint,
  whisper-server via brew formula confirmed shipped; the real gap is that Mac paths
  were never re-tested on a Mac, flagged in the PR body). User decision (paraphrased): open a pull request for now; if nothing happens, make our own repo with appropriate attribution (upstream is MIT). PR FILED: https://github.com/qonto/opencode-dictation/pull/2 - curated single
  commit 9b69b1c on branch windows-live-dictation off upstream/main (71e71fe): overlay
  of main's final tree MINUS docs/ledgers + docs/agents (internal session records
  including the user's dictated transcripts; fork-specific agent docs) and MINUS the
  fork-specific "Agent skills" section of AGENTS.md (theirs says "macOS only"; the PR
  version says "macOS and Windows" + the Windows runtime invariant). package.json
  untouched (name/author/repository already correct for upstream). Branch pushed to the
  fork; gate green on the commit (hook ran check+test+bundle). PR body states the
  Windows hand-checks and explicitly flags macOS as preserved-but-untested.
  FALLBACK if upstream stays quiet (dormant: 1 star, no commits since the Nov 18
  import): standalone repo under the user's account; MIT duties = keep LICENSE (Qonto
  copyright) + a README credit line; keep package name opencode-dictation (Ipc-prefix
  invariant); repo-name/history choices pending with the user. Fork main is unchanged
  (docs stay there); windows-live-dictation lives on the fork for the PR.

- 2026-12-06 01:0x: PR check per user request. Found the DCO check FAILING (action_
  required): commit 9b69b1c lacked a Signed-off-by line, blocking merge. Fixed by
  `git commit --amend -s` (sign-off = OnlyHelion <onlyhelion@users.noreply.github.com>,
  matches author), force-pushed with --force-with-lease -> new sha 7df0fb0. First amend
  attempt was refused by the pre-commit hook (oxfmt flagged AGENTS.md line endings);
  resolved by running oxfmt on AGENTS.md, then re-amend passed the full gate. DCO now
  SUCCESS on 7df0fb0. PR remaining state: mergeable, DCO green, but mergeStateStatus
  BLOCKED + reviewDecision REVIEW_REQUIRED - i.e. it now only waits on a human reviewer
  (nothing actionable for us). No comments/reviews yet; upstream still dormant. Local
  back on main (clean); windows-live-dictation on the fork now at 7df0fb0.

- 2026-12-06 01:2x: attribution check per user request: PR-branch README install line
  said `github:OnlyHelion/opencode-dictation` (inherited from the fork-main overlay) -
  WRONG for a PR against qonto (would redirect installs to the fork if merged; exactly
  the kind of thing maintainers reject). Fixed to `github:qonto/opencode-dictation`,
  amended (new sha 5d0e8ba, sign-off intact, tree diff = that one line only),
  force-pushed; DCO green again, PR head confirmed 5d0e8ba. Verified clean: no
  OnlyHelion refs anywhere in the branch; LICENSE untouched (Qonto copyright);
  package.json author=Qonto + repository=qonto. Fork main's README KEEPS the
  OnlyHelion install line on purpose (it is the fork's own install source). Note:
  oxfmt-vs-autocrlf EOL friction keeps breaking the hook after branch switches -
  fix pattern is `npx oxfmt <file>` then re-amend.

- 2026-12-06 01:3x: user approved a comment on anomalyco/opencode#33300 (the voice-input
  feature request where pauldes recommended the qonto plugin as "Mac only"), condition:
  no obvious AI signs in the text. POSTED as OnlyHelion:
  https://github.com/anomalyco/opencode/issues/33300#issuecomment-7448176454 - plain
  prose (no bullets/em dashes/links-as-markdown), replies to pauldes's suggestion, links
  PR #2 + fork, honest about Windows-only testing, frames the plugin as complementary to
  the native work in the thread. Temp body file deleted.

- 2026-12-06 01:4x: user asked to also cover the question-dialog dictation gap in the
  same comment. EDITED comment 7448176454 in place (no second comment): added a paragraph
  describing the limitation (question tool's "Type your own answer" field not reachable
  by plugin text input; transcript lands in the composer; workaround = dictate + dismiss)
  and links feature request anomalyco/opencode#68580. Verified full body via API; temp
  file deleted.

## Next moves (status)

1. Watch qonto/opencode-dictation#2 (DCO fixed 2026-12-06; now purely awaiting review).
   Expect little activity (dormant repo). If nothing happens, spin off the user's own
   repo with attribution - pending their repo-name and history decisions. No Mac hardware
   available here; the PR flags macOS as untested.
2. If the user wants better live-draft quality: propose WINDOW_MS overlap increase
   (e.g. 4000 window / 2000 hop) - one constant + gate + commit. Deferred until asked.
3. Nothing else pending. Do not start unrequested work. Do NOT attempt the DOM
   injection for the question-dialog dictation gap - the user chose the upstream route
   (#68580); the workaround stands until it lands.
