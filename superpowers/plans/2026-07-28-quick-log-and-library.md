# Quick Log, Mid-Session Exercises, and Library Expansion — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let the user log ad-hoc exercises — either as a standalone "Quick Log" session or appended to a preprogrammed day mid-session — and grow the exercise library from 60 to 88 movements.

**Architecture:** The exercise list of a live session becomes mutable by copying the routine's exercise definitions onto `draft.plan` at session start and rendering from that copy instead of from the shared `PROGRAM` constant. Quick Log is then just a routine whose `exercises` array is empty, and appending mid-session is the same code path. Added exercises default to a Mentzer scheme (two warm-ups at 50%/75%, one set to failure) whose loads the existing `suggestFor()` engine computes from logged history.

**Tech Stack:** Vanilla browser JavaScript, no build step, no framework. Classic `<script>` tags sharing one global scope, loaded in dependency order from `olympus/index.html`. Node is used only as a test runner for the pure-data module.

**Spec:** `docs/superpowers/specs/2026-07-28-quick-log-and-library-design.md`

## Global Constraints

- **No build step, no bundler, no npm dependencies.** Every file is served as-is. Do not add `import`/`export` — the modules share one global scope via `<script>` tags.
- **No git in this project.** `/Users/haavishbonala/Desktop/Summer Work/fitness-app` is not a repository, so the usual per-task `git commit` step cannot run. Each task ends with a verification checkpoint instead. (Optional, ask the user first: `git init` would make this work reversible.)
- **Design authority is `olympus/DESIGN.md`**, not the root `DESIGN.md` (which documents an archived dark build). The identity is Greek-classical and *structural*, never pictorial — "Cut, not printed." Square corners, bronze rationed to active/clock/record states.
- **Three typefaces, three jobs:** Cinzel = monument, Archivo = voice, IBM Plex Mono = measurement. Badges and chips are always mono, uppercase, letter-spaced.
- **`inc` must be one of `1`, `2.5`, or `5`.** The Builder's progression-jump `<select>` (`js/views/builder.js:77`) only offers those three values; any other number renders with no option selected.
- **Every key in an `m` map must exist in `MUSCLES`** (`js/data.js:182`) or the muscle heatmap silently drops that volume.
- **The persisted session shape must not change.** `finishSession` strips `draft.plan` before saving, so History, JSON/CSV export/import, and every Progress chart keep working untouched.
- **Never mutate `PROGRAM[...].exercises`.** It is shared across every session ever started.
- **`olympus-apk/www/` is a hand-copied snapshot** of `olympus/` and does not update automatically. Nothing here reaches the phone until it is re-synced and the APK rebuilt (Task 7).

---

## File Structure

| File | Responsibility | Change |
|---|---|---|
| `olympus/js/data.js` | Static domain data — exercise library, swap graph, built-in program | Modify: +28 `EXLIB` entries, `ALTS` edits, new `PROGRAM.quick` |
| `olympus/js/views/log.js` | The live session: render, mutate, finish | Modify: render from `draft.plan`; add `blankEntryFor`, `quickEx`, `addExerciseToDraft`, `removeDraftExercise`, `renderAddExerciseCard` |
| `olympus/js/views/today.js` | Today tab rendering | Modify: fill `#quick-grid` |
| `olympus/index.html` | Static scaffolding | Modify: `#quick-grid` section, Explore blurb count |
| `olympus/styles.css` | All styling | Modify: `.badge-added`, `.ex-card.added`, `.add-ex-card` |
| `tools/check-data.js` | Node assertions over the pure data module | **Create** |

`js/data.js` is pure constants with no DOM access, so it can be loaded in Node with
`new Function(src + '; return {...}')()` — this was verified against the current file
before writing this plan. That makes the library work genuinely testable. The view layer
has no test harness and none is being introduced; those tasks end with a scripted manual
browser pass.

---

### Task 1: Data-invariant check script

Builds the harness the library task is verified against. It encodes constraints that are currently only tribal knowledge: muscle names must resolve, `inc` must be selectable in the Builder, and the swap graph must not gain new asymmetry.

**Files:**
- Create: `tools/check-data.js`

**Interfaces:**
- Consumes: nothing.
- Produces: `node tools/check-data.js` — exits `0` on success, exits `1` and prints failures otherwise. Reads `olympus/js/data.js` relative to its own location. Later tasks run this command verbatim.

**Baseline note.** The current data has 26 one-directional swap pairs and one exercise
(`Tibialis Raise`, tagged `{"Calves":.5}`) with no prime mover. These are pre-existing
and **out of scope** — forcing them symmetric would mean editing 26 unrelated entries and
overriding the user's hand-curation, and a one-directional swap is often correct ("if the
upright row machine is taken, do lateral raises" does not imply the reverse). They are
baselined below so the check cannot *regress* while not demanding unrelated cleanup. The
exact contents of both baselines were generated from the current file, not guessed.

- [ ] **Step 1: Write the check script**

Create `tools/check-data.js`:

```js
/**
 * Invariant checks over olympus/js/data.js.
 *
 * data.js is pure constants and pure functions with no DOM access, so it can be
 * evaluated standalone here. Run from anywhere: node tools/check-data.js
 */
const fs = require("fs");
const path = require("path");

const SRC = path.join(__dirname, "..", "olympus", "js", "data.js");
const src = fs.readFileSync(SRC, "utf8");
const { EXLIB, ALTS, MUSCLES, PROGRAM, SPLITS } =
  new Function(src + "; return {EXLIB,ALTS,MUSCLES,PROGRAM,SPLITS};")();

const failures = [];
const check = (cond, msg) => { if (!cond) failures.push(msg); };

const names = Object.keys(EXLIB);
const muscleSet = new Set(MUSCLES);
const ALLOWED_INC = new Set([1, 2.5, 5]);

// Expected library size. Bump deliberately when adding exercises.
const EXPECTED_EXLIB = 88;

/* Pre-existing debt, baselined so it cannot grow. A one-directional swap is
   often intentional, so this is a baseline rather than a bug list. Do not add
   to it — new entries must be symmetric. */
const KNOWN_ASYMMETRIC = new Set([
  "Chest Fly Machine > Deficit Push-Up (weighted)",
  "Weighted Back Extension > Special Deadlift / RDL",
  "Close-Grip Underhand Pulldown > Neutral-Grip Pulldown",
  "Conventional Deadlift > Weighted Back Extension",
  "Cable Y-Raise > Dumbbell Lateral Raise",
  "Cable Y-Raise > Face Pull",
  "Cable Upright Row (to chest) > Cable Lateral Raise",
  "Cable Upright Row (to chest) > Cable Y-Raise",
  "Bayesian Curl > Preacher Curl",
  "Reverse-Grip Curl > Wrist Roller",
  "Overhead DB Triceps Extension > Skullcrusher",
  "Cable Pushdown > Overhead Cable Triceps Extension",
  "Cable Pushdown > Weighted Dip",
  "Wrist Curls + Extensions > Reverse-Grip Curl",
  "Barbell Curl > Incline Dumbbell Curl",
  "Barbell Curl > Bayesian Curl",
  "Barbell Squat > Bulgarian Split Squat",
  "Bulgarian Split Squat > Hack Squat",
  "Leg Extension > Bulgarian Split Squat",
  "Lying Leg Curl > Nordic Negatives",
  "Nordic Negatives > Special Deadlift / RDL",
  "Special Deadlift / RDL > Seated Leg Curl",
  "Special Deadlift / RDL > Machine Hip Thrust",
  "Seated Calf Raise > Standing Calf Raise",
  "Decline Weighted Sit-Up > Ab Wheel Rollout",
  "Ab Wheel Rollout > Hanging Leg Raise"
]);

/* Tibialis anterior is the shin, not the calf, but MUSCLES has no entry for it
   and adding one would mean new heatmap SVG paths. Baselined. */
const KNOWN_NO_PRIME_MOVER = new Set(["Tibialis Raise"]);
/* The 12 swap targets deliberately left as plain text — band/bodyweight
   filler or near-duplicates of an existing entry. modals.js renders an
   unresolved target as a non-tappable span, which is a feature, not a bug.
   Pinning the set is what makes a TYPO in a swap list distinguishable from
   a deliberate plain-text entry: any 13th unresolved name fails. */
const EXPECTED_PLAIN_TEXT = new Set([
  "Cable Hip Abduction", "Cable Hip Adduction", "Banded Lateral Walk",
  "Banded Toe Raise", "Heel Walk", "Copenhagen Plank", "Side Plank",
  "Smith Machine Calf Raise", "Neck Harness Curl", "Neck Harness Extension",
  "Band Neck Curl", "Band Neck Extension"
]);


check(names.length === EXPECTED_EXLIB,
  `EXLIB has ${names.length} entries, expected ${EXPECTED_EXLIB}`);

names.forEach(n => {
  const e = EXLIB[n];
  check(typeof e.g === "string" && e.g.length > 0, `${n}: missing group "g"`);
  check(typeof e.d === "string" && e.d.length > 20, `${n}: missing or too-short description "d"`);
  check(e.m && Object.keys(e.m).length > 0, `${n}: missing muscle map "m"`);
  Object.keys(e.m || {}).forEach(mu => {
    check(muscleSet.has(mu), `${n}: muscle "${mu}" is not in MUSCLES`);
  });
  Object.values(e.m || {}).forEach(v => {
    check(v === 1 || v === 0.5, `${n}: muscle weight ${v} must be 1 or 0.5`);
  });
  if (!KNOWN_NO_PRIME_MOVER.has(n)) {
    check(Object.values(e.m || {}).some(v => v === 1), `${n}: needs at least one prime mover (1)`);
  }
  if ("inc" in e) check(ALLOWED_INC.has(e.inc), `${n}: inc ${e.inc} is not one of 1 / 2.5 / 5`);
});

// Swap graph: keys must be real exercises; where BOTH sides are library entries
// the relationship must be reciprocal unless explicitly baselined.
Object.keys(ALTS).forEach(k => {
  check(!!EXLIB[k], `ALTS key "${k}" has no EXLIB entry`);
  ALTS[k].forEach(a => {
    check(a !== k, `ALTS["${k}"] lists itself`);
    if (EXLIB[a] && !(ALTS[a] || []).includes(k)) {
      check(KNOWN_ASYMMETRIC.has(`${k} > ${a}`),
        `new asymmetric swap: "${k}" -> "${a}" but not back`);
    }
  });
  check(new Set(ALTS[k]).size === ALTS[k].length, `ALTS["${k}"] has duplicates`);
});

// Swap targets that resolve to no library entry must be exactly the names we
// chose to leave as plain text. This is the typo net: a misspelled target is
// otherwise indistinguishable from a deliberate plain-text swap.
const unresolvedTargets = new Set();
Object.keys(ALTS).forEach(k => ALTS[k].forEach(a => { if (!EXLIB[a]) unresolvedTargets.add(a); }));
unresolvedTargets.forEach(a => {
  check(EXPECTED_PLAIN_TEXT.has(a),
    `swap target "${a}" resolves to no EXLIB entry and is not on the plain-text allowlist (typo, or an exercise that still needs adding)`);
});
EXPECTED_PLAIN_TEXT.forEach(a => {
  check(!EXLIB[a], `"${a}" is on the plain-text allowlist but now has an EXLIB entry — remove it from EXPECTED_PLAIN_TEXT`);
});

// Quick Log must exist and be invisible to every split rotation.
check(!!PROGRAM.quick, "PROGRAM.quick is missing");
if (PROGRAM.quick) {
  check(PROGRAM.quick.kind === "lift", "PROGRAM.quick.kind must be 'lift'");
  check(Array.isArray(PROGRAM.quick.exercises) && PROGRAM.quick.exercises.length === 0,
    "PROGRAM.quick.exercises must be an empty array");
  check(typeof PROGRAM.quick.brief === "string" && PROGRAM.quick.brief.length > 40,
    "PROGRAM.quick needs a brief");
}
Object.entries(SPLITS).forEach(([key, s]) => {
  check(!s.cycle.includes("quick"), `SPLITS.${key}.cycle must not contain "quick"`);
  check(!s.days.includes("quick"), `SPLITS.${key}.days must not contain "quick"`);
});

// Every routine exercise must reference a real library entry.
Object.entries(PROGRAM).forEach(([key, p]) => {
  (p.exercises || []).forEach(e => {
    check(!!EXLIB[e.n], `PROGRAM.${key} references unknown exercise "${e.n}"`);
  });
});

if (failures.length) {
  console.error(`FAIL — ${failures.length} problem(s):`);
  failures.forEach(f => console.error("  · " + f));
  process.exit(1);
}
console.log(`PASS — ${names.length} exercises, ${Object.keys(ALTS).length} swap lists, all invariants hold.`);
```

- [ ] **Step 2: Run it to confirm it fails for exactly the right reasons**

```bash
node tools/check-data.js
```

Expected: **FAIL — 22 problem(s)**:

```
  · EXLIB has 60 entries, expected 88
  · PROGRAM.quick is missing
  · swap target "Incline Barbell Press" resolves to no EXLIB entry and is not on the plain-text allowlist …
  … (20 of these in total)
```

The 20 `swap target` lines are correct and expected: they name exactly the 20 exercises
Task 2 promotes into the library. They disappear when Task 2 lands, leaving only the 12
allowlisted plain-text names unresolved.

If any failure appears that is NOT one of those three shapes — in particular any
`new asymmetric swap`, muscle, `inc`, or `plain-text allowlist but now has an EXLIB
entry` message — the script is wrong: the baselines were generated from the current file
and must absorb everything else. Fix the script before continuing.

- [ ] **Step 3: Checkpoint**

The harness exists and reports exactly the two things Tasks 2 and 3 will fix.

---

### Task 2: Expand the library to 88 exercises

28 new entries in one pass: 20 promotions of names that `ALTS` already references but that have no library entry (they currently render as dead, untappable text in the info modal), plus 8 movements filling genuine holes — the library has **no free-weight row at all** and **no direct trap work**.

**Files:**
- Modify: `olympus/js/data.js` — `EXLIB` and `ALTS`
- Modify: `olympus/index.html:187` — the Explore blurb count

**Interfaces:**
- Consumes: `node tools/check-data.js` from Task 1.
- Produces: 28 new `EXLIB` keys. No later task references them by name except in manual verification steps.

- [ ] **Step 1: Add the 20 promotions to `EXLIB`**

Insert each into its existing muscle-group block in `js/data.js`, matching the surrounding one-line-per-entry format. The first sentence of `d` is used standalone as the inline hint in the Log view, so it must make sense alone.

Chest block:

```js
  "Incline Barbell Press":{g:"Chest",d:"The classic upper-chest mass builder. 30° bench, bar to just below the collarbone, elbows tucked to about 45°. More stabiliser demand than the Smith version — leave a rep in reserve unless you have a spotter.",m:{"Chest":1,"Front delts":.5,"Triceps":.5}},
  "Incline Dumbbell Press":{g:"Chest",d:"Dumbbells let each arm travel its own path and sink below the line a bar would stop at — more stretch at the bottom, where most of the growth signal lives. Lower until the handles are level with the ribs.",inc:1,m:{"Chest":1,"Front delts":.5,"Triceps":.5}},
  "Decline Dumbbell Press":{g:"Chest",d:"Lower-chest bias with a shoulder-friendly path. The decline shortens the range slightly, so it takes more load than the flat version.",inc:1,m:{"Chest":1,"Triceps":.5}},
  "Incline Dumbbell Fly":{g:"Chest",d:"Pure upper-chest stretch — the deepest loaded lengthening available without a machine. Soft elbows, lower slowly, stop when the chest says so rather than when the arms are flat.",inc:1,m:{"Chest":1}},
```

Back block:

```js
  "Underhand Chin-Up":{g:"Back",d:"Supinated grip puts the biceps in their strongest line, so you can pull more total load than a pull-up. Full dead hang at the bottom, chest to the bar.",m:{"Lats":1,"Biceps":.5}},
  "Dumbbell Pullover":{g:"Back",d:"Lats through their longest range with a single dumbbell. Lie across a bench, hips low, and let the weight travel deep behind the head — the stretch is the entire point.",inc:1,m:{"Lats":1,"Chest":.5}},
  "Trap-Bar Deadlift":{g:"Legs",d:"The friendliest way to lift heavy off the floor — neutral grip, load in line with the hips, far less shear on the spine than a straight bar. Closer to a squat than a conventional pull, which is why it is grouped with the legs. Never to failure.",noFail:true,inc:5,m:{"Glutes":1,"Quads":.5,"Low back":.5,"Upper back":.5,"Forearms":.5}},
  "Assisted Pull-Up Machine":{g:"Back",d:"Counterweighted pull-ups, so the movement can be trained to genuine failure long before you can do many bodyweight reps. Reduce the assistance as the reps come easier.",m:{"Lats":1,"Biceps":.5}},
```

Shoulders block:

```js
  "Seated Barbell Press":{g:"Shoulders",d:"Overhead pressing with a back support, so the set ends when the delts fail rather than when the torso does. Bar to the collarbone, full lockout.",m:{"Front delts":1,"Side delts":.5,"Triceps":.5}},
  "Smith Overhead Press":{g:"Shoulders",d:"Fixed bar path overhead — the safest way to press near failure without a spotter. Set the bench so the bar clears the forehead.",m:{"Front delts":1,"Side delts":.5,"Triceps":.5}},
  "Lateral Raise Machine":{g:"Shoulders",d:"Side delts with the resistance curve matched to the movement, so the top of the range stays loaded instead of going weightless. Excellent for high-rep work to failure.",inc:1,m:{"Side delts":1}},
```

Arms block:

```js
  "Rope Hammer Curl":{g:"Arms",d:"Neutral grip on a rope with constant cable tension — brachialis and brachioradialis without the dead spot dumbbells have at the top. Spread the rope at the finish.",inc:1,m:{"Biceps":1,"Forearms":.5}},
```

Legs block:

```js
  "Walking Lunge":{g:"Legs",d:"Quads and glutes unilaterally with a long stride and a deep stretch. Carries over to sprinting better than almost any machine — and exposes any side-to-side imbalance immediately.",inc:1,m:{"Quads":1,"Glutes":.5}},
  "Sissy Squat":{g:"Legs",d:"Knees travel forward, hips stay extended — the only squat pattern that loads the rectus femoris at length. Bodyweight is plenty at first; add a plate to the chest once you clear 10 clean reps.",m:{"Quads":1}},
  "Reverse Nordic":{g:"Legs",d:"Kneel tall and lean back under control — quads at extreme length, eccentric-dominant. The knee-extension mirror of the Nordic curl and one of the best stretch-mediated quad movements there is.",m:{"Quads":1}},
  "Barbell Hip Thrust":{g:"Legs",d:"Peak glute tension at full hip extension, loaded far heavier than any other glute movement allows. Chin tucked, ribs down, 1s squeeze at the top.",inc:5,m:{"Glutes":1,"Hamstrings":.5}},
  "Leg Press Calf Press":{g:"Legs",d:"Calves on the leg press sled — the stretch is deeper than a standing machine allows and the low back is completely unloaded. 2s pause at the bottom.",inc:5,m:{"Calves":1}},
```

Core block:

```js
  "Captain's Chair Leg Raise":{g:"Core",d:"Lower abs with the back supported, so the set is limited by the abs rather than by grip. Curl the pelvis toward the ribs — lifting the knees alone is hip flexor work.",inc:1,m:{"Abs":1}},
  "Reverse Crunch":{g:"Core",d:"Pelvis to ribs rather than ribs to pelvis. Reaches the lower abs from a position most people can actually control, and scales by slowing the negative before adding load.",m:{"Abs":1}},
  "Pallof Press":{g:"Core",d:"Anti-rotation — press a cable straight out and refuse to let it twist you. Trains the obliques in the job they actually do and costs the spine nothing.",m:{"Abs":1}},
```

- [ ] **Step 2: Add the 8 gap-filling entries to `EXLIB`**

Back block:

```js
  "Barbell Row":{g:"Back",d:"The free-weight row — hinge to about 45°, pull to the navel, control it back down. Builds the whole upper back plus the bracing to hold the position, which is exactly why it should never be taken to failure.",noFail:true,m:{"Upper back":1,"Lats":.5,"Biceps":.5,"Low back":.5}},
  "Seal Row":{g:"Back",d:"Chest flat on a raised bench, feet off the floor — the strictest row there is. With the torso pinned there is nothing left to cheat with, so every rep lands on the upper back. Safe to take to failure.",m:{"Upper back":1,"Lats":.5,"Biceps":.5}},
  "Barbell Shrug":{g:"Back",d:"The heaviest direct trap loading available — rows build the upper back as a whole, but nothing else lets you put this much weight straight through the traps. Straight up and down, 1s hold at the top, no rolling.",inc:5,m:{"Upper back":1,"Forearms":.5}},
```

Chest block:

```js
  "High-to-Low Cable Fly":{g:"Chest",d:"Cables from a high pulley down and in — the lower-chest counterpart to the low-to-high fly, and the line the sternal fibres actually pull along. Finish with the hands crossing at the hips.",m:{"Chest":1}},
```

Shoulders block:

```js
  "Prone Trap Raise":{g:"Shoulders",d:"Face-down on an incline bench, raise the dumbbells overhead in a Y — the lower traps, the muscle that keeps the shoulder blade where it belongs. Very light weight; this is not a strength lift.",inc:1,m:{"Upper back":1,"Rear delts":.5}},
```

Arms block:

```js
  "Close-Grip Bench Press":{g:"Arms",d:"The heaviest triceps movement available — shoulder-width grip, elbows tucked, bar to the lower chest. Pressing is how the triceps get thick; extensions alone will not do it.",m:{"Triceps":1,"Chest":.5,"Front delts":.5}},
```

Legs block:

```js
  "Front Squat":{g:"Legs",d:"Bar on the front rack forces an upright torso and deep knee flexion, so the quads take the load the low back would otherwise share. Set the safeties, and stop a rep short of form breaking down.",noFail:true,inc:5,m:{"Quads":1,"Glutes":.5,"Abs":.5,"Low back":.5}},
  "Glute-Ham Raise":{g:"Legs",d:"Knee-flexion hamstring work at long length, under the hardest eccentric a hamstring will ever meet. The single most protective movement against hamstring strain — and it builds them too.",m:{"Hamstrings":1,"Glutes":.5}},
```

- [ ] **Step 3: Add a swap list for each of the 28 new names**

Append to the matching muscle-group block in `ALTS`:

```js
  "Incline Barbell Press":["Incline Smith Press","Incline Dumbbell Press","Machine Chest Press"],
  "Incline Dumbbell Press":["Incline Barbell Press","Incline Smith Press","Machine Chest Press"],
  "Decline Dumbbell Press":["Weighted Dip","Machine Chest Press"],
  "Incline Dumbbell Fly":["Chest Fly Machine","Low-to-High Cable Fly"],
  "High-to-Low Cable Fly":["Low-to-High Cable Fly","Chest Fly Machine"],
  "Underhand Chin-Up":["Close-Grip Underhand Pulldown","Weighted Pull-Up","Assisted Pull-Up Machine"],
  "Dumbbell Pullover":["Machine Pullover","Straight-Arm Pulldown"],
  "Trap-Bar Deadlift":["Conventional Deadlift","Special Deadlift / RDL"],
  "Assisted Pull-Up Machine":["Weighted Pull-Up","Neutral-Grip Pulldown","Underhand Chin-Up"],
  "Barbell Row":["Seal Row","Chest-Supported Row","Single-Arm Cable Row"],
  "Seal Row":["Barbell Row","Chest-Supported Row","Single-Arm Machine Row"],
  "Barbell Shrug":["Cable Y-Raise","Face Pull"],
  "Seated Barbell Press":["Dumbbell Shoulder Press","Machine Shoulder Press","Smith Overhead Press"],
  "Smith Overhead Press":["Machine Shoulder Press","Seated Barbell Press"],
  "Lateral Raise Machine":["Cable Lateral Raise","Dumbbell Lateral Raise"],
  "Prone Trap Raise":["Cable Y-Raise","Face Pull"],
  "Rope Hammer Curl":["Hammer Curl","Reverse-Grip Curl"],
  "Close-Grip Bench Press":["Skullcrusher","Cable Pushdown","Weighted Dip"],
  "Walking Lunge":["Bulgarian Split Squat","Leg Press"],
  "Sissy Squat":["Leg Extension","Reverse Nordic"],
  "Reverse Nordic":["Leg Extension","Sissy Squat"],
  "Barbell Hip Thrust":["Machine Hip Thrust","Weighted Back Extension"],
  "Leg Press Calf Press":["Standing Calf Raise","Seated Calf Raise"],
  "Front Squat":["Hack Squat","Barbell Squat","Leg Press"],
  "Glute-Ham Raise":["Nordic Negatives","Seated Leg Curl","Lying Leg Curl"],
  "Captain's Chair Leg Raise":["Hanging Leg Raise","Reverse Crunch"],
  "Reverse Crunch":["Hanging Leg Raise","Captain's Chair Leg Raise"],
  "Pallof Press":["Suitcase Carry"],
```

- [ ] **Step 4: Add the 23 required back-references**

These are the **exact** existing lists that must gain a new name, computed from the
current file — no others need touching. Replace each list wholesale with the version
shown (the additions are at the end of each):

```js
  "Machine Chest Press":["Incline Smith Press","Weighted Dip","Deficit Push-Up (weighted)","Incline Barbell Press","Incline Dumbbell Press","Decline Dumbbell Press"],
  "Chest Fly Machine":["Low-to-High Cable Fly","Incline Dumbbell Fly","Deficit Push-Up (weighted)","High-to-Low Cable Fly"],
  "Low-to-High Cable Fly":["Chest Fly Machine","Incline Dumbbell Fly","High-to-Low Cable Fly"],
  "Weighted Dip":["Machine Chest Press","Deficit Push-Up (weighted)","Decline Dumbbell Press","Close-Grip Bench Press"],
  "Weighted Pull-Up":["Neutral-Grip Pulldown","Wide-Grip Lat Pulldown","Assisted Pull-Up Machine","Underhand Chin-Up"],
  "Neutral-Grip Pulldown":["Wide-Grip Lat Pulldown","Weighted Pull-Up","Assisted Pull-Up Machine"],
  "Chest-Supported Row":["Single-Arm Machine Row","Single-Arm Cable Row","Barbell Row","Seal Row"],
  "Single-Arm Cable Row":["Chest-Supported Row","Single-Arm Machine Row","Barbell Row"],
  "Single-Arm Machine Row":["Chest-Supported Row","Single-Arm Cable Row","Seal Row"],
  "Weighted Back Extension":["Machine Hip Thrust","Special Deadlift / RDL","Barbell Hip Thrust"],
  "Machine Shoulder Press":["Dumbbell Shoulder Press","Smith Overhead Press","Seated Barbell Press"],
  "Cable Y-Raise":["Dumbbell Lateral Raise","Face Pull","Barbell Shrug","Prone Trap Raise"],
  "Face Pull":["Reverse Fly Machine","Bent-Over DB Lateral Raise","Barbell Shrug","Prone Trap Raise"],
  "Reverse-Grip Curl":["Hammer Curl","Wrist Roller","Rope Hammer Curl"],
  "Skullcrusher":["Overhead Cable Triceps Extension","Cable Pushdown","Close-Grip Bench Press"],
  "Cable Pushdown":["Skullcrusher","Overhead Cable Triceps Extension","Weighted Dip","Close-Grip Bench Press"],
  "Leg Press":["Hack Squat","Barbell Squat","Bulgarian Split Squat","Walking Lunge","Front Squat"],
  "Hack Squat":["Leg Press","Barbell Squat","Front Squat"],
  "Barbell Squat":["Hack Squat","Leg Press","Bulgarian Split Squat","Front Squat"],
  "Special Deadlift / RDL":["Conventional Deadlift","Seated Leg Curl","Machine Hip Thrust","Trap-Bar Deadlift"],
  "Nordic Negatives":["Seated Leg Curl","Special Deadlift / RDL","Glute-Ham Raise"],
  "Seated Leg Curl":["Lying Leg Curl","Nordic Negatives","Glute-Ham Raise"],
  "Lying Leg Curl":["Seated Leg Curl","Nordic Negatives","Glute-Ham Raise"],
```

**Do not promote these 12 names** — they stay plain text, and the check script does not
demand back-references for them because they have no `EXLIB` entry: Cable Hip Abduction,
Cable Hip Adduction, Banded Lateral Walk, Banded Toe Raise, Heel Walk, Copenhagen Plank,
Side Plank, Smith Machine Calf Raise, Neck Harness Curl, Neck Harness Extension, Band
Neck Curl, Band Neck Extension. They are band/bodyweight filler or near-duplicates of an
entry that already exists.

- [ ] **Step 5: Update the Explore blurb**

In `olympus/index.html:187`, change `55+ movements` to `85+ movements`. The rest of the sentence is unchanged.

- [ ] **Step 6: Run the check**

```bash
node tools/check-data.js
```

Expected: **FAIL — 1 problem(s)**, exactly `PROGRAM.quick is missing`. The count now
passes at 88 and there must be **zero** `new asymmetric swap` messages. If any appear,
the list in Step 4 was applied incompletely.

- [ ] **Step 7: Syntax check**

```bash
node --check olympus/js/data.js
```

Expected: no output (exit 0).

- [ ] **Step 8: Checkpoint**

Open `olympus/index.html` and go to Explore. Search `row` — Barbell Row and Seal Row appear. Search `shrug` — Barbell Shrug appears. Search `incline` — the two new incline presses appear. Open the ⓘ for **Incline Smith Press** and confirm its "Swap for" chips are now tappable buttons rather than plain text. Confirm the blurb reads "85+ movements".

---

### Task 3: Add the Quick Log routine

**Files:**
- Modify: `olympus/js/data.js` — add `PROGRAM.quick`

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces: `PROGRAM.quick`, resolvable via the existing `getRoutine("quick")` (`js/utils.js:109`, first branch). Task 6 wires the button that starts it.

- [ ] **Step 1: Add the routine**

In `js/data.js`, add to `PROGRAM` immediately after the `rest:` entry — i.e. at the end of the Olympus block, before the Mentzer Heavy Duty comment block:

```js
  /* ---- QUICK LOG ----
     A session with no prescription. It carries no exercises: the Log view
     appends them one at a time from the search box, so the plan is written
     as it happens. Deliberately absent from every SPLITS cycle and days
     list — nextRecommended() and restDaysOwed() only look inside `cycle`,
     so a quick session can never advance the rotation, while every stats
     path (tonnage, heatmap, weekly volume, streak, deload detection)
     reads it as an ordinary lift. */
  quick:{name:"Quick Log",kind:"lift",sub:"Ad-hoc · outside the split",
    brief:"Anything outside the plan — extra work on a lagging movement, a session at a different gym, a lift you missed. Add exercises below as you go. Each one arrives set up Heavy Duty style: two warm-ups at 50% and 75% of your working weight, then one hard set — taken to genuine failure, or stopped a rep short on the spine-loaded lifts, where failure costs more than it buys. Loads come from the last time you logged that movement anywhere. This session feeds your volume and heatmap but never advances the split — Today keeps recommending whatever came next.",
    exercises:[]},
```

- [ ] **Step 2: Run the check**

```bash
node tools/check-data.js
```

Expected: **PASS — 88 exercises, … all invariants hold.**

- [ ] **Step 3: Syntax check**

```bash
node --check olympus/js/data.js
```

Expected: no output.

- [ ] **Step 4: Checkpoint**

All data invariants hold. The Quick Log routine exists but nothing starts it yet — that is Task 6. Confirm the app still loads with no console errors and that Today looks unchanged (no new button, and "Recommended today" still shows what it showed before).

---

### Task 4: Make the live session's exercise list mutable

A pure refactor with **no user-visible change**. It exists so Tasks 5 and 6 have something to append to. A reviewer should reject this task if any behaviour differs.

**Files:**
- Modify: `olympus/js/views/log.js:22-36` (`startSession`), `:63` (`renderLog` loop header), `:390` (`finishSession`)

**Interfaces:**
- Consumes: `setLabelsFor(exDef)` (`js/utils.js:127`), `getRoutine(type)` (`js/utils.js:109`).
- Produces:
  - `blankEntryFor(exDef) -> {name:string, wu:number, sets:{t:string}[]}`
  - `draft.plan: object[]` — per-session copy of exercise definitions, index-paired with `draft.exercises`. Task 5 pushes onto it.

- [ ] **Step 1: Extract `blankEntryFor`**

In `js/views/log.js`, above `startSession`, add:

```js
/**
 * Turn an exercise definition into a blank log entry: one empty set per
 * label, warm-ups collapsed to the single type string "Warm-up" (the
 * numbered labels are display-only).
 * @param {object} exDef - a program exercise (from ex())
 * @returns {{name:string, wu:number, sets:object[]}}
 */
function blankEntryFor(exDef){
  return {
    name: exDef.n,
    wu: exDef.wu,
    sets: setLabelsFor(exDef).map(l=>({t: l.label.startsWith("Warm") ? "Warm-up" : l.label}))
  };
}
```

- [ ] **Step 2: Rewrite `startSession` to build `draft.plan`**

Replace the lift branch of `startSession` (currently `js/views/log.js:26-30`):

```js
  if(p.kind==="lift"){
    /* The session owns a COPY of its exercise definitions. PROGRAM's arrays
       are shared by every session ever started, so appending an exercise
       mid-session must never touch them. draft.plan[i] is index-paired with
       draft.exercises[i] for the whole life of the draft. */
    draft.plan=p.exercises.map(e=>Object.assign({},e));
    draft.exercises=draft.plan.map(blankEntryFor);
  } else if(p.kind==="run"){
```

- [ ] **Step 3: Render from `draft.plan`**

In `renderLog`, change the loop header at `js/views/log.js:63` from:

```js
    p.exercises.forEach((exDef,xi)=>{
```

to:

```js
    draft.plan.forEach((exDef,xi)=>{
```

Everything inside the loop is unchanged — it already indexes `draft.exercises[xi]`, which stays paired by construction.

- [ ] **Step 4: Strip `draft.plan` before saving**

In `finishSession`, immediately before `sessions.push(draft);` (currently `js/views/log.js:390`):

```js
  /* draft.plan is scaffolding for the live view only. Stripping it keeps the
     persisted shape identical to every session saved before this feature, so
     History, export/import and the Progress charts need no changes. */
  delete draft.plan;
  sessions.push(draft);
```

- [ ] **Step 5: Syntax check**

```bash
node --check olympus/js/views/log.js
```

Expected: no output.

- [ ] **Step 6: Verify nothing changed**

Serve the app:

```bash
cd olympus && python3 -m http.server 8777
```

At `http://localhost:8777`:

1. Start **Upper A**. Confirm all 7 exercises render with the same prescription chips, smart-target lines, ramp lines and "last time" recaps as before this task.
2. Fill in one set, tap **Finish & save session**.
3. Go to **History**, expand the session — confirm the set shows.
4. In the browser console:
   ```js
   PROGRAM.upperA.exercises.length            // must be 7
   sessions[sessions.length-1].plan            // must be undefined
   ```
5. Go to **Progress** — confirm the heatmap and weekly volume still move.
6. Delete the test session from History.

- [ ] **Step 7: Checkpoint**

Refactor is behaviour-neutral. If anything renders differently, stop and fix — Tasks 5 and 6 build directly on this.

---

### Task 5: Append exercises to a live session

Delivers request 3 (an extra exercise on a preprogrammed day) and the engine behind request 2.

**Files:**
- Modify: `olympus/js/views/log.js` — new functions + one call in `renderLog`
- Modify: `olympus/js/views/log.js:68` — card class
- Modify: `olympus/styles.css` — after `.badge-deload` (line 552)

**Interfaces:**
- Consumes: `blankEntryFor` and `draft.plan` from Task 4; `ex(n, opts)` (`js/data.js:295`); `renderSearchResults(container, q, onPick, allowCustom)` (`js/views/builder.js:138`); `EXLIB`, `getRoutine`, `toast`, `$`.
- Produces:
  - `quickEx(name) -> object` — an exercise def with the Mentzer scheme and `origin:"added"`
  - `addExerciseToDraft(name) -> void`
  - `removeDraftExercise(index) -> void`
  - `renderAddExerciseCard(body) -> void`

- [ ] **Step 1: Add `quickEx`**

In `js/views/log.js`, below `blankEntryFor`:

```js
/**
 * Build the definition for an exercise added mid-session, using Mentzer's
 * Heavy Duty prescription: two warm-ups at 50% and 75% of the working
 * weight, then one set to failure.
 *
 * The loads are not hard-coded — suggestFor() reads wuPct/wuReps back off
 * this object and resolves them against the last top set logged for the
 * movement anywhere, so the ramp shows real kg. With no history at all,
 * renderLog's existing fallback prints the percentages instead.
 *
 * Rep ranges follow the Ideal Routine chart: 6–10 upper body, 12–20 legs
 * and calves, 5–8 for spine-loaded lifts — which are also capped at 1 RIR
 * rather than failure, the same cap hdChest applies to the deadlift.
 * @param {string} name - exercise name (may be absent from EXLIB)
 * @returns {object} a program exercise definition
 */
function quickEx(name){
  const lib=EXLIB[name]||{};
  const reps = lib.noFail ? [5,8] : (lib.g==="Legs" ? [12,20] : [6,10]);
  return ex(name,{
    wu:2, wuPct:[0.5,0.75], wuReps:[8,3],
    work:[lib.noFail?"1 RIR":"Failure"],
    reps, rest:120,
    tempo:"4s up · 2s hold · 4s down",
    origin:"added"
  });
}
```

- [ ] **Step 2: Add the mutators**

```js
/**
 * Append an exercise to the live session and re-render. Both arrays are
 * pushed together so draft.plan[i] stays paired with draft.exercises[i].
 * @param {string} name - exercise name
 */
function addExerciseToDraft(name){
  const def=quickEx(name);
  draft.plan.push(def);
  draft.exercises.push(blankEntryFor(def));
  renderLog(getRoutine(draft.type));
  /* A full re-render is safe: every input is repainted from
     draft.exercises[xi].sets, so nothing already typed is lost. */
  const cards=$("log-body").querySelectorAll(".ex-card.added");
  const last=cards[cards.length-1];
  if(last) last.scrollIntoView({behavior:"smooth",block:"center"});
  toast(name+" added to this session");
}

/**
 * Remove an added exercise from the live session.
 * @param {number} i - index into draft.plan / draft.exercises
 */
function removeDraftExercise(i){
  const name=draft.plan[i].n;
  draft.plan.splice(i,1);
  draft.exercises.splice(i,1);
  renderLog(getRoutine(draft.type));
  toast(name+" removed");
}
```

- [ ] **Step 3: Add the search card**

```js
/**
 * The "add an exercise" card at the foot of a lifting session. Reuses the
 * Builder's library search; allowCustom lets a movement absent from the
 * library be typed in freehand.
 *
 * Built with createElement and no id attributes — renderLog rebuilds
 * #log-body on every render, and duplicate ids would collide.
 * @param {HTMLElement} body - the #log-body container
 */
function renderAddExerciseCard(body){
  const card=document.createElement("div");
  card.className="ex-card add-ex-card";

  const lbl=document.createElement("label");
  lbl.className="b-lbl blk mb6";
  lbl.textContent=draft.plan.length
    ? "Add another exercise to this session"
    : "Add your first exercise";

  const wrap=document.createElement("div"); wrap.className="search-wrap";
  const inp=document.createElement("input");
  inp.type="text"; inp.autocomplete="off"; inp.enterKeyHint="search";
  inp.setAttribute("aria-label","Add an exercise to this session");
  inp.placeholder="e.g. lateral raise, shrug, calf raise…";

  const box=document.createElement("div");
  box.className="search-results hidden";
  box.setAttribute("role","listbox");
  box.setAttribute("aria-label","Exercise matches");

  inp.oninput=()=>{
    box.classList.remove("hidden");
    renderSearchResults(box,inp.value,(n)=>{
      inp.value=""; box.classList.add("hidden");
      addExerciseToDraft(n);
    },true);
  };
  inp.onfocus=()=>inp.oninput();

  wrap.append(inp,box);
  card.append(lbl,wrap);
  body.appendChild(card);
}
```

- [ ] **Step 4: Mark added exercises and give them a remove button**

At `js/views/log.js:68`, change:

```js
      const card=document.createElement("div"); card.className="ex-card";
```

to:

```js
      const card=document.createElement("div");
      card.className="ex-card"+(exDef.origin==="added"?" added":"");
```

Then in the same loop, immediately after the line `card.querySelector(".ex-name").onclick=()=>openInfo(exDef.n);`, insert:

```js
      // Exercises added mid-session are marked and can be taken back out.
      // Programmed exercises cannot — dropping a prescribed movement is a
      // different decision from undoing an accidental tap.
      if(exDef.origin==="added"){
        const top=card.querySelector(".ex-top");
        const box=document.createElement("div"); box.className="badges";
        const b=document.createElement("span"); b.className="badge-added"; b.textContent="ADDED";
        const x=document.createElement("button");
        x.type="button"; x.className="b-remove";
        x.textContent="✕"; x.title="Remove from this session";
        x.setAttribute("aria-label","Remove "+exDef.n+" from this session");
        x.onclick=()=>removeDraftExercise(xi);
        box.append(b,x);
        top.appendChild(box);
      }
```

This can append a second `.badges` container when the exercise also carries a coaching
badge, because the smart badges are baked into `card.innerHTML` before this runs.
`.ex-top` is `display:flex` with `align-items:flex-start`, so two badge columns sit side
by side rather than overlapping. Verify this visually in Step 8 item 3 — an added
exercise that also earns an `▲ ADD 2.5kg` badge.

- [ ] **Step 5: Call the card from `renderLog`**

At the end of `renderLog`'s lift branch, immediately **before** the session-notes card is built (currently `js/views/log.js:232`, the line beginning `const nc=document.createElement("div"); nc.className="ex-card log-notes";`), insert:

```js
    renderAddExerciseCard(body);
```

- [ ] **Step 6: Add the styles**

In `olympus/styles.css`, after the `.badge-deload` rule (line 552):

```css
.badge-added{
  font-family:var(--mono);font-size:8.5px;font-weight:500;letter-spacing:.13em;
  text-transform:uppercase;white-space:nowrap;border-radius:0;padding:3px 7px;
  color:var(--dim);border:1px solid var(--line-2);
}
/* An added exercise is marked at the edge, not given a different card — it is
   the same kind of thing as everything above it, just not prescribed. */
.ex-card.added{border-left:2px solid var(--line-2)}
/* The one card that is an instrument rather than a record, so it reads as an
   outline against the solid cards above it. */
.add-ex-card{background:none;box-shadow:none;border-style:dashed}
.add-ex-card .search-results{max-height:220px}
```

- [ ] **Step 7: Syntax check**

```bash
node --check olympus/js/views/log.js
```

Expected: no output.

- [ ] **Step 8: Verify in the browser**

With `python3 -m http.server 8777` running in `olympus/`:

1. Start **Upper A**. Scroll to the bottom — the dashed "Add another exercise to this session" card sits above Session notes.
2. Type `lateral` and pick **Cable Lateral Raise**. Confirm a toast fires, the page scrolls to the new card, it carries an `ADDED` badge and a ✕, and it shows **Warm-up 1 / Warm-up 2 / Failure**.
3. Upper A already programs Cable Lateral Raise, so `suggestFor` has history — confirm the **Ramp:** line shows real kg (roughly 50% and 75% of the target), not percentages. If it also shows a `▲ ADD 1kg` badge, confirm the two badge columns sit side by side without overlapping.
4. Add **Barbell Shrug** (never logged). Confirm the fallback reads *"First time logging this lift — ramp with ~50% × 8 then ~75% × 3 before working sets."*
5. Add **Barbell Squat** (`noFail`). Confirm its single working set reads **1 RIR**, not Failure, and the rep chip reads **12–20** (Legs).
6. Add **Close-Grip Bench Press**. Confirm the rep chip reads **6–10**.
7. Type a movement not in the library, e.g. `Zercher Carry`, and pick the "➕ Add … as custom exercise" row. Confirm it is added and its ⓘ shows the generic custom-exercise text.
8. Type a weight into one added exercise, then add another. Confirm **the typed weight survives** the re-render.
9. Tap ✕ on one added exercise. Confirm it disappears and the others keep their typed values.
10. Fill a set on a programmed exercise and one added exercise, **Finish & save**. In History confirm both appear. In the console confirm `PROGRAM.upperA.exercises.length === 7`.
11. Delete the test session.

- [ ] **Step 9: Checkpoint**

Request 3 is complete. Request 2 needs only its entry point.

---

### Task 6: Quick Log entry point on the Today tab

**Files:**
- Modify: `olympus/index.html:124` — after the Program days picker
- Modify: `olympus/js/views/today.js` — inside `renderToday`, after the program-day picker block

**Interfaces:**
- Consumes: `PROGRAM.quick` (Task 3), `startSession` (`js/views/log.js:22`), `renderAddExerciseCard` (Task 5), `esc`, `$`.
- Produces: nothing later tasks depend on.

- [ ] **Step 1: Add the markup**

In `olympus/index.html`, between the Program days grid and the Running heading:

```html
    <h2 class="section">Program days</h2>
    <div class="picker-grid" id="picker-grid"></div>
    <h2 class="section">Quick log</h2>
    <div class="picker-grid" id="quick-grid"></div>
    <h2 class="section">Running</h2>
```

- [ ] **Step 2: Render the button**

In `js/views/today.js`, inside `renderToday`, immediately after the program-day picker block (which ends `grid.appendChild(b); });`) and before the running picker:

```js
  // Quick log — deliberately its own section, not a program day. It is
  // absent from every split cycle, so starting one never advances the
  // rotation shown above.
  const qg=$("quick-grid"); qg.innerHTML="";
  const qb=document.createElement("button"); qb.className="pick-btn";
  qb.innerHTML=`<div class="p-name">${esc(PROGRAM.quick.name)}</div>
    <div class="p-sub">Add exercises as you go · doesn't affect the split</div>`;
  qb.onclick=()=>startSession("quick");
  qg.appendChild(qb);
```

- [ ] **Step 3: Syntax check**

```bash
node --check olympus/js/views/today.js
```

Expected: no output.

- [ ] **Step 4: Verify**

1. Reload Today. A full-width **Quick Log** button sits under a "Quick log" heading between Program days and Running.
2. **Write down what "Recommended today" currently says.**
3. Tap Quick Log. Confirm the header reads **Quick Log**, the pill reads **lift**, the brief explains the Heavy Duty defaults, and the only other thing on the page is the "Add your first exercise" card.
4. Confirm the rest-timer bar is visible (it shows for `kind==="lift"`).
5. Tap **Finish & save** with nothing entered — confirm it refuses with *"Log at least one set first"*.
6. Add two exercises, fill a set on each, **Finish & save**.
7. On **Today**: "Recommended today" is **unchanged** from step 2, and the week summary counts one more lifting session.
8. On **History**: the session is titled **Quick Log** with a `lift` tag and its working volume.
9. On **Progress**: the heatmap and weekly volume include the new sets, and each exercise is searchable under Exercise progress.
10. Switch to the **Mentzer Heavy Duty** split and confirm its recommended day and rest-days-owed message are unaffected by the quick session.
11. Delete the test session.

- [ ] **Step 5: Full regression pass**

```bash
node tools/check-data.js \
  && node --check olympus/js/data.js \
  && node --check olympus/js/views/log.js \
  && node --check olympus/js/views/today.js
```

Then export a JSON backup from History and confirm **no `plan` key** appears on any session. Re-import it and confirm no duplicates.

- [ ] **Step 6: Checkpoint**

All three requests delivered in the browser.

---

### Task 7: Sync to the APK

`olympus-apk/www/` is a hand-copied snapshot; nothing above reaches the phone until this runs. **Ask the user before starting this task** — they may want to live with it in the browser first.

**Files:**
- Modify: `olympus-apk/www/**` (synced), `olympus-apk/android/app/build.gradle` (version bump)

- [ ] **Step 1: Confirm the drift**

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app"
diff -rq olympus/ olympus-apk/www/
```

- [ ] **Step 2: Sync**

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app"
rsync -a --delete --exclude '.impeccable' --exclude '*.md' --exclude '.DS_Store' \
  olympus/ olympus-apk/www/
```

- [ ] **Step 3: Bump the version**

In `olympus-apk/android/app/build.gradle`, increment `versionCode` and set `versionName` to `1.5`.

- [ ] **Step 4: Build**

The toolchain is not on PATH; these exports must be in the same shell invocation as the build.

```bash
cd "/Users/haavishbonala/Desktop/Summer Work/fitness-app/olympus-apk"
export JAVA_HOME="/usr/local/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home"
export ANDROID_SDK_ROOT="/usr/local/share/android-commandlinetools"
export ANDROID_HOME="$ANDROID_SDK_ROOT"
export PATH="$JAVA_HOME/bin:$PATH"
npx cap copy android && cd android && ./gradlew :app:assembleDebug --no-daemon
```

- [ ] **Step 5: Checkpoint**

Copy the built APK to the project root as `Olympus-1.5-debug.apk` and tell the user where it is.

---

## Self-Review

**Spec coverage.** Library additions → Task 2 (28 entries reaching 88, verified by count assertion). `PROGRAM.quick` and the cycle-exclusion guarantee → Task 3, asserted mechanically. `draft.plan` + `blankEntryFor` + stripping on save → Task 4. `quickEx` Mentzer defaults, the add card, the ADDED badge and remove → Task 5. Today entry point → Task 6. Deployment note → Task 7. The spec's 7-point verification list is distributed across Task 4 Step 6, Task 5 Step 8, and Task 6 Steps 4–5.

**Naming consistency.** `blankEntryFor` (defined Task 4 Step 1; used Task 4 Step 2 and Task 5 Step 2), `quickEx` (Task 5 Step 1; used Step 2), `addExerciseToDraft` (Step 2; used Step 3), `removeDraftExercise` (Step 2; used Step 4), `renderAddExerciseCard` (Step 3; used Step 5), `draft.plan` (Task 4; consumed Task 5), `origin:"added"` (set in `quickEx`, read in Task 5 Steps 2 and 4), `.ex-card.added` (set Task 5 Step 4, scrolled to in Step 2, styled in Step 6).

**Corrections made after checking the plan against the real data** — all three were caught by running the invariant checks against the current file rather than assuming:

1. The swap graph already has **26 one-directional pairs**, and `Tibialis Raise` already has no prime mover. An earlier draft of this plan claimed Task 2 would end with "zero symmetry failures", which was false and would have sent the implementer chasing 26 unrelated edits. Both are now baselined in the check script.
2. The back-reference list was **computed, not hand-written**. The original draft listed several lists that need no change (e.g. `Incline Smith Press` already references both new incline presses) and would have caused churn. The verified list is exactly 23 entries.
3. The two library tasks were **merged**. Splitting promotions from gap-fills created an intermediate state where the symmetry check could not cleanly pass at 80 entries, and no reviewer would accept one half while rejecting the other.

**Two deliberate deviations from the skill's default structure:**

1. **No TDD cycle for Tasks 4–6.** This project has no test framework and no DOM harness, and introducing one is far larger than the feature. Rather than write fake test commands, the data layer — which is pure and genuinely testable — gets a real Node check script in Task 1, and the view tasks get numbered manual browser steps with exact expected strings.
2. **No `git commit` steps.** The project is not a git repository. Worth raising with the user: `git init` here would make this work reversible, which matters given this codebase's archived-not-deleted history.

**One judgement call flagged for the user, in the spec and here:** `quickEx` sets a `4s up · 2s hold · 4s down` tempo, so an exercise appended to Upper A shows a different tempo chip from the six programmed above it. Coherent with Mentzer's method (the rep range is a time-under-load target), but easy to revert — delete the `tempo` key in Task 5 Step 1 and the exercise inherits the host day's cadence.
