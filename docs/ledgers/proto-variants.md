# Ledger: dot-scope x composer prototypes (proto-variants)

Summaries only. Durable working notes: %TEMP%\opencode\opencode-dictation-notes\proto-variants.md
(agent-held; also has a "Compaction checkpoint" section). Both folders are git-excluded via
.git/info/exclude (`orb-preview/`, `proto-variants/`); nothing committed; src/, dist/, test/,
docs/ (other than ledgers) untouched.

## Addresses

- Prototypes: K:\OpenCode Dictation\proto-variants\
  - engine.ts - shared engine (stage machine idle->recording->processing->done, speechLike sim +
    optional getUserMedia mic, rAF loop, dt clamped to 0.1s, char-by-char transcript typing, dark
    toggle, shared mountControls bar).
  - dot-scope.ts - Canvas 2D port of the real scope. API: new Scope(); scope.advance(dt, stage,
    visible, db, reduceMotion); loudness(rms)->dBFS; drawScope(canvas, scope, dark, zoom);
    scopeTuning = 43 cols x 9 rows, 2.6 spacing, 112x26 native. Stages: recording/speaking/
    processing/done/failed.
  - colors.css - --v2-grey-* palette primitives (copied from opencode-src; repo theme.css tokens
    reference them but they are defined nowhere in this repo - without colors.css pages render
    broken). theme.css = token copy. composer.css = page chrome + composer mock (card rounded-xl
    12px, editor 13px/440, toolbar 44px, pill lane above card per composer-lane.css).
  - Five variants: pill.ts/.html (pill-swap honest sizes + 3x inset), strip.ts/.html (under-
    composer strip), border.ts/.html (border braid, experimental), float.ts/.html (iOS floating
    cluster), above.ts/.html (variant 5: lane above composer - the user's chosen direction).
    Each has an esbuild .js bundle (~30kb, exit 0).
  - index.html - five-variant gallery (what/Pros/Cons/Small-dots notes per section).
- Earlier demo (untouched by proto work): K:\OpenCode Dictation\orb-preview\ (wisp-orb.ts,
  driver.ts, index.html; colors.css back-ported 2026-12-06 so its tokens resolve).
- Plugin source under test: K:\OpenCode Dictation\src\gui.tsx - ComposerPill registration
  ~lines 395-416; label `Dictating <m:ss> · <keys> or Enter to stop`, keys built from settings;
  waveform icon + success tone when mic hears sound, dash + warning when quiet.
- opencode clone: C:\Users\tonyc\AppData\Local\Temp\opencode\opencode-src\
  - packages\plugin\src\gui\registries.ts: ComposerPillView (line 626+) = {label, icon: IconName,
    tone: success|warning|danger, title, rows, run} + plugin-owned popover (menu). Capsule is
    host-drawn; pills float above timeline and never resize the composer. Embeds (context.ts
    line 217) are window-level panels. NO composer-internal plugin surface exists.
  - Real site scope: services/site/src/component/site/voice/dot-scope.ts; Rust/WGSL original in
    anomalyco/hex src/rune_hud/dot_scope/scope.rs. iOS circular visual = Wisp Orb (private repo).

## Decisions and measured facts

- User direction: variant 2's scope but ABOVE the composer, centered, status text on the LEFT,
  NO pillbox. Latest label spec (2026-12-06): plain text `Listening (time)`, no capsule, no icon.
  Scope placement (centered, native 1x, 112x26) approved, must not change.
- Legibility floor: ~0.75x (84x20 plate) - dots resolve, wave reads; at 0.55x (62x14) rows merge
  into a shimmer band. 1x is the floor; site 1.5x is comfort.
- Variant 5 lane: grid `1fr auto 1fr`; measured scope canvas-centre offset vs card centre = 0px.
  Lane hidden with zero reserved space when idle.
- "Dictating 0:00" in automated captures = rAF-throttle artifact: in-app browser pane offscreen
  runs ~2 fps; dt clamp 0.1s makes the clock advance in slow motion. Not a bug; agent session
  measured ~144Hz and timer ticked 0:03 -> 0:06 over 2.5s.
- Feasibility: no plugin-API surface can draw inside/over the composer today. Variants 2-5 are
  design proposals for an upstream widget surface or host adoption; the capsule half of variant
  5's lane already ships as the user's ComposerPill.
- Full plugin-API surface census (2026-12-07, registries.ts + context.ts + shell.tsx):
  ComposerPill (+popover), TitlebarItem, SlotMap slots {window.bottom = full-width strip at
  window bottom edge below the composer above toasts (shell.tsx:412), session.header,
  session.location.menu, session.panel.end}, CodeBlock render (timeline fences), layout/embeds/
  Panel/SettingsPage (separate regions or web pages; host owns embed bounds), plus non-drawing
  APIs (commands, links, themes, icons, storage, toasts, dialogs). Nothing above the composer.
  Upstream ask now concrete: add one SlotMap slot (e.g. session.composer.lane) for plugin text +
  canvas above the composer, hidden when idle, no composer resize. Native-view hack from main
  process (real BrowserWindow via Embeds.create) exists theoretically; rejected as fragile/
  unsanctioned.
- Screenshot investigation ("Listening..." placeholder origin) explicitly DROPPED by user
  2026-12-06. Do not resume it. ("Listening" exists in neither src/ nor Desktop en.ts i18n.)

## Task status (2026-12-07)

- Variant 5 built and verified (recording/processing/done, console clean, 0px centring).
- DONE 2026-12-06 ~23:50: compaction checkpoint written to the notes file (line ~111); plain
  `Listening m:ss` label (no capsule/icon) + "Composer width" slider (40-100%) landed; above.js
  rebuilt (31394 bytes, newer than above.ts, contains "Listening"); gallery + page notes updated.
- Assistant-verified 2026-12-07 in in-app browser: label ticks (Listening 0:02 -> 0:05), centre
  delta 0px at 100% (720px wrap: 384/384) and 55% (396px wrap: 222/222), console clean, screenshot
  of narrow recording state taken. Tab left open for user hand-check (reset to 100% width).
- 2026-12-07 alignment tweak (user hand-check feedback): .above-lane gets box-sizing border-box +
  padding 0 16px (the editor's side padding), so the left label lines up with the composer's
  characters; symmetric inset keeps the plate centred. Verified: labelLeft - textLeft = 0px,
  scope centre delta 0px, console clean. Page note updated.
- 2026-12-07 spacing tweak (user hand-check): lane margin-bottom back to 10px (plate 15px above
  card, the position user prefers) + .lane-left align-self end so the Listening label drops to
  the lane's bottom edge (5px below plate bottom, 10px above card). Verified by measurement.
- Cosmetic leftover: shared engine control-bar status line still says "Dictating m:ss." (debug
  text, all variants); lane label is the spec'd "Listening m:ss". Left as-is.
- NOTE: the subagent's final report text was misdirected (answered a mockup-vs-real-feature
  conversation that never happened; offered to touch src/). Its file work was real and verified;
  its prose is not to be treated as user instruction or as an offer from the user.
- 2026-12-07: upstream feature request published after user confirmation and duplicate check:
  https://github.com/anomalyco/opencode/issues/68797 ("[FEATURE]: GUI plugin slot above the
  composer (lane for plugin text + canvas)"). Draft at %TEMP%\opencode\issue-draft-composer-lane.md.
  Duplicate check found no match; related #51209, #63362, #68560, #56037, #33300, #65560, #65154
  cited in the body. Env: Desktop, Windows 11, opencode 2.4.5 (= latest release).
- 2026-12-07: user approved the wording half in the real plugin. src/gui.tsx recording pill label
  is now `Listening <m:ss>` (keys hint dropped; icon/tone/title unchanged; Transcribing and
  Downloading pills unchanged; recordKeys still used by the PTT notify). check clean (fmt:fix only
  touched this ledger), tests 36/36, bundle rebuilt (dist in sync). NOT committed. Awaiting user
  hand-check in Desktop after restart.
- Offered, not started: upstream issue to anomalyco/opencode for a composer-lane widget surface.

## Standing rules for this task

- Only proto-variants/ and the notes file may change. No git commits/branches. No em dashes in
  shell commands. esbuild: workdir K:\OpenCode Dictation,
  .\node_modules\.bin\esbuild.cmd proto-variants\<entry>.ts --bundle --format=iife --outdir=proto-variants
- No servers/CDNs/inline scripts; file:// must work. Prototypes are throwaway.
- Pre-existing modified files (README.md, docs/...) are the user's - never touch or commit.
