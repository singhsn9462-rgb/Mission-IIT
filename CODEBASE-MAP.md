# StudyOrbit IIT — Current code map (C2.73)

C2.73 is based on C2.72. It keeps separate Study and Vacant Leave attribution paths: Study Time is pooled across each Leave block and split over two working dates before and two after for graphs, averages, and Study Consistency; Vacant Time stays on original dates for graphs/averages and is pooled across the Leave block then split over four dates before and four after only for VC consistency.

## C2.73 corrections and runtime paths

- `index.html`: `trackerLeaveAttributionTargets()` always selects the nearest two non-Leave calendar dates before and two after the whole contiguous Leave block; it no longer applies a first-saved-date lower bound. `studyRecords()` continues to derive Study Hours on those four target dates and omits the Leave dates. A local `trackerDateRange()` removes the accidental dependency on the feature script's private `range()` helper from `vacantConsistencyEntries()`. The Consistency Meter popup has defensive data-build handling and summary-card lookup no longer depends on `:has()`.
- `studyorbit-features.js`: `firstDate()` includes earlier Study attribution targets. The main Study Hours graph uses `studyRecords()` directly; subject Study graphs and subject consistency continue through the same two-before/two-after attribution. Weekly/monthly Study totals also use the derived Study series.
- Vacant Time remains deliberately separate: `vacantTimeEntries()` is the original-date source for graphs and averages; `vacantConsistencyEntries()` pools each complete Leave block and spreads its net total across four non-Leave dates before and four after only for VC replay/benchmark.
- `sw.js`: new `c273-study-leave-repair-consistency-modal` cache identity and matching asset query strings.
- `README.md`: C2.73 behavior and validation boundary.


## C2.70 runtime changes

- `index.html`: `studyDailyConsistencyChange()` now uses `−14.5 × tanh(1.25 × abs(relative))` when `relative < 0`. The shared function is used during the chronological consistency replay, so historical and downstream consistency values are recalculated from saved data with the new coefficient. Positive response and bonus are unchanged.
- `sw.js`: cache identity and asset query strings are updated to C2.70.

## Retained C2.69 runtime changes

- `index.html`: `trackerLeaveAttributionTargets()` centralizes the nearest-working-day routing rule. `studyRecords()` now aggregates Study Hours from Leave dates into working-date rows; `vacantTimeEntries()` does the same for Vacant Time. The original source records remain under their original dates. Both-side routing uses 50%/50%; a single available side receives 100%. The derived records feed the existing averages, benchmark, and SC:VC replay.
- `studyorbit-features.js`: Analysis activity uses the same attribution helper. The Summary metric graph, Daily Study Hours graph, and weekly/monthly comparison Vacant Time totals use the redistributed working-date series. Existing subject-wise Study Hours redistribution remains aligned with this helper.
- `sw.js`: cache identity and feature CSS/JS query strings are updated to `c269-three-day-leave-boundary`.
- `README.md`: C2.69 behavior, attribution rule, and data-preservation details.
- `StudyOrbit-C2.69-Changed-Files.txt` and `StudyOrbit-C2.69-Validation.txt`: exact file scope and validation results.

## Relevant calculation/data paths

- `trackerLeaveAttributionTargets(date)`: the common source-date to working-date routing rule. Leave ranges are read from the saved leave array; the helper does not mutate Daily Log data.
- `studyRecords()`: produces a derived working-day Study Hours series, including Leave-day inputs routed to adjacent workdays. The same series powers recorded-study averages and consistency history.
- `vacantTimeEntries()`: produces a derived working-day Vacant Time series, including Leave-day inputs routed to adjacent workdays. The same series powers Vacant Time averages, benchmark inputs, Vacant-Time Consistency, and overall consistency replay.
- `overallConsistencyTrend()`: retains the existing SC/VC formulas and replays the attributed working-day inputs in date order.
- `effectiveDates()` and `activity()`: Analysis excludes Leave dates as independent day slots while attributing logged study/QB/revision activity to nearest working dates. Subject-wise Daily Study Hours uses the same routing rule.
- The IndexedDB database remains `StudyOrbit-Persistent-Tracker`, object store `trackerSnapshots`, key `mainState`. The existing localStorage key remains `teraJEEAdvancedTracker_v3_51chapters`.

## Validation boundary

Static checks and targeted redistribution/consistency harness results are recorded in `StudyOrbit-C2.69-Validation.txt`. The package has not been tested against live GitHub Pages or on the physical Android tablet; no device-level performance claim is made here.

---

# StudyOrbit IIT C 2.1 — Codebase & UI Map

This map documents C 2.1, based on the uploaded C 2.0 codebase. Earlier S7.x/C1.x/C2.0 details are historical lineage. It is a navigation guide, not a substitute for testing live GitHub Pages deployment.

## C 2.1 current interaction map

- `index.html`: visible model label `C 2.1`; `v=c21` feature/To-Do asset references; full-history 85:15 Study/Vacant-Time Consistency Meter and thinner 1.5–1.6 px summary metric graph strokes.
- `studyorbit-features.js`: subject-wise 28-day SCI (45% Frequency, 30% Gap & Continuity, 25% Weekly Stability) with a capped ±5 question/test trend adjustment; shared graph/table analytics use the same subject score. Daily vacant-time statistics exclude unrecorded values.
- `sw.js`: current cache is `studyorbit-tracker-c21-subject-consistency-85-15-v1`, with aligned `?v=c21` URLs.
- Existing `drawGraphs()` point-reading controls, graph zoom, data-table panels, Testing, To-Do, Leave and restore flows are retained. The existing feature canvas trace thickness remains 1.44 px.

## C 2.0 previous-release interaction map

C 2.0 introduced the tapped-point reading presentation, compact modal sizing, and shorter summary metric graph viewport. Those interactions remain except for the summary metric trace thickness adjustment in C 2.1.

## C1.3O baseline behavior retained

- Existing C1.3O section-stage sizing, graph-point toggling, missing current-day values, selected-test panel behavior, and non-blocking summary metric overlay remain. C 2.0 only refines reading text/graph width behavior, reading-selector scroll mechanics, table modal sizing/spacing/theme, and summary metric chart height/reading text.

## File responsibilities

- `index.html`: static app shell, original chapter/stage engine, summary dashboard, original Chapter Plan / Integrated Question Bank / Daily Log containers, snapshot/restore card, header, inline styling, and Service Worker registration.
- `studyorbit-features.js`: runtime enhancement layer. It preserves legacy QB/Daily Log DOM, injects dated practice forms and Leave/Testing/Analysis sections, loads/saves records through the existing tracker state, draws charts, and handles edit modes.
- `studyorbit-features.css`: dynamic section/table/modal/chart styling, responsive layouts, and Improvement Insights panel.
- `studyorbit-todo.js` / `studyorbit-todo.css`: To-Do List tasks, carry-forward, history/statistics, floating control, and parchment-panel styles.
- `sw.js`: PWA cache install, activation, and fetch behavior. Current cache: `studyorbit-tracker-c21-subject-consistency-85-15-v1`.
- `manifest.json`: app metadata, start URL, scope, display mode, theme, and icons.
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`: declared PWA icons.
- `studyorbit-logo.png`, `studyorbit-background.png`, `studyorbit-master.png`: image assets referenced by the page/metadata.
- `inline0.js`–`inline3.js`: retained project files; current `index.html` does not directly reference them.
- `.nojekyll`: GitHub Pages processing marker.
- `README.md`: release notes and deployment/test guidance.

## Rendered section order

The HTML starts with these static sections:

1. `#summary` — summary metrics and study consistency.
2. `#questionBankSection` — Integrated Question Bank.
3. `#dailyLogSection` — Daily Log (heading uses the explicitly requested 🔖 marker).
4. `#chapterPlanSection` — Chapter Plan.
5. `#orbTestingSection` — Testing.
6. `#orbAnalysisSection` — Analysis.
7. `#orbLeaveSection` — Add Leave.
8. Red glowing `NOTE❗` divider message.
9. Snapshot/restore card.

At runtime, `studyorbit-features.js` moves existing section nodes into this order; IDs, forms, and handlers are preserved.

## Important IDs

### Static shell (`index.html`)
- Header: `.hero`, `.studyorbit-logo`, `.orbit-architect-credit`, `.orbit-model-label`.
- Summary: `#summary`, `#totalChapters`, `#completedCount`, `#percent`, `#progressBar`, `#distribution`, `#medianStudyHours`, `#consistencyPercent`, `#consistencyBar`.
- Chapter Plan: `#chapterPlanSection`, `#planSubject`, `#drawers`.
- Legacy QB/Daily: `#questionBankSection`, `#dailyLogSection` and their original input IDs.
- Backup/restore: `#copyAll`, `#exportJSON`, `#importJSON`, `#restoreJSON`, `#resetTracker`.

### Runtime feature layer (`studyorbit-features.js`)
- Dated QB: `#orbQBSubject`, `#orbQBChapter`, `#orbQBExercise`, `#orbQBDate`, `#orbQBSolved`, `#orbQBRepeat`, `#orbQBCorrect`, `#orbQBTime`, `#orbQBTheory`, `#orbQBSave`, `#orbQBList`.
- Revision: corresponding `orbRev*` IDs.
- Daily hours: `#orbDailySection`, `#orbDailyDate`, `#orbDailyMathsHours`, `#orbDailyPhysicsHours`, `#orbDailyPCHours`, `#orbDailyOCHours`, `#orbDailyIOCHours`, `#orbDailySave`.
- Leave: `#orbLeaveSection`, `#orbLeaveFrom`, `#orbLeaveTo`, `#orbLeaveReason`, `#orbLeaveSave`, `#orbLeaveList`.
- Testing: `#orbTestingSection`, `#orbTestDate`, `#orbTestType`, `#orbTestSession`, `#orbTestScore`, `#orbTestMax`, `#orbTestPercentile`, `#orbTestNegative`, `#orbTestTotalQ`, `#orbTestAttempted`, `#orbTestCorrect`, `#orbTestSave`, `#orbTestList`, `#orbTestCharts`.
- Analysis: `#orbAnalysisSection`, `#orbWindow`, `#orbAnalysisOverview`, `#orbStudyCharts`, `#orbQuestionCharts`, `#orbSubjectCharts`, `#orbSpeedCharts`, `#orbTaskCharts`, `#orbRealityCharts`, `#orbStageTable`, `#orbProgressReport`, `#orbLeaveCharts`.

## State and compatibility

- Original tracker state remains under localStorage key `teraJEEAdvancedTracker_v3_51chapters`.
- Feature records are stored under `state.orbit` (`daily`, `qb`, `rev`, `tests`, `leaves`, `start`). To-Do data is stored under `state.todo` (`tasks`, `events`, `position`, transient `undo` snapshots).
- `ensure()` supplies missing containers and normalizes legacy S7.5 test property names (`negative` → `negativeMarks`, `totalQ` → `totalQuestions`, including subject records) in memory. Existing values are preserved; normal persistence occurs through the existing save flow.
- Optional percentile is stored separately from whether it was actually supplied. A blank percentile must not be interpreted as an observed percentile of zero.
- Browser `localStorage` is device/browser-origin-specific. The Service Worker cache is separate from saved study data.

## Critical initialization order

`testSubjects` must be declared **before** the `testHTML` template is evaluated because that template calls `testSubjects.map(...)`. A temporal-dead-zone `ReferenceError` here aborts the whole feature script before Leave, Testing, and Analysis are inserted. This was the cause of the new header appearing above the old static tracker layout.

## Cache/link alignment (C 1.1)

- `index.html` loads the changed feature JavaScript/CSS assets with `v=c110` for feature and To-Do JS/CSS assets.
- `sw.js` caches the corresponding versioned URLs in `CORE`; its cache name is `studyorbit-tracker-c110-graph-interaction-1` and the UI model label is C 1.1.
- The HTML registers `./sw.js` with `updateViaCache: 'none'`.
- Cache cleanup is scoped to names beginning `studyorbit-tracker-`; localStorage is not cleared by cache activation.

## Change safety and testing

1. Build from the immediately preceding approved model unless the user explicitly selects another base.
2. Change only requested/approved areas; preserve unrelated UI, data schema, and behavior.
3. For runtime-injected sections, inspect HTML generation, CSS selectors, IDs, handlers, state shape, and render order together.
4. Before deployment, check JavaScript syntax, ZIP integrity, all referenced local assets, CSS/JS query versions, and Service Worker `CORE` URLs.
5. Test live section injection, saving/editing, JSON export/restore, graphs, and offline launch on the target browser. Static checks alone do not prove interactive correctness.


## S7.9 Testing changes

- `studyorbit-features.js`: Test Type Filter options, JEE MAIN fixed-value enforcement, separate Saved Tests tables, and graph grouping are implemented here. The graph calculation routines remain unchanged; existing graph DOM nodes are moved into category drawers after generation.
- `studyorbit-features.css`: styles added only for the new test list headings and analysis drawers.
- `index.html`: visible model label and changed feature asset query version updated.
- `sw.js`: cache identity and changed feature asset URLs updated.
- Startup wiring audit: restored the missing existing S7.8 dynamic entry-form mounting and generated-section helper because the supplied base ZIP referenced them but did not define/execute them. The focused-main-section navigation from the S7.9 reference package was not copied.


## C 1.1 current behavior map

- The summary's Total Chapters modal adds `☑` after completed chapter names only. The Completed Chapters modal adds `🔖 🎗` before a chapter only when every Revision stage, including its ribbon stages, is complete. Chapter Plan dropdowns show only `🎗` when all configured stages (including optional stages) are complete.
- Study consistency is a damped running score, not a count of days above the mean. Its update is `score += 6 × tanh(1.25 × relativeDeviation)`, clamped to 0–100; overall scoring begins with a 4-hour reference, and average vacant-time penalties remain applied. Subject-level scoring starts from the first positive subject-study day at 100 and compares later days to that subject's previous mean.
- `#orbAnalysisOverview` uses the same overall scoring method within the chosen Analysis Window; the dashboard score is all recorded days, so Last 7/Last 30 Days can correctly differ from the all-time dashboard. The small caption now says `Study-hour consistency · selected window`, not the incorrect `Days ≥ average study hours`.
- `#orbStudyCharts` contains an average/consistency line for Daily Study Hours and a table beneath Subject-wise Daily Study Hours. Each Speed & Accuracy graph has an adjacent table strip for accuracy and average time/question.
- Leave Analysis displays the same From/To/Reason/Days entries held in `o.leaves`, matching My Leaves.
- OFF Chapter Plan drawers are hidden and ignore edit events until switched ON.


## C 1.1 additions

- `studyorbit-features.js` renders the page-style Selected Tests panel, pending selection state, Know more! Out Of/Scored panel, and per-graph Show Marking modal.
- Graph series selection controls only which series are drawn. Separate Show Marking selections control numeric labels. Tapped point annotations are temporary graph UI state stored on each canvas element (not in the tracker JSON), and `clearGraphTransientState()` clears them when graph drawers or sections transition.
- Summary Dashboard metric graph annotations are managed by the local `pinnedMetricPoints` set and are discarded when that modal is removed.
- `analysisTable()` and the table-normalization pass ensure numeric readings in percentage-labelled columns display `%`; this is presentation-only and does not alter stored numeric values.
- Global modal close controls are enlarged while `orbit-focus` Back controls are deliberately untouched.
- Current runtime query versions are `v=c21`; `inline0.js` and `inline3.js` remain retained reference copies and are not runtime entry points.

- `StudyOrbit-C2.56-Changed-Files.txt` and `StudyOrbit-C2.56-Validation.txt`: C2.56 scope and validation record.


### C2.71 Leave attribution
`index.html` owns the shared Leave-boundary target helper: up to two preceding and two following working dates. `studyorbit-features.js` keeps Vacant Time on its original date and includes Leave-date readings in its averages/consistency inputs; the daily analysis chart explicitly displays Vacant Time on Leave dates.


## C2.72 — Vacant Time consistency-only redistribution

- `index.html` — `vacantTimeEntries()` remains the original-date source for Vacant Time graphs and averages, including Leave dates. New `vacantConsistencyEntries()` pools all recorded Vacant Time across each contiguous Leave block and attributes the net total equally to four non-Leave dates before and four after. `vacantTimeComponent()` and `overallConsistencyTrend()` use this derived series, so the VC benchmark and overall consistency use the redistributed values without double-counting Leave dates.
- Future boundary dates keep their allocated share and are included only once those dates are current/past. Original Daily Log values are unchanged.
- `sw.js` — cache identity and asset query version updated to C2.72.
- No changes to Study Hours routing, SC formulas, benchmark anchor tables, graph source, average source, data storage, or unrelated app behavior.
- `StudyOrbit-C2.72-Changed-Files.txt` and `StudyOrbit-C2.72-Validation.txt` document the implementation and checks.


## C2.73 current runtime paths
- `index.html`: `trackerLeaveAttributionTargets()` now always resolves two non-Leave dates before and two after the entire contiguous Leave block, without truncating to the first saved log date. `trackerDateRange()` is self-contained and used by `vacantConsistencyEntries()` so the builder no longer calls a helper hidden inside the feature-script IIFE.
- `studyorbit-features.js`: `firstDate()` includes earlier Study attribution targets; `studyHourPoints()` makes the main Study Hours Analysis graph use the same derived `studyRecords()` series as the dashboard average and Study Consistency. Subject-wise Study Hours continue to use the shared attribution helper.
- `vacantTimeEntries()` remains the original-date series for graph/average. `vacantConsistencyEntries()` remains the pooled whole-block eight-boundary-day series for VC consistency only.
- Summary metric cards are selected from their element IDs, avoiding reliance on `:has()` selectors for interaction setup. The metric modal catches a chart-data failure so the panel itself still opens and reports the issue rather than failing silently.
