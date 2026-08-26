# Muscle Heatmap — MuscleMap Anatomy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the hand-drawn silhouette figure in the Progress-tab muscle heatmap with MuscleMap's anatomical path data, drawn as a plate, with a split deltoid cap so Side delts gets a region of its own.

**Architecture:** A new global `ANATOMY` data file holds 167 SVG path strings. `buildHeatmapBody()` in `progress.js` walks it once at load and emits exactly the `<path class="hm" data-m="…">` elements `index.html` used to declare by hand — so `renderHeatmap`, `hmSelect`, `hmPaintSelection`, all four delegated event handlers and the whole `#heatmap` CSS block keep working against the new geometry unchanged. Only the geometry source is replaced.

**Tech Stack:** Vanilla browser JavaScript. No build step, no bundler, no npm runtime dependencies. Node is used only to run the data-invariant script.

**Spec:** `docs/superpowers/specs/2026-07-28-muscle-heatmap-musclemap-design.md`

## Global Constraints

- **Never add `import` or `export` to any file under `olympus/js/`.** Every file is a classic `<script>` sharing one global scope, loaded in dependency order from `index.html`. A module keyword breaks the whole app at load.
- The generated data file already exists at `/private/tmp/claude-501/-Users-haavishbonala-Desktop-Summer-Work-fitness-app/ab499fa9-1da9-4194-ba61-7e5e50472147/scratchpad/anatomy.js`. **Copy it; do not rewrite, reformat, reorder, or re-derive it.** Its 167 path strings were transcribed from MuscleMap and cannot be reconstructed by hand.
- The MIT copyright notice `Copyright (c) 2026 Melih Colpan` must stay in the header of `olympus/js/anatomy.js`. The licence requires it.
- `viewBox` is exactly `0 95 1445 1290`.
- The deltoid band is exactly the outer **45%** of each cap's bounding box.
- Bounding boxes come from `ANATOMY.deltCap`. **Never call `getBBox()` at runtime** — `#view-progress` is `display:none` at load and `getBBox()` returns zeros inside a hidden subtree.
- Do not touch `olympus-apk/www/` — it is a stale hand-copied snapshot and syncing it is explicitly out of scope.
- Run `node tools/check-data.js` after any change to `data.js` or `anatomy.js`. It must exit 0.
- Do not change `volumeByMuscle`, `HM_RAMP_LIGHT`, `HM_RAMP_DARK`, `HM_MAX`, `hmColor`, `hmBand`, `hmHalf`, or the 7/30 toggle.

## Manual verification

This project has no browser test framework and none is wanted. The data layer is checked in Node; the view layer is checked by eye. To serve the app:

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app/olympus" && python3 -m http.server 8777
```

Then open `http://localhost:8777/index.html#progress`. **Hard-reload with `cmd+shift+r`** — this project has repeatedly served stale JS from cache after an ordinary reload, and a "the fix didn't work" report that is really a cache hit costs a whole debugging round.

The app holds one real logged session in IndexedDB (keys `gg:log`, `gg:custom`, `gg:settings`). **Do not clear site data and do not write test sessions.** Every task in this plan is read-only with respect to stored data; if a step seems to need a fake session, stop and report rather than creating one.

## File Structure

| File | Responsibility |
|---|---|
| `olympus/js/anatomy.js` (new) | Path data and cap boxes only. No behaviour. |
| `olympus/js/views/progress.js` | Gains `HM_MAP`, `HM_STONE`, `hmPath`, `hmRegion`, `buildHeatmapBody`, `buildDeltBands`. Loses the glow line. |
| `olympus/index.html` | Loses ~90 lines of inline SVG geometry; gains one `<script>` tag. |
| `olympus/styles.css` | Stroke widths and font size rescaled for the new viewBox; four dead rules removed; two new rules. |
| `tools/check-data.js` | Gains the `MUSCLES` ↔ `HM_MAP` ↔ `ANATOMY` assertion. |

---

### Task 1: Land the anatomy data

Adds the data file and wires it in. Nothing consumes it yet, so the app must be visually unchanged at the end of this task.

**Files:**
- Create: `olympus/js/anatomy.js`
- Modify: `olympus/index.html:551` (script tags)
- Modify: `tools/check-data.js`

**Interfaces:**
- Consumes: nothing.
- Produces: global `ANATOMY` with shape
  `{viewBox:string, deltCap:{front:{l,r},back:{l,r}}, front:Object, back:Object, structure:{front:Object,back:Object}}`.
  Each region is `{c?:string[], l?:string[], r?:string[]}`. Each `deltCap` entry is `{x:number,y:number,w:number,h:number}`.
  `ANATOMY.front` keys: `chest abs obliques deltoids biceps triceps forearm quadriceps adductors calves tibialis trapezius neck serratus hipFlexors`.
  `ANATOMY.back` keys: `deltoids triceps forearm upperBack trapezius lowerBack gluteal hamstring adductors calves neck`.
  `ANATOMY.structure.front` keys: `head hair hands knees ankles feet`. `ANATOMY.structure.back` keys: `head hair hands ankles feet`.

- [ ] **Step 1: Copy the generated data file**

```bash
cp "/private/tmp/claude-501/-Users-haavishbonala-Desktop-Summer-Work-fitness-app/ab499fa9-1da9-4194-ba61-7e5e50472147/scratchpad/anatomy.js" \
   "/Users/haavishbonala/Desktop/Summer Work/fitness-app/olympus/js/anatomy.js"
```

Do not edit the file after copying. Confirm the header contains `Copyright (c) 2026 Melih Colpan` and the commit `7dc03071e03052e8bd4f6351e9176994cd28aa7d`.

- [ ] **Step 2: Write the failing assertion**

Append to `tools/check-data.js`, immediately before the closing `if (failures.length) { … }` block. The file already requires `fs` and `path` and already defines `const check = (cond, msg) => { if (!cond) failures.push(msg); };` — reuse both; do not add a second reporting style or a second `require`.

```js
/* ---------- anatomy data ---------- */
const anatomySrc = fs.readFileSync(path.join(__dirname, "..", "olympus", "js", "anatomy.js"), "utf8");
const { ANATOMY } = new Function(anatomySrc + "; return {ANATOMY}")();

check(ANATOMY.viewBox === "0 95 1445 1290",
  `ANATOMY.viewBox is "${ANATOMY.viewBox}", expected "0 95 1445 1290"`);

/* Every path string must be an absolute moveto. A region that lost its
   leading M renders as nothing — invisible, and indistinguishable from a
   muscle you never trained. */
let pathCount = 0;
["front", "back"].forEach(view => {
  Object.entries(ANATOMY[view]).forEach(([slug, region]) => {
    ["c", "l", "r"].forEach(k => (region[k] || []).forEach(d => {
      pathCount++;
      check(d.startsWith("M"), `${view}.${slug} has a path not starting with M: ${d.slice(0, 24)}`);
    }));
  });
});
["front", "back"].forEach(view => {
  Object.entries(ANATOMY.structure[view]).forEach(([slug, region]) => {
    ["c", "l", "r"].forEach(k => (region[k] || []).forEach(d => {
      pathCount++;
      check(d.startsWith("M"), `structure.${view}.${slug} has a path not starting with M: ${d.slice(0, 24)}`);
    }));
  });
});
check(pathCount === 167, `ANATOMY has ${pathCount} paths, expected 167`);

/* The deltoid band is clipped to these boxes at build time, so a missing or
   zero-width one silently erases Side delts from the chart. */
["front", "back"].forEach(view => ["l", "r"].forEach(side => {
  const b = (ANATOMY.deltCap[view] || {})[side];
  check(b && b.w > 0 && b.h > 0, `ANATOMY.deltCap.${view}.${side} missing or empty`);
}));
```

- [ ] **Step 3: Run it and watch it fail**

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app" && node tools/check-data.js
```

Expected before Step 1's copy: a thrown `ENOENT` on `olympus/js/anatomy.js`. If Step 1 already ran, temporarily rename the file to see the failure, then rename it back. Confirming the assertion can fail is the point — an assertion that passes unconditionally is worse than none.

- [ ] **Step 4: Run it and watch it pass**

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app" && node tools/check-data.js
```

Expected: exit 0, with the pre-existing baselines (`KNOWN_ASYMMETRIC` 26, `KNOWN_NO_PRIME_MOVER`, `EXPECTED_PLAIN_TEXT` 12) still reported as before. **Do not add to those baselines.**

- [ ] **Step 5: Add the script tag**

In `olympus/index.html`, insert immediately after the `js/data.js` line:

```html
<script src="js/anatomy.js"></script>       <!-- heatmap path data (MuscleMap, MIT) -->
```

It must load before `js/views/progress.js`. Placing it next to `data.js` keeps the two pure-data files together.

- [ ] **Step 6: Verify the app is unchanged**

Serve and hard-reload `http://localhost:8777/index.html#progress`. The heatmap must look **exactly as it did before** — nothing consumes `ANATOMY` yet. Open the console and confirm: no errors, and `typeof ANATOMY === "object"`.

- [ ] **Step 7: Commit**

```bash
git add olympus/js/anatomy.js olympus/index.html tools/check-data.js
git commit -m "Add MuscleMap anatomical path data"
```

---

### Task 2: Build the plate

Replaces the hand-drawn figure. At the end of this task 16 of 17 muscles render; Side delts is deliberately absent and arrives in Task 3.

**Files:**
- Modify: `olympus/index.html` (the `<svg id="heatmap">` block, around lines 218–300)
- Modify: `olympus/js/views/progress.js`
- Modify: `olympus/styles.css:891-913`

**Interfaces:**
- Consumes: `ANATOMY` (Task 1); existing globals `MUSCLES`, `$`.
- Produces: `HM_MAP` (`Object<string, Array<[string,string]>>`), `HM_STONE` (`Array<[string,string]>`), `hmPath(d, cls, m)` → `SVGPathElement`, `hmRegion(view, slug)` → `string[]`, `buildHeatmapBody()` → `void`. Task 3 calls `hmPath` and appends to the same `<defs>` this task creates.

- [ ] **Step 1: Empty the SVG in index.html**

Replace the entire `<svg id="heatmap" …> … </svg>` block — including its `<defs>`, both `<g class="hm-fig">` groups, every `<path class="hm">`, the `.hm-line` group, the `hm-base`/`hm-shade`/`hm-body` `<use>` elements and the two `<text>` labels — with this, keeping the surrounding comment updated:

```html
<!--
  Anatomical plate. Front and back are authored in one coordinate space, so
  no transform is needed. The body is empty here and filled by
  buildHeatmapBody() from ANATOMY — 167 paths is too much geometry to read
  in markup, and keeping it in JS puts it next to the mapping table that
  decides what each shape means.
-->
<svg id="heatmap" viewBox="0 95 1445 1290" width="100%" role="img" aria-label="Anatomy heatmap of trained muscles, front and back views"></svg>
```

- [ ] **Step 2: Add the mapping table**

In `olympus/js/views/progress.js`, immediately above `function renderHeatmap()`:

```js
/* Which anatomical regions paint each muscle.
   Two of these cross over between the two naming schemes, and were checked
   against EXLIB rather than assumed: MuscleMap's `upperBack` is the
   latissimus wing, which this app calls Lats; its `trapezius` is the
   trapezius proper, which this app calls Upper back. Trust the exercise
   tags, not the slug names.
   Side delts is absent on purpose — it has no region of its own and is
   added by buildDeltBands(). */
const HM_MAP={
  "Chest":       [["front","chest"]],
  "Abs":         [["front","abs"],["front","obliques"]],
  "Front delts": [["front","deltoids"]],
  "Rear delts":  [["back","deltoids"]],
  "Biceps":      [["front","biceps"]],
  "Triceps":     [["front","triceps"],["back","triceps"]],
  "Forearms":    [["front","forearm"],["back","forearm"]],
  "Lats":        [["back","upperBack"]],
  "Upper back":  [["front","trapezius"],["back","trapezius"]],
  "Low back":    [["back","lowerBack"]],
  "Neck":        [["front","neck"],["back","neck"]],
  "Quads":       [["front","quadriceps"]],
  "Hamstrings":  [["back","hamstring"]],
  "Glutes":      [["back","gluteal"]],
  "Adductors":   [["front","adductors"],["back","adductors"]],
  /* Tibialis Raise is tagged Calves:0.5 in EXLIB, so the shin belongs here. */
  "Calves":      [["front","calves"],["front","tibialis"],["back","calves"]]
};

/* Real muscle, but nothing in EXLIB names them, so they can never carry a
   value. Drawn cold once and left alone. */
const HM_STONE=[["front","serratus"],["front","hipFlexors"]];

const SVGNS="http://www.w3.org/2000/svg";
```

- [ ] **Step 3: Add the builders**

Directly below the table:

```js
/**
 * One <path> in the SVG namespace. createElement would produce an HTML
 * element that renders as nothing inside an <svg>.
 * @param {string} d - path data
 * @param {string} [cls] - class attribute
 * @param {string} [m] - muscle name, becomes dataset.m
 * @returns {SVGPathElement}
 */
function hmPath(d,cls,m){
  const p=document.createElementNS(SVGNS,"path");
  p.setAttribute("d",d);
  if(cls) p.setAttribute("class",cls);
  if(m) p.dataset.m=m;
  return p;
}

/**
 * Every path string in one region, midline then left then right.
 * @param {string} view - "front" or "back"
 * @param {string} slug - region key
 * @returns {string[]}
 */
function hmRegion(view,slug){
  const r=(ANATOMY[view]||{})[slug];
  return r?[].concat(r.c||[],r.l||[],r.r||[]):[];
}

/**
 * Fill #heatmap with the plate. Runs once, before the first renderHeatmap().
 *
 * The elements emitted here are identical in class and dataset to the ones
 * index.html used to declare by hand, which is the whole point: renderHeatmap,
 * hmSelect, hmPaintSelection, the four delegated handlers, the aria/title
 * logic and every #heatmap CSS rule keep working untouched. Only the geometry
 * changed.
 */
function buildHeatmapBody(){
  const svg=$("heatmap"); if(!svg||svg.dataset.built) return;
  svg.setAttribute("viewBox",ANATOMY.viewBox);
  svg.appendChild(document.createElementNS(SVGNS,"defs"));

  /* Structure first so muscles paint over it. No data-m: not a muscle, not
     tappable, never heated. */
  const struct=document.createElementNS(SVGNS,"g");
  ["front","back"].forEach(view=>{
    const s=ANATOMY.structure[view]||{};
    Object.keys(s).forEach(slug=>{
      [].concat(s[slug].c||[],s[slug].l||[],s[slug].r||[])
        .forEach(d=>struct.appendChild(hmPath(d,"hm-struct")));
    });
  });
  svg.appendChild(struct);

  const stone=document.createElementNS(SVGNS,"g");
  HM_STONE.forEach(([view,slug])=>hmRegion(view,slug)
    .forEach(d=>stone.appendChild(hmPath(d,"hm-stone"))));
  svg.appendChild(stone);

  MUSCLES.forEach(m=>(HM_MAP[m]||[]).forEach(([view,slug])=>
    hmRegion(view,slug).forEach(d=>svg.appendChild(hmPath(d,"hm",m)))));

  /* FRONT / BACK, centred under each figure. */
  [["FRONT",363],["BACK",1081]].forEach(([label,x])=>{
    const t=document.createElementNS(SVGNS,"text");
    t.setAttribute("x",x); t.setAttribute("y",1378);
    t.setAttribute("class","hm-t"); t.setAttribute("text-anchor","middle");
    t.textContent=label;
    svg.appendChild(t);
  });

  svg.dataset.built="1";
}
```

- [ ] **Step 4: Call it, and drop the glow**

In the existing `(function wireHeatmap(){ … })()` IIFE, make `buildHeatmapBody()` the first statement after the `const svg=$("heatmap"); if(!svg) return;` guard. It must run before any `renderHeatmap()` call.

Then in `renderHeatmap()`, delete this line and the three-line comment above it:

```js
    el.style.filter=v>4?`drop-shadow(0 0 ${Math.min(7,(v-4)*.55).toFixed(1)}px ${c})`:"none";
```

The plate separates adjacent muscles with a hairline, so a drop shadow bleeds across the boundary and muddies both. The seven-stop ramp already carries intensity.

- [ ] **Step 5: Rescale the CSS**

In `olympus/styles.css`:

Delete these four now-dead rules (nothing emits `hm-base`, `hm-shade`, `hm-body` or `hm-line` any more) along with the `/* surface detail … */` comment above the last one:

```css
#heatmap .hm-base{...}
#heatmap .hm-shade{...}
#heatmap .hm-body{...}
#heatmap .hm-line path{...}
```

In `#heatmap .hm{…}`, change `stroke-width:1` to `stroke-width:1.6`. The viewBox went from 218 units wide to 1445, so the old value is 6.6× thinner relative to the figure; 1.6 is the value validated at 390px during design.

In `#heatmap .hm-t{…}`, change `font-size:7.5px` to `font-size:44px` — same rescale, applied to the FRONT/BACK captions.

Add, after the `.hm-t` rule:

```css
/* the plate's non-muscle furniture: skull, hands, knees, feet. Stone, so the
   figure has joints to hang from without competing with the heat. */
#heatmap .hm-struct{fill:var(--panel3);stroke:var(--line-2);stroke-width:1.6;stroke-linejoin:round;pointer-events:none}
/* serratus and hip flexors: real muscle, but no EXLIB entry names them, so
   they can never carry a value. Cold, and never repainted. */
#heatmap .hm-stone{fill:var(--panel2);stroke:var(--ink);stroke-width:1.6;stroke-linejoin:round;pointer-events:none}
```

- [ ] **Step 6: Verify in the browser**

Serve, hard-reload `#progress`, and check every one of these. Report any that fail rather than working around them:

1. Console is clean.
2. Both figures render, side by side, front left.
3. `document.querySelectorAll('#heatmap .hm').length` is **115**. The other 52
   of the file's 167 paths are furniture, not muscle: 44 `.hm-struct` and 8
   `.hm-stone`.
4. Sixteen muscles are reachable. In the console:
   `[...new Set([...document.querySelectorAll('#heatmap .hm')].map(e=>e.dataset.m))].sort()`
   — expect all of `MUSCLES` **except** `Side delts`.
5. Light theme, then toggle to dark (the button top-right). Both repaint. In dark, confirm the stone structure at `--panel3` is still distinguishable from the card.
6. Narrow the window to 390px. The anatomy stays legible and the card does not scroll sideways.
7. Tap a muscle: it selects, the others dim, the readout strip updates. Tap it again to deselect.
8. Tab into the figure: **one** stop per muscle, not one per path.
9. Click a "Needs work" gap chip: it selects that muscle.
10. Toggle 7 days / 30 days: the figure repaints.
11. Hover a muscle drawn from several paths (Quads, Calves): **all** its paths outline together.
12. When a muscle is selected, the head/hands/feet stay at full opacity while muscles dim — they carry no `.hm` class. Judge whether that reads as deliberate. If it does not, say so; the fix is a companion selector, not a change to the class scheme.

- [ ] **Step 7: Commit**

```bash
git add olympus/index.html olympus/js/views/progress.js olympus/styles.css
git commit -m "Draw the heatmap from MuscleMap anatomy"
```

---

### Task 3: Split the deltoid caps

Gives Side delts a region. MuscleMap draws one cap per view and ships no lateral-head path, but Side delts is the prime mover of nine lifts and is a commonly skipped head — precisely what this chart exists to surface. Letting it paint the whole cap would make a week of lateral raises light the rear cap too, reporting work on the head you actually skipped.

**Files:**
- Modify: `olympus/js/views/progress.js`

**Interfaces:**
- Consumes: `hmPath(d, cls, m)`, `SVGNS`, `ANATOMY.deltCap`, the `<defs>` created by `buildHeatmapBody`.
- Produces: `HM_DELT_BAND` (`number`), `buildDeltBands()` → `void`.

- [ ] **Step 1: Add the builder**

In `olympus/js/views/progress.js`, directly below `buildHeatmapBody()`:

```js
/* Fraction of each deltoid cap's width given to the lateral head. */
const HM_DELT_BAND=0.45;

/**
 * Give Side delts a region of its own by splitting each deltoid cap: the
 * outer 45% is overlaid with a duplicate path tagged "Side delts", leaving
 * the inner remainder as Front (front view) or Rear (back view) delts.
 *
 * The boundary is an approximation, not a fabrication — the lateral head does
 * sit outboard of the other two heads.
 *
 * Boxes come from ANATOMY.deltCap, measured once in a browser. getBBox() is
 * NOT usable here: #view-progress is display:none at load, and getBBox()
 * returns zeros inside a hidden subtree, so every band would collapse to
 * nothing — silently, on first paint only, and invisibly to anyone who opens
 * the view before looking.
 *
 * Each band is a real .hm[data-m] element, so selection, hover, gap chips and
 * aria all treat it as Side delts with no special-casing elsewhere.
 */
function buildDeltBands(){
  const svg=$("heatmap"); if(!svg) return;
  const defs=svg.querySelector("defs"); if(!defs) return;
  ["front","back"].forEach(view=>{
    const cap=ANATOMY[view].deltoids, box=ANATOMY.deltCap[view];
    ["l","r"].forEach(side=>{
      const b=box[side]; if(!b) return;
      const w=b.w*HM_DELT_BAND;
      (cap[side]||[]).forEach((d,i)=>{
        const rect=document.createElementNS(SVGNS,"rect");
        /* "outer" is the edge away from the midline: low-x for the left cap,
           high-x for the right. */
        rect.setAttribute("x",side==="l"?b.x:b.x+b.w-w);
        rect.setAttribute("y",b.y-4);
        rect.setAttribute("width",w);
        rect.setAttribute("height",b.h+8);
        const cp=document.createElementNS(SVGNS,"clipPath");
        cp.setAttribute("id","hm-delt-"+view+"-"+side+"-"+i);
        cp.appendChild(rect);
        defs.appendChild(cp);
        const p=hmPath(d,"hm","Side delts");
        p.setAttribute("clip-path","url(#"+cp.id+")");
        svg.appendChild(p);
      });
    });
  });
}
```

- [ ] **Step 2: Call it**

In the `wireHeatmap` IIFE, call `buildDeltBands()` on the line immediately after `buildHeatmapBody()`. Order matters twice: the bands must be appended after the base caps so they paint on top, and `<defs>` must already exist.

- [ ] **Step 3: Verify in the browser**

Serve, hard-reload `#progress`:

1. `document.querySelectorAll('#heatmap .hm[data-m="Side delts"]').length` is 4.
2. `document.querySelectorAll('#heatmap .hm').length` is **119** — the 115 from
   Task 2 plus the four bands.
3. All 17 muscles now appear:
   `[...new Set([...document.querySelectorAll('#heatmap .hm')].map(e=>e.dataset.m))].length === 17`
4. **The band is on the outboard edge of all four caps** — the outer edge of each shoulder, away from the midline, on both figures. If any band sits inboard, the `side==="l"` test is inverted for that view; fix it and re-check all four.
5. Click the outer sliver of a shoulder: the readout says **Side delts**. Click the inner part of the same cap: it says Front delts (front figure) or Rear delts (back figure).
6. Hover the band: all four bands outline together, and the underlying caps do not.
7. Tab order still gives one stop per muscle.

To see the split under real colour without touching stored data, temporarily paint it from the console — this writes nothing and is undone by a reload:

```js
document.querySelectorAll('#heatmap .hm').forEach(e=>{
  e.style.fill = e.dataset.m === 'Side delts' ? '#963520' : '#EFECE6';
});
```

- [ ] **Step 4: Commit**

```bash
git add olympus/js/views/progress.js
git commit -m "Split the deltoid cap so Side delts has its own region"
```

---

### Task 4: Guard the mapping

A mistyped slug in `HM_MAP` renders as silently-missing anatomy: a muscle that never lights up, indistinguishable from one you never trained. That is the same class of invisible failure `check-data.js` already exists to catch for swap targets.

**Files:**
- Modify: `tools/check-data.js`
- Modify: `olympus/DESIGN.md`

**Interfaces:**
- Consumes: `ANATOMY` (Task 1), `HM_MAP` and `HM_STONE` (Task 2), `MUSCLES` from `data.js`.
- Produces: nothing consumed by later tasks.

- [ ] **Step 1: Write the failing assertion**

`HM_MAP` lives in `progress.js`, which touches the DOM and so cannot be loaded wholesale in Node. Extract just the two tables by regex, the way the file already loads `data.js` by evaluating a slice of source:

```js
/* ---------- heatmap mapping ---------- */
/* progress.js touches the DOM, so it cannot be evaluated in Node. Lift out
   just the two literal tables and evaluate those. */
const progSrc = fs.readFileSync(path.join(__dirname, "..", "olympus", "js", "views", "progress.js"), "utf8");
const mapSrc = progSrc.match(/const HM_MAP=\{[\s\S]*?\n\};/);
const stoneSrc = progSrc.match(/const HM_STONE=\[[\s\S]*?\];/);
check(!!mapSrc && !!stoneSrc, "could not find HM_MAP / HM_STONE in progress.js");
const { HM_MAP, HM_STONE } = new Function(mapSrc[0] + stoneSrc[0] + "; return {HM_MAP,HM_STONE}")();

/* Side delts is mapped by buildDeltBands(), not by HM_MAP. */
const HM_MAPPED_ELSEWHERE = ["Side delts"];

MUSCLES.forEach(m => {
  if (HM_MAPPED_ELSEWHERE.includes(m)) return;
  check((HM_MAP[m] || []).length > 0, `MUSCLES has "${m}" but HM_MAP does not paint it`);
});
Object.keys(HM_MAP).forEach(m => {
  check(MUSCLES.includes(m), `HM_MAP paints "${m}", which is not in MUSCLES`);
});
check(HM_MAP["Side delts"] === undefined,
  "HM_MAP now maps Side delts directly — buildDeltBands() also paints it, so it would be drawn twice");

[].concat(...Object.values(HM_MAP), HM_STONE).forEach(([view, slug]) => {
  check(ANATOMY[view] && ANATOMY[view][slug],
    `HM_MAP/HM_STONE references ${view}.${slug}, which is not in ANATOMY`);
});

/* buildDeltBands() reads these directly. */
["front", "back"].forEach(view =>
  check(ANATOMY[view].deltoids, `ANATOMY.${view}.deltoids missing — the Side delts band needs it`));
```

- [ ] **Step 2: Run it and watch it fail**

Temporarily change one slug in `HM_MAP` — e.g. `["back","upperBack"]` to `["back","upperBak"]`:

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app" && node tools/check-data.js
```

Expected: `HM_MAP/HM_STONE references back.upperBak, which is not in ANATOMY`. Then revert the typo. Also try deleting the `"Calves"` line and confirm you get `MUSCLES has "Calves" but HM_MAP does not paint it`, then restore it.

- [ ] **Step 3: Run it and watch it pass**

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app" && node tools/check-data.js
```

Expected: exit 0, baselines unchanged.

- [ ] **Step 4: Record the change in the design doc**

`olympus/DESIGN.md` is the live design authority for this build (the root `DESIGN.md` documents the archived dark app — do not edit that one).

Add one bullet to the **`## Surfaces`** list, matching the voice of the entries already there ("The plaque is a stele…", "The cycle strip is a colonnade…") — a bolded name, then what it is and why. It must carry:

- the figure is an anatomical plate transcribed from MuscleMap (MIT, `Copyright (c) 2026 Melih Colpan`), not a hand-drawn silhouette
- plate rather than shaded body, because the identity is incision and not illustration — the muscles do not sit on a rendered torso, the ground shows between them
- MuscleMap's sub-head paths are deliberately unused: there is one `Chest` number, so a line between upper and lower pec would promise a distinction the colour can never make
- Side delts has no source path and is the outer 45% of each deltoid cap

Then amend the **`## Scope`** section. It currently reads that "Builder, Explore, Progress and History currently inherit the palette and the room but have not had a composition pass". That is now only half true for Progress — its heatmap has been directed, the rest of the view has not. Reword that sentence so it stays accurate; do not simply move Progress into the directed list.

- [ ] **Step 5: Commit**

```bash
git add tools/check-data.js olympus/DESIGN.md
git commit -m "Guard the heatmap muscle mapping"
```

---

## Notes for the reviewer

- **`olympus-apk/www/` is intentionally untouched.** It is a stale hand-copied snapshot of `olympus/`; syncing it and rebuilding the APK is out of scope. None of this reaches the phone until that is done deliberately.
- **Task 2 leaves Side delts unrendered.** That is the planned intermediate state, not an oversight — Task 3 adds it, and Task 4's assertion covers the seam with `HM_MAPPED_ELSEWHERE`.
- **The `.hm` element contract is the load-bearing part of this change.** If a review finds behaviour that used to work and now does not, the first thing to check is whether the emitted elements still carry exactly `class="hm"` and `dataset.m`.
