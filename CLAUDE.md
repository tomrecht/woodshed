# Woodshed – sax practice tracker

Personal web app (installable PWA) for tracking saxophone practice. Live at https://tomrecht.github.io/woodshed/ –
GitHub Pages serves the `main` branch as-is, so **a push to `main` is a deploy**. There is no build step.
**Always push finished changes straight to `main` (owner, 2026-10-24)**, even when a session is set up on another branch.

The owner plays alto sax and often asks for changes from their phone. Keep replies short and say plainly what changed.

## Files
- `index.html` – the whole app: CSS, HTML shell and one `<script>` (vanilla JS, no framework, no dependencies).
- `sw.js` – offline cache. The page (navigation / index.html) is network-first (4 s timeout, cached copy offline), so an update
  shows on the first open; everything else is cache-first, refreshed in the background. **Bump `CACHE` (`woodshed-vN`) on every deploy**, or phones keep the old version.
  New static files must be added to its `FILES` list.
- `library.json` – ~1,355 chord charts (iReal Pro), as **E♭ (alto) parts**: `{t: title, s: style, c: composer, k: key, ts, b: [bar]}`;
  a bar is `{n, c: [chord symbols], sec?, ro?/rc? (repeat open/close), end? (ending no.), rep? (% bar), mk? (Segno/Coda/D.C.)}`.
- `vendor/abcjs-basic-min.js` – abcjs 6.4.4 (MIT, licence beside it), loaded only when a phrase is shown. ii–V–I phrases are
  exercises with notation. `PHRASES` (built-ins) is empty since 2026-10-25 (owner adds their own; rev 10 removed them); the user's carry `ex.abc` + `ex.abcKey`
  (ABC body, L:1/8, 4/4, chords in quotes). Categories by length since rev 11: `phrases-2` / `phrases-4` (`sec.len`);
  a saved phrase goes to the one matching its bar count. Since rev 12 minor ii–V–i phrases have their own `phrases-m2` / `phrases-m4`
  (`sec.minor`); a phrase goes by its written key (`isMinorKey(ex.abcKey)`, `phraseSecFor(bars, minor)`). Other phrase categories (no `sec.len`, since libRev 17): Edit category → "Phrase category" checkbox sets `sec.phrases`,
  optional `sec.chords` (default chords in C, a bar per |, transposed to the written key); 2/4/8-bar takes; phrases stay in their category
  (only the ii–V–I ones re-sort by length/mode). libRev 17 made the owner's "Rhythm changes middle 8" one (`isRhythmBridge`, `RHYTHM_BRIDGE` = III7 VI7 II7 V7);
  libRev 18 did the same for "Rhythm changes A section" (`isRhythmA`, `RHYTHM_A` = I VI | ii V | iii VI | ii V | v I7 | IV #iv° | iii VI | ii V). libRev 20/21: "Turnarounds" (`isTurnaround`, `TURNAROUND` = iii VI | ii V | I | I, 2 beats a chord). A new category so named gets these automatically (`rhythmChords`). Phrases are numbered within their category (`nextPhraseNum(sec)`, libRev 19 renumbered
  each category 1..n in old number order; one that moves category takes the next number there). One tempo for all 12 keys (`keys: ['—']`); shown in any key, octave chosen to
  stay in the sax range, played with melody over `playChords`; "All 12 keys" (`S.settings.phAll`, default on) plays it round the
  cycle of fourths from the chosen key, re-rendering the notation a beat before each key (`phrasePlay` `keys`/`onKey`). The phrase editor can record a take from the mic
  (`recordPhrase`: AudioWorklet capture → YIN pitch → grid of 6 units per beat (eighths, swung or straight, or a triplet beat) → ABC in the written key);
  held notes survive metronome clicks (`detectNotes`: a same-pitch re-attack needs a dip below the level just before it, and a
  short pitch dropout with no level dip is bridged); test the analysis with synthetic audio (`detectNotes`/`quantizeNotes`/`notesToAbc`) and Chrome's fake mic
  (`--use-file-for-fake-audio-capture=file.wav`).
- Neff bebop exercise (`NEFF`, "Bebop dom. Neff ex. 1-12"): its sheet shows Steve Neff's *Mastering the Dominant Bebop Scale* ex. 1–12
  (`NEFF_ABC`, transcribed from the owner's photos, written in G7) with Exercise and Key pickers; `neffRender` transposes
  by `phraseShift` (octave kept in the sax range); the chosen exercise is `S.settings.neffN`.
  Since libRev 14 also "Bebop minor ii–V Neff ex. 1-12" (`NEFF_MIN`, `NEFF_MIN_ABC`, written K:F = ii–V to Dm, keys `MIN` named by
  the minor tonic). Both go through `NEFF_BOOKS` / `neffBook(ex)` (`abc`, written `sig`, `home` key, `keys`, settings key `set`, `label`).
- Audio: notes, drums and phrase melody are created ~3 s before they sound (`soon()` queue, cleared by `earStop`), not all up
  front – hundreds of scheduled sources made phones crackle. New playback code should go through `soon()` too.
  Battery (2026-11-08): `audioIdleSleep` suspends `M.ctx` after 60 s with nothing playing (`audioBusy`; `M.last` = last
  `audioCtx()`/metronome use) or at once when the app is hidden and idle. New playback must start via `audioCtx()` (it resumes)
  and, if it runs longer than a minute, be covered by `audioBusy()`.
  The Chord qualities ear quiz plays with `playChords(..., {clear: true})` (2026-11-29, owner: chords were muddy): one held chord each, root-only bass
  E2–D♯3, little reverb, no drums; voiced by `quizVoicing` at a level `QV_NAMES` Shell / Basic (root-position 1-3-5-7, `clearVoicing`) /
  Drop 2 / Spread (bass root, 7th | 3-5-9 above) / Jazz (rootless `voicing`). Train tab's Chord qualities card: Auto (default) or a fixed level
  (`S.settings.quizVoicing`). Auto (`EARS().qv` = {lvl, win}, shared across instruments): each Chord qualities answer goes into the last 20 (`qvRecord`); >= 85% adds the next level,
  < 50% drops one; `qvPick` plays the newest level 60% of the time, an easier one otherwise. The changes quiz and chart playback use the realistic comping (owner).
- `fingerings.json` – fingering reference (Train tab → 📖 Fingering chart, view `vFing`, `tab = 'fing'`): `{sets: [{id, name, src, items: [{n: written note, f: [{k: keys, d?, for?}]}]}]}`.
  Keys are space-separated ids (`8va Fx Pd Pe Pf L1 bis L2 L3 G# C# B Bb | Se Sc Sb F# R1 R2 Fk R3 Eb C`), drawn by `fingSvg`. Altissimo from the
  Woodwind Fingering Guide (`sax_alt_4`/`_5`/`_6`, F♯6–D8) plus Kevin Danenberg's tenor chart (fingerings are written pitch, so they're shown on alto
  as they are; `for` only where a source says which sax); set `qt` = WFG quarter tones (note `C#4q` = a quarter tone above C♯4). set `mp` = multiphonics (`flat`: one list, tiles titled by `t`). Stars (works on my horn) in `S.fstar`.
- Sheet-music packs: Progress → "Import sheet music" reads `{app: 'woodshed-sheets', pitch, tunes: [{name, composer?, pages: [jpeg data URLs]}]}` and adds
  pages to each tune's `t.sheets[pitch]` under fixed ids `pk-<slug>-<n>` (re-import replaces). `pk-` pages are NOT synced to the gist (too big) – import per device.
  A pack tune may also carry `lead: {abc, key}` → `t.lead` (melody as notation, in the pack's pitch): the tune sheet draws it for the current instrument
  (`leadKey`: moved by `SOUND` difference, plus the version's key) and plays it (`phrasePlay`). Melodies are copyrighted, so they travel in packs, not the repo.
  The owner's Standards in B♭ pack was built from his PDFs (copyrighted scans – never commit them to this public repo).
- `tools/openbook/` – `ly2abc.py` converts an OpenBook (github.com/veltzer/openbook, MIT; LilyPond, voice in `\relative c'`) tune to ABC with chord symbols;
  `make_pack.py` builds a concert-pitch melody pack from it. The owner's 78-tune OpenBook pack was built this way (check bar lengths after converting).
- Tune type tags (blues, rhythm changes, ballad, standard, bebop, …): `TUNE_TYPES` applied once per tune by `applyTuneTypes` (migrate + after import; `t.typed`).
  Tunes tab "Learning now" card → `tunePickSheet` (not-started tunes, filter by type, one-tap Start = `started`). While any tune is being
  learned, `pickFor('tune')` never suggests not-started tunes.
- Tunes from the owner's "Standards in Bb" books: `STANDARDS_BB`, added by libRev 15.
  A tune added in a migration together with a new library chart must set `chart` itself (libRev 22): the first open after a deploy still gets the old cached `library.json`, and `linkCharts` would mark it chartless for good.
  When a linked chart is missing from the loaded library, `refreshLibrary` fetches a new copy past the cache (old copy put back if that fails).
- `licks/` lick images, `piano/` Salamander piano samples (CC BY 3.0), `drums/` VCSL drum samples (CC0).
- `tools/ireal_decode.py`, `tools/add_chart.py` – decode iReal Pro forum share links and add a chart to `library.json`
  (converts concert → alto). Forum: https://forums.irealpro.com (XenForo; search with `/search/search?keywords=...`).
- PDFs (the owner's iReal export and lick sheets) are git-ignored and not in the repo, except `books/*.pdf`:
  `books/Crossing-the-Bridge-Clarinet.pdf` (50 clarinet break exercises), built by `tools/bridge_book/` (see its README).
- The same 50 exercises are a library category for clarinets (libRev 13): section `clarinet-bridge` with `forInst: 'clarinet'`
  (shown only on instruments whose name contains it: `secShown`/`libSecs`; `allEx` is per instrument, `findEx` searches all)
  and `ordered: 1` (`readyKeys` offers nothing past `nextInOrder`, the first exercise with an unlogged key). Exercises
  `cb-1`…`cb-50` (`ex.cb` = index into `CLAR_BRIDGE` in index.html: [book section, title, note, ABC with 5 bars a line],
  regenerated by `tools/bridge_book/app_data.py`); `cbRender` draws them on a wide staff scaled to the screen.

## Data – never lose the owner's data
- All state lives in `localStorage` key `woodshed.v1` (object `S`), optionally synced to a private GitHub gist.
  Lick photos the user adds live in IndexedDB and sync to the gist as a separate file (`woodshed-images.json`).
- `S.lib` = shared library (sections → exercises, licks, tunes); `S.prog[instrumentId]` = per-instrument progress
  (`bpm`, `hist`, `sessions`, `tunes`, `touched`, `badges`, …).
- Each instrument in `S.inst` has a colour scheme `theme` (key of `THEMES`: accent + tinted dark surfaces, applied as CSS
  variables by `applyTheme()` on every render); new instruments get an unused one, picked in Progress → Instruments.
- Consolidation (`P().cons`, see the comment above `CONS_GAP`): when none is open on today's plan and none is due, `consEarly`
  offers the backlog key that falls due soonest; practising a key that is on the plan as a consolidation item counts even if early.
- Floor keys: `floorTopUp` keeps an unplayed floor key on today's plan whenever a completed exercise has one to offer
  (one taken off the plan stays off that day: `S.plan.floorOut`).
- Tempo record XP: `recordXp` = 3 per BPM gained (shown units, `uk`), 5..50, stored on the hist entry as `h.xp` (since 2026-11-04);
  older records have no `xp` and count the old flat 10.
- A lick's first tempo ever (first hist entry for `l:id`) = first time practising it: `LICK_NEW_XP` (15) instead of 2.
- `p.exDone` = exercises completed (every key logged) → +25 XP once (`exDoneCheck`; `exDoneHeal` credits any missed, e.g. via sync);
  0 = complete before the bonus existed (no XP). Shown in the celebration pop-up (`p.cel.ex` = already shown), not a toast.
- New keys: `newTopUp`/`pickNew` (least recently worked category first) keep an open plan item in a not-yet-logged key of an ordinary exercise (not a phrase section) on
  today's plan whenever one exists (tagged `nu`; one taken off stays off that day: `S.plan.newOut`); a second one
  (`NEW_MIN` 2) is added while the plan has fewer than `PLAN_MAX` (7) items.
- Suggestions (`pickFor`, `pickNew`, `pickFloor`) skip anything practised today and anything taken off today's plan with ✕/⇄
  (`S.plan.out`, `'t:id'`; `skipToday`).
- Non-tempo exercises (`ex.noTempo`, Edit exercise checkbox, 2026-11-14): the sheet shows no tempo boxes/floor/history, only ✓ Practiced;
  `exInfo` returns `nt: true` (no floor, never `full`), and they are left out of new keys (`unloggedReady`), completion (`secDone`, `exDone`), the Table entry grid,
  and an ordered category counts one as done once practised (`nextInOrder`). libRev 16 marks clarinet bridge 1–4 and études 47, 48, 50 (`CB_NO_TEMPO`).
- Away days (`S.off` = `[{from, to}]` day keys, Progress → under Weekly goal; `isOffDay`): a week with any that misses the goal keeps the streak and uses no freeze (`weekHistory`).
- Every day's plan gets one ii–V–I phrase (`pickPhrase`, the one practised longest ago; `S.plan.ph` marks it done for the day).
- Stretch reminder: every `S.settings.stretchMin` (default 30, 0 = off) minutes of running session time (`S.session.brk` = session ms at the last one);
  `stretchCheck` (from `tickSession`) waits while a sheet is open or anything plays, so it never interrupts an exercise.
- `S.sched` = scheduled practice (once, or weekly on chosen days; optional length; kept by a session on ANY instrument (`slotKept`); phone reminders via ntfy.sh, settings per device in `woodshed.ntfy`); `S.ear` = shared ear-training stats;
  `S.quiz[Eb|Bb|C]` = changes-quiz results per pitch.
- Tempo undo (`tempoUndoAt`): a change that is still current can be put back – ↶ in each item's Tempo history and in Progress → All changes,
  and the toast after typing a tempo (`tempoToast`) has an Undo button. Clearing a tempo leaves no hist entry; the old value goes to `p.cleared[k]`
  (`{bpm, t}`, dropped when a new tempo is typed) and can be put back the same ways (`clearedUndo`).
- **Tempos are stored as quarter-note BPM.** Items/keys can be shown in half notes (`unit: 2`, exercise `unitKeys`).
- Tunes have versions (keys): version id = `tuneId` or `tuneId@Key`. Progress per version: checkpoints `cp`, review `rv`, quiz `qz`.
- Changing data shape? Add a one-time migration in `migrate()` guarded by a flag/revision, and keep old data working.
  Automatic saves (not user edits) use `save(true)` so they don't cause sync conflicts.

## Checking a change
1. Syntax: `sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > /tmp/app.js && node --check /tmp/app.js`
2. Run it: `python3 -m http.server 8000` and load `http://localhost:8000/` in a headless browser (e.g. Playwright) at
   phone width (~360–390px); click through the feature and check the console for errors.
3. Commit with a clear message, bump the `sw.js` cache version, push to `main`.

## Limber (moved)
Limber, the owner's daily-exercise app, lives in its own repo `tomrecht/limber` (https://tomrecht.github.io/limber/) since 2026-11-05.
`limber/` here only forwards the old address and retires its service worker. Same origin as Woodshed: each app's worker deletes only
its OWN caches (`woodshed-*` / `limber-*`) – keep it that way.
