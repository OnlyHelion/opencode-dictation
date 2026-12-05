# Ledger: Windows port + live dictation

Finished entries (initial port through Phase 2 step 5, 2026-12-05):
`docs/ledgers/archive/windows-port-archive-2026-12-05.md` (frozen snapshot; grep it,
don't expect it to grow).
Completed user reports and their resolutions, 2026-12-05 ~20:28-21:5x:
`docs/ledgers/archive/windows-port-reports-2026-12-05.md` (frozen; grep it).

## State as of 2026-12-05 ~22:3x

- Branch `windows-support`, pushed through the 22:28-fix commit (chevron pin + legacy
  row retirement).
- Model row = prototype variant C ("Aligned master-detail"): fixed-width control column
  with a pinned-width preset select + compact Browse…; transient folder panel (Browse →
  confirm folder → full-width .bin rows, check on the saved one; Escape/outside click
  dismisses back to the pre-Browse row; a pick saves, toasts and closes the panel).
- The legacy typed-name row (Custom… field + Apply) is RETIRED per the user's 22:28
  lean. The one real loss: download-on-first-use for exotic names outside the presets -
  recoverable as a one-line preset addition on request, or a manual download into the
  folder + Browse. Row copy updated to match ("A preset - downloaded on first use from
  Hugging Face - or a .bin file picked with Browse…").
- Live dictation Phase 1+2 code complete; the routing proof (info-level `chunk via
  server` lines) is still outstanding - see Next moves.
- Gate green: 36 tests, typecheck clean, bundle ~33.4 kB.

## User reports

- 2026-12-05 ~22:28: user (dictated): "img1-2 this seems to work mostly fine, only issue
  is the drop down box chevron changes depending in the length of the model that is
  selected. I think it should be permanently stuck to our browsers, so they are aligned
  with each other. So it doesn't go back and forth depending on how long the model that
  is chosen is. ... I think the Chevron should stay over where browse is. Yeah / img3-4
  This is where it pretty much just breaks, kind of like just before that we try to fix.
  And the thing that I'm wondering is if we still need the old legacy way of doing it,
  where you type the model, then click Apply. I feel like it's breaking what we have now
  built. And isn't very necessary if we can now either select the ones that are in the
  native folder or then pick another folder and then choose one of the ones that are in
  the folder. I feel like it's fucking what we made now and doesn't really bring much. In
  terms of features." + 4 screenshots (img1/2: preset and panel states where the chevron
  slides with label length; img3/4: custom field+Apply clutter above/beside the panel).
  Reading: (1) pin the select's width so the chevron never moves between states (host
  Select sizes to its label; fix with scoped CSS full-width on the wrapper); (2) retire
  the legacy typed-name row per the user's lean - the one real loss is download-on-first-
  use for exotic names outside the presets, recoverable via a one-line preset addition on
  request or a manual download + Browse. Row copy updated to match.
  SHIPPED: select wrapper gets class dictation-model-select-wrap plus a scoped <style>
  pinning it (and its button child) to 100% width !important, so the chevron sits at a
  constant spot next to Browse…; the Custom… entry, field, Apply, draft/custom/valid/
  saveDraft/editDraft signals and the CUSTOM const are all gone; pickFile no longer
  touches a draft; options() drops the CUSTOM option; row copy rewritten. If the host
  Select still renders intrinsic (inline style beating the scoped CSS), next step is
  inspecting its DOM in the Desktop asar. AWAITING USER hand-check.

## Next moves (status)

1. User hand-check of the 22:28 fixes (reload Desktop; chevron stays put across preset/
   path/pick states; no field+Apply anywhere; panel transience still as confirmed).
2. Still outstanding: the Phase 2 routing proof - one short dictation with the
   info-level build loaded, then read `[dictation]` lines in
   %USERPROFILE%\.local\share\opencode\log\opencode.log; verify `chunk via server in
   X ms` + report first-chunk (model load) vs steady-state timings on turbo.
3. If the user wants better live-draft quality: propose WINDOW_MS overlap increase
   (e.g. 4000 window / 2000 hop) - one constant + gate + commit.
4. Nothing else pending. Do not start unrequested work (no PR, no upstream sync).
