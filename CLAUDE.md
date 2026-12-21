# Context for working on this repo

Lee's migraine attack logger. Built Oct 2026, replacing a Google Sheets
workbook that had become too laborious to fill in mid-attack. He is an
engineer — 45 years, controls and automation — so reasoning, trade-offs and
honest limitations land better than reassurance.

## The point of the design

The old tracker failed for a structural reason worth not re-creating: its
primitive was "a moment I looked at myself", but every question worth asking
is attack-level — how long, which side, did the warning signs fire, did the
drug work. You cannot answer those from moments without reconstructing them.

Two consequences, both load-bearing:

**Capture timestamps in the moment, characteristics afterwards.** One tap
says an attack started. The six symptom questions are asked at close-out and
are worded *"at any point during it"*, not "right now". The old sheet asked
at onset, which systematically under-reported — an attack scored at 2am
before nausea or photophobia developed reads as tension-type. That bias was
real and measurable: 20 "Tension-type likely" against 6 "Migraine likely",
when the by-type count said 24 migraine days.

**Dark-only and blue-free.** Not a style choice. It gets used at 2am with
photophobia, and blue-white is the wavelength that provokes it hardest. The
chart palette is the one exception, and uses validated non-blue slots.

## Data model

An append-only event log. One row per thing that happened, never edited.
Event types: `attack start`, `attack end`, `attack ended, not yet scored`,
`signal`, `dose`, `dose outcome`, `postdrome`, `reading`, `reading edit`,
`severity`.

`severity` is how bad the attack was, 1–3, asked at close-out (At its worst)
and anchored to behaviour, not feeling: 1 noticed it, carried on; 2 took
something, worked round it; 3 stopped me, lay down or cancelled. Not 0–10,
which drifts over years and reads as a trend. It is its own row, like
`postdrome`, so it needs no `Code.gs` change: Attack ID, **Started** = the
attack's start, **Type** = `1` / `2` / `3` (blank clears it). The latest wins.
Written only when the value changes, so re-saving an attack adds no row.

`reading edit` corrects a BP reading (Edit, under Show the numbers on the BP
chart). Like `dose outcome` it needs no `Code.gs` change: it carries the
*whole* corrected reading in the usual Systolic/Diastolic/Pulse/Dizzy/Note
columns, with **Started** = the original reading's timestamp. The app matches
it by time (within 2s) and the latest wins; a blank Pulse or Note means
cleared. The original `reading` row is never touched, so the Log sheet itself
still shows the old numbers. Undo appends another edit restoring the old
values. The time of a reading can't be edited.

`dose outcome` records whether a dose helped. It reuses existing columns on
purpose, so it needs no change to `Code.gs` and no redeploy: Drug, Drug class,
Attack ID, **Started** = the timestamp of the dose it refers to, and **Note** =
`yes` / `partly` / `no`. The app matches it to the dose by drug and time
(within 2s, as Sheets can round milliseconds); the latest row wins. Never
re-run `setup()` on a live Sheet to add columns — `sheet()` clears the Log.

`postdrome` records the drained, hungover stretch once the pain has gone, and
reuses columns the same way: Attack ID, **Started** = when the attack ended,
**Type** = `none` / `mild` / `heavy`, or `unknown` for Can't remember (it
stops the asking and Patterns leaves it out; on a Still going card it keeps
the severity and only blanks the length), **Signs** = what, joined with " / ",
**Note** = how long (`few hours` / `rest of day` / `next day` / `2+ days` /
`still going`). The length bands follow sleep, not hours, because that is how
it is felt. One answer per attack; the latest wins. It often starts the same
day, so it is asked 3h after the attack ends, not at close-out, when it hasn't
happened yet. "Still going" asks again 12h after that answer, and it stops
asking 7 days after the end. The first version used 24h and the bands
`under 12h` / `about a day`; any row with those still displays, but is not
counted in the Patterns length rows.
`none` is recorded explicitly, because the triptan comparison on Patterns needs
the attacks without one too. The attack itself still ends when the pain ends,
so the postdrome never stretches the hours POUND scores.

Re-scoring an attack appends a *second* `attack end` row for the same
`Attack ID`. That is deliberate — a correction is a fact too — and the
Attacks tab de-duplicates with a COUNTIFS that keeps the latest per ID.

The app keeps a local mirror in `localStorage` plus an outbox of unsent
events, so a tap at 2am is instant and survives the signal dropping. On
start-up it reads the whole Log back and rebuilds state from it, which is
what keeps phone and PC in step.

## THE COLUMN CONTRACT — read before changing anything

The Log sheet's 28 columns are a contract between three places. Change one
and the others break *silently*:

1. `LOG_HEADERS` and `toRow()` in `apps-script/Code.gs`
2. the `C` index map in `index.html` (`rebuild()` reads by position)
3. the `Attacks` and `Summary` formulas written by `buildSummary()` /
   `buildAttacks()`, which reference columns by letter

Order: Timestamp, Date, Time, Event, Attack ID, Started, Ended, Type, Side,
Aura, Throbbing, One-sided, Nausea, Light/Sound, Stopped activity, Worse on
movement, Watery eye, Blocked nose, Autonomic side, Signs, Drug, Drug class,
Systolic, Diastolic, Pulse, Dizzy on standing, Note, Source.

Append new columns at the end. Never insert or reorder.

## Scoring

Mirrors the validated screens, and the app and the Sheet must agree:

- **ID Migraine** (0–3) = nausea + light/sound + stopped activity. 2+ is
  roughly 93% likely migraine.
- **POUND** (0–5) = throbbing + duration 4–72h + one-sided + nausea +
  stopped activity.
- **Verdict**: aura with head pain returns "Migraine likely" on its own —
  neither screen contains an aura question, so aura attacks previously came
  out Unclear. Then ID ≥ 2 or POUND ≥ 4 → Migraine likely. ID = 0 and
  POUND ≤ 1 and not worse-on-movement → Tension-type likely. Otherwise
  Unclear, which is a real answer and should not be forced either way.

Medication classes for the rolling 30-day windows: triptan (Sumatriptan,
Naratriptan), combo (Paracetamol+Caffeine+Aspirin, Lemsip), simple
(Paracetamol, Ibuprofen, Naproxen). Thresholds 10/10/15 days. The classes
are **not independent** — the combined any-acute-med count is the one that
matters most, and it is the number to surface.

## Severity estimate and the build-up test

Attacks without a logged severity get an estimate (`sevProxy()`), worked out
at runtime and **never written to the Log**: the Log holds what was recorded,
not what was inferred, and a logged value always wins (`sevOf()`). Points:
triptan +2, else any analgesic in `CLASS` +1 (Sudafed and Other don't count);
Stopped activity +2; ≥12h +2, 4–12h +1. Out of 6, banded 0–1 / 2–3 / 4–6.
A term with no data (no end, not scored) is skipped, never scored as 0, and
the result is out of 4, banded 0–1 / 2 / 3–4; meds alone returns null. Known
weaknesses are stated on the page, not hidden: triptans are partly about the
day (an early drive), the inputs aren't independent, and Stopped activity is
rarely ticked because night attacks have nothing to stop, so an estimated 3
mostly needs a triptan and 12h+. On the Dec 2026 history it gave 18 / 19 / 2.
Once 15 attacks have both a logged value and an estimate, Patterns compares
them; under 2 in 3 exact agreement puts a warning under the cycle grid. Do
not backfill severity from memory.

The cycle grid shades each day by its worst attack: yellow / orange / red
(`C_SEV`). Lee chose that on 21 Dec over three steps of one ember, which were
too close to tell apart at cell size. Validated against `--bg` for CVD and
normal-vision separation; yellow is above the dark band and red is 2.8:1, so
the legend and tap readout carry the number. Today's outline is `--fg`, as
amber vanished on a yellow cell. Unknown severity is an outline. The column counts underneath still count attack days.

Build-up (`buildUp()`): do severity 1 onsets gather in the 3 days before a
severity 3 onset? By attack: a mild attack still running when the bad one
began is left out as the same episode. Severe days are held fixed and out of
the pool; the statistic is the rate in the 3-day window minus the rate on all
other days, and the mild onsets are shuffled among the non-severe days 2,000
times, seeded. The combined window is the pre-specified headline; per-lag
rows, and the same lags *after* as a clustering control, are description
only. Below 10 severity-3 attacks it prints counts and no percentage. Note the
shuffle treats days as exchangeable, so it does not by itself separate
build-up from attacks simply clustering; the after-rows are there for that.

## Patterns: cycles

A cluster is a run of attack days with no more than 2 clear days inside it
(`clusterList()`). The cycle finder folds the last 20 weeks into rows of N days
(4–14, chosen length kept in `localStorage`, not the Sheet) and reports the
share of attack days in the busiest 3 consecutive days of the cycle. Chance is
judged by dropping each *cluster*, shape kept, at a random point in the cycle,
400 seeded runs, 95th percentile. Do not "simplify" that to shuffling single
days: days in one run sit next to each other whatever the rhythm, so a
day-level shuffle makes every cycle length look better than chance. The page
also warns that picking the best of 11 lengths is itself a multiple-comparison
trap. Chart colours were checked with the dataviz validator against `--bg`.

Every window wraps round the end of the cycle, and all statistics are worked
out from a fixed anchor (the Monday on or before the first attack day) with a
never-negative `md()` modulo. The ◀ ▶ phase control only rotates the drawing
(`cyPh`, reset when the length changes). A tie for busiest window goes to
the one with more attack days in the last 4 cycles, then to the one whose
next run starts soonest. Those are real counts and dates, so neither the
anchor nor the phase can change a score or a prediction. It was tested by
shifting the anchor every way for every length.

Predictions (`predDays()`): if today is part-way through a busiest-window run,
the days of it *after* today, then the next full run. Otherwise just the next
full run. Defined by date, not by drawn row, so the ◀ ▶ phase can't change it.
Never today or earlier: a prediction only counts if it was made before the day.
Locks are append-only in `localStorage` (`attacklog.predictions`, per device,
not the Sheet), one open per cycle length (open until its last day), and are
scored on the fly, never rewritten. Each predicted day scores once it has
passed: today waits until tomorrow. "Outside" counts attack days from the day
after locking to the end of the last window's cycle (its start + length − 1;
the last 3 stored days are always that window), marked "so far" until then.
Locks from before this change hold only 3 days and score the same way. The
list shows the share of all days that were attack days, as the blind-guess
baseline.

## Known issues

- Four of the imported October attacks have end times that were inferred,
  not measured; where Lee had recorded Attack hours himself, his number was
  used. The 17 Oct evening attack's end time was a guess and flagged in its
  note.
- The Attacks de-duplication uses COUNTIFS with array criteria. It works,
  but the simpler fallback query is written in a note at cell U3 of that
  sheet if it ever misbehaves.

## Rules

- **No secrets in this repo, ever.** The `/exec` URL and token live in each
  device's `localStorage`. No health data either — that is in the Sheet.
- **Nothing computed on the Log sheet.** An ARRAYFORMULA there makes Sheets
  treat those rows as occupied and `appendRow` writes past the bottom of the
  data. Derived values belong on Attacks and Summary.
- `index.html` is one self-contained file: no build step, no bundler, no
  dependencies, markup and styles and script together. Keep it that way —
  it has to be openable from a phone's filesystem.
- Avoid `alert()` / `confirm()` in the Apps Script. `getUi().alert()` run
  from the editor blocks on a dialog in the *spreadsheet* tab and burns the
  six-minute execution limit.
- After changing `Code.gs`, redeploy. Saving is not deploying.

## Tone

Direct, plain, no corporate waffle. Give options rather than one prescribed
answer. Do not over-explain basics. When something is uncertain or was
inferred rather than measured, say so — he would rather know the limitation
than get a confident wrong number.
