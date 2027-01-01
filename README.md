# StudyOrbit IIT — C2.73 (Study Leave Attribution and Consistency Meter Repair)

C2.73 corrects Study Time Leave attribution and the Consistency Meter calculation path while preserving C2.72's separate Vacant Time treatment. See the C2.73 release notes below for current behavior.

## C2.73 corrective release

- **Study Time:** each contiguous Leave block is pooled and divided equally among the nearest two non-Leave dates before it and two after it. A 30–31 December Leave block therefore credits 28–29 December and 1–2 January. Leave dates do not receive a Study Hours bar or become independent recorded Study days. The same derived series feeds Study averages, overall Study Consistency, the main Daily Study Hours graph, subject-wise attribution/consistency, and weekly/monthly Study totals. Original Daily Log records are retained.
- **Vacant Time:** C2.72's three separate paths remain unchanged: graphs show original-date readings; averages include original Leave-date readings; VC consistency alone pools the complete Leave block and distributes its net total equally across four non-Leave dates before and four after. The VC benchmark uses that derived consistency series.
- **Consistency Meter:** the C2.72 Vacant consistency builder called `range()` even though that helper was private to the features-script closure. C2.73 replaces that dependency with a self-contained date-range helper, preventing Leave-period consistency replay from failing. The metric detail panel now opens even if its data builder reports an error, and its summary-card lookup avoids the CSS `:has()` selector dependency.
- **Boundary dates:** Study attribution no longer stops at the first saved tracker date. The two preceding target dates remain eligible even when no Daily Log row existed on those dates; the Analysis time range includes them.
- **Unchanged:** the negative Study Consistency response remains `−14.5 × tanh(1.25 × |relative deviation|)`. Positive SC response, extra bonus, 75:25 SC:VC weighting, Vacant penalty anchors, pooled Vacant rule, visual theme, and unrelated tracker features are unchanged.

C2.73 was checked with targeted date-attribution, graph-series, Vacant-series, consistency-replay, syntax, asset-reference, and ZIP-integrity checks. Live GitHub Pages and physical Android-device interaction testing were not available, so those are not claimed.

C2.72 is based on the uploaded C2.71 package. It changes only the Vacant Time input used by Vacant-Time Consistency and the overall SC:VC consistency replay. For each contiguous Leave block, all recorded Vacant Time values within that entire block are added into one net total. That pooled total is divided equally across four non-Leave calendar dates immediately before the block and four non-Leave calendar dates immediately after it. For a 30–31 December Leave block with 6h and 10h recorded, the 16h net total contributes 2h to each of 26, 27, 28, 29 December and 1, 2, 3, 4 January. Future boundary dates retain their allocated share and enter the consistency replay only when their date arrives.

The three Vacant Time treatments are deliberately separate:
- **Graph:** show each Vacant Time reading on its original Leave or non-Leave date.
- **Average:** calculate Average Vacant Time from the original-date entries, including Leave dates.
- **Consistency and its benchmark:** use the derived pooled eight-boundary-date series; do not count the original Leave-date values again. The existing lowest-three-of-the-latest-15 benchmark, penalty anchors, VC conversion, and 75:25 SC:VC weighting are unchanged.

Study Hours redistribution remains the C2.71 rule (up to two non-Leave dates before and two after the contiguous Leave block). No Study Hours, Leave records, or Vacant Time source records are physically moved, rewritten, or deleted. The negative SC response remains `−14.5 × tanh(1.25 × |relative deviation|)`. All unrelated C2.71 behavior is retained.

`index.html` now derives a separate consistency-only Vacant Time series; the existing `vacantTimeEntries()` path remains the source for original-date graphs and averages. `sw.js` receives a new cache identity so browsers fetch the updated calculation. Static syntax, ZIP integrity, asset/cache alignment, and targeted pooled-distribution/data-conservation checks are recorded in `StudyOrbit-C2.72-Validation.txt`. Live GitHub Pages and physical-device verification are not claimed.

---

## C2.70 update

Negative Study Consistency response coefficient is updated from −13.5 to −14.5:
`P = −14.5 × tanh(1.25 × abs(relative))` for `relative < 0`.
The positive Study Consistency response, extra bonus, reference calculation, 75:25 SC:VC weighting, and C2.69 three-before/three-after Leave redistribution remain unchanged. Because the coefficient is applied inside the shared daily consistency-change function, historical consistency replay and all derived consistency displays recalculate from saved records using the new coefficient; no saved Daily Log or Leave data is rewritten.

# StudyOrbit IIT — C2.70 (Negative SC response coefficient)

C2.69 is based on the verified C2.68 package. It closes a data-attribution gap: Daily Log Study Hours and Vacant Time entered on Leave dates are now redistributed to the nearest available working dates instead of being excluded from tracker averages and consistency calculations. A contiguous Leave block is treated as one pool: its combined Study Hours, Vacant Time, and dated activity are distributed equally across up to the three nearest working dates before the block and three nearest working dates after it. For example, a 30–31 December Leave block distributes across 27, 28, 29 December and 1, 2, 3 January when those are the six available boundary working dates. If fewer than six eligible dates exist within the tracker-history boundary, the pooled value is divided equally across the available dates. Future boundary dates retain their allocated shares and enter date-based calculations when those dates arrive.

The redistribution is derived at read/calculation time. Original Daily Log records on Leave dates are **not changed, moved, overwritten, or deleted**. If a Leave period is edited or removed, derived attribution is recalculated from the retained source records. Multiple Leave dates that map to the same neighbouring workdays are added together.

The same derived working-day values feed recorded Study Days and Study-hour averages, Vacant Time averages/benchmark inputs, overall SC:VC consistency replay, the Summary Vacant Time metric graph, the Daily Study Hours/Vacant Time Analysis graph, and weekly/monthly comparison totals. Subject-wise study graphs and QB/revision activity continue using the shared nearest-working-day attribution rule. Leave dates remain excluded as independent recorded days.

The established split rule is equal allocation across the selected boundary dates: up to three previous working dates and up to three next working dates. If one side has fewer than three eligible dates, all available dates on both sides share the pooled value equally. A zero-hour Study Log or zero Vacant Time entry on a Leave date is not transferred as a synthetic zero-value day.

C2.67 and C2.68 changes remain intact: red `H` holiday markers in Subject-wise Daily Study Hours, zero-data months omitted from Monthly Performance, period-specific Previous/Current Week/Month headers, the `−13.5 × tanh(1.25 × |relative deviation|)` negative SC coefficient, Leave-aware day exclusion, and the performance optimizations. The positive SC reward, +3.4 bonus cap, 1.26 trigger, 75:25 SC:VC weighting, and Vacant Time penalty formulas are unchanged.

No storage schema migration is introduced. The existing localStorage key and IndexedDB database/store are retained; no tracker data is migrated, cleared, moved, or deleted. Attribution is calculated from existing records so historical Leave-day inputs are also credited under the same rule.

Static and targeted logic validation is recorded in `StudyOrbit-C2.69-Validation.txt`. Live GitHub Pages and physical Android-device testing are not claimed. See `StudyOrbit-C2.69-Changed-Files.txt` for exact file scope and deployment guidance.
---

# StudyOrbit IIT — C2.60 (Consistency Scoring Update)

C2.60 is based on the supplied C2.59 fixed package and implements the two newly approved scoring changes only. The Base Vacant Time Penalty now interpolates through the approved 2h–16h anchor table and is capped at −160 for 16h and above; the established sub-2h curve remains unchanged. The Benchmark Extra Vacant Time Penalty, lowest-three-of-the-latest-15-prior-days benchmark, and VC aggregation/clamp remain unchanged.

Study Hours Consistency (SC) retains its existing negative daily response, while the positive base reward changes from `3.2×tanh(1.25r)` to `3.6×tanh(1.25r)`. A separate smooth bonus is added when Study Hours exceed 1.26× the Reference Target: `3.5×tanh(1.2×max(0, StudyHours/Reference−1.26))`. There are no fixed reward intervals. The bonus approaches +3.5 asymptotically. The cumulative SC 0–100 clamp and 75:25 SC:VC Overall Consistency weighting remain unchanged.

No IQB/CPI, Daily Log input, saved-record schema, visual theme, or unrelated feature logic was changed. Source-level checks are documented in `StudyOrbit-C2.60-Validation.txt`; no live GitHub Pages or interactive browser deployment test is claimed.

See `StudyOrbit-C2.60-Changed-Files.txt` for the exact file scope.

---

# StudyOrbit IIT — C2.59 (review candidate)

C2.59 is based on the supplied C2.58 archive. It applies the approved scoring revisions: the Daily Study Hours reference multipliers are updated to the latest table; Overall Consistency changes to 75% Study Hours Consistency + 25% Vacant Time Consistency; the revised Base Vacant Time Penalty anchors cap at −80; and the Benchmark Extra Vacant Time Penalty anchors cap at −30. The existing lowest-three-of-the-latest-15-prior-recorded-days benchmark and the existing VC average/clamp aggregation are retained. Base + Extra remains uncapped before aggregation.

The Summary metric detail graphs for Consistency Meter, Avg. Study hr/Day, and Avg. Vacant Time use restrained shape-preserving cubic curves. Their underlying readings, dates, axes, thresholds, labels, values, and interactions are unchanged. The Overall Progress graph remains unchanged.

The existing score replay and clamp rules are intentionally retained. As a result, a component already at its lower/upper clamp can temporarily appear insensitive to further changes; this is documented in the C2.59 validation notes and is not silently replaced with a different scoring model.

This is a review candidate and has not been packaged as a ZIP pending user approval. See `StudyOrbit-C2.59-Changed-Files.txt` and `StudyOrbit-C2.59-Validation.txt`.

---

# StudyOrbit IIT — C2.58

C2.58 is based on C2.57 and makes only the requested final refinements to Analysis → Main Analysis → Subject-wise Daily Study Hours: bar width is fixed at 14px (slightly narrower, leaving more space between consecutive bars); the subject-coloured curve is reduced to 0.45px with a minimal glow and uses monotone cubic interpolation through each consecutive bar-top centre, preventing the curve from overshooting between readings; and the explanatory “Subject Consistency Index · 28-day rolling window…” paragraph below the charts is removed. OC remains white; Maths, Physics, PC and IOC retain their subject colours.

No study-hour data, aggregation, averages, consistency calculations, card layout, chart controls, or unrelated feature was changed. See `StudyOrbit-C2.58-Changed-Files.txt` and `StudyOrbit-C2.58-Validation.txt` for scope and checks.

---

# StudyOrbit IIT — C2.57

C2.57 is based on C2.56 and refines only Analysis → Main Analysis → Daily Study Hours → Subject-wise Daily Study Hours. The five subject charts are arranged as separate fixed-height cards in a two-column grid (Maths/Physics, PC/OC, IOC in the final left-hand card). Each card retains independent Overall/Current and zoom controls. Each default viewport is sized for at least 15 date slots; the timeline extends horizontally as more dates accumulate. Bars use a constant 17px width, and the thin smooth curve follows each bar-top centre in the subject colour (OC remains white).

No Daily Log input, stored record, subject-hour aggregation, average, consistency formula, or unrelated graph was changed. See `StudyOrbit-C2.57-Changed-Files.txt` and `StudyOrbit-C2.57-Validation.txt` for release scope and checks.

# StudyOrbit IIT — Current release C 2.56

C2.56 is based on C2.55 and only refines the Subject-wise Daily Study Hours chart finish: bars now use a restrained luminous yellow gradient/glow while retaining their black outlines, and the white connector uses a smooth monotone cubic curve through each bar-top centre instead of a visibly angular join. Chart size, date axis, subject colours, independent controls, source data, Daily Log values, averages, consistency calculations, and all other graphs remain unchanged.

See `StudyOrbit-C2.56-Validation.txt` and `StudyOrbit-C2.56-Changed-Files.txt` for the current release scope and checks. C2.55 and older release history remains below.

---

# StudyOrbit IIT — C 2.1 (Subject Consistency + Integrity)

C 2.1 is based on the uploaded C 2.0 codebase. It adds a subject-wise 28-day Subject Consistency Index, integrates the C 2.0 85:15 overall consistency model, tightens historical-record handling and 24-hour validation, and restores the thinner summary metric graph strokes. Existing tracker storage keys and saved records are retained.

StudyOrbit IIT is a static, browser-based study tracker published through GitHub Pages and installable as a Progressive Web App (PWA). Study records are stored in browser `localStorage`; GitHub Pages does not sync them between devices.


## C 2.1 — subject consistency and calculation integrity

- Each subject receives an independent 28-day Subject Consistency Index (SCI): Study Frequency 45%, Gap & Continuity 30%, and Weekly Stability 25%.
- Daily study credit is `min(subject hours / 0.5, 1)`: 30 minutes or more earns one day-credit; shorter positive entries earn proportional credit. A meaningful active day for ending a long gap requires at least 15 minutes.
- A run of at least three consecutive zero-study days is counted as a long gap. Missing Daily Log dates count as zero as requested. Incomplete/legacy total-only records are not assigned to an individual subject.
- Question attempts, accuracy, and subject test performance can adjust the core subject score by at most ±5 points. The comparison uses two consecutive 14-day windows and neutral adjustment when the minimum sample is unavailable. Chemistry aggregate tests are not guessed into Physical / Organic / Inorganic Chemistry.
- The overall Consistency Meter follows the 85:15 Study Component / Vacant-Time Component model. Study scores are replayed chronologically over the full saved history; 7/30-day views carry forward the previous cumulative value rather than resetting.
- Explicitly recorded vacant time of zero is valid; an old zero without an explicit-record marker remains ambiguous and is excluded. Blank vacant time is stored as `null` with `vacantTimeRecorded=false`. Vacant-time averages and graphs exclude missing values.
- Legacy total-only daily records remain unsplit unless a complete five-subject breakdown matches the saved total within 0.01 hour. Both legacy and modern Daily Log time are included in the 24-hour/day guard.
- Summary metric graph line strokes are returned to a thinner 1.5–1.6 px style. Feature canvas graph strokes remain at their existing 1.44 px thickness.
- Cache identity and asset query parameters are aligned to C 2.1 (`v=c21`). No localStorage key or existing record schema migration is introduced.

See `StudyOrbit-C2.1-Validation.txt` for checks and known runtime limitations, and `StudyOrbit-C2.1-Changed-Files.txt` for the exact deployment list. The inherited `StudyOrbit-S7.9.4-Changed-Files.txt` and `StudyOrbit-S7.9.4-Validation.txt` are retained as historical files from the uploaded archive; they do not describe this C 2.1 build.

## C 2.0 — graph-reading clarity and modal sizing (previous release)

- Tapped-point reading boxes on generated feature graphs show only the Y-axis reading (for example, `34.56%`); series and date stay in the chooser only when needed to distinguish overlapping points.
- Enabling `Show Readings` no longer widens the graph/horizontally zooms it. Existing explicit zoom buttons continue to work.
- The point chooser heading is `Choose reading to show`. Its heading and circular close control remain fixed while its option list scrolls; the `Show Readings` options list scrolls independently so its heading, close control, and `Select` button stay visible.
- Both graph-reading panels are slightly narrower and taller, preserving the requested compact rectangle and graph-attached positioning.
- Testing & Analysis `Open data table` panels are about 12% smaller by area, use the Completed Chapters navy/gold theme, and keep their title/close button fixed while the data body scrolls. Table rows use tighter, consistent vertical spacing, and the table opens at its left/top edge.
- Summary Dashboard metric graphs use a shorter plotted viewport; tapped metric readings show only the numerical Y-axis value rather than repeating the date.
- C 2.0 cache name and core asset query versions are aligned to `v=c20`.

## C 1.3O baseline retained

C 1.3O introduced the graph-readings interaction, section-stage height adjustment, non-blocking summary metric detail panels, current-day missing-data handling, and the selected-test panel rules. Those behaviors remain in place except where this C 2.0 release explicitly refines reading-label content and panel sizing.

## Build lineage

- S7.8 is the next feature release after the corrected S7.7 codebase and retains the S7.6 Math Integrity Fix lineage.
- Existing StudyOrbit sections and the S7.6 Testing/Analysis features are retained.
- Historical S7.9 baseline note: S7.5 creator-credit styling/typography remained preserved and the label was then S7.9. The visible model label is updated in `index.html`.

## Retained Testing/Analysis features and integration fixes

- Adds Testing analysis modes: Selected Tests, All Tests, and Particular Test.
- Adds the requested efficiency, accuracy, marks, subject-contribution graphs and per-graph data-table modal.
- Keeps the two separate subject-entry tables: marks/negative marks and question counts.
- Keeps manual percentile entry optional; blank percentile is not counted as a real percentile observation.
- Normalizes legacy S7.5 test record field names in memory so older saved test entries remain readable.
- Fixes a startup-order bug where `testHTML` referenced `testSubjects` before initialization. That ReferenceError stopped `studyorbit-features.js` before it could inject Leave, Testing, and Analysis sections; the static old layout therefore remained visible under the new header.
- Keeps saved-test edit/delete controls behind the existing settings-style toggle and uses the form for editing instead of sequential prompts.
- At the S7.8 release, aligned the versioned JavaScript/CSS URLs with that release’s Service Worker cache URLs (`v=7802`); the S7.9 release below bumps the feature assets separately.
- Preserves S7.5's no-forced-reload behavior when a new Service Worker takes control.

## To-Do List and S7.8 refinements

- Adds the parchment-style floating To-Do List entry point and 90vw wide, 70dvh tall overlay panel.
- Adds Today's Plan, Pending From Past, completion/deletion actions, daily carry-forward, recent-change Undo, a seven-day History drawer, and aggregate task statistics.
- Saves task records and floating-button position in browser storage. The full JSON export/copy includes To-Do tasks, task-event history, and button position; restoring a backup rebinds the module to the restored state. Undo snapshots are intentionally transient and are not included in backups. This is browser/device-specific and does not automatically synchronize across devices.
- The History drawer shows only completed task names and dates for the latest seven calendar days; event-type labels are excluded. Completion/deletion counts and rates are retained in aggregate data.
- Regularity returns “Not enough data” until at least one task is completed or deleted. It uses bounded per-task scoring; deleted tasks receive a strong penalty plus a capped pending-delay penalty.
- S7.8 restores the original section names except for the explicitly requested Daily Log heading, keeps the requested section order, adds the red glowing NOTE❗ divider box, and updates the visible model label plus Service Worker cache/versioned asset URLs to S7.8 (`v=7802`).

## Files

- `index.html` — app shell, original chapter/stage engine, summary, static sections, service-worker registration, and model/creator header.
- `studyorbit-features.js` — dynamically injects and operates Leave, date-based QB/Revision/Daily Log, Testing, Analysis, graphs, data tables, and saved-record editing.
- `studyorbit-features.css` — feature section layout, responsive tables, modal, graph controls, and Improvement Insights styling.
- `sw.js` — PWA cache install/activation/fetch behavior; Historical C1.3O cache name: `studyorbit-tracker-c13o-readings-layout-1`; earlier S7.9/S7.8 names are historical lineage.
- `manifest.json` — app metadata and icon references.
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — app icons.
- `studyorbit-logo.png`, `studyorbit-background.png`, `studyorbit-master.png` — visual assets.
- `inline0.js`–`inline3.js` — retained original project files; not directly referenced by the current HTML shell.
- `CODEBASE-MAP.md` — selector, insertion-order, data-flow, and deployment map.
- `.nojekyll` — disables GitHub Pages Jekyll processing.

## Deployment and data safety

1. Export a JSON tracker snapshot before replacing deployed files.
2. Upload the ZIP's **root files** to the same GitHub Pages source directory, preserving filenames and folder structure.
3. Ensure `index.html`, `studyorbit-features.js`, `studyorbit-features.css`, and `sw.js` are uploaded together. If the feature script is absent or fails before initialization, the static legacy layout can remain visible even though the header looks new.
4. Open the site online once to install the new Service Worker, then reload. If the UI still looks stale, verify the deployed files before clearing site data; clearing site data can delete local tracker records.
5. Test JSON export/restore and offline launch on the target browser.

## Historical S7.9 baseline verification (not a C 1.0 runtime test)

- The earlier S7.9 baseline recorded ZIP integrity, JavaScript syntax, manifest JSON, internal asset references, CSS/JS-to-Service-Worker URL alignment, and a headless Chromium interaction simulation for Testing and Analysis. These historical checks do not certify the new C 1.0 changes.
- For C 1.0, see the verification notes below: this build’s static syntax, manifest, asset/cache alignment, and 20-file inventory are checked. Live interaction and real-device behavior remain unverified in this environment.

- S7.8 visual refinement: compacted the NOTE❗ divider box and message typography; separated the plain “To DO List” label below the floating parchment icon so the label and icon move as one control; Integrated Question Bank retains only the 🏅 emoji. Asset query version is `v=7802`.


## S7.9 — Test Type Analysis and JEE MAIN Fixed Inputs

- Based directly on the updated S7.8 Compact Note and Floating To-Do Label package.
- Test Type Filter now offers only JEE ADV and JEE MAIN. Analysis data is filtered to the selected type.
- Generated test-analysis graphs are organised into four single-open category drawers in the requested order. Existing graph construction and calculation functions are retained.
- JEE MAIN uses fixed overall values (Out Of 300, 75 questions), subject maxima (100 each), and subject question counts (25 each); fixed input rows/columns are hidden only while JEE MAIN is selected.
- Saved Tests are shown in two tables: JEE ADV first, then JEE MAIN. Existing test edit/delete controls and test-analysis modes remain.
- Updated feature asset query versions to `v=7901` and service-worker cache name to `studyorbit-tracker-s79-test-analysis1`.
- Startup audit note: the selected S7.8 archive was missing the S7.8-era dynamic QB/Daily form mounting, `makeSection`/`analysisHTML`, and Add Leave mounting code referenced elsewhere in the same script. These baseline connections were restored minimally so the existing sections and requested Testing features load; the later S7.9 focused-main-section redesign was not imported.


## C 1.0 — requested tracker completion updates (historical)

- Summary chapter list: `☑` appears after completed chapter names only in the Total Chapters list; the Completed Chapters list shows `🔖 🎗` when that chapter's entire Revision stage set is complete. Chapter Plan lists show only `🎗` when all stages (including optional stages) are complete.
- Summary sublabels are compacted to eligible stage ticks and recorded study-day count only.
- Consistency uses a damped running comparison against the previous recorded average (first overall reference: 4 h), with per-day score movement capped to a smooth maximum of 6 points. Subject consistency starts at 100 on the first positive subject-study day, then compares each subsequent calendar day with that subject's prior average. Subject values marked N/A have no positive subject-study record in the selected window. High vacant-time penalties remain part of the overall Summary/Analysis study consistency score.
- Analysis labels and explanatory boilerplate are compacted; subject-wise hours/consistency and each Speed & Accuracy graph have table-style data strips. Subject Reality Check adds Avg Time/Que and Consistency. Leave Analysis uses the same saved leave periods as My Leaves.
- Chapter Plan drawers marked OFF are hidden and cannot be expanded or edited until switched ON.
- Assets/Service Worker references use `v=c100`; cache is `studyorbit-tracker-c100-completed-1`.

## C 1.0 deployment and verification notes (historical)

- Upload the ZIP's root files into the same GitHub Pages source directory, replacing matching files in place. No files were removed from the 20-file base package.
- `inline0.js`–`inline3.js` are retained source/reference copies and are not loaded by the current HTML shell; `index.html` remains the active chapter engine and `studyorbit-features.js` the active injected Analysis/Leave/QB layer.
- Static syntax, asset/cache version alignment, ZIP integrity and file-count checks are performed for this build. Live GitHub Pages/PWA visual behavior and on-device saved-data regression still require deployment testing.


## C 1.1 — requested graph and test-analysis interaction updates

- Test Analysis: choosing `Selected Tests` opens a page-style selection panel. Checkbox edits remain pending until `Yes Select`; the circular X closes without applying pending choices. The `Select Test` button remains available to reopen the panel.
- `Marks & Accuracy (OVERALL)`: long per-test Out Of text was replaced with `Know more!`, opening a date/type/session table with Out Of and Scored columns. The Particular Test details table renames `% of overall obtained marks` to `Contribution in Total` and lightly highlights the Overall row.
- All feature-analysis graph panels receive side-by-side `Open data table` and `Show Marking` controls. Show Marking allows per-series label selection and only commits after `Select`; closing/crossing cancels. Legend clicks hide/show lines without automatically adding labels.
- Tapped data points on feature-analysis canvas graphs keep their numeric annotations until a tracker drawer/section changes. Summary Dashboard metric graph points similarly retain selected annotations for the lifetime of that graph modal. Transient markings are cleared on drawer/section transitions, not saved to tracker data.
- Percentage-based table columns are normalized to display `%` on numeric readings when not already present. `Contribution in Total` is centered beneath its wrapped heading.
- Feature asset query versions use `v=c110`; Service Worker cache name is `studyorbit-tracker-c110-graph-interaction-1`.
- Static syntax, inventory, asset/cache alignment and archive checks are run for C 1.1. This environment may block browser-driven interaction, so real-device/GitHub Pages verification must be done after deployment.


## C2.71 — Leave Study/Vacant Time handling
- Leave-period Study Time and attributed QB/Revision activity use up to two working dates before and two after the contiguous Leave block, with equal weights across the available boundary dates.
- Vacant Time remains on its original date, including Leave dates; it is not redistributed. Leave-day Vacant Time remains part of Vacant Time averages, benchmarks, and Vacant Consistency inputs.
- The Daily Study Hours graph uses calendar dates so the Vacant Time series can show readings recorded on Leave dates, while Study Hours remain blank on Leave dates.
- Negative SC response remains `-14.5 × tanh(1.25 × |r|)` from C2.70.


## C2.73 — Study Leave attribution and consistency-meter repair
- Study Time from each contiguous Leave block is pooled and split equally over the nearest two non-Leave dates before and two after. The four boundary dates are not truncated by the first saved Daily Log date; derived analysis windows include earlier allocated dates when needed.
- Study Hours graphs, subject-hour attribution, recorded-study averages, and Study Consistency use the same derived working-date attribution. Leave dates remain blank for Study Hours graphs and are excluded as independent Study days. Original Daily Log records remain unchanged.
- Vacant Time remains on original Leave dates in its graph and average. For consistency only, the net Vacant Time across the complete Leave block is pooled and split equally over four non-Leave dates before and four after; its Leave dates are not counted separately in the VC series.
- Replaced an out-of-scope `range()` dependency in the Vacant consistency builder with a local date enumerator, preventing Leave histories from breaking consistency replay. Summary metric cards now use robust ID-to-card selection, and chart-data errors no longer prevent the consistency detail panel from opening.
- Negative Study Consistency response remains `−14.5 × tanh(1.25 × |r|)`. Positive response, bonus, 75:25 SC:VC weighting, Vacant penalties, and remaining tracker behavior are unchanged.
