# Muscle Heatmap — MuscleMap Anatomy

**Date:** 2026-07-28
**Status:** approved

## Problem

The muscle heatmap on the Progress tab draws the body as two hand-authored
silhouettes with generous blobs clipped to them. At a glance the figure reads as
a mannequin and the muscles as indistinct lumps: the pectoral, the deltoid cap
and the biceps are the same kind of rounded shape at different sizes. Nothing in
it is recognisably anatomical, so the one job the heatmap has — letting you see
at a glance which muscle you have been neglecting — is done by colour alone,
with the shapes contributing nothing.

## Source

[MuscleMap](https://github.com/melihcolpan/MuscleMap) by Melih Colpan, MIT
licensed. It ships as a SwiftUI SDK for iOS and macOS, so it cannot be consumed
as a library here. The usable part is its path data: `MaleFrontPaths.swift` and
`MaleBackPaths.swift` declare SVG `d` strings grouped by muscle slug and split
left/right, and both views are authored in one shared coordinate space — front
at x 0–727, back at x 718–1445, both y 95–1375. That means a single SVG with
`viewBox="0 95 1445 1290"` renders front and back side by side with no transform,
which is the layout the heatmap already uses.

The MIT licence requires the copyright notice to travel with the data. It goes
in the header of `js/anatomy.js`:

```
Copyright (c) 2026 Melih Colpan — MIT
```

## Design decisions

### Plate, not figure

Muscle shapes are drawn alone on the card ground, with nothing connecting them.
The gaps between them show the card. MuscleMap ships no silhouette path; one
could be synthesised by fattening strokes until the shapes merge, but that
produces a picture of a person, and `olympus/DESIGN.md` is explicit that the
classical identity lives in structure rather than illustration — "cut, not
printed". An anatomical plate is an incision. A shaded body is a drawing.

Sub-head paths (`upperChest`, `lowerChest`, `innerQuad`, `outerQuad`,
`upperAbs`, `lowerAbs`, `frontDeltoid`) are **not** rendered, as fill or as
hairline. They encode divisions the data cannot honour: there is one `Chest`
number, so drawing a line between upper and lower pec promises a distinction the
colour can never make.

### The deltoid split

MuscleMap draws one deltoid cap per view and has no lateral-head path, but
`Side delts` is the prime mover of nine exercises in `EXLIB` and is a commonly
neglected head — exactly what the heatmap exists to surface. Two mappings were
considered:

- Each cap shows the maximum of its own head and the side delts. Invents no
  geometry, but a week of lateral raises paints the rear cap hot, telling you
  that you trained the head you actually skipped.
- The cap is split: the outer 45% of its own bounding box takes side-delt
  volume, the inner remainder takes front (front view) or rear (back view).

The split is chosen. The boundary is an approximation rather than a fabrication
— the lateral head does sit outboard of the other two — and a heatmap that hides
a neglected muscle has failed at its only job. The hard vertical edge where the
band cuts is consistent with the incised idiom.

### Glow removed

`renderHeatmap` currently applies a `drop-shadow` filter once a muscle clears 4
weekly-equivalent sets. On blobs separated by wide silhouette that reads as
intensity; on a plate, where adjacent muscles are separated only by a hairline,
the shadow bleeds across the boundary and muddies both. The ramp already encodes
intensity across seven stops. The filter is dropped.

## Architecture

### `olympus/js/anatomy.js` (new)

A global `const ANATOMY`, loaded by a classic `<script>` tag before
`js/views/progress.js`. No `import`/`export` — the project has no build step and
every file shares one global scope.

```js
const ANATOMY = {
  viewBox: "0 95 1445 1290",
  deltCap: { front:{l:{x,y,w,h}, r:{…}}, back:{…} },
  front:     { chest:{l:[…], r:[…]}, … },
  back:      { upperBack:{l:[…], r:[…]}, … },
  structure: { front:{head:{c:[…]}, …}, back:{…} }
};
```

Each region is `{c,l,r}` — midline, figure's left, figure's right — with empty
keys omitted. The l/r split earns its keep in exactly one place, the deltoid
band, where "outer" means opposite edges for the two sides.

167 path strings, ~40KB — the same order of magnitude as `data.js`. Transcribed
from the Swift sources; the extraction script is not committed. It ran once, and
the part that will actually need maintenance is the mapping table below, which
lives in readable JS. The header records the copyright notice, the upstream URL,
and the commit the data was taken from:
`7dc03071e03052e8bd4f6351e9176994cd28aa7d` (2026-04-20).

### `olympus/index.html`

The `<svg id="heatmap">` element keeps its id, `role`, and `aria-label`, and
loses everything inside it — roughly 90 lines of `<defs>`, silhouette paths,
clip path, shading gradient, muscle blobs and `.hm-line` fluting. Its `viewBox`
becomes `0 95 1445 1290`. One `<script src="js/anatomy.js">` tag is added before
the `progress.js` tag.

### `olympus/js/views/progress.js`

Two new functions and one deletion.

`HM_MAP` — the mapping table, muscle name to a list of `[view, slug]` pairs:

| OLYMPUS muscle | Regions |
|---|---|
| Chest | front `chest` |
| Abs | front `abs`, front `obliques` |
| Front delts | front `deltoids` (inner portion) |
| Side delts | front + back `deltoids` (outer band) |
| Rear delts | back `deltoids` (inner portion) |
| Biceps | front `biceps` |
| Triceps | front + back `triceps` |
| Forearms | front + back `forearm` |
| Lats | back `upperBack` |
| Upper back | front + back `trapezius` |
| Low back | back `lowerBack` |
| Neck | front + back `neck` |
| Quads | front `quadriceps` |
| Hamstrings | back `hamstring` |
| Glutes | back `gluteal` |
| Adductors | front + back `adductors` |
| Calves | front `calves`, front `tibialis`, back `calves` |

Two mappings are non-obvious and were verified against `EXLIB` rather than
assumed. MuscleMap's `upperBack` is the latissimus wing, and OLYMPUS tags
pulldowns, pull-ups and pullovers as `Lats` — so `Lats` → `upperBack`.
MuscleMap's `trapezius` is the trapezius proper, and OLYMPUS tags rows, shrugs
and Y-raises as `Upper back` — so `Upper back` → `trapezius`. The two names
cross over; the data, not the slug names, decides.

`front.serratus` and `front.hipFlexors` have no corresponding OLYMPUS muscle.
They are drawn permanently in stone and never heated. `head`, `hair`, `hands`,
`feet`, `knees` and `ankles` are likewise structural: stone fill, hairline
stroke, no `data-m`, not interactive.

`buildHeatmapBody()` — runs once at load, before the first `renderHeatmap()`.
Walks `ANATOMY`, appends structural paths first, then one
`<path class="hm" data-m="…">` per muscle path. **The elements it emits are
identical in class and dataset to the ones `index.html` used to declare**, which
is why `renderHeatmap`, `hmSelect`, `hmPaintSelection`, the four delegated
handlers (`.hm-btn` range, click, keydown, `.hm-gap`), the aria-label and
`<title>` logic, and every `#heatmap` rule in `styles.css` continue to work
unchanged. This is the crux of the design: only the geometry source is replaced.

The deltoid band is built here too. A `<clipPath>` holding a rect over the outer
45% of each cap is appended to `<defs>`, and a duplicate cap path carrying
`data-m="Side delts"` is clipped to it. The underlying cap keeps
`data-m="Front delts"` or `"Rear delts"`. Because the band is a real `.hm`
element with a real `data-m`, tapping it selects Side delts and the gap chips
highlight it, with no special-casing anywhere in the existing code.

The four caps' bounding boxes are **measured once and stored in
`ANATOMY.deltCap`**, not read with `getBBox()` at runtime. `getBBox()` returns
zeros for an element inside a `display:none` subtree, and `#view-progress`
carries `.hidden` at load — so a runtime call would collapse every band to
nothing, and would do it silently, on the first paint only, in a way that
disappears the moment you open the view in a debugger. Each cap is a single path
per side, so one box per side suffices.

"Outer" means the edge away from the body's midline: the rect starts at `x` for
the cap in the `l` array and ends at `x + w` for the one in `r`. That
correspondence was confirmed by measurement rather than inferred from the field
names — the front midline sits at x 363 with `l` at x 194 and `r` at x 449, and
the back midline at x 1081 with `l` at 914 and `r` at 1185.

Deleted: the `el.style.filter` glow line in `renderHeatmap`.

Not changed: `hmDays`, the 7/30 toggle, `volumeByMuscle`, weekly-equivalent
scaling, `HM_RAMP_LIGHT` / `HM_RAMP_DARK`, `HM_MAX`, `hmColor`, `hmBand`,
`hmHalf`, the gap chips, the readout, the legend, and half credit for synergists.

### `tools/check-data.js`

One new assertion: every entry in `MUSCLES` resolves to at least one region in
`HM_MAP`, and every `[view, slug]` pair in `HM_MAP` exists in `ANATOMY`. A
mistyped slug currently produces silently-missing anatomy — a muscle that never
lights up, indistinguishable from one you never trained. That is precisely the
class of invisible failure the script already exists to catch for swap targets.

## Verification

The data layer is checkable in Node and gets the assertion above. The view layer
has no harness, so it is verified by serving `olympus/` and inspecting:

1. All 17 muscles reachable — no `MUSCLES` entry renders as permanent stone.
2. Both themes. The light palette was confirmed during design; dark needs a
   check that structural stone at `--panel3` (`#1C2327`) stays visible against
   the card.
3. 390px width — confirmed legible during design at both themes.
4. Tap a muscle: it selects, the rest dim via `.has-sel`, the readout updates.
   Structural paths carry no `.hm` class, so `#heatmap.has-sel .hm:not(.sel)`
   leaves them at full opacity. Confirm the head, hands and feet staying lit
   while the muscles dim reads as deliberate; if it does not, the rule needs a
   companion selector for the structural group.
5. Tap the outer band of a deltoid cap: selects Side delts, not Front delts.
6. Keyboard: one tab stop per muscle, not one per path.
7. A gap chip selects its muscle.
8. 7/30 toggle repaints.
9. Theme toggle repaints (`theme.js` calls `renderHeatmap`).

## Out of scope

MuscleMap's female path sets, its sub-head slugs, and any change to how volume
is computed or scored.
