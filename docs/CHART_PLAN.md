# Chart tracking plan

**Status:** phases 1-3 are implemented (calibration, row highlight, start side, repeat wrap, shading presets and custom, heavy gridlines, dimming, scroll-follow, tap-to-set-row, undo, sync). Confirmed by the user: the chart alternates direction each row, row 1 is at the bottom, no chart spans pages. Remaining: grid auto-detect, rotation correction, column cursor, colour legend. Note: with an odd repeat length (such as 77 rows) flat knitting starts repeat 2 on the other side; the "Restart start side each repeat" option overrides that.

Based on the sample pattern (Hönkä-scarf, double knitting). Page 3 is a raster chart (no text layer): about 22 columns by 77 rows, with a legend of empty = background colour and "0" = pattern colour. The pattern text says cast on 22 sts (44 on the needle, so each chart cell is a stitch pair), a 77-row repeat, then start again at row 1. The row-text follower can't read an image chart, so the counter alone can't show where you are. Hence this feature.

## Data model (per project, synced; coordinates are page fractions like pins, so phone and PC agree)
```
P.charts = [{
  id, page,
  x, y, w, h,                 // grid rectangle on the page (fractions)
  cols, rows,                 // e.g. 22 x 77
  repeat: rows,               // chart row = ((count-1) % repeat) + 1, so row 78 -> row 1
  counter: <counter id>,      // which counter drives it
  rowOrigin: 'bottom'|'top',  // charts usually number row 1 at the bottom
  mode: 'flat'|'round'|'flat-same',
  firstSide: 'R'|'L',         // where row 1 starts (flat)
  shade: { size: 1, gap: 1, offset: 0, from: 'R', color, opacity },  // stripe columns
  gridEvery: { cols: 5, rows: 5 },   // heavier gridlines
  follow: true                // scroll to keep the current row in view
}]
```
Included in the undo snapshot. Nothing per-device except zoom and UI collapse state.

## Direction rules (configurable; verify against your pattern)
- `round`: every row starts at the right.
- `flat`: rows alternate: row 1 starts at `firstSide`, row 2 the opposite, and so on.
- `flat-same`: every row starts at the same side (some double-knitting charts are drawn this way).
The indicator shows "→ start here" or "← start here" at the current row's starting edge, plus the row's side label (RS/WS) for flat.

## Setup (calibration) flow
1. Toolbar "Chart" tool: drag a rectangle over the chart image on the page.
2. Dialog: columns, rows, repeat, in the round or flat, first side. Pre-fill from the pattern if known (22 x 77).
3. Live gridlines appear over the picture. Drag the four corner handles or edges to line the grid up with the printed cells; zoom in for precision. Lock when done.
4. Optional later: auto-detect the grid by scanning the rendered page for long dark horizontal and vertical lines, then propose bounds and counts.

## Following
- Each counter increment highlights the next grid row (solid band), dims or ticks rows already done (toggle), and optionally outlines the next row.
- Typing a count or tapping a row sets the counter to that row.
- Optional scroll-follow keeps the highlighted row in the middle third of the screen.
- Counter 0 shows "next: row 1". Counter 78 on a 77-row repeat shows row 1 and a "repeat 2" label.

## Column shading
Stripe rule: `size` columns shaded, `gap` columns unshaded, `offset`, counted from the right or left. Presets: every other column (1/1), two on and two off (2/2), 5-blocks (5/5). Custom pattern string (for example `1100`) as an advanced option. Separate heavier gridlines every N columns and rows.

## Rendering
One SVG layer per page, inside the existing per-page overlay, so continuous scroll works. A few shaded stripe rects, one row-band rect, and a single path for gridlines (not one element per cell).

## Phases
1. MVP: data model, calibration, row highlight, side indicator, repeat wrap, undo.
2. Shading presets and custom patterns, heavy gridlines, done-row dimming.
3. Scroll-follow, tap-to-set-row, multiple charts per project.
4. Grid auto-detect; small rotation correction for crooked scans.
5. Column cursor (stitch counter tied to the highlighted row) and a colour legend for colour-work.

## Open questions
- For double knitting, does the chart read the same direction every row (`flat-same`) or alternate?
- Is row 1 at the bottom of the chart? (The sample's cast-on edge suggests yes.)
- Do any of your charts span two pages?
