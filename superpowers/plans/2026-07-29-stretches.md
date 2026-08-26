# Stretches Section Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a flexibility section to OLYMPUS — a browsable stretch library, three built-in stretch routines, and a done/not-done log — stored so that no existing statistic can see it.

**Architecture:** Stretches get a fourth top-level store (`gg:stretch`) and a `stretchLog` array parallel to `sessions`. A new `js/views/stretch.js` owns the whole feature and holds its own `stretchDraft`, never the shared `draft`. History merges the two arrays for display only. Nothing in `progress.js`, `coaching.js` or `utils.js` is touched.

**Tech Stack:** Vanilla browser JavaScript, no build step, no bundler, no npm runtime dependencies. Classic `<script>` tags sharing one global scope, loaded in dependency order from `olympus/index.html`.

## Global Constraints

- **Never add `import` or `export` to any file under `olympus/js/`.** Every file shares one global scope via classic script tags. Adding a module keyword breaks the whole app at load.
- **Do not touch `olympus-apk/www/`.** It is a stale hand-copied snapshot and is out of scope for this branch.
- **Do not edit the root `DESIGN.md`.** It documents the archived dark app. `olympus/DESIGN.md` is the live authority.
- **Do not add entries to `tools/check-data.js`'s three baselines:** `KNOWN_ASYMMETRIC`, `KNOWN_NO_PRIME_MOVER`, `EXPECTED_PLAIN_TEXT`.
- **The app holds real logged training data in IndexedDB** (keys `gg:log`, `gg:custom`, `gg:settings`). Do not clear site data. Do not write test sessions into `gg:log`. Verifying stretch features by writing to `gg:stretch` is fine — that store starts empty.
- **No duration anywhere.** No timer, no elapsed minutes, no hold countdown, no `durMin` on a stretch record. `hold` strings are display-only prose.
- **`stretchLog` must never be read by** `volumeByMuscle`, `personalRecords`, `sessionTonnage`, `weekStreak`, `nextRecommended`, `restDaysOwed`, `historicBest`, `runPB`, `isStalled`, `deloadActive`, `renderChart`, or `renderPantheon`. The single permitted statistic is the "Last 7 days" sentence in `today.js`.
- **A stretch record must never be pushed into `sessions[]`,** including via CSV import.
- `node tools/check-data.js` must exit 0 at the end of every task.
- Match the surrounding code's style: 2-space indent, compact one-line statements where the existing file uses them, a JSDoc block on every new function, and comments that explain *why* rather than *what*.

---

### Task 1: The stretch data layer

**Files:**
- Modify: `olympus/js/data.js` (append a new section before the `STORE_LOG` line at :622; modify `demoLink` at :235)
- Modify: `olympus/js/storage.js` (state line :23, `loadAll` :146-151, persist helpers :153-158)
- Modify: `tools/check-data.js`

**Interfaces:**
- Consumes: nothing.
- Produces: globals `STRETCHLIB` (object keyed by stretch name), `STRETCH_ROUTINES` (object keyed by routine key), `STORE_STRETCH` (string `"gg:stretch"`), `stretchLog` (array), `async persistStretch()`, and `demoLink(name, suffix)` with a new optional second parameter.

- [ ] **Step 1: Add the library and routines to `data.js`**

Insert this block immediately **before** the existing final line
`const STORE_LOG="gg:log", STORE_CUSTOM="gg:custom", STORE_SET="gg:settings";`
(currently `olympus/js/data.js:622`):

```js
/* ============================================================
   STRETCH LIBRARY
   Flexibility work is logged done/not-done and nothing else — no
   load, no duration, no range measurement. `hold` is guidance to
   read, not a field to fill.

   `g` is written in plain anatomical prose and deliberately does NOT
   use the 17 strings in MUSCLES. Half of what you stretch — hip
   flexors, t-spine, ankles — has no MUSCLES entry, and borrowing that
   vocabulary would imply a link to the heatmap that does not exist.
============================================================ */
const STRETCHLIB = {
  "Couch stretch":{g:"Hip flexors · quads",hold:"45s per side",
    d:"Rear foot up on a couch or bench, front foot planted flat, torso upright. Squeeze the rear glute to tuck the pelvis under — that tuck is the stretch. If the front knee is screaming, walk it further forward."},
  "90/90 hip switch":{g:"Glutes · hip rotators",hold:"10 switches, 3s each side",
    d:"Sit with the front and rear shins at right angles. Lean over the front shin for the outside of that hip, then rotate the knees across to the other side. Keep the chest tall — rounding hides the rotation you came for."},
  "Frog":{g:"Adductors",hold:"60s",
    d:"Knees wide on a padded floor, shins in line with the thighs, hips settled back toward the heels. Rock gently rather than forcing — the adductors guard hard and fight a dead static hold."},
  "Pigeon":{g:"Glutes · piriformis",hold:"60s per side",
    d:"Front shin across the body, rear leg long behind you. Square the hips before folding forward; a hip that has rotated open is stretching the joint capsule instead of the glute."},
  "Seated hamstring hinge":{g:"Hamstrings",hold:"45s per side",
    d:"One leg straight, the other tucked in. Hinge from the hip with a flat back and reach the chest toward the shin, not the hands toward the toes — a rounded spine converts this into a low-back stretch."},
  "Standing hamstring on a step":{g:"Hamstrings",hold:"45s per side",
    d:"Heel on a low step, leg straight, hips square to the front. Hinge forward from the hip with the back flat. The lower the step, the more honest the position."},
  "Calf on a step":{g:"Calves · soleus",hold:"45s per side",
    d:"Ball of the foot on the edge of a step, knee locked straight, heel dropping under its own weight. The straight knee biases the gastrocnemius."},
  "Bent-knee calf on a step":{g:"Soleus",hold:"45s per side",
    d:"The same position with the knee softly bent, which takes the gastrocnemius out and leaves the soleus under load. This is the one that limits how deep you can squat."},
  "Deep squat hold":{g:"Hips · ankles · adductors",hold:"60s",
    d:"Heels flat, feet about shoulder width, elbows inside the knees pushing them out. If the heels lift, hold a doorframe or put a small plate under them until the ankles come around."},
  "Adductor rock-back":{g:"Adductors",hold:"10 slow rocks per side",
    d:"On hands and knees with one leg extended out to the side, foot flat. Rock the hips back toward the heel of the kneeling leg and return. The stretch arrives at the back of the rock."},
  "Kneeling shin and quad":{g:"Quads · tibialis",hold:"45s",
    d:"Kneel with the tops of the feet flat on the floor and sit back onto the heels, leaning onto the hands behind you for more. Screaming shins mean the tibialis, not the quad."},
  "Wall ankle dorsiflexion":{g:"Ankles · tibialis",hold:"20 slow reps per side",
    d:"Foot a hand's width from a wall, drive the knee forward over the toes without letting the heel lift. Ankle range is the quiet limiter on squat depth."},
  "Supine figure-four":{g:"Glutes",hold:"45s per side",
    d:"On your back, ankle across the opposite knee, then pull the underneath thigh toward you. Kinder to the knee than pigeon and far easier to relax into."},
  "Thoracic extension":{g:"T-spine",hold:"60s, or 8 slow extensions",
    d:"Upper back over a foam roller or the edge of a bench, hands behind the head, ribs pulled down. Extend over the support without letting the lower back take the movement."},
  "Open book":{g:"T-spine · chest",hold:"8 slow reps per side",
    d:"On your side, knees bent and stacked, arms straight out in front. Rotate the top arm open and follow it with your eyes, keeping the knees pinned to the floor."},
  "Doorway pec":{g:"Chest · front delts",hold:"45s per side",
    d:"Forearm on the frame, elbow at about shoulder height, then step through and rotate away. Vary the elbow height between sets to sweep across the different fibres."},
  "Overhead lat hang":{g:"Lats · teres",hold:"30–60s",
    d:"Hang from a bar with straight arms and let the shoulders ride up around the ears — or kneel, rest the elbows on a bench and sit the hips back. Breathe all the way out at the bottom; the ribcage position is half of it."},
  "Child's pose with side reach":{g:"Lats · low back",hold:"45s per side",
    d:"From child's pose, walk both hands over to one side and press that hip toward the opposite heel. Runs the whole flank from the armpit to the hip."},
  "Cross-body rear delt":{g:"Rear delts",hold:"30s per side",
    d:"Arm straight across the chest, pulled in above the elbow rather than at the joint. Keep the shoulder down — shrugging it up gives the stretch straight back."},
  "Wrist flexors and extensors":{g:"Forearms",hold:"30s each direction",
    d:"On hands and knees, fingers pointing back toward the knees for the flexors, then flip onto the backs of the hands for the extensors. Worth doing on any day with heavy pulling."},
  "Neck side bend and rotation":{g:"Neck · upper traps",hold:"30s per side, each direction",
    d:"Ear toward the shoulder with the opposite hand anchoring the collarbone down, then repeat looking down over the armpit. Never force rotation under the hand."},
  "Seated twist":{g:"Obliques · low back",hold:"45s per side",
    d:"Sit tall, one foot crossed over the opposite thigh, and rotate toward the top knee with the opposite elbow braced against it. Lengthen upward first, then rotate."}
};

/* ============================================================
   STRETCH ROUTINES
   Ordered hips → legs → upper: the hips lead because a
   squat-and-hinge split is what shortened them. These reference
   STRETCHLIB by name; check-data.js enforces that every name resolves.
============================================================ */
const STRETCH_ROUTINES = {
  fullbody:{name:"Full Body Stretch",sub:"9 stretches · every major restriction",
    brief:"The whole body in one sitting. Work down the list in order — hips first, because that is what the split shortens hardest, then legs, then everything above the waist. Hold times are printed beside each stretch as a guide; nothing is timed and nothing is measured. Tick what you actually did and finish. A partial session logged honestly is worth more than a full one logged optimistically.",
    stretches:["Couch stretch","90/90 hip switch","Frog","Seated hamstring hinge","Calf on a step","Thoracic extension","Doorway pec","Overhead lat hang","Neck side bend and rotation"]},
  lower:{name:"Lower Body",sub:"5 stretches · after legs",
    brief:"The short version for the end of a leg day, while everything is still warm. Hips, hamstrings and calves only — the three that a heavy squat or hinge leaves shortest.",
    stretches:["Couch stretch","Pigeon","Adductor rock-back","Standing hamstring on a step","Calf on a step"]},
  upper:{name:"Upper Body",sub:"5 stretches · desk and shoulders",
    brief:"For a day spent at a desk, or after pressing. Opens the thoracic spine and the front of the shoulder — the two places that close down under both a keyboard and a bench press.",
    stretches:["Thoracic extension","Open book","Doorway pec","Cross-body rear delt","Neck side bend and rotation"]}
};
```

- [ ] **Step 2: Add `STORE_STRETCH` and widen `demoLink`**

Change the final line of `data.js` from:

```js
const STORE_LOG="gg:log", STORE_CUSTOM="gg:custom", STORE_SET="gg:settings";
```

to:

```js
const STORE_LOG="gg:log", STORE_CUSTOM="gg:custom", STORE_SET="gg:settings", STORE_STRETCH="gg:stretch";
```

Change `demoLink` (currently `olympus/js/data.js:235`) from:

```js
function demoLink(name){ return "https://www.youtube.com/results?search_query="+encodeURIComponent(name+" exercise form"); }
```

to:

```js
function demoLink(name,suffix){ return "https://www.youtube.com/results?search_query="+encodeURIComponent(name+" "+(suffix||"exercise form")); }
```

Also update its JSDoc to document the new optional parameter:

```js
/**
 * A YouTube search URL for a demonstration of a movement.
 * @param {string} name - exercise or stretch name
 * @param {string} [suffix="exercise form"] - search qualifier; stretches
 *   pass "stretch how to" so the results are not lifting tutorials
 * @returns {string}
 */
```

- [ ] **Step 3: Wire the store into `storage.js`**

Change the state line (currently `olympus/js/storage.js:23`) from:

```js
let sessions=[], customs=[], settings={deload:{}}, draft=null, editing=null, progExercise=null;
```

to:

```js
let sessions=[], customs=[], settings={deload:{}}, stretchLog=[], draft=null, editing=null, progExercise=null;
```

Add `stretchLog` to the GLOBAL STATE comment block above it, after the `settings` line:

```
   stretchLog   – logged stretch sessions, oldest → newest. Deliberately
                  NOT part of `sessions`: every volume, tonnage, record and
                  streak calculation reads `sessions`, and flexibility work
                  must be invisible to all of them.
```

In `loadAll()`, add a fourth hydration line after the `STORE_SET` line:

```js
  try{ const v=await store.get(STORE_STRETCH); stretchLog=v?JSON.parse(v):[]; }catch(e){ stretchLog=[]; }
```

Add a persist helper beside `persistLog` / `persistCustom` / `persistSettings`:

```js
/** Persist the stretch log; warns via toast if the write is not durable. */
async function persistStretch(){ const ok=await store.set(STORE_STRETCH, JSON.stringify(stretchLog)); if(!ok) toast("⚠ Save failed — export a backup before closing",true); }
```

- [ ] **Step 4: Add the invariants to `tools/check-data.js`**

Change the destructuring at the top from:

```js
const { EXLIB, ALTS, MUSCLES, PROGRAM, SPLITS } =
  new Function(src + "; return {EXLIB,ALTS,MUSCLES,PROGRAM,SPLITS};")();
```

to:

```js
const { EXLIB, ALTS, MUSCLES, PROGRAM, SPLITS, STRETCHLIB, STRETCH_ROUTINES } =
  new Function(src + "; return {EXLIB,ALTS,MUSCLES,PROGRAM,SPLITS,STRETCHLIB,STRETCH_ROUTINES};")();
```

Insert this block immediately **before** the final `if (failures.length)` block:

```js
/* ---------- stretch library ---------- */
/* Expected library size. Bump deliberately when adding stretches. */
const EXPECTED_STRETCHLIB = 22;

const stretchNames = Object.keys(STRETCHLIB);
check(stretchNames.length === EXPECTED_STRETCHLIB,
  `STRETCHLIB has ${stretchNames.length} entries, expected ${EXPECTED_STRETCHLIB}`);

stretchNames.forEach(n => {
  const s = STRETCHLIB[n];
  check(!!s.g, `STRETCHLIB "${n}" has no target (g)`);
  check(!!s.d, `STRETCHLIB "${n}" has no description (d)`);
  check(!!s.hold, `STRETCHLIB "${n}" has no hold guidance`);
  /* A name in both libraries would make openInfo() and openStretchInfo()
     disagree about the same string, and would let a stretch round-trip
     through the sets CSV back into sessions[]. */
  check(!EXLIB[n], `"${n}" is in both EXLIB and STRETCHLIB`);
});

Object.entries(STRETCH_ROUTINES).forEach(([k, r]) => {
  check(!!r.name && !!r.sub && !!r.brief, `STRETCH_ROUTINES.${k} is missing name, sub or brief`);
  check(Array.isArray(r.stretches) && r.stretches.length > 0,
    `STRETCH_ROUTINES.${k} lists no stretches`);
  check(new Set(r.stretches).size === r.stretches.length,
    `STRETCH_ROUTINES.${k} lists the same stretch twice`);
  r.stretches.forEach(n =>
    check(!!STRETCHLIB[n], `STRETCH_ROUTINES.${k} references "${n}", which is not in STRETCHLIB`));
  /* The sub line states the count; a mismatch is a silent lie on the Today card. */
  check(r.sub.startsWith(r.stretches.length + " stretches"),
    `STRETCH_ROUTINES.${k}.sub says "${r.sub}" but the routine has ${r.stretches.length} stretches`);
});
```

Change the final success line from:

```js
console.log(`PASS — ${names.length} exercises, ${Object.keys(ALTS).length} swap lists, all invariants hold.`);
```

to:

```js
console.log(`PASS — ${names.length} exercises, ${Object.keys(ALTS).length} swap lists, ${stretchNames.length} stretches, all invariants hold.`);
```

- [ ] **Step 5: Run the checker**

Run: `node tools/check-data.js`
Expected: exit 0, and the final line reads
`PASS — 88 exercises, 88 swap lists, 22 stretches, all invariants hold.`

- [ ] **Step 6: Prove the new assertions actually fire**

This is the step that proves the guard is not dead code. Temporarily break each of three things, confirm the specific message appears and the exit code is 1, then restore:

1. Rename `"Frog"` to `"Frogg"` in `STRETCH_ROUTINES.fullbody.stretches` only.
   Expected: `STRETCH_ROUTINES.fullbody references "Frogg", which is not in STRETCHLIB`
2. Delete the `hold` key from `"Pigeon"` in `STRETCHLIB`.
   Expected: `STRETCHLIB "Pigeon" has no hold guidance`
3. Add `"Leg Press":{g:"x",hold:"x",d:"x"}` to `STRETCHLIB`.
   Expected: `"Leg Press" is in both EXLIB and STRETCHLIB` **and** the
   `EXPECTED_STRETCHLIB` count failure.

Restore the file to its correct state after each, and re-run
`node tools/check-data.js` to confirm it is back to PASS before committing.

- [ ] **Step 7: Commit**

```bash
git add olympus/js/data.js olympus/js/storage.js tools/check-data.js
git commit -m "Add the stretch library, routines, and its own store"
```

---

### Task 2: The stretch session view

**Files:**
- Create: `olympus/js/views/stretch.js`
- Modify: `olympus/index.html` (Today view :127-130, new section after `view-log` :153, script tags :396-402)
- Modify: `olympus/js/app.js` (`VIEWS` :12, `showView` :24-26, `viewFromHash` :38-40, nav handler :51-53)
- Modify: `olympus/js/views/today.js` (`renderToday`)
- Modify: `olympus/styles.css`

**Interfaces:**
- Consumes: `STRETCHLIB`, `STRETCH_ROUTINES`, `stretchLog`, `persistStretch()` from Task 1; `$`, `esc`, `fmtDate`, `toast` from `utils.js`; `showView` from `app.js`; `renderToday`, `renderHistory` at runtime.
- Produces: globals `stretchDraft` (object or null), `renderStretchBlock()`, `startStretch(key)`, `renderStretch()`, `finishStretch()`, `cancelStretch()`, `stretchAgo(key)`, `stretchRoutine(key)`. Task 3 consumes `stretchLog` and `STRETCH_ROUTINES`; Task 4 adds `renderStretchResults()` to this same file.

**Note on `openStretchInfo`:** the ⓘ affordance is wired in this task but
`openStretchInfo()` is not defined until Task 4. Guard the call with
`if(typeof openStretchInfo==="function")` so this task is independently
runnable, and delete the guard in Task 4.

- [ ] **Step 1: Create `olympus/js/views/stretch.js`**

```js
/**
 * @file views/stretch.js
 * The flexibility feature end to end: the Today picker block, the live
 * stretch session, and saving it.
 *
 * A stretch record is done/not-done and nothing else — no load, no reps,
 * no duration. It is held in `stretchLog`, NOT in `sessions`, because
 * every volume, tonnage, record and streak calculation in the app reads
 * `sessions` and flexibility work must be invisible to all of them. The
 * live draft is `stretchDraft` and NOT the shared `draft`, which keeps
 * the rest timer, finishSession() and showView()'s draft check untouched.
 *
 * Depends on: data.js (STRETCHLIB, STRETCH_ROUTINES), storage.js
 * (stretchLog, persistStretch), utils.js ($, esc, fmtDate, toast),
 * modals.js (openStretchInfo), app.js (showView), today.js (renderToday)
 * and history.js (renderHistory), the last three called at runtime.
 */

/** The stretch session in progress, or null. */
let stretchDraft=null;

/**
 * Resolve a routine key to its definition.
 * @param {string} key - a STRETCH_ROUTINES key
 * @returns {object|null}
 */
function stretchRoutine(key){ return STRETCH_ROUTINES[key]||null; }

/**
 * Midnight of the day a timestamp falls in, so "yesterday" means the
 * calendar day and not "more than 24 hours".
 * @param {number} t - epoch ms
 * @returns {number} epoch ms at 00:00 local
 */
function stretchDayStart(t){ const d=new Date(t); d.setHours(0,0,0,0); return d.getTime(); }

/**
 * How long ago a given routine was last performed, in words.
 * @param {string} key - a STRETCH_ROUTINES key
 * @returns {string|null} "today" / "yesterday" / "N days ago", or null if never
 */
function stretchAgo(key){
  let last=null;
  for(let i=stretchLog.length-1;i>=0;i--){ if(stretchLog[i].type===key){ last=stretchLog[i]; break; } }
  if(!last) return null;
  const days=Math.round((stretchDayStart(Date.now())-stretchDayStart(new Date(last.date).getTime()))/864e5);
  if(days<=0) return "today";
  if(days===1) return "yesterday";
  return days+" days ago";
}

/** Render the Flexibility picker on the Today view. */
function renderStretchBlock(){
  const g=$("stretch-grid"); g.innerHTML="";
  Object.entries(STRETCH_ROUTINES).forEach(([key,r])=>{
    const ago=stretchAgo(key);
    const b=document.createElement("button"); b.className="pick-btn";
    b.innerHTML=`<div class="p-name">${esc(r.name)}</div>
      <div class="p-sub">${r.stretches.length} stretches · ${ago?`last done ${esc(ago)}`:"not logged yet"}</div>`;
    b.onclick=()=>startStretch(key);
    g.appendChild(b);
  });
}

/**
 * Begin a stretch session and open its view.
 * @param {string} key - a STRETCH_ROUTINES key
 */
function startStretch(key){
  const r=stretchRoutine(key);
  if(!r){ toast("Stretch routine not found"); return; }
  stretchDraft={id:Date.now(),date:new Date().toISOString(),type:key,typeName:r.name,done:[]};
  renderStretch();
  showView("stretch");
}

/** Repaint the "N of M done" pill from the live draft. */
function updateStretchCount(){
  const r=stretchRoutine(stretchDraft.type);
  $("stretch-count").textContent=`${stretchDraft.done.length} of ${r.stretches.length}`;
}

/** Render the whole stretch view for the active draft. */
function renderStretch(){
  const r=stretchRoutine(stretchDraft.type);
  $("stretch-title").textContent=r.name;
  $("stretch-date").textContent=fmtDate(stretchDraft.date);
  const body=$("stretch-body"); body.innerHTML="";

  const bc=document.createElement("div"); bc.className="ex-card brief-card";
  bc.innerHTML=`<div class="brief-head">How to run this session</div><div class="ex-note note-lg">${esc(r.brief)}</div>`;
  body.appendChild(bc);

  const card=document.createElement("div"); card.className="ex-card";
  r.stretches.forEach((n,i)=>{
    const lib=STRETCHLIB[n]||{};
    const id="st-tick-"+i;
    const row=document.createElement("div"); row.className="st-row";
    /* A real checkbox rather than a div with a click handler, so the row is
       keyboard-reachable and screen-reader-legible without any extra work. */
    row.innerHTML=`<input type="checkbox" class="st-tick" id="${id}">
      <label for="${id}">
        <span class="st-name">${esc(n)}<span class="info-i" role="button" tabindex="0" aria-label="Details for ${esc(n)}">ⓘ</span></span>
        <span class="st-meta">${esc(lib.g||"")}${lib.hold?" · "+esc(lib.hold):""}</span>
      </label>`;
    const box=row.querySelector(".st-tick");
    box.checked=stretchDraft.done.includes(n);
    row.classList.toggle("done",box.checked);
    box.onchange=()=>{
      if(box.checked){ if(!stretchDraft.done.includes(n)) stretchDraft.done.push(n); }
      else stretchDraft.done=stretchDraft.done.filter(x=>x!==n);
      row.classList.toggle("done",box.checked);
      updateStretchCount();
    };
    const info=row.querySelector(".info-i");
    /* The ⓘ sits inside the <label>, so a bare click would also toggle the
       checkbox. preventDefault() stops the label from activating its input. */
    const openIt=(ev)=>{
      ev.preventDefault(); ev.stopPropagation();
      if(typeof openStretchInfo==="function") openStretchInfo(n);
    };
    info.onclick=openIt;
    info.onkeydown=(ev)=>{ if(ev.key==="Enter"||ev.key===" ") openIt(ev); };
    card.appendChild(row);
  });
  body.appendChild(card);
  updateStretchCount();
}

/**
 * Save the active stretch draft and return to Today. Refuses an empty
 * log the way finishSession() refuses a session with no sets.
 * @returns {Promise<void>}
 */
async function finishStretch(){
  if(!stretchDraft){ showView("today"); return; }
  if(!stretchDraft.done.length){ toast("Tick at least one stretch first"); return; }
  const total=stretchRoutine(stretchDraft.type).stretches.length;
  const n=stretchDraft.done.length, name=stretchDraft.typeName;
  stretchLog.push(stretchDraft);
  await persistStretch();
  stretchDraft=null;
  renderToday(); renderHistory();
  showView("today");
  toast(`${name} logged — ${n} of ${total}`);
}

/** Discard the active stretch draft without saving. */
function cancelStretch(){
  stretchDraft=null;
  showView("today");
  toast("Stretch discarded");
}

$("stretch-finish").onclick=finishStretch;
$("stretch-cancel").onclick=cancelStretch;
```

- [ ] **Step 2: Add the markup to `index.html`**

In the Today view, insert between the Running block and `<div id="custom-block"…>` (currently after `olympus/index.html:130`):

```html
    <h2 class="section">Flexibility</h2>
    <div class="picker-grid" id="stretch-grid"></div>
```

Immediately after the closing `</section>` of `view-log` (currently `olympus/index.html:153`), insert:

```html
  <!-- ============================================================
       VIEW: STRETCH — the flexibility session being ticked off.
       Reached from Today, like the log view; no nav button.
  ============================================================ -->
  <section id="view-stretch" class="hidden" aria-label="Stretch session">
    <div class="log-head">
      <div>
        <div class="log-title" id="stretch-title"></div>
        <div class="muted" id="stretch-date"></div>
      </div>
      <span class="pill rest" id="stretch-count"></span>
    </div>
    <div id="stretch-body"></div>
    <div class="finish-bar">
      <button class="primary" id="stretch-finish">Finish &amp; log stretches</button>
      <button class="ghost" id="stretch-cancel">Discard</button>
    </div>
  </section>
```

Add the script tag between the `history.js` and `data-io.js` tags:

```html
<script src="js/views/stretch.js"></script>
```

- [ ] **Step 3: Route the new view in `app.js`**

Change `VIEWS` (currently `olympus/js/app.js:12`) from:

```js
const VIEWS=["today","log","builder","explore","progress","history"];
```

to:

```js
const VIEWS=["today","log","builder","explore","progress","history","stretch"];
```

In `showView`, change the nav-highlight line from:

```js
    b.classList.toggle("active",b.dataset.view===name||(name==="log"&&b.dataset.view==="today"));
```

to:

```js
    b.classList.toggle("active",b.dataset.view===name||((name==="log"||name==="stretch")&&b.dataset.view==="today"));
```

In `viewFromHash`, add a guard directly after the existing log guard:

```js
  if(name==="log"&&!draft) name="today";   // never land on an empty log view
  if(name==="stretch"&&!stretchDraft) name="today";
```

In the nav click handler, add a stretch branch after the existing draft branch:

```js
    if(b.dataset.view==="today"&&draft){ showView("log"); return; }
    if(b.dataset.view==="today"&&stretchDraft){ showView("stretch"); return; }
```

Do **not** touch the `timerOn` line. It already requires `name==="log"`, so
the rest timer can never appear during a stretch.

- [ ] **Step 4: Call the block from `renderToday`**

In `olympus/js/views/today.js`, immediately after the Running picker loop
(the `RUN_DISTANCES.forEach(…)` block) and before the custom-routine block,
add:

```js
  // Flexibility — logged done/not-done only, and stored outside sessions[]
  // so it reaches no statistic. See views/stretch.js.
  renderStretchBlock();
```

Add `stretch.js (renderStretchBlock)` to the `Depends on:` list in the
file's header comment.

- [ ] **Step 5: Add the styles**

Append to `olympus/styles.css`, near the `.ex-card` rules:

```css
/* stretch rows — a real checkbox, sized up for a thumb. Stretching is not
   a lift and not cardio, so it borrows the neutral stone voice of .pill.rest
   rather than bronze (reserved for records) or sage (cardio). */
.st-row{display:flex;align-items:flex-start;gap:10px;padding:11px 0;border-bottom:1px solid var(--line)}
.st-row:last-child{border-bottom:0}
.st-tick{flex-shrink:0;width:20px;height:20px;margin-top:1px;accent-color:var(--sage);cursor:pointer}
.st-row label{flex:1;display:flex;flex-direction:column;gap:2px;cursor:pointer}
.st-name{font-weight:600}
.st-meta{font-size:11px;color:var(--dim-2)}
.st-row.done .st-name{color:var(--dim);text-decoration:line-through;text-decoration-color:var(--line-2)}
.st-name .info-i{color:var(--bronze);font-size:11px;margin-left:6px}
```

- [ ] **Step 6: Verify in a browser**

Serve the app and check, without clearing site data and without saving any
lifting session:

```bash
cd olympus && python3 -m http.server 8777
```

1. Today shows a **Flexibility** heading with three cards, each reading
   `N stretches · not logged yet`.
2. Tapping *Full Body Stretch* opens a view titled "Full Body Stretch" with
   the brief card and 9 tick rows; the pill reads `0 of 9`.
3. Ticking a row strikes its name through and the pill counts up.
4. The rest-timer bar does **not** appear.
5. *Discard* returns to Today with nothing saved.
6. Start again, tick 3, *Finish* → toast `Full Body Stretch logged — 3 of 9`,
   back on Today, and the card now reads `9 stretches · last done today`.
7. Reload the page: the card still reads `last done today` (it persisted).
8. **Open Progress. The Pantheon's Sessions number is unchanged, and the
   heatmap is unchanged.** Record both numbers before step 6 and compare.
9. Keyboard: Tab reaches every checkbox; Space toggles it.
10. The back button from the stretch view lands on Today.

- [ ] **Step 7: Commit**

```bash
git add olympus/js/views/stretch.js olympus/index.html olympus/js/app.js olympus/js/views/today.js olympus/styles.css
git commit -m "Add the stretch session view and its Today block"
```

---

### Task 3: History and the 7-day line

**Files:**
- Modify: `olympus/js/views/history.js` (`renderHistory` :26-81)
- Modify: `olympus/js/views/today.js` (the 7-day summary, :157-175)
- Modify: `olympus/styles.css`

**Interfaces:**
- Consumes: `stretchLog`, `persistStretch()`, `STRETCH_ROUTINES` from Task 1; `showUndoToast` from `utils.js`; `renderStretchBlock` indirectly via `renderToday`.
- Produces: nothing new for later tasks.

- [ ] **Step 1: Extract the existing session row into its own function**

In `olympus/js/views/history.js`, `renderHistory` currently does
`[...sessions].reverse().forEach(s=>{ …builds el… list.appendChild(el); })`.

Move that whole callback body into a new function that **returns** the
element instead of appending it. Change nothing inside it except the final
line:

```js
/**
 * Build one History row for a logged training session.
 * @param {object} s - a session from sessions[]
 * @returns {HTMLElement}
 */
function sessionRow(s){
  const r=getRoutine(s.type);
  /* …the entire existing body, unchanged… */
  el.append(head,bodyEl);
  return el;                 /* was: list.appendChild(el); */
}
```

- [ ] **Step 2: Add the stretch row builder**

Add directly below `sessionRow`:

```js
/**
 * Build one History row for a logged stretch session. Deliberately does
 * not go through sessionRow(): a stretch record has no sets, no tonnage
 * and no routine in PROGRAM, and must never be handed to sessionTonnage().
 * @param {object} x - an entry from stretchLog[]
 * @returns {HTMLElement}
 */
function stretchRow(x){
  const r=STRETCH_ROUTINES[x.type];
  const name=(r&&r.name)||x.typeName||"Stretch";
  const total=r?r.stretches.length:x.done.length;
  const el=document.createElement("div"); el.className="sess k-stretch";
  const head=document.createElement("div"); head.className="sess-head";
  head.innerHTML=`<div><strong>${esc(name)}</strong><div class="sess-date">${fmtDate(x.date)}</div>
    <div class="sess-ton">${x.done.length} of ${total} stretches</div></div><span class="sess-kind">stretch</span>`;
  const bodyEl=document.createElement("div"); bodyEl.className="sess-body hidden";
  x.done.forEach(n=>{ bodyEl.innerHTML+=`<div class="row"><span>${esc(n)}</span><span class="w">done</span></div>`; });
  const del=document.createElement("button"); del.className="del-btn"; del.textContent="Delete stretch log";
  del.onclick=async(ev)=>{
    ev.stopPropagation();
    const removed=x;
    stretchLog=stretchLog.filter(y=>y.id!==x.id);
    await persistStretch();
    renderHistory(); renderToday();
    showUndoToast("Stretch log deleted",async()=>{
      if(!stretchLog.some(y=>y.id===removed.id)){
        stretchLog.push(removed);
        stretchLog.sort((a,b)=>new Date(a.date)-new Date(b.date));
        await persistStretch();
        renderHistory(); renderToday();
        toast("Stretch log restored");
      }
    });
  };
  bodyEl.appendChild(del);
  head.onclick=()=>bodyEl.classList.toggle("hidden");
  el.append(head,bodyEl);
  return el;
}
```

Note it calls `renderHistory()` and `renderToday()` only — **not**
`renderChart()`, `renderVolume()` or `renderRuns()`, because no chart can
contain stretch data.

- [ ] **Step 3: Merge the two lists in `renderHistory`**

Replace the body of `renderHistory` with:

```js
function renderHistory(){
  const list=$("hist-list"); list.innerHTML="";
  /* Two stores, one list. The merge is for display only — stretchLog is
     never folded into sessions, because everything that computes volume,
     tonnage, records or streaks reads sessions. */
  const rows=[
    ...sessions.map(o=>({t:new Date(o.date).getTime(),stretch:false,o})),
    ...stretchLog.map(o=>({t:new Date(o.date).getTime(),stretch:true,o}))
  ].sort((a,b)=>b.t-a.t);
  if(rows.length===0){
    list.innerHTML=`<div class="empty">Nothing logged yet.<br>Finish your first session and it will appear here.</div>`;
    return;
  }
  rows.forEach(r=>list.appendChild(r.stretch?stretchRow(r.o):sessionRow(r.o)));
}
```

Update the file's header comment: add `STRETCH_ROUTINES` to the data.js
dependency list and `stretchLog, persistStretch` to the storage.js list.

- [ ] **Step 4: Add the stretch count to Today's 7-day line**

In `olympus/js/views/today.js`, inside `renderToday`'s summary block, after
the `const cardio=…` line add:

```js
  /* The ONLY statistic in the app that reads stretch data. The week streak
     deliberately does not: a week of stretching alone does not keep a
     training streak alive. */
  const stretchDays=stretchLog.filter(x=>new Date(x.date).getTime()>=weekAgo).length;
```

After the existing `if(cardio) bits.push(…)` line add:

```js
  if(stretchDays) bits.push(`${stretchDays} stretch day${stretchDays!==1?"s":""}`);
```

Then change the empty-state condition from `recent.length` to
`recent.length||stretchDays`, so a week containing only stretching does not
still read "No sessions logged in the last 7 days":

```js
  let txt=(recent.length||stretchDays)
    ? `Last 7 days: ${bits.join(", ")}. ${split.weekTarget}`
    : "No sessions logged in the last 7 days. The plaque above shows where to pick up.";
```

Leave the `All-time:` sentence alone — it counts `sessions.length` and must
keep doing so.

- [ ] **Step 5: Style the stretch row**

In `olympus/styles.css`, beside the existing `.sess.k-lift::before` and
`.sess.k-cardio::before` rules, add:

```css
.sess.k-stretch::before{background:var(--line-2);opacity:.9}
```

- [ ] **Step 6: Verify in a browser**

1. History lists the stretch log from Task 2 interleaved with your real
   sessions **in the correct date order**, with a `stretch` kind chip.
2. Expanding it lists the ticked stretch names.
3. Today's 7-day line now includes `1 stretch day`.
4. Delete the stretch log → it disappears, the undo toast appears, undo
   restores it, and the Today card returns to `last done today`.
5. **The Pantheon Sessions count and the heatmap are still unchanged.**
6. Existing sessions still expand, still show tonnage, still delete and undo.

- [ ] **Step 7: Commit**

```bash
git add olympus/js/views/history.js olympus/js/views/today.js olympus/styles.css
git commit -m "Show stretch logs in History and the 7-day line"
```

---

### Task 4: The stretch library in Explore

**Files:**
- Modify: `olympus/index.html` (`view-explore` :187-194)
- Modify: `olympus/js/views/stretch.js` (append)
- Modify: `olympus/js/modals.js` (append after `openInfo`)
- Modify: `olympus/styles.css`

**Interfaces:**
- Consumes: `STRETCHLIB` from Task 1, `demoLink(name, suffix)` from Task 1, the existing `#modal-bg` / `#m-name` / `#m-group` / `#m-desc` / `#m-demo` / `#m-alt` modal elements.
- Produces: `openStretchInfo(name)` and `renderStretchResults(container, q)`. Task 2's `typeof openStretchInfo==="function"` guard is removed in this task.

**Do not modify `renderSearchResults` or anything in `builder.js`.** That
function is shared with the Builder's exercise picker; teaching it about
stretches would put stretches into custom lift routines, which is out of scope.

- [ ] **Step 1: Restructure the Explore markup**

Replace the whole body of `<section id="view-explore">` with:

```html
  <section id="view-explore" class="hidden" aria-label="Explore exercises">
    <h2 class="section">Library</h2>
    <div class="lib-tabs" role="tablist" aria-label="Library">
      <button class="lib-tab active" id="lib-tab-lifts" role="tab" aria-selected="true" aria-controls="lib-pane-lifts">Lifts</button>
      <button class="lib-tab" id="lib-tab-stretches" role="tab" aria-selected="false" aria-controls="lib-pane-stretches">Stretches</button>
    </div>
    <div id="lib-pane-lifts" role="tabpanel" aria-labelledby="lib-tab-lifts">
      <div class="card muted mb8">85+ movements spanning the V-taper program and Mentzer's Heavy Duty staples, each tagged by muscle and annotated from hypertrophy research. Tap any ⓘ for details and a demo link — then add favourites to a routine in the Builder.</div>
      <div class="search-wrap">
        <input type="text" id="lib-search" placeholder="Search all exercises…" autocomplete="off" aria-label="Search all exercises" role="combobox" aria-autocomplete="list" aria-expanded="true" aria-controls="lib-results" enterkeyhint="search">
        <div class="search-results" id="lib-results" role="listbox" aria-label="Library results"></div>
      </div>
    </div>
    <div id="lib-pane-stretches" class="hidden" role="tabpanel" aria-labelledby="lib-tab-stretches">
      <div class="card muted mb8">22 stretches covering everything the program shortens. Tap any ⓘ for how to do it and what usually goes wrong. Stretches are logged done or not done — nothing here is timed or measured, and none of it reaches your records or your heatmap.</div>
      <div class="search-wrap">
        <input type="text" id="st-search" placeholder="Search all stretches…" autocomplete="off" aria-label="Search all stretches" role="combobox" aria-autocomplete="list" aria-expanded="true" aria-controls="st-results" enterkeyhint="search">
        <div class="search-results" id="st-results" role="listbox" aria-label="Stretch results"></div>
      </div>
    </div>
  </section>
```

The `<h2>` changes from "Exercise library" to "Library" because it now heads
both. The existing `#lib-search` and `#lib-results` ids are unchanged, so
`builder.js:136` and `app.js` keep working untouched.

- [ ] **Step 2: Add the stretch info modal to `modals.js`**

Append after `openInfo`:

```js
/**
 * Open the info modal for a stretch. Reuses the exercise modal's elements
 * but shows no swap chips — stretches have no alternatives list.
 * @param {string} name - a STRETCHLIB key
 */
function openStretchInfo(name){
  const lib=STRETCHLIB[name];
  if(!lib) return;
  $("m-name").textContent=name;
  $("m-group").textContent=lib.g+" · "+lib.hold;
  $("m-desc").textContent=lib.d;
  $("m-demo").href=demoLink(name,"stretch how to");
  const box=$("m-alt");
  box.innerHTML="";
  box.classList.add("hidden");
  $("modal-bg").classList.remove("hidden");
}
```

Add `STRETCHLIB` to the `Depends on:` line in the file's header comment.

- [ ] **Step 3: Add search and tab wiring to `stretch.js`**

Append to `olympus/js/views/stretch.js`:

```js
/* ============================================================
   EXPLORE — the stretch half of the library
   Deliberately parallel to renderSearchResults() rather than a mode of
   it: that function is shared with the Builder's exercise picker, and
   the Builder must never offer stretches.
============================================================ */

/**
 * Search the stretch library by name or target.
 * @param {string} q - query (empty returns everything)
 * @returns {string[]} matching stretch names
 */
function searchStretches(q){
  q=q.trim().toLowerCase();
  const names=Object.keys(STRETCHLIB);
  if(!q) return names;
  return names.filter(n=>n.toLowerCase().includes(q)||STRETCHLIB[n].g.toLowerCase().includes(q));
}

/**
 * Render stretch search results into a list container. Tapping a row
 * opens its info modal — there is nothing else to do with a stretch here.
 * @param {HTMLElement} container - results list element
 * @param {string} q - query
 */
function renderStretchResults(container,q){
  const res=searchStretches(q);
  container.innerHTML="";
  res.forEach(n=>{
    const item=document.createElement("div"); item.className="sr-item"; item.setAttribute("role","option"); item.tabIndex=0;
    item.innerHTML=`<span>${esc(n)}</span><span style="display:flex;gap:8px;align-items:center"><span class="g">${esc(STRETCHLIB[n].g)}</span><button class="info-btn" aria-label="Details for ${esc(n)}">ⓘ</button></span>`;
    item.querySelector(".info-btn").onclick=(ev)=>{ ev.stopPropagation(); openStretchInfo(n); };
    item.onclick=()=>openStretchInfo(n);
    item.onkeydown=(ev)=>{ if(ev.key==="Enter") openStretchInfo(n); };
    container.appendChild(item);
  });
  if(!container.children.length){
    container.innerHTML=`<div class="sr-item" style="cursor:default;color:var(--dim)">No matches</div>`;
  }
}

/**
 * Switch the Explore library between lifts and stretches.
 * @param {boolean} stretches - true to show the stretch pane
 */
function showLibraryPane(stretches){
  $("lib-pane-lifts").classList.toggle("hidden",stretches);
  $("lib-pane-stretches").classList.toggle("hidden",!stretches);
  $("lib-tab-lifts").classList.toggle("active",!stretches);
  $("lib-tab-stretches").classList.toggle("active",stretches);
  $("lib-tab-lifts").setAttribute("aria-selected",String(!stretches));
  $("lib-tab-stretches").setAttribute("aria-selected",String(stretches));
  if(stretches) renderStretchResults($("st-results"),$("st-search").value);
}

$("lib-tab-lifts").onclick=()=>showLibraryPane(false);
$("lib-tab-stretches").onclick=()=>showLibraryPane(true);
$("st-search").oninput=()=>renderStretchResults($("st-results"),$("st-search").value);
```

- [ ] **Step 4: Remove the Task 2 guard**

In `renderStretch`'s `openIt` handler, change:

```js
      if(typeof openStretchInfo==="function") openStretchInfo(n);
```

to:

```js
      openStretchInfo(n);
```

`modals.js` loads before `views/stretch.js`, so the function is defined by
the time any handler can fire.

- [ ] **Step 5: Style the tabs**

Append to `olympus/styles.css`, near the `.search-wrap` rules:

```css
/* library tabs — two flat stone faces, the active one cut proud */
.lib-tabs{display:flex;gap:1px;background:var(--line);border:1px solid var(--line);margin-bottom:10px}
.lib-tab{flex:1;padding:9px 0;background:var(--panel3);color:var(--dim);border:0;cursor:pointer;
  font-family:var(--mono);font-size:10px;font-weight:600;letter-spacing:.16em;text-transform:uppercase}
.lib-tab.active{background:var(--panel2);color:var(--bronze-hi)}
.lib-tab:focus-visible{outline:2px solid var(--bronze);outline-offset:-2px}
```

- [ ] **Step 6: Verify in a browser**

1. Explore opens on **Lifts**, showing exactly what it showed before.
2. Tapping **Stretches** swaps the pane; 22 rows are listed.
3. Typing `hip` filters to the hip entries; typing `zzz` shows "No matches".
4. Tapping a row opens the modal: title, `target · hold` under it, the
   description, a working demo link, **and no swap chips**.
5. The demo link URL contains `stretch+how+to`, not `exercise+form`.
6. Tapping **Lifts** again: the exercise modal still shows swap chips, and a
   lift's demo link still contains `exercise+form`.
7. **Open the Builder, tap "New routine", and search the exercise box. No
   stretch appears.** This is the acceptance test for this task.
8. In a stretch session, tapping ⓘ on a row opens the modal **without**
   toggling that row's checkbox.

- [ ] **Step 7: Commit**

```bash
git add olympus/index.html olympus/js/views/stretch.js olympus/js/modals.js olympus/styles.css
git commit -m "Add the stretch library to Explore"
```

---

### Task 5: Backup, import, wipe, and the design note

**Files:**
- Modify: `olympus/js/data-io.js` (JSON export :18-22, import :198-213, wipe :221-257)
- Modify: `olympus/DESIGN.md`

**Interfaces:**
- Consumes: `stretchLog`, `persistStretch()`, `STORE_STRETCH` from Task 1.
- Produces: nothing for later tasks.

- [ ] **Step 1: Add `stretchLog` to the JSON backup**

Change the export handler from:

```js
  const payload={app:"olympus",version:4,exported:new Date().toISOString(),sessions,customs,settings};
```

to:

```js
  const payload={app:"olympus",version:5,exported:new Date().toISOString(),sessions,customs,settings,stretchLog};
```

**Leave the CSV export completely alone.** The CSV is one row per logged set;
a stretch has no sets, and anything written there would be read back by
`sessionsFromCSV()` as a session — putting stretch data into `sessions[]`
through the back door, which is the one thing this whole feature is built to
prevent. Add that reasoning as a comment above the CSV handler:

```js
/** Download a flat CSV — one row per logged set (and per cardio field).
    Stretches are deliberately absent: they have no sets, and sessionsFromCSV()
    would read any row back as a session, smuggling them into sessions[]. The
    JSON backup is the complete one. */
```

- [ ] **Step 2: Merge `stretchLog` on import**

Change `mergeImported`'s signature and body to take a third argument:

```js
/**
 * Merge imported sessions/customs/stretch logs into state without
 * duplicating. Dedupes sessions by id AND by date+routine fingerprint (so
 * re-importing your own CSV export is a no-op), sorts chronologically,
 * persists, and refreshes every dependent view.
 * @param {object[]} newSessions
 * @param {object[]} [newCustoms]
 * @param {object[]} [newStretches] - absent in version-4 and CSV imports
 * @returns {Promise<void>}
 */
async function mergeImported(newSessions,newCustoms,newStretches){
```

Immediately before the existing `await persistLog(); await persistCustom();`
line, add:

```js
  let addedX=0;
  if(Array.isArray(newStretches)){
    const xids=new Set(stretchLog.map(x=>x.id));
    newStretches.forEach(x=>{
      if(x&&x.id&&Array.isArray(x.done)&&!xids.has(x.id)){ stretchLog.push(x); xids.add(x.id); addedX++; }
    });
    stretchLog.sort((a,b)=>new Date(a.date)-new Date(b.date));
  }
```

Change the persist and toast lines to:

```js
  await persistLog(); await persistCustom();
  if(addedX) await persistStretch();
  renderToday(); renderHistory(); renderVolume(); renderRuns();
  toast(`Imported — ${addedS} session${addedS!==1?"s":""}, ${addedC} routine${addedC!==1?"s":""}${addedX?`, ${addedX} stretch log${addedX!==1?"s":""}`:""} added`,true);
```

In the file-picker handler, pass the new argument for JSON only:

```js
      await mergeImported(data.sessions, data.customs, data.stretchLog);
```

Leave the CSV branch as `await mergeImported(sessionsFromCSV(text), []);` —
its third argument is `undefined`, so the block above is skipped entirely.

- [ ] **Step 3: Include the store in the wipe**

In the wipe handler, change the in-memory reset from:

```js
  sessions=[]; customs=[]; settings={deload:{},theme};
```

to:

```js
  sessions=[]; customs=[]; stretchLog=[]; settings={deload:{},theme};
```

Change the nuke and re-write lines from:

```js
    await store.nuke([STORE_LOG,STORE_CUSTOM,STORE_SET]);
    await persistLog(); await persistCustom(); await persistSettings();
```

to:

```js
    await store.nuke([STORE_LOG,STORE_CUSTOM,STORE_SET,STORE_STRETCH]);
    await persistLog(); await persistCustom(); await persistSettings(); await persistStretch();
```

Add `stretchLog, persistStretch` to the `Depends on:` list in the file's
header comment.

- [ ] **Step 4: Document the surface in `olympus/DESIGN.md`**

Add a bullet to the `## Surfaces` list, written in the file's existing voice:

```markdown
- **Flexibility** — three stretch routines drawn from a 22-entry library,
  ticked off rather than measured. It is the one surface that records
  nothing but attendance: no load, no duration, no range. Its records live
  in their own store and are invisible to the Pantheon, the heatmap and
  every chart, because a thing you cannot measure should not be allowed to
  pretend it has a number.
```

Amend the `## Scope` section so it names the stretch view among the directed
surfaces, alongside the heatmap.

**Do not edit the root `DESIGN.md`.**

- [ ] **Step 5: Verify**

Run: `node tools/check-data.js`
Expected: `PASS — 88 exercises, 88 swap lists, 22 stretches, all invariants hold.`

Then in a browser, **without using the Erase button on your real data**:

1. History → **Export JSON**. Open the downloaded file: it has
   `"version": 5` and a `stretchLog` array containing your logged stretch.
2. **Import that same file back.** Toast reads `0 sessions, 0 routines added`
   with no stretch mention, History is unchanged, and no row is duplicated.
3. Hand-edit a copy of the backup: change one stretch entry's `id` to a new
   number and re-import. It adds exactly one stretch log. Delete that one
   from History afterwards.
4. Take an old version-4 backup (or hand-remove `stretchLog` from a copy)
   and import it: it works, and no error is thrown.
5. The wipe path is verified by reading the diff, **not by running it.**
   Confirm by inspection that `STORE_STRETCH` appears in the `nuke` array,
   `stretchLog=[]` in the reset, and `persistStretch()` in the re-write.

- [ ] **Step 6: Commit**

```bash
git add olympus/js/data-io.js olympus/DESIGN.md
git commit -m "Carry stretch logs through backup, import and wipe"
```

---

## Self-review notes

Checked against `docs/superpowers/specs/2026-07-29-stretches-design.md`:

- Every spec section maps to a task: data → 1, view + Today block → 2,
  History + 7-day line → 3, Explore + modal → 4, portability + DESIGN.md → 5.
- Spec verification item 5 ("the Pantheon's Sessions counter does not move")
  appears as an explicit browser step in both Task 2 and Task 3.
- Spec verification item 9 ("the Builder's picker still shows only lifts")
  is Task 4's step 6.7, called out as that task's acceptance test.
- The spec lists a `side` boolean on every `STRETCHLIB` entry. It is **cut
  from this plan**: nothing renders it, "per side" already appears in every
  `hold` string that needs it, and dead data guarded by an assertion is worse
  than no data. Implementers must not add it back. If a per-side treatment is
  ever built, the field comes back with the renderer that reads it.
- Names are consistent across tasks: `stretchLog`, `stretchDraft`,
  `persistStretch`, `STRETCH_ROUTINES`, `STRETCHLIB`, `STORE_STRETCH`,
  `renderStretchBlock`, `renderStretchResults`, `openStretchInfo`,
  `stretchRow`, `sessionRow`, `showLibraryPane`.
- Task 2 forward-references `openStretchInfo` (defined in Task 4); the guard
  and its removal are called out in both tasks.
- Task 3 refactors `renderHistory` into `sessionRow` + `stretchRow`, which is
  the one place an implementer could accidentally change existing behaviour.
  Step 1 says explicitly: move the body unchanged, alter only the last line.
