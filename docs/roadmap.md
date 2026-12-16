# Needleworks roadmap

Written 2026-11-10 from an audit of release v12 (f79107c): the code, the last release's 556-file batch, the
competitors' public documentation, and fourteen rounds of tester reports. Goal: the best home-embroidery software
there is, judged by what comes off a real machine and by what a newcomer can do without help.

## Progress
Tick a step in the same commit that finishes it. A round in progress lives on its own branch on origin
(`git branch -r`); a finished round is a merge commit on `main` with a tag `vN` (N = the cache number), so a round
is undone with `git revert -m 1 <merge>` and a cache bump.

Phase 1, the base (no visible change, byte-identical batches):
- [x] **F0 Ground**
  - [x] local folder fast-forwarded, `v12` tagged
  - [x] this roadmap
  - [x] scoreboard in `tests/check.sh` (`flow_lint.mjs --score`), baseline committed (`tests/fixtures/quality.json`)
  - [x] AGENTS.md cut to rules and a map (828 -> 130 lines); topic references in `docs/` (nothing dropped)
  - [x] stale test page and fixtures out. Each overlapping test is folded in by the round that works in its
    area, where it can be proven against the check it joins (perf into monkey and matrix into files_flow: F2;
    picture_history into picture_corpus: S4; starters into studio_batch: U1); dead code in shipped files goes
    with F1, which edits those files anyway (so F0 ships no code and needs no cache bump)
- [x] **F1 Recipes and context** ( batches byte-identical to v12 after each step, 439 of 439)
  - [x] `js/core/recipes.js`: limits, move costs, thread-weight factors; design, geom, quality, doctor, render,
    pieces read them
  - [x] sew context: `sewAs(fabric, thread)` set by the editor and by `compose`; fits and collisions outside a
    build are measured on the stitches sewn
  - [x] a failed check is not a pass (`verdictOf`); a dead doctor worker frees its piece; unused helpers out
  - [x] `js/core/density.js`: one every-offset count for the checker's `peak` (same answers on 450 files, 4.5x
    faster) and the Thickness view (was offset 0 only)
  - [x] lettering satins by fabric, satin border recipes and fill rows in `recipes.js` (439 of 439 identical).
    Still inline, to move as S1-S3 rework their builders: satin width rule, towel lattice, underlay shapes
  - [x] `js/core/colour.js` (one CIELAB, one luminance: same numbers) and `geom.js` `within()` for the three
    point-in-polygon copies
  - [x] second part released as v14 (439 batch files and 117 picture-corpus files identical to v12; monkey 960
    steps 0 problems; ui_sweep's Picture state was "never ready" twice in the full run and passed alone twice:
    watch it)
  - Moved on, with the reason: `relieve` and the doctor's `slide`/`crowd` onto `density.js` goes with S2 (their
    block rule differs from the checker's, so aligning it changes bytes); the marching-squares and scanline-fill
    copies go with S3 (it rewrites fills; merging them now risks vertex order); bounding-box copies with F2
- [x] **F2 Structure** (released v15-v24; batches byte-identical to v12 throughout)
  - [x] `js/core/fill.js`: the fill engine out of digitize.js (439 of 439 identical)
  - [x] pieces.js, first seams: `shapes.js`, `fabrics.js`, `files.js` (439 of 439 identical). Lettering, stages,
    fit and compose share the sew context and five caches: lift those into one module first, then split
  - [x] `compose.js`: the top layer (compose, quilting and carving stages, gang, two hoopings, step tidying) out
    of pieces.js (now 1,899 lines); the sew context has `sewing()`/`sewWith()` instead of other code setting it
  - [x] `lettering.js`: drawing a word to strokes, counters, arches, column shapes and `stitchLetters` out of
    pieces.js (now 1,313 lines, from 2,553); the thread weight is passed to `stitchLetters`, the drawing state is
    read and set through `drawings()`/`inkOnly()`
  - Tooling lesson: moving code between modules is checked by an undefined-name pass (TypeScript's checker over a
    copy, kept in the session scratchpad). It ran vacuously through v15-v18 (one line of typed.js it can't parse made
    it skip the pass without saying so); the batches and browser checks carried those releases, and the repaired
    pass confirms them clean. It caught nothing on the first palette.js attempt, which `check.sh` did catch
    (pictures changed). Decide in F3 whether it joins `check.sh` (it needs TypeScript fetched: a dev-only tool)
  - [x] speed on a busy design (`tests/perf.mjs`, 15 pieces + appliqué letters: 6-9 of 23 actions over 500 ms,
    worst 745-830 ms, run to run). Measured, not guessed:
    - a per-piece memo for collision measuring changed nothing (clouds and `near` are ~57 ms of a towel change):
      reverted. The audit's O(n²) reading was right about the shape of the code, wrong about the cost
    - `relieve` was ~560 ms of a towel change's work; it now sums each window's hits instead of picking its
      points out and keys its cells by number (the same points dropped as v14's on 879 runs at limits 24, 16 and
      10; 4.6x faster). Towel change 745 -> 509 ms
    - what is left of a thread or fabric change's freeze (~550 ms) is fills made on the page: `fillPolygon`,
      `distanceTransform` and `tatami` are ~500 ms of a thread change on this design (motif and appliqué fills
      re-made because the weight is in their cache key, though 60 wt doesn't change a fill). Next: fills through
      the worker as carved patches already go (`fillLater`), and the weight out of a fill's key where it changes
      nothing
    - plain fills kept by shape and settings (`filled`): 60 wt change 554 -> 278 ms, worst freeze 687 -> 562,
      5 of 23 over 500 ms. Left: 30 wt and knit (fills that really differ: through the worker), towel and typing
      on the 17-piece design (lettering re-stitched: ~520-550 ms)
    - a shape drawn and measured for filling is kept (`shaped` in fill.js: the mask, its parts, the distance
      transform don't depend on row spacing): 107 fills identical to v23's; 30 wt 541 -> 440 ms, knit 531 -> 441.
      `tests/perf.mjs`: 0 of 23 over 500 ms, worst 455 ms (the margin is thin: runs vary by ~10 %)
  - [x] the speed guard is routine: `check.sh` runs `tests/perf.mjs` (budget 600 ms) whenever core or studio code
    changes. Kept as its own script rather than folded into monkey: it times named everyday actions by the longest
    freeze, which monkey's random steps and 1000 ms budget don't
  - [x] released so far as v15 (439 batch and 117 corpus files identical to v12; monkey 960 steps 0 problems;
    ui_sweep's one failure is the Picture-tab intermittent, which v12 has too: `docs/decisions.md`)
  - [x] that intermittent found and fixed: a picture with nothing to stitch was kept and reopened at the next
    visit with its error (`docs/pictures.md`); ui_sweep `picture-after-blank` fails without the fix
  - [x] released as v16 with the fill cache (check.sh passed: 439 files unchanged, ui_sweep 340/0, monkey 960
    steps 0 problems)
  - [x] `core/palette.js`: colour learning, labelling and ink out of digitize.js (now 1,105 lines, from 2,081:
    the three picture styles and sizing)
  - [x] ui.js, first parts out: `starters.js` (the Start from designs, one id counter) and `names.js` (One for
    each name), the latter through `S`, the editor's state-and-helpers object (getters over the closure's state):
    the way every further part of ui.js moves out, one at a time, each proven by the name check + monkey + sweep
  - [x] ui.js: `recent.js` (Recent designs) and `placing.js` (where a piece goes) out through `S`, cut by a tool
    that reads the name check's report (state and helpers become `S.x`, read when used: a helper defined further
    down the editor isn't there yet at start-up)
  - [x] ui.js: `threadsaid.js` (how the editor names threads) and `toobig.js` (too big for the hoop and the ways
    out) through `S`; ui.js is 2,135 lines, from 2,911
  - Lessons from these cuts, now guarded: `sw.test` (CI) checks every import resolves to a file of the app that
    exports the name (a mangled path stopped the page loading and nothing in Node saw it); the name check must
    list TypeScript's separate codes for shorthand properties, missing modules and `$`; a part's rewrite touches
    code only (never comments, strings or property names); after every cut the app is started in a clean browser
    before the long checks
  - [x] ui.js: `fixes.js` (one-tap fixes), `stepsui.js` (the steps panel), `offpage.js` (quilting, fills and file
    re-stitching in workers); the parts are all made in one place under `S`; ui.js is 1,747 lines
  - [x] ui.js: `problems.js` (the problems list) and `editor.js` (the piece editor panel); ui.js is 1,430 lines,
    half what it was: what's left is the editor's state, the piece list, `make()`, new designs and the event handlers
  - [x] app.js by its sections: `state.js` (shared state, storage, hoop helpers), `focus.js`, `onitem.js`,
    `along.js` (Sew along, the names dialog), `threadui.js`, `picture.js` (the Picture tab), `opened.js` (the Open
    tab); app.js is 814 lines, from 2,276 (preview, toasts, download, tabs, start-up). A section may call into
    app.js when things happen but never while it loads (app.js loads after its sections)
  - Left for a housekeeping pass (no user-visible gain, so behind F3 and the stitch rounds): one worker job queue
    (four hand-written ones today, one with a time limit); matrix into files_flow; bounding-box copies
- [x] **F3 Atomic releases** (v25): sw.js lists every file with its SHA-256 and installs a release only when every
  file fetched is its copy; the page's files come from that one set; a new release waits for the page's Reload or for
  every tab to close; the cache's name carries a fingerprint of the set. `tests/upgrade.sh` proves it in a browser
  (whole on A; B waits and is offered; Reload gives all B; a half-published C is refused); `sw.test` (CI) keeps the
  hashes current. The name check stays a scratchpad tool (it needs TypeScript fetched): `sw.test`'s import check is
  the in-repo guard for moved code

Phase 2, stitch quality (measured against the scoreboard, VM-checked):
- [x] **S1 One sequencer** (entry, exit, hidden travel, trim or loose, locks in cover: shared by every builder)
  - [x] v26: script pieces chained by the moves as sewn (after the arch, wave or bridge bend) and sewn in one go
    where their columns touch (`recipes.js` `LINK`). Arcs and ovals: wasted moves 52 -> 13, trims 513 -> 444;
    bookmark names 4 -> 1. The 13 left are 1.5-2.3 mm gaps between columns: a stitch there would show.
  - [x] v27: print letters start partway along a plain stroke and, where reading order leaves loose threads,
    every second or third letter is sewn first (small print loose 27 -> 0, wasted 33 -> 5; caption starters
    12 -> 2 and 13 -> 3; travel about doubles); tie-ins 0.7 mm, or 0.5 where the next point is 0.7 on (zero ties
    73 -> 0 in every group); appliqués in one thread sewn stage by stage together (two take 3 stops, not 6)
  - [x] v28: the planner for frames, appliqué and quilting was measured and not built (9 avoidable moves in 167
    files, 6 of them lettering on frames); Zoë's dots, the T of "Tabitha" sewn through
  - left, closed 2026-12 (owner: work the backlog only where it is still worth doing): one wasted move in `st_lines_JosefinSans` and one 2.7 mm loose thread in Zoë's ë: below what
    anyone would see or snip twice. flow_lint's "loop" on print letters sewn as read is the cost of the no-connector rule
- [x] **S2 Density at the source** (v28): runs give way as they are built (`recipes.js` `EASE`), fans settled
  before sewing. Files at the 24 limit: frames and fills 61 -> 0, arcs and ovals 23 -> 0, bookmarks 19 -> 4,
  towel 16 -> 6, starters 9 -> 0; `relieve` removed about 1,640 points on v27, now 9 outside pictures.
  - left, closed 2026-12 (owner: work the backlog only where it is still worth doing): towel names and 8 pictures reach 24, the limit, never past it (the checker passes them); the
    doctor's `crowd` onto `density.js` changes bytes for no one. Done 2026-12: the lines of one piece are one font size (lettering.md: a
    line of digits was sized a third smaller, "2026")
- [x] **S3 Vector fills** (exact edges, edge-run underlay, pull and density by fabric, contour fill)
  - [x] v26: rows worked out from the outline (row-end error 0.06 mean / 0.19 worst -> 0), edge-run underlay,
    pull by fabric (`recipes.js` `FILLS`), sections sewn in row order. 41 files: trims 182 -> 140, loose 22 -> 13,
    wasted 36 -> 17; 12 test fills 420 -> 237 ms
  - [x] v28: fill in rings (patch pattern "Rings", Rows/Rings on filled motifs); patch fills travel under the
    satin edge (heart patch 2 trims -> 1, scallop 4 -> 1)
  - left, closed 2026-12 (owner: work the backlog only where it is still worth doing): ring fill's 190-280 ms and 5 trims round a carved monogram, and batch files for motifs on knit
    and towel: the Design tab is not the product now (the paid site is pictures only)
- [x] **S4 Pictures** (shapes made sewable first; no tiny stitches, zero ties or exposed locks)
  - [x] v26, Filled: flecks take the colour round them, travel along the shape's own edge, no tiny row links,
    locks under their own rows. 12 samples: trims 1464 -> 1162, loose 153 -> 67, tiny 336 -> 0, zero ties
    164 -> 5, exposed locks 173 -> 90; corpus trims 791 -> 538, loose 73 -> 9. Digitizing about 25 % slower
  - [x] v27: Small details, "Leave out specks" (default) or "Keep all" (v26's bytes); digitizing back to v25's
    time. 12 samples: trims 1162 -> 1119, loose 67 -> 51, wasted 39 -> 31. A third, bolder level was built
    four ways and dropped (`docs/pictures.md`): what is left of a picture's trims is whole sprigs, stems and
    letters
  - [ ] exposed locks (90: mostly dots that are their own lock; flow_lint no longer counts a lock-only run, 2026-12:
    pictures, filled 65 -> 5 on v51);
    thread matching (9 of 113 hued colours on a grey thread: measured, left); Line drawing's ring moves;
    picture_history folded into picture_corpus

Phase 3, friction and features:
- [ ] **U1** open tester findings, then a fresh three-tester round on the live site
  - [x] v26: the findings that are UI only (see `docs/app-ui.md`)
  - [x] v27: Picture and Open code loads after the first design is up; the page's own fonts after the first
    preview, over stand-in faces of the same width (slow phone: first paint 4.0 -> 1.8 s, first preview
    17.7 -> 14.1 s; desktop first visit 0.8 -> 0.45 s). The rest is bytes: scripts 376 KB, Great Vibes 158 KB
  - [ ] tester round on live v27 (2026-11-11, cut short: newcomer 7, hobbyist 7 on 4 of 8 tasks, expert 6 on
    2.5 of 8). No P0 or P1. Open, by the path each belongs to:
    - stitches: the ë of "Zoë" in Great Vibes at 19 mm has its dots joined by a sewn line (reads "Zoē": the
      v26 join rule reaches a letter's dots); "Tabitha" in Allura 20 mm on an arc has 4 trims in one word (T bar
      to stem 0.63 mm apart, each part ending back at its own start); a 27 mm trim inside one connected patch
      fill; satin border fanning onto one pivot at a heart's tip and cleft (23-24 hits); a lock's sideways hit
      showing beside a one-thread stroke; wide script columns (2.2 mm) with a centre run only
    - [x] truth of what is said (v28, 3227c0c and 849dc37; re-checked on v51, 2026-12-12, said_flow 31 of 31 with
      every case run): the Stroke label reads the file (`sewsThin`: 5 mm thin, 6 and 8 mm bold, as sewn); "Keep
      all" says "Every speck is sewn" and names the dots as sewn round "with either choice"; a caution in the
      checkup is a note; ufront.pes resized keeps Lavender (`ownPalette`); gnome.pes with words added keeps its
      placement-line steps
    - [x] names batch: a hoop turned on purpose stays turned for every name (v28; said_flow)
    - [x] editor (v28; said_flow, and measured on v51): a zoomed drag off the selected piece slides the view; the
      opened design's size slider is 204-274 px at 820, 390 and 1413 px wide (`.range.wide`); notes clear of
      Download and Send at 390, 820, 1024 and 1413 px; the stats chips are one row that slides, faded at its
      right edge, on a phone; Fit to hoop says how much bigger, with Undo; a machine with the same hoop is no
      Undo step and says "Set for the ..."
    - [x] editor, decided 2026-12 (owner: "make the most logical choice"): the name keeps following who it's for,
      else the biggest words, else the starter. It names what is sewn; a name typed in Rename stays. An untouched
      starter is named after its sample words (Ashley.pes) because those are what it sews
    - [x] pictures (v28; on v51 with etsy_1): the Small details note sits 6 px under the control; "Show them"
      rings what was left out (2 rings for "5 specks": the others are one stitch each, not ringed); the rose
      print says "a busy picture ... 11,167 stitches in about 180 separate pieces" by Download
    - [x] pictures, decided 2026-12: a busy picture is one of the verdict's "won't sew well" items (its pieces in one
      line; the numbers and fewer colours stay by Download), so "Good for stitching" never stands over it; "Show
      them" says "2 of 5 (the rest are a stitch or two)" when it can't ring them all
    - [ ] pictures, left: "Leave out specks" gave more loose threads than "Keep all" on one (stitches)
    - [x] from (c): the cut file says it's for the cutting machine only (toast, titles, the done dialog), now
      in the chosen format's name (it said ".pes" beside a Bernina's .exp, as did the names batch's note);
      Ctrl+S / ⌘S puts focus on Download from the Words box
    - asked for by the expert: lettering on a circle by radius; per-piece density, underlay and pull; entry and
      exit points; trim-or-connect for small text
    Reports and screenshots: the session scratchpad's `ut27/` (not kept in the repo)
  - closed 2026-12: first load further only with a build step, and the site has none by design (scripts shipped without comments needs (scripts shipped without comments needs
    a release step; a lighter first starter font changes the starters)
- [x] **N1** layout tools (v28, Arrange box: repeat in a circle, one in each corner, flip, monogram orders).
  The ring and corners use the hoop's centre, not a frame's
- [x] **N2** borders and quilting (v28: Decorative line with scallops, diamonds and blanket stitch; blanket-stitch
  appliqué edge on frames; crosshatch and stripes). Not built: shaded fill; blanket edge on appliqué letters and motifs
- [x] **N3** use your own font file (v28: .ttf and .otf, kept in the browser; a saved design opened elsewhere
  falls back to the default font)
- [x] **N4** more Brother machines and hoops
  - [x] v27: "My machine" choice; Brother SE2000 (5x7, 4x4) added
  - [x] v28: writer change W1 (160 x 260 page for designs no 5x7 holds) and the Brother NQ1700E (6x10); unproven
    on a 6x10 machine
  - parked 2026-12, nothing to prove it on (the owner sews on a PE900, 5x7): 6x10 machines wait for writer change W1 (`docs/writer-changes.md`; started on branch `w1-page`: no page
    bytes established yet, the trial PE-DESIGN cannot save, so Brother's 379 samples are the only source: run
    that branch's `tests/vm/measure.ps1`); 4x4-only models (SE700, PE545)
    wait for a published fact: whether they cut jump stitches

## Cycle 2: as good as the best commercial PES (owner, 2026-11-11)
The work runs as a loop: fresh review, plan, improve, release. The bar: every file matches or beats the best
professionally digitized PES measure by measure, and stays compatible with the machine chosen. The fresh review
of v28 (agents that had not seen the work) found:
- The "Brother-made" reference files on this machine are not Brother's: three commercial designs from other
  software, three hobby-tool files, three poor auto-digitized ones, one conversion. Earlier "better than Brother's
  samples" lines were measured on those. Brother's 379 real samples are inside the PE-DESIGN VM only.
- Against the three commercial designs: our fills lay 2.8 mm of thread per mm² where they lay 6.0 (rows 0.35 mm
  apart against 0.18-0.20, lattice 2.5 mm against 1.1-1.3; closed in v39, stitch-model.md "Cover"); pictures and fine lines have 47 % of stitches under
  0.8 mm against 5-7 %; pictures trim 12-28 times per 1,000 stitches against 0.4-1.8 and pile colour on colour
  (to 32 hits/mm²); the inside of satin curves crowds (same-side gap p5 0.21 against 0.28); every fill is at 45°;
  36 % of wide print columns have no underlay. At or better than them: trims on lettering, borders, patches and
  quilting; loose threads; tied ends; colour order; satin borders.
- Code: a second open tab is not reloaded at a release (mixed files); a failed fill job can leave Download
  waiting; ring fills 3-5 times slower than rows and unguarded; check.sh skipped batches for borders.js/ownfont.js;
  the scoreboard never fails; 8 own fonts with no way to remove one.
- An agent can make a file only by reaching into internals: no entry that returns bytes, verdict, steps and
  warnings as data; lettering needs a browser; the verdict is prose; a design as data is undocumented and bad
  input is silently changed; the skill is stale.

- [x] **P0 References and the parity scoreboard**, closed 2026-12 (owner: work the backlog only where it is still worth doing): superseded by T0, the blind jury
  against ZigZag on customer pictures (an outside reference, AGENTS.md "Judging quality").: Brother's samples measured (out of the VM, untracked),
  more commercial designs gathered (untracked), eight numbers per kind beside the professional range, printed by
  check.sh and failing when a row gets worse; batch pruned (504 files: only cases that guard a distinct path)
- [x] **Tester feedback, pictures (v29)**: the white inside a design sewn and said; textured pictures smoothed;
  a verdict under the picture; any thread for a colour; Paste a picture; a hole measure in the picture corpus
- [x] **P1 Fills and pictures**, closed 2026-12 (owner: work the backlog only where it is still worth doing): superseded by T2/T3 (fills from traced outlines).: bare patches inside fills (the corpus's new `holes`: 20 on the corpus, 48 on
  etsy_3; dropped pieces to the neighbouring colour, thin bands absorbed, overlap both ways), a fill's rows chosen
  off its edges' direction (a 3 mm diamond's edge 15° off the rows sews ragged); fill cover, lattice and angle; ring fill off the page's blocking path; even run
  lengths; an all-colour density limit; cross-stitch in rows; picture trims
- [x] **P2 Satin and lettering**, closed 2026-12 (owner: work the backlog only where it is still worth doing): the digits-only size fixed (2026-12); the rest are
  Design-tab details, not the product now.: short stitches inside curves, underlay under print columns, towel counters,
  the digits-only size bug, crosshatch travel, locks on opened files
- [x] **W5 Other formats out** (owner approved 2026-11-13): DST, EXP, VP3 from the clean-room spec, through
  the gate, a "File for" choice by Download; JEF waits for Janome's measured thread order
- [x] **A1 Agent-drivable**, closed 2026-12 (owner: work the backlog only where it is still worth doing): a public `make(job)` would hand out the engine the paid
  build keeps on the server (the skill drives the page as a person does).: one job format with validation, `make(job)` returning bytes, verdict, steps and
  problems as data (the UI calls it too), page API and link form, a command-line tool (macOS), docs and the skill;
  with it the two-tab reload, the stuck fill job, removing an own font
Unproven until sewn, in the order to sew: fill cover, small print order, script joins, ring fills, the 6x10 page.

Ask the owner first: photo stitch, free-standing lace, 3D puff. (Other formats out: W5, JEF still to measure.)
Not planned: wireless send, FCM cut files, BX fonts, an AI helper.

## Cycle 3: ZigZag parity
What ZigZag (an open-source embroidery editor) lets a maker set, made here from its clean-room spec
(`docs/zigzag-spec.md`), wherever it doesn't break a rule of `AGENTS.md` (where it does, ours wins). Each round
leaves a design with no setting byte-identical.
- [x] **Z1a Per-piece settings record and fill settings** (spec 1.1, 1.2): `stitches` on a piece, saved and copied
  with it, clamped (`recipes.js` `FILL_SET`); a fill's angle on a shared row grid, rows apart, stitch length, reach
  past the edge, what goes underneath; the editor's Stitches section
  - [x] record, fills and the editor (`settings.js`); batches byte-identical with no setting; `st_fillset_*` cases
  - [x] proven: check.sh (534 of 534 files pass the checker; sw.test stale hashes only, written at the release),
    the editor at desktop and phone width
  - [x] merged and released (v30)
  - left: a filled motif's edge run never sews (laid 0.4 mm inside, rows inset 0.6: every point dropped;
    `docs/decisions.md`); with "Edge only" underneath, the travel to the first row shows between open rows
- [x] **Z1b Satin settings per piece**, closed 2026-12: expert settings for the Design tab, hidden on the paid site (spec 1.3)
- [x] **Z1c Start and end points, trim or pause after a piece**, closed 2026-12: expert settings for the Design tab, hidden on the paid site (spec 1.5, 1.6); with it, the underlay's travel
  to the first row ending where it hides
- [x] **Z2 SVG import**, closed 2026-12: expert settings for the Design tab, hidden on the paid site;
  SVG in came last in the bake-off (our own trace beat it) (spec 2)
- [x] **Z3 Stitch types we lack or half have**, closed 2026-12: expert settings for the Design tab, hidden on the paid site (spec 3)
- [x] **Z4 Test swatches**, closed 2026-12: expert settings for the Design tab, hidden on the paid site (spec 4)
- [x] **W5 Other formats out**: DST, EXP, VP3 released (v30), see Cycle 2's line
  - closed 2026-12, no source to measure (archive/w6-jef keeps the work): JEF: Janome's thread order measured on Janome's own software (`docs/formats-out-spec.md` §7)
  - [x] Open tab: a DST with two colour changes in a row (an empty block) failed the doctor's fixes ("fewer thread
    colours than colour changes"). Passes since the threads-per-block work (checkup `blockThreads`); held by
    tests/doctor.test.mjs (empty block at the start, the end, between, with a jump between: every fix validates)

## Cycle 4: picture to stitches, the best there is (owner, 2026-11-13)
Owner: makers will bring their own art, often made with AI, so turning a picture into stitches is the product:
"world class at turning picture to stitches, work with all machines, push the state of the art following all
guidelines and perhaps even come up with novel ways". Cycle 3's remaining rounds wait behind this one (Z2 SVG import
joins PX1's shape path). Every round keeps the hard rules of `AGENTS.md`; nothing is proven until sewn, so each
stitch round ends with a small sew-out pack.
- [x] **PX-R State of the art**: papers, commercial auto-digitizers' published behaviour, where they fail;
  `docs/research/picture-sota.md` (ideas and numbers only, credited; no one's code)
- [x] **PX0 Looks like the picture**: a realistic thread render of a file and a score against the source picture,
  beside the stitch scoreboard in the picture corpus; a corpus of AI-style art (flat illustration, logo, cartoon,
  mascot, photo) drawn or made here. Done: `tests/look.js` (render + score), 26 pictures in
  `tests/browser/art.js`, the "looks like the picture" table in `picture_corpus.sh`, baseline
  `tests/fixtures/look.json` (the numbers PX1-PX4 must beat; reading them: `docs/testing.md`)
- [x] **PX1 Picture to clean shapes**: fewer, smoother regions; slivers merged; curves fitted; small details kept
  on purpose (`regions.js`: blend bands, flecks, smoothed edges; layers under later colours; the Thread colours count
  holds with the closed-in white; numbers in `docs/pictures.md`)
  - left: art_line_mandala's look -5; a closed-in panel inside a sewn frame left as fabric at a full count; the
    dog's shading rim, brown ears sewn near-black and soft drop shadow are thread matching and soft-shade rules
    (palette), not shapes
- [x] **PX2 Stitch types like a human digitizer** (after PX1): thin strokes as satin columns, outlines as run or
  satin, areas as fill, dots as satin; back to front, hidden fill removed, pull by fabric
  - done: strokes 1-4 mm as satin columns walked like lettering, small blobs as satin dots, strokes cut off fills,
    hairlines as runs, the picture's hits eased to 19/mm² (`docs/pictures.md` "Stitch types"); corpus look +0.8, no
    kind down, files at the density limit 5 -> 3; released v33
  - left: trims +1-2 % and bare locks +6-11 on the samples; satin outer corners at star points and square column ends (holes 22 -> 49 mm²; a mitre tried: `px2-mitre`); tapered strokes and
    leaf halves as satin; back to front beyond light-first; a sew-out of picture satin (list in `docs/pictures.md`)
- [x] **PX3 Fill direction that follows the form**: each region's rows at its own angle, or curving with it
  (`docs/stitch-model.md` "Direction that follows the form")
  - [x] each part's angle scored over a sweep, the principal axis and the edges' direction (fewer row ends, no
    ragged edge, never more sections than today's angle); Follow the shape for patches and filled motifs; pictures
    with `direction: "auto"` (a one-line hook in digitize.js; the Picture panel doesn't offer it yet)
  - [x] curved rows: level lines of a fitted stripe field, never closer than the spacing, where they beat straight
  - left (the Picture panel's choice and the default: C5-DI); curved rows with
    singularities (a disc's, a star's middle) and rows that end inside a narrowing band; sewn proof
- [x] **PX4 Shading** (after PX1): two-colour blends by density, colour mixing for photos and gradients. Done:
  `core/shade.js` (soft borders gated to real shading, the two threads that meet, a line screen on one grid and
  angle), the Soft shading choice; patents and numbers in `docs/pictures.md`
  - left: the gain is small (gradient +0.5, pet photo +0.2, watercolour -0.2): the palette cuts a gradient into a
    few threads and only their borders blend; a gradient into the fabric (soft shadows) is not blended; no sew-out
- [x] **PX5 Every machine**: machines and hoops of Janome, Bernina, Husqvarna/Pfaff, Tajima-format machines from
  the makers' published specs (machines.js, cited); the machine sets the file, the checks use its field and limits.
  Left: JEF once Janome's thread order is measured (a Janome trial in the VM), Singer and the no-jump-trim machines
  (a loose-thread count for machines that cut nothing between parts), fields past 409.6 mm (writer-changes W1c)
- [x] **PX6 Art that stitches well**: an "ask your AI for…" guide and a check of the uploaded picture saying what
  will and won't sew well, and why (`artcheck.js`, `artwords.js`, `recipes.js` `ART`; docs/pictures.md)


## Cycle 5: pictures a digitizer would sign (2026-11-16)
From v34's picture corpus (239 scored cases, 254 files passing pe900_check), the 15 lowest look scores per style
viewed by reviewers who had not seen the work, plus cycle 4's leftovers. The look baseline was re-saved first under
the corrected thread render (highlight is the thread's own colour brightened: added white drew Black as grey sRGB 66
and Prussian Blue as lavender), so every number below is on that renderer. What a human digitizer would do
differently, by style:
- Filled: soft edges, JPEG halos and drop shadows learned as threads (a 50 px icon's blur sewn as 4 pastel satin
  rings; a navy title's shadow sewn orange, another's as a Silver fill); closed-in white wrong both ways (the line
  mandala's 95 mm white disc and its 24 dots lost: PX1's "cause not found"; a D's counter sewn beige; a framed
  panel left bare with no word, 86 -> 52); muted and dark threads (navy -> Ultramarine, dusty red -> Carmine, an owl's
  near-black outline Prussian Blue); thin rules dropped ("2 colours" sews 1); small lettering as fuzzy satin fans and
  travel showing on top (a logo's 22 trims).
- Line drawing: inner lines lost where colours are near (no mountain ridge, owl wings, robot grille) because edges
  come from the quantised labels; one weight and one thread for everything (bold strokes and text as hairlines, every
  line the darkest thread); fat shapes traced twice or skeletonised into one wobbly spine; sticker die-cut borders,
  spurs, open junctions; 23-40 trims on text and doodles.
- Cross-stitch: no backstitch, so every line thinner than a cell is lost; line art filled with white crosses (the
  closed-in white rule sewing the paper inside a stroke); one 2.5 mm cell for every picture (text unreadable, dots 0,
  1 or 4 cells); travel bars across open fabric, 21-34 trims.
- The scorer itself: Cross-stitch colour is 0 on right threads (two 0.4 mm diagonals cover ~43 % of a cell; the blur
  averages in fabric) and is registered half a cell off (picture centre vs grid centre); a line drawing is scored
  against the filled picture (colour and shape, 55 %, measure the style, so a near-perfect trace scores 28 and one
  missing its ridge 36); fabric taken from an unsewn frame; SSIM on flat areas.

Rounds run in parallel, each in `.worktrees/<id>` on its own branch from `origin/main`, with its ports and the
files (or functions) it owns. Browser batches, `picture_corpus.sh`, `check.sh` and the VM take one lock
(`lockf .worktrees/heavy.lock ...`) so only one runs at a time (16 GB). A round is proven by look score + scoreboard +
pe900_check against this baseline and ships as its own release (`docs/releases.md`).
- [x] **C5-LK The score sees each style as a person does** (tests/look.js, look() in picture_corpus.html): Cross
  colour on covered thread only and registered by the grid's origin; line drawings scored against the picture's
  edges and ink centre lines (recall, precision, doubling, line colour, weight), self-tested with degraded tracings;
  fabric from inside a sewn frame; no SSIM on flat areas. Re-saves the baseline at release.
  done: look.js per style (`perceived` thread cover, `lineScore`/`lineRef`, `frameOf`, flat-area SSIM, cross at half
  a cell on the grid's origin) with line and cross self-checks; Filled 80.4 -> 81.8, line 42.2 -> 81.6, cross 41.5 ->
  70.5 (testing.md). left: the releaser re-saves look.json (new one in the c5-lk scratch dir); a pale backdrop panel
  left bare still counts as ink left out; die-cut borders count as traced; the worker could send `origin` and `cell`.
- [x] **C5-CO Colour (PX7, built for real)**: near-black hue fade from L 15, far threads capped with a chroma gain,
  3x3 soft-edge sampling (the text PX7 wrote and never coded); fringes and shades judged in mm and relative to the
  source's pixel size; a shade never given another design colour's thread; muted navy/dusty red/near-black picks.
  Owns palette.js, regions.js. done: PX7's four parts; flat judged at the picture's own pixel (tiny_50px 6 -> 2
  threads); shades judged where the colour is two steps deep (soft_shadow's shadow left out at every count, never
  orange/Silver); closed-in shade stays fabric. left: muted picks (navy -> Ultramarine, dusty red -> Carmine, owl
  outline -> Prussian Blue: a chroma penalty in the choice fixed them and broke etsy_1/3's olive and mauve), the
  owl's wings+body merge (keeping them cost its outline), judging in mm (colours are learned before the size).
  Owns palette.js, regions.js.
- [x] **C5-SA Satin finish (PX2 leftovers)**: mitred outer corners at star points (`px2-mitre`: holes 48.8 -> 44.0
  mm²), square column ends on bold strokes, bare locks back down (PX2 added 6-11 on the samples), tapered strokes and
  leaf halves as satin, small lettering as columns not fans. Owns digitize.js `columnNets`/`netStitches` and the
  stroke part of `build`, recipes.js `COLUMNS`.
  - done: mitre ported (holes 48.4 -> 42.9 mm², star outline 5.4 -> 2.1), tapers and leaf halves as satin
    (`taper`), stitches square to the line's run (`steady`), a small counter keeps its ring; look by kind within
    -0.2..+0.1, batch trims 1,120 -> 1,114 (`docs/pictures.md` "Stitch types")
  - left: bare locks unchanged (86: ~60 are sub-1 mm fill dots, specks; the rest fill tie-ins on sharp tips, none
    columns); square ends had no measurable holes left; E corners and D bowls round small counters still fan (needs
    the letter's strokes, not a skeleton)
- [x] **C5-KE Keep what matters, cut what costs**: v34's blends cost (60 mm sunset loose 1 -> 7, icon trims 6 -> 11);
  closed-in white (the mandala's disc and dots, sewn counters, a panel left bare said in the note); thin rules and
  dots not dropped; travel under later stitches. Owns shade.js, digitize.js `keptParts`/specks/`lostLines`.
  - done: the paper inside a line drawing left as fabric and said (`lineInside`; mandala 66.6 -> 75.1 and 71.3 ->
    81.5, its dots back); blend travel under the later thread's rows (icon trims 17 -> 10, sunset 60 mm 21 -> 13 and
    loose 7 -> 0); faint hairlines and dashed lines sewn (pc_rules 60 mm 70.8 -> 75.4); a bare panel that is most of
    the design said as what to sew it on. Filled: line art +4.9, drawing +1.2, trims 1,635 -> 1,554, loose 33 -> 25
  - left: pc_rules' red rule and the owl's 60 mm chevrons are lost in the labelling (palette, C5-CO); a bold
    letter's counter on the fabric (panel's D) is still sewn; soft_shadow's O counter
- [x] **C5-LN Line drawing a person would trace**: edges from the unquantised picture; each line its own thread and
  weight (run, triple, satin column, dot from the measured width); one centre line per band, outline only for fat
  shapes; no die-cut borders or spurs, closed junctions; routed by word and column. Owns digitize.js `lineArt`,
  `lineEnds`, raster.js.
  done: colours told apart finer than threads (`fineColours`), each line in its own thread, weight from width (run,
  triple, satin, satin dots), soft shadows/gradients/blend rings not traced, one centre line per band to 4 mm, ticks
  dropped, lookahead routing; line look 42.2 -> 54.2, trims 8.6 -> 8.8. left: laurel chains as one wobbly satin, a
  50 px picture's blurred rim as a satin ring, travel along sewn lines, lock ticks on small circles.
- [x] **C5-XS Cross-stitch a stitcher would chart**, closed 2026-12 (held since 11-16, kept as tag
  archive/c5-xs; cross-stitch is no customer's ask):: backstitch over the crosses for lines under ~0.6 of a cell;
  closed-in white only inside a filled colour; cell size and grid offset per picture, half crosses on diagonals;
  travel hidden under crosses to come, rows per colour. Owns digitize.js `crossStitch`.
  held (2026-11-16, branch `c5-xs` 6e4b5df, not shipped): measured with the corrected look score (C5-LK) it is a
  net loss: 9 cross cases 3+ down (doodle sheet 77 -> 59, monogram 63 -> 51, photo cat 88 -> 77, white_inside 79 -> 71),
  2 up (line mandala 23 -> 43, line cat 43 -> 59: the closed-in white fix), and busy pictures cost 2.5-5x the trims
  (etsy at 100 mm: 19-58 -> 90-244). Its gains were measured on the old score. Next: keep the closed-in white rule
  and backstitch for thin lines, re-judge the smaller cells and grid offsets on the corrected score, and a trim budget.
- [x] **C5-DI Direction (PX3 leftover + novel)**: Follow the shape on the Picture panel and whether it is the
  default; trial: each region's angle from the picture's own texture or brush strokes (structure tensor), kept only
  where look and pe900_check say so. Owns picture.js direction UI, digitize.js `form` hook, fill.js angles. Wave 2.
  - done: Follow the shape on the Picture panel (More settings, off by default: trims -2.7 %, look +0.1, the flat
    landscape -3.7); curved rows no longer drop a piece of a part in pieces (a leaf unsewn, the bee's band); the grain
    trial measured and dropped (docs/pictures.md)
  - left: the landscape's neighbouring colours running one way under `dir=auto`; a sew-out before it's the default
- [x] **C5-AU Style chosen per picture (novel trial)**: Filled, Line drawing or Cross-stitch picked from the picture
  (flat colour areas, line share, photo-ness), proven on the corpus as the style a person would pick. Wave 2, after
  LN and XS (better styles change the choice). Owns artcheck.js and its picture.js hook.
  done: `chooseStyle` (thin-stroke share of the ink by local thickness, colours drawn in; `STYLE`) starts a new
  picture as a line drawing when it is one, the reason under Style; labels written first
  (`tests/fixtures/style_labels.json`), 69/74 agree (always-Filled 64/74), no filled picture moved; `picture_corpus.sh
  ... styles`. left: Cross-stitch is never chosen (photos measure like soft-shaded clip art); crayon/marker strokes
  and a sheet of doodles under a bold title start Filled.
- [x] **C5-SB Scoreboard**: `tests/fixtures/quality.json` saved again 2026-12 from v51's own batch files (main, not a
  round's), with flow_lint no longer counting a dot that is its own lock: pictures, filled lockOut 65 -> 5; the
  stitches (+978), trims (+15) and ends (+15) it had drifted by since the last save were v39-v51's.
- Parked: JEF (`w6-jef`) needs Janome's order for 27 more thread numbers; no source to measure them from yet (the 127
  Janome-sponsored designs gave 51).

## Cycle 6: what the machine showed, and a paid version (owner, 2026-11-18)

Sewn by the owner on sweatshirts: fills an open mesh, a logo's gap between two legs sewn white, an outline's satin
bunched at each inner corner of a K. Then: open the site to other people without giving the code away.

- [x] **S6-A1 Solid fills**: rows 0.25 / 0.2 mm, the turn on one needle point, underlay rows 1.25 mm, picture pull
  0.2 mm, the preview's thread at its real width, fill travel 2-5x faster (stitch-model.md "Cover").
- [x] **S6-A2 Choose what is sewn**: a tap leaves a sewn part of a picture empty or sews the fabric's colour
  (pictures.md `applyAreas`). A see-through picture is sewn exactly as cut out already.
- [x] **S6-A3 Mitred corners**: a picture outline's sharp corner as two straight legs (stitch-model.md "Satin").
- [ ] **S6-A4 Sewn proof** (the ladder is in T5's sew folder): the owner sews the cougar and the K again (v39 or later), and the ladder
  (`node tests/ladder.mjs OUT.pes`: four 22 mm squares at rows 0.4 / 0.3 / 0.25 / 0.2 mm, a line above the 0.4 one)
  if the cover is still in question.
- [x] **S6-A5 Picture clean-up tools** (v40): Rub out and Join two colours in "Choose what is sewn", Crop beside
  Rotate; the dialog's changes are kept with the last picture over a reload (pictures.md).
- [x] **Corners elsewhere** (v40): the mitre's point is cut short at corners sharper than square; lettering and the
  Design tab's borders were measured and keep their fan (stitch-model.md "Satin corners").
- [x] **What v39 cost**, measured: the look score's fall is the pull alone, the trims' rise is fills with holes
  (stitch-model.md "Cover"); `look.json` re-saved.

**The paid version (owner, 2026-11-19: cut over now; Picture and Open first, Design follows).** Until the cutover
the present site stays live from the public repo and gets every fix. One codebase, two builds, no build step: the
page takes everything that *makes* stitches from one module, `js/engine.js`; the public build swaps that file for
`js/engine-remote.js`, whose jobs run on AWS Lambda (the same `js/core` files). What only *reads* a file (the
reader, the counts, the checker's rules, the drawing) ships in both builds: it is not what is being protected.

- [x] **C1a Split read from make**: the read-side code the page needs moves out of the engine's files into its own
  (the checker's limits out of `recipes.js`, the hoop turn out of `design.js`, the checkup out of `doctor.js`, a
  picture's canvas work out of `digitize.js`), re-exported where it was. Proof: batches byte-identical.
- [x] **C1b One door**: the page imports what makes stitches only from `js/engine.js` (the picture and doctor
  jobs, a picture's plan, the fixes, the gate, the Design tab). Proof: batches byte-identical, check.sh.
- [x] **C1c Server engine**: `server/handler.mjs` takes the workers' job messages (pixels sent raw and gzipped: no
  canvas on the server for pictures), keeps the whole file, answers with the preview. `Design` marks underlay and
  locks; the preview is the file without them. Proof: the same jobs through the server and the page give the same
  whole file; a file rebuilt from the preview fails the checker's lock rule.
- [x] **C2 AWS**: Lambda (concurrency capped) behind CloudFront, S3 for kept files (30 days), DynamoDB for codes
  and per-address limits, a $5 budget alert; `server/admin.mjs mint`; `POST /file` runs the gate and spends one
  use of a code. Free tier; the owner's account already holds his older sites (left alone).
- [ ] **C3 Thin client** (built and working against the live server, 2026-11-19, with 2,000 previews a day and 300
  requests a minute per address, lifted by a code; still to do: the offline copy tried in the public build, ui
  checks on it): `engine-remote.js`, a script that writes the public file set, a guard that fails if that
  set can reach a file that makes stitches, the Design tab shown as coming, the code dialog at Download, a
  privacy and terms page (pictures are uploaded). Proof: ui_sweep and files_flow on the thin build.
- [ ] **C4 Cutover**: the source repo renamed and private, a fresh public repo with only the thin build at the
  same address; the owner runs the full app locally and testers get codes. Each step that cannot be undone is
  confirmed with the owner first.
- [x] **Trial address** (2026-11-20): the public build at 4gables.com/needleworks-next (repo `4gables/needleworks-next`,
  built files only), swapped onto the live address at C4. The paid site does pictures only (owner): no Design tab.
- [x] **C5 Small lettering in pictures** (v42; pictures.md "Small lettering"). Then Stripe.

Limits accepted: the code and its history have been public (0 forks, 0 stars on 2026-11-19); a visitor's browser
keeps the old engine in its offline cache until its next visit; preview stitches can still be read out of the page;
every setting change is a round trip.

## Cycle 7: as good as ZigZag on a customer's logo, and it sews (owner, 2026-11-21)

The bake-off (8 customer pictures, blind judge): ZigZag first on 5 (clean logos, a wordmark, a letter sheet), ours on
3 (busy art, flowers, a typed bookmark). Every ZigZag file failed our PE900 limits; every one of ours passed. ZigZag's
picture fed to our engine came last 5 times: our loss is in how we trace, not in what we are given. Past releases:
v33-v37 had smoother logo edges than v39-v50 (the solid-fill change serrated every edge); lettering is best now.
The cause, named in 2026-11-13 and parked: we stitch from pixel edges. ZigZag traces to smooth outlines first
(`docs/zigzag-trace-spec.md`, clean room).

- [ ] **T0 Judge**: the bake-off pictures plus the corpus' real customer pictures (20-30), our file and ZigZag's,
  one renderer, blind pairs; a stitch release keeps every pair it won. Our look score adds an unblurred edge
  measure and a "page sewn as thread" count, and learns from the pairs. Judged by three blind judges
  each with its own shuffle, majority per pair: one judge flipped two pairs whose files were byte-identical between
  runs (2026-11-21), so a single verdict is noise. Held-out pictures (drawn before any stitch was seen, never tuned
  on) are scored apart from the bake-off set; a change wins only if it wins on both.
- [x] **T1 One picture**: the Louisville L and the BYU Y traced to smooth outlines (spec 3.4, 3.8, 3.9, 3.12) and
  sewn by our fill; beside ZigZag's. Go on only if ours is as clean by eye and passes the checker. Done 2026-11-21
  (`js/core/trace.js`, `tests/trace_one.mjs`): blind judge preferred ours on both (BYU Y 4/5, Louisville L 5/5:
  true colour, white left as fabric, no seams); both pass the checker (density 9 and 11, 3 and 2 tiny). Our edge is
  still a little serrated where ZigZag's is straight. The Windows box check: both of ours fit; both of ZigZag's fail
  it (their PEC design box is not at the stitch minimum, the bug that sewed a design shifted and cut in half on a
  real PE900: AGENTS.md "PEC design box"), so ZigZag's files are not safe on a PE900 as written.
- [ ] **T2 Trace**: every Filled picture from smooth outlines; white is fabric (spec 3.10, 3.7); specks by area,
  thin parts kept (3.9); thin parts to satin or run, never fill (spec 8: ZigZag's density failure).
  State 2026-11-21 (branch trace1): flat art traced and sewn, strokes as satin (`js/core/tracesew.js`). Three
  blind judges, majority: bake-off set 7 of 10 (v50: 3 of 8), held-out set 3 of 6. Every unanimous loss is small
  lettering (2-4 mm: strokes about 0.5 mm, too thin for the column test, left to 45 degree fill whose row ends serrate
  each edge) and one painted (non-flat) picture. Next: small text found in the traced shapes and sewn as v50 sews
  it (centre run and a narrow satin along each stroke), then the same jury on both sets.
  Against Ink/Stitch 3.3 (Inkscape 1.4.4 Trace Bitmap, colours matched per picture, Ink/Stitch defaults; same jury):
  bake-off 7 of 10 ours (6 of 9 without the derby, where Ink/Stitch wrote an error marker), held-out 4 of 6. All
  16 Ink/Stitch files fail the PE900 checker (density to 59, tiny to 25 %). Its wins: the BYU Y, the cougar (cleaner
  edges, no travel lines), the letter sheet, the badge and the crest (small text): the same two causes as ZigZag's wins.
  Parked 2026-12 until T5: another screen-judged pass is what AGENTS.md "Judging quality" warns against (nothing sewn
  since v39), and the jury's ZigZag files and tools are gone (ZigZag's renders and the sources stay on the private
  bake-off page). The sew set is made instead (T5).
- [ ] **T3 Edges**: fill rows end on the smooth outline at v39's cover; no serration. Parked with T2.
  2026-12: flat pictures' fills are traced and edge-run in the Picture tab (docs/pictures.md "Flat art's fills and
  the outline"), with an outline option; from the sweater logos sewn for the owner. Thin parts still pixel columns.
- [x] **T4 Words**, closed 2026-12: the tracer's satin strokes already sew small lettering as v50's columns do;
  re-setting read lettering in a font is a guess at the font, worth trying only if T5 shows the strokes losing.
- [ ] **T5 Sewn**: the owner sews ours and ZigZag's of two logos; that result overrides every screen judgment.
  Ready 2026-12-12: the owner's Desktop folder needleworks-sew-test (not in the repo): the ladder, and the cougar,
  BYU Y, Louisville L and Louisville School of Medicine logo at 90 mm, each as the app sews it (v52) and as the
  tracer does, with a README of what to compare. Every file passes pe900_check. ZigZag's files can't be in it (its
  PEC design box is wrong for a PE900, T1). The result decides whether the tracer goes into the app.

## Verdict
Strong, and kept: the machine layer (locked writer, PEC box, palette, locks, the 5 mm loose-thread rule, 24 hits
per mm² at every offset), the 4 mm satin border and staggered seams (both from real sew-outs), the exit gate, the
plain-words guidance, and stitch flow on frames, patches, in-the-hoop projects and script names (near zero wasted
moves; better than the Brother-made samples measured the same way).

Weak at the base:

| # | Problem | Evidence | Consequence |
|---|---|---|---|
| B1 | Stitch numbers are constants scattered through six files; fabric and thread weight reach the builders through module state (`wt`) that only `compose` sets | pieces.js `wt`, `sewnWith`; 0.3 / 24 / 5 mm / 1.5 re-typed in design, doctor, digitize, pieces, render | fit and collision checks outside `compose` measure 40 wt cotton stitches that are never sewn; a fabric can't change fills or pictures |
| B2 | Every builder plans its own start, end, travel, underlay and locks | lettering `order`, frames `enter`/`rings`, `applRoutes`, `routeFill`, quilting `chain`, doctor `restitch` | each flow fix is made five times; the open classes (rings on arcs, small print, picture moves) are all "the builder didn't know where the needle goes next" |
| B3 | Density is built over the limit and thinned afterwards; five copies of the hit counter disagree on what a block is | 161 of 439 files peak exactly at 24; quality `peak`, design `relieve`, doctor `slide`/`heat`/`crowd` | "spread, not piled" is met by deleting stitches; thick script crossings on the machine |
| B4 | Fills are raster: polygons drawn at 8 px/mm, rows sampled from the mask, one angle, one underlay | digitize.js `fillPolygon`/`tatami` | 0.125 mm edge steps on motifs and patches, slow carving, no contour or curved fill |
| B5 | Four modules of 2,000-2,900 lines; ui.js is one 2,700-line closure; geometry and colour maths copied 3-20 times | code audit below | risky edits; measuring is O(n²) per keystroke (1-2 s on 15+ pieces) |
| B6 | Errors swallowed | `verdictOf` returns "no problems" when the checker throws; a crashed doctor worker leaves Download waiting for ever | a hole in the one place that says "Checked" |
| B7 | Releases aren't atomic: network-first files behind a 10-minute Pages cache | 2026-10-31: new ui.js with old pieces.js | a release can look broken for 10 minutes |
| B8 | AGENTS.md is 830 lines, loaded into every session, round logs creeping back | "Round 12/13/14" blocks | rules get buried |
| B9 | "Better" is argued by hand each round | numbers rebuilt ad hoc | no standing scoreboard; overlapping test scripts |
| B10 | No sew-out since 2026-11-06; PE-DESIGN reads only the block the machine doesn't sew | tester history | every stitch change since is unproven on a machine |

## (a) Stitch quality, measured on release v12

`tests/flow_lint.mjs` and `tests/pe900_check.py` over the release's batch. "Wasted" = flow_lint's `avoid` (a move
that could have been a stitch, a hidden run, a better ring entry or a run started at its near end).

| Group | Files | Trims/file | Loose/file | Wasted | Other |
|---|---|---|---|---|---|
| Pictures, Filled (samples) | 12 | 122 | 12.8 | 48 | 336 tiny stitches, 173 lock hits outside cover, 164 zero ties; etsy_8: 374-466 trims, 50 loose |
| Pictures, Filled (corpus) | 54 | 14.5 | 1.4 | 22 | 12 hidden-travel misses, 31 zero ties |
| Pictures, Line | 44 | 9-12 | 0.1 | 39 | every one a ring left far from the next part |
| Pictures, Cross-stitch | 35 | 5-40 | 0 | 0 | |
| Small print 5-8 mm (`st_small*`) | 4 | 19-34 | 5.5-8 | 33 | 107 loose per 10k stitches: worst per stitch |
| Lettering on arcs and ovals | 49 | 8-9 | 0.1 | 49 | every one a ring |
| Caption starters (birth, bookplate, pet) | 5 | 19-25 | 3-4 | 24 | |
| Towel lettering | 19 | 1.5 | 0 | 0 | 17 of 19 at the 24 cap, about 40 windows at 22+ each |
| Frames, patches, motifs, in-the-hoop | 121 | 1.3-3.5 | 0 | 10 | clean; their density peaks belong to the lettering inside |
| Bookmark names | 97 | 6.6 | 0.1 | 4 | 19 at the cap (script crossings) |
| Brother-made reference | 11 | 19.5 | 5.1 | 1-3 typical | |

Also: satin gaps 0.31-0.42 mm (0.49 at 30 wt, by design), longest stitch 5.8 mm, no same-hole stitches, tiny
stitches only in Filled pictures.

Reading:
1. Filled pictures are the weakest output. Only 48 of about 1,460 trims are wasted moves: the trims are separate
   small shapes, so the lever is fewer and better shapes ("make it stitchable"), then locks in cover, no zero ties
   and no tiny stitches. More routing was tried before and is not the answer.
2. Files at the cap are script crossings and the towel lattice, not borders or fills. A lower cap was tried
   (18: 15 of 3,300 stitches dropped) and changed nothing, so the columns must be built not to pile.
3. Small print leaves the most loose thread per stitch; rings on arcs and in line drawings are entered at the
   wrong point.
4. Fills use one recipe: straight tatami at one angle, one crossing underlay at 2.5 mm with no edge run, pull
   0.15 mm a side on every fabric but knit. Published practice (Wilcom's help): pull 0.20 mm on cotton, 0.35 on
   T-shirt knit, 0.40 on fleece; tatami 0.38 mm rows, 4 mm stitches, quarter offsets; edge run plus a crossing
   layer under large shapes; centre run under 2-3 mm columns, zigzag under wide ones; satin split from 7 mm.

## (b) Missing features, value to a home user against effort

| # | Feature | Who has it | Value | Effort | Note |
|---|---|---|---|---|---|
| 1 | Mirror, repeat round a circle, wreath, corner set | Embrilliance, PE-DESIGN, Bernina | High | S-M | layout only; the pieces exist |
| 2 | Use your own font file | Hatch, PE-DESIGN, Embird | High | M | the lettering engine sews any loaded font; needs a glyph map and a "sews badly" check |
| 3 | Contour (spiral) fill, edge-run underlay | Ink/Stitch, StitchArtist, PE-DESIGN | High (look) | M | round S3 |
| 4 | "Make it stitchable" for pictures | nobody does it well | High | M | round S4; the top complaint about every auto-digitizer |
| 5 | Blanket-stitch appliqué edge; triple-run and motif-run borders | Ink/Stitch, StitchArtist | Medium | S | new border kinds |
| 6 | Crosshatch and stripe quilting | PE-DESIGN | Medium | S | reuses `freeMask` |
| 7 | Shaded (gradient) fill | Hatch, StitchArtist, Ink/Stitch | Medium | S-M | `blend` is half of it |
| 8 | Monogram layouts that show which initial goes where | Embrilliance, Artspira | Medium | M | asked three times by testers |
| 9 | More Brother machines and hoops | all | Medium | S | data in `machines.js` |
| 10 | Stitch-level editing in Open | Hatch, Embrilliance | Low-medium | M-L | experts only |
| 11 | Other formats out (DST, JEF, EXP, VP3) | Embrilliance, Hatch | Medium (sharing) | M | DST, EXP, VP3 done (W5); JEF waits for the measured Janome order |
| 12 | Photo stitch | Hatch, PE-DESIGN, mySewnet | Medium | L | ask first; a look shown before any engine |
| 13 | Free-standing lace, 3D puff | StitchArtist | Low-medium | L | later; unprovable without sew-outs |

Where we already lead: free, no account, any device, offline; instant name batches; plain-words steps and Sew
along; in-the-hoop projects made to size; cut files; "threads I own". The paid packages' users complain of price
tiers, Windows-only installs, subscriptions, and auto-digitizing that needs clean-up.

## (c) UX friction still open
From the round 13 reruns (scores 8/8/7, 8/8/7, 8/8/8); round 14's fixes have not been seen by a tester.

Classes that keep scores at 7-8: a one-tap fix that doesn't land; asked size against sewn size; one fact worded
differently on two surfaces; toast timing; discoverability; picture fidelity; expert stitch nits.

| Area | Open item |
|---|---|
| First run | "Make another in the hoop" hard to find on a phone; turned-hoop note long for plain fabric |
| Lettering | words fitted to the hoop (no frame) shrink with no two-lines offer; arch split lines 13 vs 17 mm; Alex Brush b, Quicksand V/M, Josefin N/M |
| Placement | "+ Motif" on a full coaster says no room; patch starter + Lettering lands below the initials |
| Preview | ornament ribbon loop not drawn; step view shows no front fabric at step 2 |
| Pictures | pastels and pinks matched to greys; cross-stitch can't hit the asked size; "make it stitchable" |
| Guidance | appliqué has 6 pauses where 3 would do; Sew along has no how-to-hoop or needle tip |
| Speed | empty preview for about 30 s on a slow first load; thread or fabric change on 15+ pieces 1-2 s |
| Trust | the random test twice saw Open saved switch the hoop (5x7 to 4x4), never reproduced |
| Asked for | bone motif (2), hoop and needle tips in Sew along (2), clearer monogram order (3) |

Unproven on a machine: everything since fa15b06 (4 mm border, staggered seams) and every stitch change of rounds
12-14; whether the PE900 cuts trims of 5 mm or less; Brother's own script fonts at crossings.

## (d) Code quality

| # | Problem | Where | Fix | Size | Stitch risk |
|---|---|---|---|---|---|
| 1 | Measuring is O(n²) per `make()`: `touchingAll` re-fits and re-clouds every pair; `fittedSizes` called about 40 times | pieces.js `touchingAll`, `near`, `cloud`; ui.js `pieceProblems` | one memo per make | M | none |
| 2 | `wt` is module state; `pacer`, `drawn`, `inking`, doctor's `G`/`COV`/`BOX` likewise | pieces.js, doctor.js | explicit context | M | byte compare; fits on 30/60 wt and towel may rightly change |
| 3 | Five hit counters with string keys; STOP is a block edge in one, not in four; `relieve` re-types 24 | quality.js, design.js, doctor.js | one module | M | byte compare |
| 4 | Swallowed errors | quality.js `verdictOf`; pieces.js `drawAhead`; ui.js `allThread`, `forNames`, `restitchFiles`; app.js fixed copy | surface them | S | none |
| 5 | Copies: point-in-polygon x3, marching squares x2, scanline fill x3, polyline-to-mask x4, bounding box about 20, signed area x4, CIELAB x3, luminance x4 (different thresholds), tiny-stitch removal x3 (rules differ), recentre over 200 mm x2, 12 hand-written caches | pieces, quilt, outline, digitize, doctor, render, sheet, gate | geom/raster/colour helpers, one `lru(n)` | S-M | byte compare |
| 6 | Module size | ui.js 2,901; pieces.js 2,553; app.js 2,271; digitize.js 2,081 | split: pieces into lettering, shapes, stages, fit, compose, clean; digitize into colour, fill, styles, plan; ui and app over one shared state | L | byte compare |
| 7 | Main-thread work: a second full compose for "one thread for everything"; the checker's full scan; carve's distance transforms; blend fills twice | ui.js `allThread`; app.js `setView`; pieces.js `carve`, `patchFill` | worker or memo | M | byte compare |
| 8 | Four worker queues, one with a time limit; quilt-worker imports all of pieces.js | app.js, ui.js | one job queue | S-M | none |
| 9 | Dead code: unreachable bookmark-engine branches in raster.js; `makeMask`, `problemsText`; about 20 needless exports; parameters never passed; `tests/browser/phone.html`, two unused fixtures | listed | delete | S | none |
| 10 | Tests that overlap | perf vs monkey budget; starters vs studio_batch; picture_history vs picture_corpus; matrix vs files_flow; surfaces vs sweep + monkey + steps_lint | fold in, retire | S | none |

Limits typed in more than one place, to come from `recipes.js`: 24 hits (quality, design, render, doctor); tiny
0.3 mm (quality, design x3, doctor x2, pieces); the 5 mm trim setting (geom, doctor, digitize, pieces); the
200 mm recentre (design, doctor); hoop slack `2 * MARGIN + 2` (digitize, pieces).

## (e) Left alone, and why
- `js/core/formats.js`, the golden files, the PEC box, palette 62-64, a trim on every jump: proven on Brother
  files and a real PE900.
- Lock shape, the 5 mm loose-thread rule, `moveCost`, 24 per mm² at every offset, the 2 mm margin.
- The 4 mm border with edge walk and zigzag (0.4; 0.34 tore the tear-away, 2026-12-16), and staggered seams: from real sew-outs.
- Everything recorded as "Worse:" or decided against, unless a round brings new numbers.
- Thread naming (swatch, the machine's name, "≈ Brand number"); clean room; no build step.
- No art engine before a look is approved; no new test scripts.

## How every round is proven
- A worktree of `origin/main` under `.worktrees/`; baseline batches built before any change.
- `zsh tests/check.sh origin/main BASE`: CI tests, both batches, `pe900_check`, byte compare, the scoreboard for
  baseline and new, files_flow, ui_sweep quick, monkey; area checks by what changed. Every job time-limited.
- Phase 1 rounds are byte-identical (exceptions listed one by one). Phase 2 rounds: the target group better, no
  group worse, every changed group explained and looked at on before/after contact sheets.
- VM: box check on the changed files, two opened in PE-DESIGN.
- Each stitch round ends with a small test pack of the changed designs and a list of what is unproven on a
  machine.
