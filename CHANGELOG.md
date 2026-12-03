# Changelog

## 1.1

Glyph shapes brought in line with SBOL Visual 3, a calmer default palette,
and a fix for the themes that came back unreadable.

### Added

- **`background`.** `theme` (the default) keeps the style's own page,
  `white` makes it exactly white, `none` paints no background at all so
  the figure takes the colour of whatever it is placed on. Several
  styles use a near-white page - `#FCFCFD` and the like - chosen to sit
  kindly under their glyphs, and that difference is invisible until two
  figures are pasted side by side onto one slide, where one of them has
  a faintly grey panel behind it. The contrast calculations follow the
  setting, so asking for white does not leave a dark theme's glyphs
  computed against a dark page.
- **`.tif` output, and `export_dpi`.** Give `outfile` a name ending in
  `.tif` and the figure is written as a TIFF, flattened onto white with
  no alpha channel and LZW compressed, which is the form most journals
  ask for. `export_dpi` (default 600) sets the resolution of `.png` and
  `.tif` in real dots per inch rather than an arbitrary multiplier: a
  16 cm figure at 600 dpi is 3780 px across. Needs `pillow` alongside
  `cairosvg`.
  Rasterising here rather than in a vector editor is deliberate. An
  editor's bitmap export goes through that editor's own renderer, and a
  figure that is right on screen can still come out of one with its
  filled shapes missing; writing the bitmap from the SVG means the same
  renderer every time.

### Changed

- **25 of the 55 part types are now drawn with the shape SBOL Visual 3
  defines for that feature**, taken from the proportions of the reference
  grid (a 20-unit body band on 45 x 45, backbone through the middle) so
  they hold at any figure size. `--list` marks every part type `(SBOL)`
  or `(cistron)` and prints the tally, so nothing passes itself off as
  part of the standard.
  - corrected to the standard: `operator` (was a hexagon, is a
    rectangle), `engineered_region` (was a bracket, is a rectangle),
    `scar` (was an upright bar, is two rules straddling the backbone),
    `spacer` (was a box, is a struck-through circle), `restriction_site`
    (two facing staples), `protease_site` (the crossed pair),
    `stop_codon` (head on a stem), `intron` (two notched flanking
    exons), `locus` (a shallow double bend), `aptamer` (leaning stem
    and head)
  - refined: `rbs` is a half-round rectangle rather than a plain
    semicircle, `primer` is the single-barb half arrow, and the
    `promoter` ends in an open chevron rather than a filled triangle
  - the remaining 30 part types keep a cistron shape, because the
    standard has no glyph for a transit peptide, an affinity tag, a 2A
    peptide, an insulator and the like, and drawing them all as "no
    glyph assigned" would say less
- **the default palette is now `nature`** instead of `spectrum`. The old
  look is still one word away: `theme = spectrum`.
- `blueprint` is paired with `tol-bright` rather than the `ocean` ramp. A
  single-hue ordered ramp cannot separate a dozen parts, as KNOWN_ISSUES
  5 already said, and on a dark page it separated none of them.
- `spacer` is a fixed-width marker, since the circle the standard draws
  for it is a mark rather than a length.

### Fixed

- **a dark palette on a dark page collapsed into near-identical
  outlines.** Pushing a colour for contrast moved it toward white or
  black, which desaturates, so `blueprint` and `lineart` lost the hue
  that told two parts apart — a dozen parts, one colour. Contrast is now
  gained in lightness alone, leaving hue and saturation intact. Measured
  on `blueprint`, the closest pair of drawn colours went from 10.5 to
  53.5 apart.
- **`tint` fills washed out.** Mixing 58 per cent into the page took
  `sepia` and `watercolour` below the point where two tints could be
  told apart; the mix is now 40 per cent with the lost chroma restored.
- the five prime and three prime `overhang` glyphs were mirrored with
  respect to the standard, and are now the right way round.
- **a figure from a shadowed theme opened with every part missing.** The
  soft styles - `slides`, `keynote`, `blossom` - put a drop shadow behind
  each glyph by wrapping it in a filtered group. A renderer that would
  not resolve that filter dropped the group whole, so the figure arrived
  with its backbones and labels intact and not one part drawn, on screen
  and in exported bitmaps alike. **No theme emits an SVG filter any
  more**, and a test now fails if one ever does.
  Rewriting the filter in older primitives was tried first and is not
  enough: a filter is the one SVG feature renderers genuinely disagree
  on, and a drawing meant to survive an editor, a print RIP and a
  journal's conversion pipeline should not depend on one for its
  contents to appear. The soft styles keep their rounded corners, pale
  page and fine outlines; they have lost only the shadow.
- the repo-hygiene test walked the whole working tree, so untracked
  working material sitting next to the script — a downloaded reference
  pack, say — was reported as though the repository shipped it. It now
  honours `.gitignore`, which is what its own docstring claimed.

## 1.0

First public release.

- Construct maps drawn as editable SVG from an Excel workbook
- 55 part types across 22 glyph shapes, each declaring whether its width
  carries information
- 17 themes, 10 styles, 13 palettes, chosen by name in the spreadsheet
- Labels inside, above or below the glyph, printed once or on every use
- Colour assignment deterministic in the part label and checked for
  perceptual distance, so a gene keeps its colour and never collides
- Sanity check reporting illegible label sizes, overflowing glyphs,
  exhausted palettes and colour-blind collisions
- Gallery of worked examples in `examples/`, regenerated by
  `examples/make_gallery.py` so it cannot drift from the code
- 123 tests, run on Python 3.8 through 3.13

- `dir = rev` on a part whose shape is symmetrical is now reported by the
  sanity check instead of being dropped in silence, matching how an ignored
  `size` is handled

### Fixed before publishing

- the gallery drew its captions without measuring them, so a long one ran
  straight into the panel beside it; captions now wrap to the cell and the
  generator refuses to draw one that does not fit
- every gallery panel was rendered to the same pixel width, which magnified
  the narrower ones - so the two panels of the `join` pair, whose whole
  point is the difference between them, came out at different sizes. They
  are rendered at a fixed scale per drawing unit now, and are comparable
- the README gave two different install recipes, one at the top and one
  under Install, and the shorter one did not fetch the files at all
- the repository was rebuilt on a single commit: rebuilding the gallery
  had committed about 2 MB of PNG each time, and the history had grown
  to 12 MB for 140 KB of code. What was found and fixed is recorded
  here rather than in the commit log

- the colour check compared the colours chosen, not the colours painted. A
  `tint` style washes every fill 58 per cent towards the background, which
  squeezes them about two and a half times closer, so two parts could come
  out the same colour on the page with nothing said. `sepia` and
  `watercolour` now warn where they used to stay quiet
- a glyph's outline is drawn centred on its path and its cap rounds off
  above that, which was not counted in the room reserved for the label
  above it - up to 6.5 of the 7 units of clearance on a thick style
- what is left is written down in KNOWN_ISSUES.md, linked from the top of
  the README, from `--help` and from the workbook's first sheet

- `-l` stopped working when unknown flags began to be refused, because it
  was tested for but left out of the known set
- `--new` wrote a workbook even with `--check`, which promises to write
  nothing, and a second file name on the command line was silently ignored
- only the cassettes sheet kept formula-looking text as text; on the
  settings sheet `outfile = =figure.svg` was stored as a formula, read back
  as blank, and the figure went to the default name with no word said
- a misspelled setting name was skipped in silence; it is now reported
- requirements.txt names all three packages and says what each is for

### Fixed in a second review

- **`outfile` was validated after the drawing had been written to it**, so
  pointing it at the workbook replaced 32 KB of constructs with 2.5 KB of
  SVG and then reported it as an error. It is checked at load time now, and
  only `.svg`, `.png` and `.pdf` are accepted
- the figure is written through a temporary file and renamed, so a full
  disk leaves the previous one intact instead of truncated
- `outfile` and `export_prefix` may no longer climb out of the folder
  with `..`, and `nan` / `inf` no longer pass the positive-number check
- a failed `.png` conversion deleted the only copy of the drawing and then
  pointed at the deleted file
- `--watch` resolved its workbook differently from the main path, so a
  relative name watched a file that was not there, silently, forever
- a pinned colour was kept clear within the palette but not within its
  spares, so roughly one figure in fifty gave an automatic part a colour a
  pin already owned
- the repair pass judged colours in normal vision only; it now also checks
  both common forms of red-green colour blindness, except on ordered ramps
- the legend drew point features at up to twice the width they have on the
  backbone, so the key did not match the figure
- `overhang` reversed drew a different glyph instead of a mirrored one
- a C0 control character in a label produced an SVG no editor could open
- the tier warning fired when nothing was stacked, and none of the fixes it
  offered could clear it; the advised figure width rounded down, so
  following it exactly failed about half the time

### Fixed in review before release

- leader lines ran the full height at a label's centre and struck through
  the labels on lower tiers; every leader is now drawn first and each label
  carries a background halo that interrupts it
- `deep`, `earth` and `pastel` each held a near-duplicate colour, so the
  tool warned about colours it had chosen itself
- `--themes` wrote 17 files while `--check` promises to write nothing;
  the combination is refused
- a mistyped flag was ignored, so `--chek` ran a normal draw and overwrote
  the figure `--check` exists to protect; `-V` never worked at all
- a brand new workbook opened with four of its five demo rows flagged red
  by its own conditional formatting, because they used aliases while the
  rule checks canonical names
- the theme, style and palette dropdowns were built inline, eight themes
  short of Excel's 255-character limit, past which the file opens damaged
- a label beginning with `=`, `+`, `-` or `@` was stored as a formula and
  came back empty
- writing a `.png` renamed the drawing onto `<name>.svg`, overwriting a
  file of that name and leaving the intermediate behind
- `export_each` wrote two constructs whose names differ only in punctuation
  to one file
- a three-digit hex in the colors sheet crashed the workbook writer
- `oriT`'s tick and the round caps on stroked glyphs were not counted in
  the room reserved above a glyph


- `--new` refused to overwrite an existing workbook only after this review;
  it previously replaced it with an empty starter, without asking
- the SVG is written as UTF-8 and declares it, so a Greek letter or a CJK
  character in a gene name no longer kills the run on a non-UTF-8 system
- a relative workbook path resolves against the folder you are standing in
  before the folder holding the script, so the command `--new` prints works
- a corrupt or still-open workbook, a non-numeric setting and a zero or
  negative size each report what is wrong instead of raising
- row titles in `above` mode, and legend entries with wide capitals, were
  measured too narrow and ran off the edge of the canvas
- the colour-blindness warning recommended `cividis`, which has three pairs
  its own test rejects; it now recommends `tol-bright`
- two labels pinned to the same colour on purpose were reported as the
  palette running out
- in `inside` mode the sanity check advised raising `label_pt`, which widens
  the glyph and shrinks the text again; that advice is no longer offered
- promoter and terminator glyphs were drawn 4.5 units left of the slot their
  label was centred on

### Fixed before release

- An outside or below label on the first or last part of a construct was
  centred on its glyph and so hung past the edge of the canvas, which cut
  the name off. The canvas now includes label ink in its bounds.
