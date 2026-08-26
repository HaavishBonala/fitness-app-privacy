# Stretches — a flexibility section

**Date:** 2026-07-29
**Status:** approved

## Problem

OLYMPUS tracks load and nothing else. Every surface it owns — the Pantheon,
the heatmap, tonnage, PRs, the deload scheduler — exists to answer "how much
did you lift". Flexibility work has no home, so it does not happen, and the
one program the app prescribes (a squat-and-hinge V-taper split) shortens
exactly the tissue that goes untracked.

The requirement is narrow and was stated plainly: a stretches section, a
full-body stretch day, and a record of whether the stretches were done.
Nothing about how long, nothing about how far, and nothing that reaches the
Pantheon or any other statistic.

## The constraint that shapes everything

Stretch records must not be visible to any existing statistic.

That is stronger than "don't show stretches in the Pantheon". `sessions[]` is
read by `volumeByMuscle` (`progress.js:33`), `personalRecords`,
`sessionTonnage`, `weekStreak`, `nextRecommended`, `restDaysOwed`,
`lastEntryFor`, `lastEntryAnywhere`, `historicBest`, `runPB`, `isStalled`,
`deloadActive`, `renderChart`, and `renderPantheon` — where the headline
counter is a bare `sessions.length` (`progress.js:121`) with nowhere to hang
a guard short of rewriting it as a `.filter()`.

A session carrying `kind:"stretch"` would need fourteen guards today and
would silently impose a fifteenth on whatever stat surface gets added next.
So stretches do not live in `sessions[]` at all. They get their own store.
Nothing that computes volume, tonnage, records or the week streak can see
them, because they are not in the array those functions read.

The cost is three places that must be taught the new store exists — History,
JSON export/import, and the wipe. Bounded, enumerable, and each one fails
loudly rather than silently if missed.

## Data

### `STRETCHLIB` — the library

Keyed by name, matching `EXLIB`'s convention, so a saved record can store
names directly and History can render one without a lookup table.

```js
"Couch stretch": {
  g:"Hip flexors · quads",     // target, in plain anatomical prose
  hold:"45s per side",         // guidance, never a field the user fills
  d:"Rear foot up on a couch…" // how to do it, and what goes wrong
}
```

**Amended 2026-07-29, before implementation:** an earlier draft of this spec
carried a `side` boolean on each entry. It is cut. Nothing renders it, "per
side" already appears in every `hold` string that needs it, and dead data
guarded by a `check-data.js` assertion is worse than no data. The `side`
column in the table below is documentation of which stretches are performed
one side at a time — it is not a field in `STRETCHLIB`.

`g` deliberately does **not** use the 17 strings in `MUSCLES`. Half of what
you stretch — hip flexors, t-spine, ankles — has no `MUSCLES` entry, and
borrowing that vocabulary would imply a link to the heatmap that does not
exist and must not be built.

`hold` is prose shown on the card. It is guidance to read, not data to
enter. There is no timer and no duration field anywhere in this feature.

The 22 entries:

| Name | `g` | `side` | `hold` |
|---|---|---|---|
| Couch stretch | Hip flexors · quads | yes | 45s per side |
| 90/90 hip switch | Glutes · hip rotators | no | 10 switches, 3s each side |
| Frog | Adductors | no | 60s |
| Pigeon | Glutes · piriformis | yes | 60s per side |
| Seated hamstring hinge | Hamstrings | yes | 45s per side |
| Standing hamstring on a step | Hamstrings | yes | 45s per side |
| Calf on a step | Calves · soleus | yes | 45s per side |
| Bent-knee calf on a step | Soleus | yes | 45s per side |
| Deep squat hold | Hips · ankles · adductors | no | 60s |
| Adductor rock-back | Adductors | yes | 10 slow rocks per side |
| Kneeling shin and quad | Quads · tibialis | no | 45s |
| Wall ankle dorsiflexion | Ankles · tibialis | yes | 20 slow reps per side |
| Supine figure-four | Glutes | yes | 45s per side |
| Thoracic extension | T-spine | no | 60s, or 8 slow extensions |
| Open book | T-spine · chest | yes | 8 slow reps per side |
| Doorway pec | Chest · front delts | yes | 45s per side |
| Overhead lat hang | Lats · teres | no | 30–60s |
| Child's pose with side reach | Lats · low back | yes | 45s per side |
| Cross-body rear delt | Rear delts | yes | 30s per side |
| Wrist flexors and extensors | Forearms | no | 30s each direction |
| Neck side bend and rotation | Neck · upper traps | yes | 30s per side, each direction |
| Seated twist | Obliques · low back | yes | 45s per side |

Each `d` is written in the voice of the existing `EXLIB` descriptions: what
to do, then the failure mode. "Hinge from the hip with a flat back and reach
the chest toward the shin, not the hands toward the toes — a rounded spine
converts this into a low-back stretch."

### `STRETCH_ROUTINES` — the built-in days

```js
const STRETCH_ROUTINES = {
  fullbody:{ name:"Full Body Stretch", sub:"9 stretches · every major restriction",
             brief:"…", stretches:[ …9 names… ] },
  lower:   { name:"Lower Body",  sub:"5 stretches · after legs",           … },
  upper:   { name:"Upper Body",  sub:"5 stretches · desk and shoulders",   … }
};
```

- **fullbody** — Couch stretch · 90/90 hip switch · Frog · Seated hamstring
  hinge · Calf on a step · Thoracic extension · Doorway pec · Overhead lat
  hang · Neck side bend and rotation
- **lower** — Couch stretch · Pigeon · Adductor rock-back · Standing
  hamstring on a step · Calf on a step
- **upper** — Thoracic extension · Open book · Doorway pec · Cross-body rear
  delt · Neck side bend and rotation

Ordered hips → legs → upper. The hips lead because a squat-and-hinge program
is what shortened them.

The three routines draw on 14 distinct names, so 8 library entries — the
bent-knee calf, deep squat hold, kneeling shin and quad, wall ankle
dorsiflexion, supine figure-four, child's pose with side reach, wrist work
and seated twist — exist only to be browsed and are reachable nowhere else.
That is the point of having a library rather than three hard-coded lists.

### The saved record

```js
{ id:1753812251000,
  date:"2026-07-29T18:04:11.000Z",
  type:"fullbody",
  typeName:"Full Body Stretch",
  done:["Couch stretch","90/90 hip switch","Frog"] }
```

No `exercises`, no `run`, no `cardio`, no weight, no reps, no `durMin`. The
length of `done` is the whole measurement. `typeName` is denormalised the way
sessions already do it, so a record survives a routine being renamed.

`const STORE_STRETCH = "gg:stretch";` joins `gg:log` / `gg:custom` /
`gg:settings` in `data.js`.

## Architecture

### `olympus/js/views/stretch.js` (new)

Owns the entire feature: the Today block, the view, ticking, and saving. It
holds its own draft in a module-level `stretchDraft`, deliberately **not**
the shared `draft`. That keeps the rest timer, `finishSession()`, and
`showView`'s `draft.exercises` check untouched by this feature.

Exports (as globals, per the project's one-scope convention):
`renderStretchBlock()`, `startStretch(key)`, `renderStretch()`,
`finishStretch()`, `renderStretchResults(container, q)`, `lastStretchAgo()`.

Finishing with nothing ticked is refused with a toast, mirroring
`finishSession`'s "Log at least one set first".

### `olympus/index.html`

- A **Flexibility** block on the Today view, below the running picker,
  built from the same `.pick-btn` grid every other picker uses. Each card's
  subtitle carries that routine's own stretch count and its own last-done
  age — `9 stretches · last done 3 days ago`, or `9 stretches · not logged
  yet` when that particular routine has never been performed.
- A hidden `<section id="view-stretch">` with its own Finish and Cancel
  buttons. Reached from Today, exactly like `view-log` — **no nav button**,
  the nav stays at five.
- A segmented `[ Lifts ][ Stretches ]` control at the top of Explore, and a
  second results list for stretches.
- One `<script src="js/views/stretch.js">` tag, after `modals.js` and before
  `app.js`.

### `olympus/js/views/builder.js` — untouched

`renderSearchResults()` is shared between Explore and the Builder's exercise
picker (`builder.js:136`). Making it library-aware would give the Builder
stretches, which is out of scope. The stretch path gets its own
`renderStretchResults()` instead, and the Builder never learns stretches
exist.

### `olympus/js/modals.js`

A new `openStretchInfo(name)` beside `openInfo(name)`, reusing the same modal
element: name, target, hold, description, demo link. No swap chips —
`#m-alt` is hidden.

### `olympus/js/data.js`

`demoLink(name, suffix)` gains an optional second argument defaulting to
`"exercise form"`. Stretches pass `"stretch how to"`, so the demo link
searches "couch stretch how to" rather than "Couch stretch exercise form".

### `olympus/js/storage.js`

`let stretchLog=[]` beside `sessions`; a `loadAll()` line; and
`persistStretch()` modelled on `persistLog()`, including its
save-failure toast.

### `olympus/js/app.js`

`VIEWS` gains `"stretch"`. `viewFromHash()` gains
`if(name==="stretch"&&!stretchDraft) name="today"`, mirroring the existing
log guard. `showView`'s nav-highlight condition widens so Today stays lit
during a stretch. Tapping Today with a live stretch draft returns to the
stretch view, matching how a live session returns to Log.

The rest-timer condition already requires `name==="log"`, so the timer bar
can never appear during a stretch. No change needed there.

### `olympus/js/views/today.js`

Renders the Flexibility block (delegating to `renderStretchBlock()`), and the
7-day summary sentence gains a stretch count read from `stretchLog`:

> Last 7 days: 3 lifting sessions, 1 run, 2 stretch days.

This is the **only** statistic anywhere that reads stretch data. The week
streak does not: a week containing nothing but stretching does not keep a
training streak alive.

### `olympus/js/views/history.js`

`renderHistory()` merges two arrays for display, newest first — it does not
merge them in storage. Stretch rows carry `.k-stretch`, show
`Full Body Stretch · 7 of 9 stretches`, expand to the list of ticked names,
and delete from `stretchLog`.

`sessionTonnage()` is not called for a stretch row and needs no guard,
because a stretch record never reaches it.

### `olympus/js/data-io.js`

- **JSON export** — payload version 4 → 5, gaining `stretchLog`.
- **JSON import** — merges `stretchLog` by id when present. A version-4
  backup has no such key and imports exactly as it does today.
- **CSV export** — stretches are **excluded**. The CSV is one row per logged
  set; a stretch has no sets, and anything written there would be read back
  by `sessionsFromCSV()` as a session, which would put stretch data into
  `sessions[]` through the back door. The JSON backup is the complete one.
- **Wipe** — `STORE_STRETCH` joins the `store.nuke()` key list,
  `stretchLog=[]` joins the in-memory reset, and `persistStretch()` joins the
  re-write.

### `olympus/styles.css`

`.k-stretch` kind colour for History rows, the Explore segmented control, and
the tick-row treatment in the stretch view. The tick is a real checkbox
input, styled — not a div with a click handler — so it is keyboard-reachable
and screen-reader-legible for free.

### `tools/check-data.js`

Four assertions:

1. Every name in every `STRETCH_ROUTINES[*].stretches` exists in `STRETCHLIB`.
   A typo currently produces a routine row that renders as a bare name with no
   cue and no target — indistinguishable from a deliberately terse entry.
2. Every `STRETCHLIB` entry has non-empty `g` and `d`.
3. **No `STRETCHLIB` name collides with an `EXLIB` name.** A collision would
   make `openInfo` and `openStretchInfo` disagree about the same string and
   would corrupt CSV round-tripping.
4. Every `STRETCH_ROUTINES` key referenced by the Today block exists.

The three existing baselines — `KNOWN_ASYMMETRIC`, `KNOWN_NO_PRIME_MOVER`,
`EXPECTED_PLAIN_TEXT` — are not to be added to.

## Verification

The data layer is checkable in Node and gets the assertions above. The view
layer has no harness and is verified by serving `olympus/` and inspecting:

1. The Flexibility block shows three routines; each opens its stretch view.
2. Tick some, Finish. The record appears in History with the right count.
3. Finish with nothing ticked → refused with a toast, nothing saved.
4. Cancel → nothing saved, returns to Today.
5. **The Pantheon's Sessions counter does not move.** This is the acceptance
   test for the whole design.
6. The heatmap does not change; volume, tonnage and PRs do not change.
7. The week streak does not change.
8. Today's 7-day line gains "N stretch days".
9. Explore: the toggle switches lists; ⓘ opens the stretch modal with no swap
   chips; the Builder's picker still shows only lifts.
10. Back button behaves: Today → stretch → back lands on Today.
11. JSON export contains `stretchLog`; re-importing it duplicates nothing.
12. Both themes, and 390px width.

## Out of scope

Custom stretch routines in the Builder. Adding a stretch mid-session. Any
duration, hold-timer, or range-of-motion measurement. Per-side tracking (a
stretch is ticked once, not twice). Any data flow between stretches and the
heatmap. Re-syncing `olympus-apk/www/`.
