# Quick Log, mid-session exercises, and a larger library

Design — 2026-07-28

## Problem

Three requests, in the user's words:

1. Add more scientifically-proven hypertrophy exercises to the Builder + Explore section.
2. Add a Quick Log section for logging an exercise or a few ad hoc — separate from
   program days, because it is more variable.
3. Allow appending an extra exercise at the end of a preprogrammed workout, once that
   day's session is already open.

Requests 2 and 3 are the same capability. Both need something the app cannot currently
do: **change the exercise list of a session that is already in progress.**

## Why it cannot do that today

`renderLog(p)` in `js/views/log.js` iterates `p.exercises` — the exercise array owned by
the `PROGRAM` constant in `js/data.js` — while indexing `draft.exercises[xi]` in
parallel. The two arrays are kept in step only by both being derived from the same
routine at `startSession` time.

Appending to a live session therefore means mutating `PROGRAM.upperA.exercises`, which
would permanently alter the built-in program for every future session.

## Approach

Considered three options:

**A. `draft.plan` (chosen).** `startSession` copies the routine's exercise definitions
onto the draft. `renderLog` iterates `draft.plan` instead of `p.exercises`. Appending
pushes to `draft.plan` and `draft.exercises` together.

**B. Clone the routine onto `draft.routine`.** Smaller diff — `renderLog` keeps reading
`p.exercises`, `p` is just a clone. Rejected: `getRoutine(draft.type)` called anywhere
else still returns the original, so the session has two definitions of itself that drift.

**C. A separate `draft.extras` list rendered in a second loop.** Rejected: duplicates
roughly a hundred lines of set-grid rendering, and Quick Log degenerates into an
all-extras special case.

A wins because the two index spaces stay 1:1 by construction, and Quick Log needs no
special casing at all — it is a routine whose `exercises` is `[]`.

## Data model

`draft.plan: ExDef[]` — a per-session copy of the exercise definitions, created by
`startSession` and appended to by `addExerciseToDraft`. Element `i` is always paired
with `draft.exercises[i]`.

Ad-hoc entries carry `origin:"added"`, which drives the ADDED badge and the remove
control. Programmed entries have no `origin`.

`finishSession` deletes `draft.plan` before pushing onto `sessions`. **The persisted
session shape does not change.** History, JSON/CSV export, import, the muscle heatmap,
weekly volume, the 1RM charts and PR detection all continue to read `s.exercises` and
need no modification.

### Shared helper

`startSession` and `addExerciseToDraft` both need to turn an exercise definition into a
blank log entry. That logic is currently inline in `startSession`:

```js
{name:e.n, wu:e.wu, sets:setLabelsFor(e).map(l => ({t: l.label.startsWith("Warm") ? "Warm-up" : l.label}))}
```

Extract it as `blankEntryFor(exDef)` in `js/views/log.js` and call it from both.

## The Quick Log routine

A new entry in `PROGRAM`:

```js
quick:{name:"Quick Log", kind:"lift", sub:"Ad-hoc — outside the split",
  brief:"Anything outside the plan — extra work on a lagging movement, a session at a "+
        "different gym, a lift you missed. Added exercises arrive pre-set Heavy Duty "+
        "style: two warm-ups at 50% and 75% of your working weight, then one hard set "+
        "— taken to genuine failure, or stopped a rep short on the spine-loaded lifts, "+
        "where failure costs more than it buys. Loads come from the last time "+
        "you logged that movement anywhere. This session feeds your volume and heatmap but never "+
        "advances the split — Today keeps recommending whatever came next.",
  exercises:[]}
```

`quick` is deliberately absent from every `SPLITS` entry's `cycle` and `days`. That
single omission delivers the agreed stats behaviour with no extra code:

| Behaviour | Mechanism | Result |
|---|---|---|
| Never advances the rotation | `nextRecommended` / `restDaysOwed` only search inside `cyc` | quick sessions are skipped |
| Never appears in the day picker | `renderToday` iterates `split.days` | not listed |
| Counts as a hard week | `consecutiveHardWeeks` tests `getRoutine(type).kind === "lift"` | counts |
| Counts toward streak, tonnage, heatmap, volume, 1RM | all aggregate over `sessions` generically | counts |
| Never breaks `stalledCount` | it scans `PROGRAM` keys; `quick.exercises` is `[]` | no-op |

`PROGRAM.quick.exercises` is a shared empty array. `startSession` copies it into
`draft.plan`, and nothing mutates `p.exercises` — this invariant must hold.

## Defaults for an added exercise: Mentzer scheme

Added exercises use Heavy Duty prescription: two warm-ups at 50% and 75% of the working
weight, then one set to failure.

```js
function quickEx(name){
  const lib = EXLIB[name] || {};
  const reps = lib.noFail ? [5,8] : (lib.g === "Legs" ? [12,20] : [6,10]);
  return ex(name, {
    wu:2, wuPct:[0.5,0.75], wuReps:[8,3],
    work:[lib.noFail ? "1 RIR" : "Failure"],
    reps, rest:120,
    tempo:"4s up · 2s hold · 4s down",
    origin:"added"
  });
}
```

Three pieces of "smart" here, each already supported by the existing engine:

**Ramp weights come from history.** `suggestFor()` reads `exDef.wuPct` and
`exDef.wuReps` and returns `wus` — the actual kg for each warm-up, computed off the last
logged top set for that movement, found via `lastEntryFor(type, name)` falling back to
`lastEntryAnywhere(name)`. So a lateral raise added to Lower A picks up the weight used
on Upper A. Those numbers land in the per-set placeholders and in the `Ramp:` line.

With no history at all, `suggestFor` returns null and `renderLog`'s existing fallback
branch fires: *"First time logging this lift — ramp with ~50% × 8 then ~75% × 3 before
working sets. Exact weights appear here next session."*

**Rep range follows the muscle group**, matching Mentzer's Ideal Routine chart as
already documented in `js/data.js`: 6–10 upper body, 12–20 legs and calves, 5–8 for the
spine-loaded lifts.

**Spine-loaded lifts are capped at 1 RIR, not failure**, keyed off the existing `noFail`
flag in `EXLIB` — the same cap `hdChest` applies to the conventional deadlift.

The 4s/2s/4s tempo is included because the app's own notes argue a Heavy Duty rep range
is a time-under-load target in disguise. It is set at exercise level, so it overrides
the host day's tempo for that one added movement only. **Flagged as reversible** — drop
the `tempo` key if it reads as too opinionated when added to a non-Mentzer day.

`inc` is left at the library default (`lib.inc || 2.5`). Mentzer's ~10% jumps would need
a second progression model in `coaching.js`; out of scope.

## UI

### Today tab

New section between *Program days* and *Running*:

```html
<h2 class="section">Quick log</h2>
<div class="picker-grid" id="quick-grid"></div>
```

`renderToday` fills it with one full-width `.pick-btn` — name "Quick log", sub
"Add exercises as you go · doesn't affect the split" — wired to
`startSession("quick")`. `.picker-grid` is single-column, so one button spans the width.

### Log view

An **add-exercise card** appended to `#log-body` for every `kind === "lift"` session,
positioned immediately above the session-notes card. It reuses the Builder's
`search-wrap` / `search-results` markup and calls the existing
`renderSearchResults(box, q, onPick, true)` — `allowCustom: true`, so a movement absent
from the library can be typed in freehand.

Built with `createElement` and no `id` attributes, because `renderLog` rebuilds
`#log-body` on every render and duplicate ids would collide.

`onPick` runs:

```js
function addExerciseToDraft(name){
  const def = quickEx(name);
  draft.plan.push(def);
  draft.exercises.push(blankEntryFor(def));
  renderLog(getRoutine(draft.type));
  // scroll the new card into view
}
```

A full re-render is safe and is the simplest correct option: every input is repopulated
from `draft.exercises[xi].sets` (`if(st0.weight) w.value = st0.weight`), and the notes
textarea from `draft.notes`.

Added exercises render with an `ADDED` badge beside the name and a ✕ that splices index
`i` out of both arrays and re-renders. Programmed exercises get neither — removing a
prescribed movement is a different feature and is out of scope.

**Empty state.** A Quick Log session with `draft.plan.length === 0` shows the brief and
the add-exercise card only. `finishSession` already refuses to save a lift session with
no filled sets ("Log at least one set first"), so no new guard is needed.

**Unused set rows cost nothing.** History, tonnage, PR detection and the charts all test
`weight || reps` before counting a set, so leaving the second warm-up blank is harmless.
Adding a fourth set is one tap on the existing "+ add set".

## Library additions

28 new entries, taking `EXLIB` from 60 to 88. Two buckets.

**Promotions (20).** `ALTS` currently references 32 names that have no `EXLIB` entry, so
they render as dead text in the info modal's "Swap for" row. Promote the 20 that deserve
a real entry — Incline Barbell Press, Incline Dumbbell Press, Incline Dumbbell Fly,
Decline Dumbbell Press, Underhand Chin-Up, Dumbbell Pullover, Trap-Bar Deadlift,
Assisted Pull-Up Machine, Seated Barbell Press, Smith Overhead Press, Lateral Raise
Machine, Rope Hammer Curl, Walking Lunge, Sissy Squat, Reverse Nordic, Barbell Hip
Thrust, Leg Press Calf Press, Captain's Chair Leg Raise, Reverse Crunch, Pallof Press.
Promoting them makes those swap chips tappable. The remaining 12 stay plain text — they
are band/bodyweight filler or near-duplicates of an entry that already exists: Cable Hip
Abduction, Cable Hip Adduction, Banded Lateral Walk, Banded Toe Raise, Heel Walk,
Copenhagen Plank, Side Plank, Smith Machine Calf Raise, Neck Harness Curl, Neck Harness
Extension, Band Neck Curl, Band Neck Extension.

**Gaps (8).** Movements with strong hypertrophy support that the library has no
equivalent for:

- **Barbell Row** and **Seal Row** — there is currently no free-weight row at all
- **Barbell Shrug** — traps receive zero direct work
- **Close-Grip Bench Press** — heavy triceps mass
- **High-to-Low Cable Fly** — lower/mid chest at length
- **Glute-Ham Raise** — knee-flexion hamstring work at long length
- **Front Squat** — upright torso, deep knee flexion
- **Prone Trap Raise** — lower traps

Every entry follows the house format: muscle group `g`, a coaching description `d` whose
first sentence works standalone as the inline hint, the fractional `m` map (prime mover
1.0, significant synergist 0.5) that drives volume counting, and `inc` / `noFail` where
warranted. `ALTS` entries are added in **both directions** so the swap graph stays
symmetric.

## Files touched

| File | Change |
|---|---|
| `js/data.js` | `EXLIB` + `ALTS` additions; `PROGRAM.quick` |
| `js/views/log.js` | render from `draft.plan`; `blankEntryFor`, `quickEx`, `addExerciseToDraft`, remove handler; the add-exercise card; strip `draft.plan` in `finishSession` |
| `js/views/today.js` | render the quick-log button into `#quick-grid` |
| `index.html` | quick-log section; update "55+ movements" → "85+ movements" in the Explore blurb |
| `styles.css` | `.badge-added`; add-exercise card spacing |

## Out of scope

- Removing a *programmed* exercise from a live session
- Reordering exercises within a session
- A percentage-based (~10%) progression model
- Changing which exercises the built-in program days prescribe — explicitly declined;
  logged history and progression targets stay continuous

## Verification

No test framework exists in this project; verification is manual in the browser.

1. Start Upper A, add a Cable Lateral Raise at the end — confirm the ramp line shows real
   kg drawn from the last time that movement was logged anywhere.
2. Add a movement never logged before — confirm the "~50% × 8 then ~75% × 3" fallback.
3. Add an exercise with `noFail` (e.g. Barbell Squat) — confirm 1 RIR, 5–8 reps.
4. Add a Legs exercise — confirm the 12–20 rep range.
5. Quick log two exercises, save, confirm: History shows "Quick Log"; the heatmap and
   weekly volume move; "Recommended today" has **not** advanced.
6. Confirm `PROGRAM.upperA.exercises` still has its original length after adding to and
   finishing an Upper A session.
7. Export JSON and confirm no `plan` key appears on the saved session.

## Deployment note

`olympus-apk/www/` is a hand-copied snapshot of `olympus/` and does not update
automatically. After implementation, ask whether to re-sync and rebuild the APK before
treating the work as shipped.

This project is not a git repository, so this document is written but not committed.
