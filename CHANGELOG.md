# Changelog

Each release, newest first. Downloads are on the [releases page](https://github.com/izanorshahril/stdf-cypher-releases/releases).

## v0.4.34: The real New Year edition (2027-01-01)

### Added
- **Small screens:** on a laptop the side bars and the panels beside the charts fold by themselves, so the charts get most of the window. What you open or fold there is kept apart from a large screen.
- **Charts** at the top right (Ctrl+\) folds everything around the charts, and brings it back.
- **Release check** in Revision Comparison judges a new test program against your reference lots. It flags each test whose fail rate grew, or whose mean or sigma moved too far, and you can change all four limits.
- **K from data** in Limit Screening, Yield loss suggests K for each test, apart for the low and the high side, and shows the K at which no good reading is lost.
- **One limits file** works on every limits page. Save it on one page and load it on another: columns are found by name, units are converted, and rows that cannot be used are listed with the reason.
  Yield loss can also show what the limits in a file would cost.
- **Target Cpk** in Simulate, All tests can leave tests alone that are not above a Cpk, keep a smallest limit width, and give a family of tests, or every open file, the same limits.
- **A chart for each test:** Simulate shows the simulated result, the test you check against and every test it is made from in charts of their own. Drag them where you like; Add to dashboard keeps the arrangement.
- **IQR** can be used instead of MAD for static and dynamic PAT.
- **Windows scale:** the desktop window keeps its full room when Windows is set to 150 or 200 %. Settings, Appearance can follow the Windows scale instead.

### Changed
- **Validate** moved from Limit Screening to Simulate, with one tolerance that is kept for each test program. It now follows how the program counts units, and shows the older spreadsheet formula beside it.
- **Check against** in Simulate is one test picker, with no other choices to make. Running formulas always go by site and keep passing parts only.
- **Classic View** is the new name of the button that changes the layout, and it is easier to spot.
- **Resource details** at the bottom open on hover only when memory, disk or another copy of the app needs attention. A click always opens them.

### Fixed
- **Empty charts** after opening another product: a test or filter that the new files do not have is dropped, also after a restart.
- **Validate** no longer calls a correct program wrong when its relative tests share one count.
- **Formula** refuses pasted code it cannot follow exactly, such as `a[0]` beside `a[1]`, or a cast to `int`, and names the line.
- **Formula** keeps your last edit when you click a block button right after typing, reads pasted code in the style you choose, and no longer suggests an earlier formula's name after you pick an example.
- **Filter by** on the Test page is no longer cut off on a small window, and `[` and `]` step through tests while their list is folded.
- **Escape** closes one thing at a time.

## v0.4.33: Simulate limits, edit files, relative tests (2027-01-01)

### Added
- **Simulate** is a new page that shows what a limit would do before you use it. Judge a recorded test, a delta, a matching or a formula by static PAT, four kinds of dynamic limits (by lot, last 30 units, all units so far, moving mean), Johnson, sigma, Cpk or your own limits.
  The same simulation fits on a dashboard as a card.
- **Yield loss** runs one limit method over all tests and many lots, and shows which tests survive and what they would cost in good parts.
- **Limit Screening** is a new page. It shows the yield loss of new limits on every test, finds recorded relative tests, pairs each with its reference, checks them all at once and saves an Excel report.
- **Formula** builds a calculated test from blocks or text, with ready-made examples to change and try on your data.
- **Pins** and **Instruments** (experimental) show rejects by pin, channel and instrument, from the pin records in your file.
- **File Tools** can edit an STDF: take out failing or chosen parts, and change part IDs, lot and site fields.
  **Convert** turns ATDF, CSV and Excel into STDF, and STDF into ATDF.
- **ID Check** shows part IDs that repeat in a run, and whether the run is clean, repeated or looped.
- **Dashboard cards** read as a sentence whose words are menus. New cards and options: site map, volume map, named bin groups, rejects by bin, and grouping by day, week, month or quarter.
- **Excel reports** sit beside the HTML ones.
- **Pictures in Chipper:** paste or attach a screenshot to a question, if your AI provider takes pictures.
- **Chipper** explains how a value is calculated, and can change display and file settings with **Undo**. AI settings, updates and profiles stay yours.
- **Command line:** `edit`, `convert` and `ask` are new, and `ops run simulate` runs a simulation.
- **How values are calculated** is a new chapter of the manual.

### Changed
- **Pages** are grouped as Overview, Diagnose, Predict and Data.
- **File Tools, Datalog and Drift** are rebuilt and read from left to right: files, what to do, result.
- **Workspace** sections can be moved, resized and folded. **Reset layout** puts them back.
- **Files** shows a lot as one row with its runs folded under it.
- **Dashboards:** have as many of your own as you like, and rename them.
- **Long names** stay on one line and run to their end and back. Settings, Appearance sets how often.
- **What-if limits** moved from Test to Simulate, **All tests**.
- **Files with many tests** open faster.

### Fixed
- **Feedback in Chipper** keeps your own words, and lists names from your files so you can take them out before the issue page opens.
- **Two windows** or a profile no longer put back each other's older layout.
- **Final yield** counts a retest under the lot's first run, so it no longer stands as a bar near 0 %.
- **The wafer card** no longer stacks dies of different wafers on one map.

## v0.4.32: Insight compares and exports (2026-12-30)

### Added
- **What changed since the last lot?** in Insight compares final yield with the lot tested before it, for the same product and test step.
  It uses Lot history when that is on, otherwise the lots you have open.
- **Add step** on a Chipper answer keeps the question, its opening sentence and a small chart in the lot's Insight thread.
  It is greyed out, with the reason, when the answer may be about more than one lot.
- **HTML report** on Insight saves the thread and its charts as one page you can open offline or send.
  It names the part filter in use.

### Changed
- **Is it one site or wafer?** also says so when it checked and nothing stands out, with the rule it used.

### Fixed
- **Chipper's actions** work again in the Workspace layout.
  In v0.4.31 they were refused with "Chipper was closed while it answered".

## v0.4.31: Workspace layout, undo and lot history (2026-12-30)

### Added
- **Workspace** is a new layout and the default. Your files, lot and settings are on the left; dashboards, pages and insights are on the right, under Chipper.
  **Classic**, the layout you know, is one click away at the bottom of the left bar.
- **Ready-made dashboards** for yield, bins, tests, sites and wafers open without changing your own. Keep the ones you like under **Mine**.
- **Insight** tells what stands out in the lot as a thread of questions and answers, each with a small chart, and you can add your own steps.
- **Undo and redo** (Ctrl+Z, Ctrl+Y) step through your recent filter, layer, limit and dashboard changes across pages.
- **Lot history** keeps a small summary of each lot you open and shows yield and tests over time by product and step.
  It is off until you turn it on in Settings, stays on your PC, and never stores operators, part IDs or folder paths.
- **Folder watch** lists newly finished STDF files on Home, and `stdf-cypher watch` prints one line per file for scripts.
  It is off by default and never changes the files.
- **Characterization** in Reports compares tests across temperature, voltage and revision.
- **Bad neighbourhood** on Wafer flags passing dies that sit among failing ones.
- **Log axis** and **Stacked** bars are new views on charts that support them.
- **Average test time** appears on Test when the tester records it.
- **Extra instructions** in Settings, AI mode, Advanced tells Chipper your product names, preferred terms or answer language.
  **Show built-in prompt** shows what Chipper is told.
- **Chipper** can use the knowledge base of a connected service and draw the chart of a test you ask about.
- **Fails** on a bin pareto leaves the pass bins out of that chart, so the fail bins stand out. Nothing is filtered.

### Changed
- **Home** is one large drop area until you open a file, with a short list of recent files and one line for files that are missing.
  The left bar starts collapsed until a file is open, unless you have chosen otherwise.
- **Field names** in Settings use compact boxes with the default beside each changed name, a **Changed only** filter and **Reset all**.
- **Theme switching** is faster: the page changes colour first, then the charts.
- **Abnormal tests** answers about five times faster on large files.
- **Full lines** markers are light, fine dots, so limit lines stand out.
- **Statistical bin limits** leave out lots beyond 6 sigma by default, and you can change the cut-off.
- **Chipper's bubble** keeps one height and scrolls when a tip is long.

### Fixed
- **The right side panel** stays collapsed after you drag it shut.
- **Limit labels** no longer sit on top of their lines.
- **Bin Compare** can stack bars when a file has none of the failing bins shown.

## v0.4.30: Layer markers, quick controls and card views (2026-12-29)

### Added
- **Cards** / **Grid** above layer statistics and comparison tables switches between a card per row and one sortable table.
  Search, filters, colours and right-click menus work in both, and each table keeps your choice.
- **Quick controls** in a chart's header puts the axis range, markers, bars, lines, normal curve, legend and opacity one or two clicks away.
  Controls that do not fit move under one button that counts them.
- **Customise header** picks which quick controls each type of chart shows and in what order, for one type or all of them.
- **Trimmed statistics** under Figures on Test compares each layer's count, mean and sigma before and after removing an equal share of readings from both ends.
  The chart, capability, normality results and pass/fail counts stay as they are.
- **Round outward by** in What-if limits sets the step for suggested limits.
- **`--first-meas-noise`** on `synthetic-sample` makes a retest pick the right parts when the first run was made with noise.

### Changed
- **Statistic markers** now sit on each layer instead of crossing the whole plot: small shapes on each box, and a thin strip with a row per layer beside histograms, CDFs, probability charts and trends.
  Choose the shape and size of each marker, or set **Marker style** to **Full lines** or **Off**.
- **Suggested limits** always round outward, the low limit down and the high limit up, so rounding never tightens a proposed limit.
- **Side bar, side panel and docked panels** collapse when you drag them well past their smallest size, and open at the width they had.
- **Wafer comparison** is faster on dense wafers.

### Fixed
- **Dense wafer comparison maps** no longer lose their dies to the gaps between them.
- **Reset zoom** keeps an axis that is drawn reversed, such as a wafer map's Y, the right way round.
- **Escape** closes a dialog before the chart panel under it.

## v0.4.29: Lot reports, what-if limits and control charts (2026-12-29)

### Added
- **Reports** under Data offers General, Lot inquiry, Compare two files, Yield of two versions and Site misalignment.
  Pick and reorder sections, add notes, save your own report type and export to offline HTML or PDF.
- **Add to report** on a chart or **+ Report** beside a table's CSV button takes a snapshot you can annotate and arrange in Reports.
- **Qualification lot** in Reports compares the first lot with up to five standards and flags differences in yield, bins, test averages, spread and limits.
- **Tester migration** in Reports checks Old against New on 11 items, including matched parts, repeatability and test time.
  If retest results are missing, it shows the shortfall and leaves yield and bins unjudged.
- **Per-lot reports** on the command line use `report --per-lot --out-dir reports` to write a separate report for each lot.
- **What-if limits** on Test lets you edit limits on the histogram, try a target Cpk or apply Static PAT, then inspect yield loss, bin moves and affected parts without changing the data.
  Yield shows a range when missing tests leave recoveries uncertain.
- **Dynamic PAT** under What-if limits fits separate limits by wafer, lot or site and counts passing parts they would reject.
  A wafer shift can be within spec, and a flag alone cannot tell you whether a part is bad.
- **Calculated test** beside Tests lets you preview a formula such as `T1001 - T1000` and chart or compare the result.
  Its limits give capability without changing failures, bins or yield.
- **Normality / Cnpk** under Test > Figures compares Cpk with percentile capability.
  A high p-value does not prove normality, and Cnpk needs at least 1,000 readings, fixed limits and a positive percentile spread.
- **Control chart** under Test > This file plots X-bar / R or EWMA for one test by touchdown or fixed-size group, with limits you can freeze on the first groups.
- **Shift against Cpk** under Test > Compare lets you click a point to inspect a test with a large shift from the reference and low Cpk.
- **By family** at the bottom of Test > Compare groups tests by name pattern so you can compare related readings across environments, steps, revisions or lots.
- **Gage R&R** ranks tests by repeatability and reproducibility when you select files in trial order and click **Run study**.
- **Statistical Bin Limits** under Experimental estimates yield or bin limits from past lots or wafers and flags later results for review.
  Choose **Control chart** for an I-MR chart of yield, a bin rate or a test mean with limits fixed from history.
- **Golden lot baseline** in Drift Report saves an approved lot's statistics so you can check later lots for shifts in readings, spread, yield and bin rates without reopening the original file.
- **Revision Comparison** under Investigate shows changes in tests, units, limits and bins.
  Review possible renames under **Unresolved** and check filtered results under **Impact**.
- **File check** in Records checks the whole file for missing records, conflicting totals, suspect readings, verdict disagreements and duplicate part IDs or die positions.
- **Across steps** in Part Trace follows parts through each lot's test steps and shows missing steps, bin changes and parts that went on after failing.
- **Compare with** on Wafer aligns two maps and shows recoveries, degradations, bin changes and unmatched positions.
  With missing or different IDs, matching positions alone cannot identify the same die.
- **Zones** on Wafer lets you click a ring or quadrant with low yield to highlight its dies on the map.
- **Stepper field** under Zones checks whole exposures and repeated failures at the same position within a field.
  **Try offsets** suggests alignments from failure clusters, but a local patch can mimic a failed exposure and a repeating defect can go undetected.
- **Site occupancy** and **Multisite efficiency** under Part Trail > Lot and equipment show gaps by site, active sites per estimated touchdown and estimated time per part across the unfiltered file.
- **Quick leads** in Failure Investigation ranks differences between failing and reference parts.
  Select a lead to inspect the supporting parts before drawing conclusions about the cause.
- **Functional failure matrix** in Correlation shows which tests fail together.
  Expand **Failure coverage** to see which caught failures alone and where results are missing.
- **Test redundancy & skip replay** in Correlation lists failures that would escape if you skipped selected tests and estimates time saved from times you enter.
  Testing may have stopped at the first failure, so zero observed escapes cannot prove a test is safe to drop.
- **Repeated readings** in Abnormal Test lets you open a test with a long run of identical values at one head and site or include the table in Reports.
  **Site score** shows the worst site misalignment for each test.
- **Leave out parts** on a Test or Dashboard reading chart's right-click menu previews how many parts a removable filter would exclude.
- **Save all charts on this page** in a chart's export menu saves the visible charts as numbered, slide-sized PNGs with a CSV index in one ZIP file.
- **Saved sessions** on Home lets you review changed or missing files before restoring file order, groups, reference, filters and calculated tests.
- **Messages** on the status bar lets you search load warnings, errors and other notices from this session and save them as text.

### Changed
- **Chart settings** on the gear button group layers, statistics, style and reference lines in one panel.
  Add labelled lines, fit a normal curve on histograms or show a parts ellipse on two-test scatter plots.
- **Test** shows failure counts and percentages by default, follows Files order for file layers and lets you step through tests with `[` and `]`.
- **Retest warnings** in Summary, Yield, Compare files and the general report point to **Bins not retested** when missing retests may inflate final yield.
- **Reports and exports** protect open inputs and their archives from being overwritten.
  While a report builds, you can follow each section's progress or click **Cancel**.

### Fixed
- **Test limits** now follow each reading's source in merged files and each side in Compare. Cpk stays blank when the selected limits vary.
- **Compare and Unit correlation** skip tests with different units so readings on different scales no longer count as a shift or correlation.

## v0.4.28: Site comparison and evidence bundles (2026-12-23)

### Added
- **Site and reject comparison**: `ops run site_reject_compare` compares each site's yield, first-fail rejects and reading coverage across an ordered set of runs. Give the expected sites with `-s expected_sites=1,2,3,4` and a site with no finished parts is reported as unobserved, never as 0% yield. `ops run dashboard_auto -s preset=site_reject` makes a dashboard layout for the same comparison (#2).
- **Evidence bundle**: `--bundle FILE` on `ops run` saves the run selection, loader settings, filters, chart data with units and limits, insights and known limitations behind a result as one JSON file. `ops run evidence_bundle` makes one from an automatic dashboard. The raw STDF is not included, but keep bundles private: they can hold file names, lot and test identifiers, and measured values (#3).
- **Draft feedback locally** in Chipper, or `/feedback`: drafts an issue on your computer without asking the AI provider. The draft uses general descriptions, counts and public equipment names, and leaves out your own wording, names, IDs and paths. You review it before the browser opens.
- **Show for 1 layer** in a chart's legend settings keeps the legend when a chart has only one layer.

### Changed
- Issues that Chipper drafts from an AI answer use the same general descriptions instead of the AI's own text.
- Charts with one layer hide their legend unless **Show for 1 layer** is on.
- On medium-size Dashboard charts, a legend placed left, right or below stays where you put it.

## v0.4.27: Dashboard filters across files (2026-12-18)

### Fixed
- A custom Dashboard filter can name tests that live in different open files, such as `t[100] > 0 or fail(200)`: a file without one of the tests reads it as no reading. A test that no open file has, or a name that matches several tests in one file, still shows an error.
- When the open files change, a custom filter is also cleared when its head, sublot, X, Y, XY, first fail or first fail key value is gone, or when one of its tests is in no open file.
- First-pass yield on a lot result keeps its first attempts under a filter on a test that only another open file has.

## v0.4.26: Dashboard Sync, statistic markers and Chipper actions (2026-12-17)

### Added
- **Sync** on the Dashboard: clicking a test on the test pareto, the correlation matrix or an overlay chart switches the first histogram to that test. Any histogram, box, trend, probability or CDF chart can be set to follow in **Interactions**, where Sync links show as dotted lines.
- **Previous / next test** buttons beside the test picker on single-test charts, in test-number order. The test picker opens with the current test in view.
- **Statistic markers** on histograms, box plots, trends, CDF and probability charts: mean, median, mode, min, max, ±3σ and quartiles, picked under **Markers** in a chart's settings (mean and median by default).
- **Skew, kurtosis, IQR, robust σ, Q1 / Q3 and Cp** in the Test Explorer's stats card and as columns in the test tables. The Dashboard's Test table adds Sigma, Skew and Kurtosis; skew or kurtosis beyond ±1 is flagged.
- **Axis low** on bar and yield charts: Auto, Min, 0, Manual or a formula such as `min - 10%`.
- **Fail type** on the Dashboard's test pareto (First fail, Out of limit, Recorded, Alarm) and a **% / Count** switch.
- **Labels** show / hide on bar charts, and a range switch on overlay test charts.
- **Compare by** every MIR and SDR field the Auto slicer reads, including program revision (JOB_REV), sublot, operator, temperature and flow.
- **Chipper** can change a Dashboard chart's test, grouping or fail type, mark the parts behind instrument alarms, and draft an issue for the project page after you confirm it. Each change can be undone.

### Changed
- Switching the range between Adaptive, Results and Limits redraws only the test charts instead of the whole Dashboard.
- The correlation matrix picks the tests with the strongest correlations.
- Yield charts stop at 100%, and percentages near 0 or 100 keep two decimals (`<0.01%`, `>99.99%`) instead of rounding to the end.
- Every bin pareto bar is labelled past 12 bins, and the 3D yield view is no longer clipped.
- Dashboard filters reset once per app launch and are removed when the data they point to is closed.

### Fixed
- Theme fixes: WorkHeart scale, dotted marks, Glass and the yellow accent.
- STDF writing: C1 fields keep their Latin-1 bytes, arrays write as many entries as their count, and PLR group arrays are padded to the group count.
- Fixes from two review rounds: quick clicks during a Sync or range switch no longer leave a chart on an old test, and Undo of Chipper's alarm marks keeps marks you added yourself.

## v0.4.25: Environment, .Z files and Compare by everywhere (2026-12-16)

### Added
- **Environment**: a field worked out from the step name (OPER_FRQ) or the flow (FLOW_ID), as some testers swap the two. It keeps the environment words, so `XX-QA-TEST-AMB` gives `QA-AMB` and `TEST-AMB-01` gives `AMB`. The words (`QA, AMB*, HOT*, COLD*` by default) and which field is read first are set in **Settings, Auto lot**.
- `.Z` (Unix compress) STDF files open like `.gz` and `.bz2` ones.
- **Compare by** on the hard and soft bin paretos (bars as % of each group's parts), on site, wafer, file and lot yield, and on the yield and bin trends. Each chart offers only fields that vary in its own data, never its own category.
- New Compare by fields on every chart that has one: run type, environment, step, step name, program, tester and the SDR equipment fields.
- A hint beside the Dashboard's Auto slicer, and a tooltip on its Run type and CMOD slicers, say that they follow Summary.

### Changed
- Environment replaces Step name by default in Auto lot matching, Summary's columns, the File list's details line, the Auto slicer and Auto rename. Auto rename's default name now ends with the program revision (JOB_REV).
- Lot results always follow Summary: runs are matched by the Auto lot fields whichever folder they are in, and a run ticked or unticked under Include on Summary, engineering runs too, joins or leaves the lot result.
- Home's lot details show the same fields as the File list's details line. Lot, step, program, CMOD and mode stay editable when shown, and an edit to a field not shown stays in force.
- Compare by and colour-by choices start with a capital letter.

### Fixed
- Trimming, splitting, merging or saving a file from inside a zip can no longer overwrite the zip itself.
- Highlighted bin charts count each bin by its number, name and pass flag, so files that name one bin number differently no longer share counts.
- **Filter by** inside or outside the test's limits uses the focused test's own readings and limits, not every test of the same number, and leaves out parts with no reading.
- Two files in one zip whose names differ only in case open as two files.
- Compare by keeps a real group named Other when it puts many groups together, offers only fields that vary in that chart's readings, and the selected Fail Pareto keeps every column past its first ten rows.
- `ops run` opens every STDF in a zip, refuses blank Filter by values and interactions naming a widget that does not exist, and a zip with thousands of entries opens faster.

## v0.4.24: Dashboard interactions, test charts and correlation (2026-12-16)

### Added
- **Dashboard** clicks: a click on a bin or yield bar selects those parts, and the other widgets **Highlight** them (the rest fades) or **Filter** to them. **Clicks** sets Highlight, Filter or Off for the page; Ctrl or Cmd+click adds values. Fail Pareto and Linked test show the selection.
- **Interactions** draws a relationship diagram: the clickable charts on the left, the widgets they change on the right, solid lines for Filter and dashed for Highlight, with a one-line summary. Click a widget to set Filter, Highlight, None or Page default for that pair.
- Test charts on Dashboard (histogram, box plot, trend, probability) get a searchable test picker in their header, so a chart no longer needs setting up before it is added, and a **Compare by** list per chart that offers only fields with two or more values.
- **Overlay** draws two to six tests in one histogram, box plot or trend.
- **Filter by** in the Auto slicer (first try, last try, odd or even parts, inside or outside a test's limits, and more), shown as a chip.
- Right-click a point on a dashboard trend or probability chart to mark its part on every chart.
- New widgets: **Test scatter** (one test against another, with both limits, Pearson r, swap and Compare by) and **Correlation matrix** (the top 8 to 30 tests; a cell opens that pair in the scatter).
- A zip that holds several STDF files opens each of them.
- Lot results show their own CMOD name, **G\*** by default (Settings, Auto lot, Lot result CMOD), so they can be sliced apart from real G files. The saved STDF keeps the real CMOD.

### Changed
- The widget picker names each widget's chart type, such as Trend (Scatter) or Hard bin pareto (Bar).
- **Flow** is on by default in the Auto slicer and in Summary's columns.
- Dashboard Fail Pareto reads like the Tests table: first-fail parts, yield loss and fail contribution, shaded by the cell rules.
- The bin drop-down on dashboard drill-through is gone; clicks and slicers do its work.
- Test number is off by default in the Auto slicer, as each test chart picks its own test.
- Light and dark is no longer in the right-click menu; the side bar has the switch.

### Fixed
- Turning **Auto lot** off closes the lot results it built.
- Find tests by name finds wafer tests named `WF`, `WAFER_NO`, `WAFNUM` or `CHIP_ID_WNO`.
- Menus opened inside a dialog open on top of it.
- Highlighted bin charts label their bars with their own share of parts, also in Count.
- A dropped zip's copy is deleted once none of its files is open; Show in folder and split output names work for files inside a zip.

## v0.4.23: Records search and Summary in Excel (2026-12-15)

### Added
- **Summary** downloads as Excel: the same table as the CSV, with the page's cell colours kept as real Excel conditional formats, in % and in Count.
- **Records** has one search box. Type a field name (`hand id`, `part txt`) or what it holds (`lot`) to find which record holds it; a record type; a part (`#12`, `3,-2`, a WXY or a part ID); a test; or text to filter the page. What it applies shows as chips under it, each with ×, and **Clear all**.
- **Ctrl+K** finds STDF fields too, and opens Records on that record with the field marked.
- **Reference** on Records opens a compact card under the table with what the record is for and what each field holds. Hovering a column header tells what that field holds.
- **Merge** compares files whose PRR holds no wafer and X/Y by the wafer, X and Y tests set in Settings, and says how many parts have no reading.

### Changed
- The app opens on **Dashboard** instead of Yield after files load from another page, the command line or a drop on the exe. Opening files from Home keeps you on Home.
- A wafer is its lot and name everywhere, so wafers with the same name in two lots are no longer joined. A blank lot falls back to the source file.
- Records: the Part, Test number and Find field boxes, the table's own search box and the map's Part # box are replaced by the one search; **rows** per page sits beside the page arrows. The map card moves under the table when the page is narrow.

### Fixed
- Count mode labels bins with part counts, and outside labels are no longer cut off.
- Records and Part Trail show the same touchdown estimate.
- A wafer or part held in several files counts once, also in Merge's shared parts.
- Long chart titles wrap to two lines, and a legend that would wrap goes below the plot.
- The Auto slicer **Fields** list closes on Escape and outside clicks, and stays open after a tick.
- Narrow windows start with the side panel closed, and stacked panes use the full width.
- Test Compare's list column says **Worst fail %**, and the matched parts chart names its test.
- **Tester message** can be picked as a record type on Records.

## v0.4.22: Chipper memory and safer part matching (2026-12-14)

### Added
- Chipper remembers the conversation, so you can ask follow-up questions. It is kept in memory in that window only, never on disk; **New conversation** starts over, and **Earlier questions** lists what you asked.
- **Context window, tokens** in Settings, AI mode (272,000 by default). Chipper shows how full it is and shortens the oldest parts of the conversation when it fills up.
- Your question stays on screen above its answer.

### Changed
- An ID that several dies of one file share, such as wafer, X and Y read without their offset tests, no longer pairs parts on Match Part, Correlation, Bad Candidate, Failure Investigation and Kill & Catch. A note says how many parts were left out. Set the offset tests in Settings, Part identification, to match them. A file whose part records hold no wafer and X/Y cannot show this by itself, so a repeated ID there still counts as a retest.

### Fixed
- Chipper shows the answer instead of raw JSON when the model sends a lookup and an answer together, or when a reply is cut off.
- Match Part: the dual view draws its charts again.
- Yield, This file: the Yield tile and its pass count follow the part filter and **Good parts only**, and the trend axis no longer goes below 0%.
- Selected buttons are readable in ProMaxUltra light.
- Failing bins no longer share the pass colour on wafer maps, and the first two compared files differ in WorkLife dark.
- Two Excel exports started at the same moment no longer mix their sheets.

## v0.4.21: Summary column list fix (2026-12-14)

### Fixed
- Summary: **Columns** opens one list, grouped as **Run**, **Equipment** and **Results**. The equipment fields no longer open as a second box over the first.
- Summary: the **Columns**, **Lot matching** and **Bins not retested** lists stay inside the window and open over the side panel instead of being cut off. Only one is open at a time, and Escape closes it.

## v0.4.20: Part tracing, Chipper lookups and save dialogs (2026-12-14)

### Added
- **Kill & Catch** explains how far the caught parts could be traced, and names possible earlier parts for a caught part whose IDs disagree or could not be trusted. When caught parts have no usable ID, it shows how many earlier parts are ruled out and how many are left.
- **Retest advice** on Kill & Catch: when the result is uncertain, it suggests retesting the units with continue-on-fail so they reach the wafer, X and Y tests.
- Kill & Catch ranks every earlier test that flags a part when too few parts link, gives the reason for each one, marks near-misses, and names no prediction on a tie.
- **Not tested** column on Kill & Catch: linked parts a test never ran on are counted apart instead of as passes.
- A warning on Kill & Catch when parts have no ID under your settings, with a button to use a test that looks like an ID.
- `stdf-cypher id-check` and `stdf-cypher kill-catch` check part IDs and trace caught parts from the command line.
- `stdf-cypher ops run` takes `--html` and `--png` to write a result as an offline page or an image.
- Chipper can look up data in the open files, open a file from Recent, close a dataset and pick slicers. Lookups start only after you agree again in Settings, AI mode, and opening or closing a file asks you first.
- **Fields** on the Auto slicer picks the slicers shown, and **Lot matching** on Summary picks the fields that make one lot.

### Changed
- Every button that saves, exports or downloads a file now asks where to put it, starting in the last folder used, instead of using the Downloads folder. A dashboard opened from another PC saves on that PC.
- PRR Part ID no longer identifies parts automatically, because it can restart in each file. It stays visible and can still be picked by hand. Saved ID orders are updated without it.
- Kill & Catch links parts by wafer, X and Y from tests together with part text. Equal text links a part that stopped before the W,X,Y tests, and IDs that point to two different known parts are left unresolved instead of linked.
- Dashboard paretos are named **Hard bin**, **Soft bin** and **Test pareto** and show their top 15 as horizontal bars. Chart settings switch each one to All or Vertical.
- Histograms grouped by file start as counts for one lot and as % for several lots, and each choice is kept.
- **Dynamic opacity** is on by default, so overlaid histograms read front to back.
- In Failure Investigation, **Save as...** replaces **Save next to the files**.

### Fixed
- A Kill & Catch rule set's held-out check needs caught parts in the held-out group, or the page says it cannot be measured.
- A duplicated tab no longer releases the lot results of the first tab, and other windows are told when a lot result they show is removed.

### Known limits
- Kill & Catch can link the wrong parts when part text is a shared label, such as a lot name, or restarts its numbering while few parts have W,X,Y readings to check it against. Products without part text are not affected.
- When W, X and Y are held in one combined test, changed PRR coordinates between the two runs can leave parts unlinked. Three separate W, X and Y tests are not affected.

## v0.4.19: Kill & Catch rule sets, per-window settings and limit labels (2026-12-11)

### Added
- **Kill & Catch rule set**: up to five test cuts that together catch the most caught parts. Each rule shows the parts it adds, the running total, caught parts with no reading and the good parts it would kill. A rule joins the set only when it separates well and kills no more new good parts than the caught parts it adds. When the earlier run spans several lots, wafers or files, one group is held out and the set's catch and overkill on it are shown. No set is offered when the page has no traced prediction.
- **Analyse missed parts** on Kill & Catch: for caught parts the rule set misses, the tests that make each part odd (Abnormal Part's robust z-scores), up to 50 parts.
- `stdf-cypher ops run kill_catch` takes `allow_xy=true` to link two runs of the same wafer by bare X/Y coordinates.

### Changed
- Each window uses its own settings profile for results: loadboard test, WXY and test label formats and automatic names travel with each request, so another window's settings never change what this one shows. Lot results are shared only between windows on the same runs and recipe, survive a reload, and are released when a window closes or loses its connection for 10 seconds.
- LL and UL labels no longer overlap when limits are close: labels stagger from where they land on the chart and are placed again after zoom and resize, with the lines at their exact values.
- Settings profiles save safely across windows and the desktop app's New Window: a deleted profile no longer lets another window overwrite Default, a failed save is undone with a message, and the last rule edit is kept when a window closes.

### Fixed
- Dashboard final yield counts a retest opened as its own file the same way as a merged lot; runs with a blank lot stay apart, tied start times keep the file list's order, and merged files with different units per file keep their units.
- Dashboard file filters read numbers such as `.5` and `1e-3`, and the reference unit comes from a file with readings.
- Kill & Catch counts a part's repeated attempts once, keeps parts that an earlier ID tells apart, keeps a part's ID in small selections, and its guard band keeps the same counts as the chart.
- A settings profile with no matching file says so even when Default is already in use.

## v0.4.18: Settings profiles, Auto slicer and Kill & Catch tiers (2026-12-08)

### Added
- **Settings profiles**: profiles picked automatically from the open files' MIR and SDR fields (for example program or handler). Each profile holds its own field names, lot matching, part identification, labels, number formats and, if you choose, its own theme. When no one profile fits every open file, Default is used and a notice says why. Profiles are named and edited in their own window, so their names stay off the Settings page; the status bar shows the profile in use and can pin one.
- **Dashboard over all open files**: the dashboard shows every open file at once, with lot results in place of their runs, and Compare by file, lot or CMOD.
- **Auto slicer** on the dashboard, grouped Lot, Process, Equipment, Test, Part and Other, showing only the fields that vary across the open files, under your field names.
- **SDR fields** (handler type and ID, probe card, load board and the rest) in Field names, Lot details, Summary, Auto lot and part filters.
- **Records** explains every STDF V4 record: what each field means, with examples and where the app uses it.
- **Kill & Catch guard band**: the limit on the charted test that would have killed the caught parts, and how many other parts it would have killed with them.
- Kill & Catch names a site or wafer that holds clearly more of the caught parts, so a socket or wafer is checked before a test limit.
- `stdf-cypher ops run kill_catch` gives the Kill & Catch ranking to scripts and agents.

### Changed
- Kill & Catch ranks earlier tests in three tiers: failed, then alarm (the result's alarm flag or an instrument alarm naming the test, tested like failures), then unusual values. The **Score** is a Kill score from 0 to 1 banded by tier, beside **Tier** and **Sep** columns. Separation counts caught parts that spread both ways and weighs how many caught parts a test measured.
- Kill & Catch shows one alarm column, **Caught alarms**, counted on the caught and other parts, instead of the whole file's alarms.
- A part caught in the later run and passed on its retest counts once, as caught.
- Dashboard tables scale units and draw faster.

### Fixed
- Kill & Catch: the status line says caught parts, failing candidates show their failing attempt, and a test whose values have no spread no longer flags every part in the guess ranking.
- Lot details keep an SDR override when one site group is blank.
- Dashboard limits, filters and run types follow the files in each slice.
- Charts finish redrawing before they are released.

## v0.4.17: Histogram limits, Lock test and Kill & Catch ranking (2026-12-07)

### Added
- **Limits per file and per part on histograms**: when Compare's files have different limits, each file's LL and UL is drawn in its own colour with its tag; limits several files share are one line. Tests whose limits change part by part show a shaded band from the lowest to the highest limit of the parts drawn, labelled **(per part)**, and the band follows the sites you hide.
- **lim mark in Compare's test list**: tests whose limits differ between files are marked; hover lists each file's limits.
- **Lock test** on Test (This file), on by default: the chosen test and the test list filters stay when you open another file, with a **no test** warning when that file lacks the test.
- **Auto legend position**: chart legends go right, left when they would cover the bars, or below when there are many layers. Chart settings add **Auto position** (off keeps the last position you chose) and **All charts**.
- **Kill on the left** option in Kill & Catch.
- Housekeeping also lists release zips of older versions that hold the app.
- **Rename a single file too** in Settings, Auto rename.

### Changed
- Kill & Catch ranks tests by how much more often the caught parts failed them than the other parts, counting fails on any earlier attempt, and shows the Section and Passed on retest columns.
- Auto rename leaves a lone open file's name as it is by default.
- The Limits range takes in every limit drawn.
- The auto rename chips are narrower, with their arrows below the name.

### Fixed
- The run type badge in the file list no longer shows a stray dot.
- Histogram legends no longer cover the bars on the dashboard.

## v0.4.16: Dashboard widgets, slicers and chart grid (2026-12-07)

### Added
- **Add widget gallery**: widgets are grouped by the question they answer, recommended for the loaded data with a reason, previewed at the current slice and configured before they are added. Kinds that cannot show this data are marked.
- **New dashboard widgets**: insight card, one number, number rows with retest figures, yield against a goal, run slicer, section header, test table, bin table, top failing tests, and site by bin matrix (a site map above 8 sites).
- **Slicers and cross-filter**: chips for site, bins, wafer and file with part counts, list and chip slicers, and a click on a bin, site, wafer or file bar filters every widget. Number cards show the all-parts figure beside the sliced one when they differ.
- **Chart pages on the grid**: Test, Compare, Yield, Bin and the other chart pages lay their charts on the 24-column grid with drag, resize, Undo and **Reset layout**, saved per page. Cards stack one per row when the chart area is narrow.
- Chipper can set or clear a dashboard slice and add the new table and slicer widgets.

### Changed
- Dashboard number cards and the run slicer follow the Lot Summary settings (excluded bins and tests, roles, run types), so their parts and final yield match Lot Summary.
- Sliced to a first-pass run, number cards show its first-pass yield and label the final figure **Kept in final result**; the yield measure is named **Final yield**.
- Top failing tests are ranked like the fail pareto.
- The side bar scrolls its page links apart from the file list, so file rows never cover them.

### Fixed
- Wafer counts count distinct wafers on lot results; Yield trend fits data with several files.
- The Add widget picker no longer overlaps at narrow widths, refuses blank required inputs and blocks Configure & add where the widget does not fit.
- Ctrl+click on a run toggles it like the other slicers; a saved dashboard still draws when the widget gallery cannot load.

## v0.4.15: Dashboard grid and direct drag (2026-12-06)

### Added
- **Dashboard snap grid**: widgets sit on a 24-column grid and never overlap. Drag a widget by the grip at the left of its header, resize it from its bottom-right corner; every move and resize is saved at once with an **Undo** toast. Arrow keys move a grabbed widget and Shift+arrows resize it.
- **Dashboard is now a regular page**, first in the Explore group (no longer experimental). Widgets can be hidden to a tray, minimised to their title, focused and opened on their full page.
- **Small widgets show a simpler chart**: below a certain size a chart drops its legend, axis titles and toolbar; Key numbers wrap their tiles.
- **Run type table** in Settings, Auto lot: a MIR field (CMOD by default) maps codes to first run, 100% retest, continuation or retest of rejects. **Auto rename** shortens dataset names from MIR fields and leaves names given by hand.
- **Bin count box** beside the histogram Bins slider (2 to 500, kept per chart), and one **Export** menu for Copy and Save. Legends can be moved right, left, below or off from the legend itself.
- **Info button** on Home and the File pane, a **Recent** group for recent files, and an **Auto** row with the group, lot and rename ticks.

### Changed
- The automatic dashboard splits test histograms by site only for 2 to 8 sites, and gives Yield by site the full width above 8 sites.
- Dashboards saved by 0.4.14 or earlier open in the new grid in their old order.
- Compare tags entries by kind: G1, G2 for file groups, L1 for lot results, D1, D2 for files.
- Test, Compare stacks its cards when the centre is narrow; 32-site bar labels no longer collide.

### Fixed
- An engineering run ticked **Include** on Summary now counts in the lot result too.
- Chart clicks on Trace and Retest work again; Part Trail drops replies that arrive after you changed the part or dataset, and no longer brings back an old grid when no test is chosen.
- Chart cards keep fitting their box after being hidden and shown again, and release their resources when replaced.
- Chipper's Undo keeps a file's automatic naming and accepts a dashboard that has been redrawn.

## v0.4.14: Chart controls everywhere, compact Compare (2026-12-04)

### Added
- **Part search on Part Trail**: **Find part** takes a part ID, X,Y, part text or a wafer X/Y code, highlights the part's touchdowns and steps through them. The part stays found when you switch datasets (by its wafer X/Y and part text). Ctrl+K lists parts too.
- **The same chart controls on every page**: 2D/3D on bar charts, Count / % where a chart shows counts, and the axis range switch where it has a value axis. About twenty charts that had none (Wafer, Part Trace, Retest, Correlation, Machine Learning, Signature Check, Bad Candidate, Marker Search and others) get the chart card's settings, opacity, expand and save.
- **Mean/σ switch on box plots**, in the header and in chart settings, to show or hide the mean and ±σ diamond.

### Changed
- **2D/3D is per chart**: a chart keeps its own choice, as opacity does; **All charts** in its settings applies it to every chart. Bar charts start in 2D, histograms in 3D.
- **Test, Compare is compact**: one **Compared** card lists each entry on one line with its hide, solo and reference buttons, and the figures (Yield, Mean, Cp / Cpk, Shift, Fail %) as rows with a column per entry. The Layers bar is gone from Test.
- **Comparison columns on Test, Compare are off until asked for**: Flag, Most σ and the reference's Fail % are not computed, so the test list opens faster. Turning one on asks first and lasts until the app restarts.
- **AI mode** in Settings no longer shows the API address or the agreement text; **Turn on AI** shows the full terms in a question first.
- Chart header switches fold into one button one at a time, widest first, so the others keep all their choices. The hint of a tab sits beside the page title instead of on a row of its own.

### Fixed
- Dragging a Dashboard card (or a Settings ID row) onto the near half of the card next to it now swaps them instead of doing nothing.
- The **All charts** tick in chart settings no longer sits past the edge of the box.

## v0.4.13: Yield, Bin and Test pages with Compare (2026-12-04)

### Added
- **Yield, Bin and Test pages** replace Overview, Test Explorer and Compare. Each has a **This file** and a **Compare** side on one switch. Compare opens by itself when a lot's first pass and its retest are open, and a side you pick is kept.
- **Yield, Compare**: each run is its own yield trend line (a retest is dotted and never shares its first pass's line), and each entry's yield against the reference.
- **Bin, Compare**: bin shares and their changes between files or groups.
- **Layers** on Compare: one chip per entry to hide it, show it alone or make it the reference.
- **Split by site** on Yield, Bin and Test Compare: each entry per test site (D1·S3, or D1·H2S3 with more than one head), drawn as lines, one chart per site or a grid as the count grows.
- **Click a chart to filter its table**: a click filters the first matching table under the chart, with a **From chart** chip to clear it.
- **Progress bar while files load**, with the stage, percent and elapsed time.
- **Axis range switch** on chart headers: adaptive, within results or within limits. Adaptive widens to take in far limits.
- **LL / UL** in the stats card.
- **Lot details per dataset**: **Edit** on each file on Home, and a choice of which details show as a file's hint.
- **Delete all** redundant copies in the resource monitor.
- `synthetic-sample --heads N` writes sample data with several test heads.

### Changed
- Overview is gone; Lot Summary is now **Summary**, Site Map **Site** and Wafer Map **Wafer**. Chipper, Drift Report and Kill & Catch are no longer experimental and the Experimental switch is gone; Match Part moves to Experimental.
- Files grouped without a lot result are counted as a lot with Summary's rules (a part counts at its last run), so Compare yields, bins and tests agree with Summary.
- Settings: Look is **Appearance**, with a **Formatting** section (Numbering, Conditioning). Chart and status bar options move onto each chart. Resource monitor has its own section. AI is **AI mode**, with connection details in their own dialog.
- The number format applies to chart axes and limit labels.
- Chart switches narrow to one button, then hide, on narrow cards. Opacity applies to its own chart unless ticked for all. Trend lines start at the thinnest width.
- Renaming a file shows the new name everywhere.
- Partial wafers are drawn at the scale of full ones.
- Touchdown ticks moved onto Records, Edit & Trim and Part Trail; the file map on Records drives the record table.

### Fixed
- An entry with no parts left shows "no parts" instead of a 0% yield.
- The same site number on two test heads is counted as two sites.
- Refreshing a page (a filter, scope, dataset or rename) keeps the side it is on.
- The Recycle Bin prompt belongs to the app window, and a hard link to the running app is no longer listed as a copy.

## v0.4.12: Housekeeping, compact Lot Summary, file map (2026-12-03)

### Added
- **Housekeeping** in the resource monitor: the size of the app's settings and cache folders with **Open folder**, and other copies of the app found on the PC's fixed drives with their versions, **Open folder** and **Delete**. Delete asks first, needs no administrator rights and moves the exe to the Recycle Bin; when Windows refuses, the note says why. The desktop app looks in the background when it opens and warns once about older, preview or several copies; Settings turns this off.
- **File map on Records**: how the current file is built, drawn from your own data, with each record's fields and Previous and Next record.
- **Alarms page** under Kill & Catch: instrument alarms and the datalog records of a file, each with the parts it belongs to.
- **Test results** in Settings: PTR results and limits are written Compact by default (5 significant digits, an exponent such as `1.23e-9` for very small or large values), or Plain, Scientific or with a metric prefix. Counts, yields and Cpk are not changed.
- **Find part ID tests by name** in Settings: the test name shows while you type, and matches are offered as buttons and applied only when clicked.
- **Clear all** filters shows whenever a filter is on, also on the collapsed side panel.
- **New window** beside Home, and dropped files are kept in Recent.

### Changed
- **Lot Summary**: one **%** / **Count** switch for sites, bins and tests (sites: yield or good parts; bins and tests: fail rate or fails). **Sites** and **Tests** are ticks under **Columns**, **Hide HB1/SB1** is on by default, and the CSV follows what the table shows.
- **Trace defaults**: CWXY is traced by default, TWXY is off, and the Loadboard ID has no default test. Other trace fields start off and, when on, are also a Lot Summary column. A saved Loadboard test of 5100 from an older version is cleared.
- **Kill & Catch** shows two charts per side and can leave out passed candidates; Abnormal Part scores every result by default; **Within the limits only** is off by default.
- **Part Trace**: Matched Parts, ID columns by their names, untraced parts last.
- A test number logged under several names needs its full test key in Settings.

### Fixed
- Opening Settings with a file open could change saved ID tests and their order.
- Records part suggestions now match test coordinates as Datalog does.
- A visitor on `serve --host` could change the loadboard test or see the settings folder path.
- Skipped tests were counted as failed on the file map.

## v0.4.11: Safer sharing, simpler Open, drill-through (2026-12-02)

### Added
- **Drill-through on Overview and Dashboard**: turn on **Drill-through**, select a hard or soft bin to filter the Fail Pareto to its parts, then select a test to see its histogram, trend and box plot below. Test Explorer opens from the chart's right-click menu.
- **Overview charts**: on a single file, Yield trend and the hard and soft bin trends show rates in windows of consecutive parts. Each Pareto card has its own **Top**, **Compare by** and **Orientation**, and the Fail Pareto shows first-fail yield loss or **Fail contribution**.
- **Site Map trends**: each site gets a trend sparkline. Sites declared in the SDR count toward capacity, and site numbers that start at 0 are handled.
- **Lot Summary**: each run has an **Include** switch apart from its run type. Engineering runs start unchecked. Choose bins that are not retested (hard, soft or both, with HB and SB prefixes) and enter **Tests not retested**. First-fail columns count the rejects whose first failing test had that number. These can change lot yield.
- **Chipper**: **Open full page** gives a wider Ask box. Chipper can generate a dashboard from a description, with **Undo**.
- Report a problem, beside Help, opens a new issue draft in your browser.

### Changed
- **Open files** goes straight to the Windows file dialog and adds what you pick to the files already open; the staging box with Add files, Add folder and Open selection is gone. To open whole folders, or files and folders together, drag them onto the window.
- An engineering run (MODE_COD E), or a run with an unrecognised CMOD, no longer takes a run type from its codes: after you tick **Include**, choose its run type, and it counts only from then.
- **AI** starts off, and one **Turn on AI** accepts the agreement for the provider and address or program shown, for both questions and Chipper's app changes. A signed-in command-line provider fills its model list by itself. An existing questions-only agreement stays valid.
- **Dashboard** widgets move by drag handle or arrows, can span the full width, and resize in smaller steps.
- **Serving to the network (`serve --host`)**: visitors can no longer open, save, choose or drop files, use AI, change settings or close the app. They see open files by name only, never their folders, and none of the recent files. On this PC, use the window stdf-cypher opens or the link it prints.
- The command-line report (`stdf-cypher report`) always includes its chart library, so it opens without a network; it is about 4.5 MB larger. `--offline` is accepted and no longer needed.

### Fixed
- Opening several files at once from Explorer (Open with) opened extra windows instead of adding the files to the running app.
- A multi-pin result with no limits lost its record's own fail flag, so a part could lose its first failing test.
- Grouping by a field whose values include NaN could stop the page.
- Text on the fail colour was white on white in the NoirCyreel dark theme.
- Pressing Enter to confirm Japanese or Chinese input sent a half-typed Chipper question or applied a filter.
- Ctrl+K search is a proper dialog for screen readers, and toasts are announced.
- One failed request no longer breaks every request after it.
- Chipper's empty-state Open a folder button did nothing; it is removed.

### Known gaps
- AI providers work on Windows only, and only on the PC that runs stdf-cypher.
- A Copilot sign-in made only with `copilot login` is not found yet: use `gh auth login`.

## v0.4.10: Untraced parts, Abnormal Part marks, Test # filter (2026-11-30)

### Added
- **Untraced parts on Part Trace**: each run lists its parts without the chosen trace ID (PRR part ID, site, bins, first failing test, tests run, and any ID fields that were logged), with a count that adds up, for example "Run 2: 5 parts = 3 failed before + 1 first seen here + 1 untraced". A part of a later run that is untraced or first seen there is marked "may be one of run 1's N untraced parts"; it is a hint, and parts are never joined by it.
- **Untraced candidates on Kill & Catch**: when caught parts cannot be traced to the earlier run, the earlier run's untraced parts are the candidates, and the earlier tests are ranked on them the way Abnormal Test ranks them, to show which test could have killed them.
- **Abnormal Part marks parts**: mark the selected parts, or all shown; each part shows its ID by the trace ID chosen in Settings, or "No ID".
- **AI servers on the company network**: an OpenAI-compatible or signed-header address may use `http://`, with a plain warning that the key and the question travel unencrypted; **Connect directly (no proxy)** skips the system proxy for such a server. Either asks to agree again.
- `stdf-cypher synthetic-sample --stop-before-id N` (and `--first-stop-before-id N` for a retest file) makes parts that fail before the ID tests, to try the untraced-part views without real data.

### Changed
- The **Test #** column filter finds the digits it contains, like the Test filter: `10` finds 10, 100, 1001 and 2100. `=10`, `>1000` and ranges still work.
- **Lot details** on Home show the file's own lot, step, program, CMOD and mode as text in each box, so they can be selected, copied or edited; a changed value is outlined.
- GitHub Copilot in stdf-cypher signs in through the GitHub CLI: if Settings says Copilot is not signed in, run `gh auth login` in a terminal with the same account. `GH_TOKEN`, `GITHUB_TOKEN` and `COPILOT_GITHUB_TOKEN` are passed to Copilot runs only.

### Fixed
- Abnormal Part's **Use as filter** applies the filter at once.
- Chipper could refuse every change with "the file in view changed" after dropping only non-STDF files.
- `part_history` keeps its row limit.

### Known gaps
- AI providers work on Windows only, and only on the PC that runs stdf-cypher (not for visitors of `serve --host`).
- A Copilot sign-in made only with `copilot login` is not found yet: use `gh auth login`.

## v0.4.9: AI, dashboard and ops CLI (2026-11-30)

### Added
- **AI assistant (off by default)**: Chipper gets an **Ask** box and answers questions about the parts in view. Pick a provider in Settings, AI: an OpenAI-compatible API (with your key, or none for a server that needs none), a signed-header custom API, or the Codex or GitHub Copilot command-line tool already signed in on this PC. Nothing is sent until you turn AI on and agree to the address or program shown. A question sends the question and a summary of the parts in view (counts, yield, bins, sites, the tests that fail most and the lowest Cpk); it never sends file names, lot, wafer or part IDs, or measured values. **Show what a question sends** shows the exact request.
- **Chipper can change the app** (off by default, asks to agree again): open a page, change the theme, light or dark, the part filter or the dashboard, and rename the dataset in view after you confirm. Every change is checked first, at most five per answer, and one **Undo** puts them all back.
- **Ask from Ctrl+K**: type a question in the search box and pick **Ask Chipper**.
- **Models and reasoning effort**: **Load the models** lists the provider's models; pick a reasoning effort, or leave it to the model. Chipper's panel has the same pickers.
- **Keys in Windows Credential Manager**: a key is never in the settings files, belongs to the provider at its whole address, and **Forget the key** removes it.
- **Command-line tools locked down**: the Codex and Copilot CLIs run without a shell or window, in an empty folder, with every tool, MCP server, plugin and setting of yours turned off; Copilot gets an empty settings folder of its own and must be version 1.0.115 or later. The program's build (size and SHA-256) is part of what you agree to, so an update asks again.
- **Dashboard** (experimental): a page of widgets built from the open file; add, take out, move and widen widgets, and the layout is kept.
- **`stdf-cypher ops`**: the app's operations for scripts and AI agents, with JSON in and out (`ops list`, `ops describe NAME`, `ops run NAME FILES... -s key=value`), including part history across files.
- **`stdf-cypher skill`**: prints an agent skill that teaches an AI agent these operations; `--out DIR` writes it to an agent's skills folder.

### Changed
- Site Map keeps its labels readable with many sites: every cell shows "Site N" or the number alone, values show in every cell or none (the hover and the table keep them), and the map redraws when its width changes.
- Abnormal Test's `inside` default is the same in the page and the operation.
- The manual and README match the program: every page, Settings section and command form was checked.
- The update check orders betas before their release.

### Fixed
- Site Map cell labels overlapped at 64 sites.
- Leaving a page could leave window listeners and charts behind; pages now clean up when left.

### Known gaps
- AI providers work on Windows only, and only on the PC that runs stdf-cypher (not for visitors of `serve --host`).
- Codex adds its own instructions (`AGENTS.md` in its folder) and the run folder to every run; this is shown in Settings.
- Abnormal Part's **Use as filter** fills the filter box without applying it: press Enter in the box.

## v0.4.8: WebView2 window, shared test columns, charts that fit (2026-11-27)

### Added
- **Desktop window on WebView2**: the app opens its own window on the WebView2 runtime that ships with Windows 10 and 11, with the app icon and the page title; closing it quits the app. File dialogs belong to the window, CSV and PNG files go to Downloads, and Help links open in the default browser. Opening another file from Explorer adds it to the open window. Without the runtime, or with `STDF_CYPHER_BROWSER` set, the app opens an Edge or Chrome `--app` window as before.
- **64 layers and layer colours**: charts take up to 64 sites, files or groups, each with its own colour, kept apart for colour-blind readers too; a site keeps its colour on every page. Set a layer's colour from the legend menu or by right-clicking a mark, grey out all but one layer, or keep several layers' colours.
- **Panels**: side panels dock left, right or at the bottom, resize, and minimise to their title; a minimised side is a strip that opens with a click. Layouts are kept per page. Site Map's layout settings and values are such panels now.
- **Test tables share their columns**: every table of tests offers the same columns in the same order, the test's facts (**Test order**, Test #, name, units, limits), then the page's own, then what the selected parts did (N, Mean, Sigma, Min, Max, Median, Cpk, Fails, Fail %, HBin, SBin, **Alarms**, **Instr. alarms**), following the page's filter. Tables about another run, file or part offer the facts only.
- **Test order**: 1 for the first test the file runs, then 2, and so on, whatever the test numbers; sort by it to read the flow, or filter it (`<100`).
- **Alarm columns**: **Alarms** counts the parts whose result carried the tester's alarm flag, **Instr. alarms** the instrument alarm records in the datalog that name the test. They show by default when the file has alarms.
- **Reorder columns**: drag a column header sideways, drag a column's grip in **Columns** (or Alt+Up / Alt+Down there), or use **Move left** / **Move right** in the header's right-click menu. The order is kept per table.
- **Chart height**: on Test Explorer, Compare, Abnormal Test and Overview the charts size so their first two rows fit the window, and size again with the window or a panel. Drag the bottom edge of any chart to resize every chart of the page at once (kept per page); double-click the edge to fit them again.
- **Abnormal Test** (experimental): the tests where one part reads off from the other parts, even in a file of a few parts, or where one site reads off from the other sites. Its table names the **Odd part ID**, **Its site** and the **Odd site**; its charts cross marked parts, and a right-click on a point or a ringed part marks it for every other page.
- Every table has CSV and Copy, resizable columns and a header menu to highlight cells by a rule, fit the width, move or hide a column.

### Changed
- A column the rows leave empty hides while it is empty (**Columns** marks it *(empty)*) and shows again when rows fill it.
- Number filters hint `> < =`, site columns `=7`.
- A chart legend of more than twelve layers moves beside the plot and scrolls, so it no longer covers the chart's title.
- Tables of tests that had no **Columns** menu have one.

### Fixed
- The static HTML report stopped drawing its tables with a script error in 0.4.8-preview.2.
- Abnormal Test reported an infinite sigma for a part far off the others, and flagged too many tests on files of a few parts.
- Custom CSV exports now save the columns shown.

### Known gaps
- Not yet checked inside the desktop window: dragging a column or a chart edge, and the colour picker.
- A colour change redraws every chart of the page: about 2 s with 64 layers.
- Site Map cell labels are cramped at 64 sites.
- On a small window (for example 1080p at 125% scaling) Compare's two chart rows need a short scroll; charts are never shorter than 200 px.

## v0.4.7: Bin picks, test pareto, site tables (2026-11-25)

### Added
- **Overview**: the bin charts show the **Top** N bins, with **Pass bins** shown or hidden, and **Bins to show** has a tick for each hard and soft bin. A new **Fail pareto by test** chart shows the parts each test failed first and the parts outside its limits; click a bar to open the test in Test Explorer.
- **Site Map**: **By site** under the map lists the bins or the tests with a column per site (% or parts), with column filters and a Columns menu; click one to show it on the map. With more than eight sites the columns are named S1, S2… (S01, S02… with two-digit sites).
- **Files**: each file or group Compare compares carries its tag (D1, D2…) left of its name; one taken out of Compare loses it.
- **Part Trace**: right-click a run's column in Parts to remove that run.

### Changed
- **Site Map**: sites between the file's sites that tested no part, such as two blocked sites on a 16-site run, keep their place and show as blocked. Sixteen sites lay out from the middle out (13 9 5 1 4 8 12 16 over 14 10 6 2 3 7 11 15), as do twelve. A wide layout sits under the map, its boxes scroll instead of being cut off, and **Hide** puts it away for a wider map.
- **Auto group** unticked builds no lot result on its own and closes the ones the app built; ticking it again builds them again.
- **Part Trace** drops a run as soon as its file is taken out of Compare.

### Fixed
- The part trace report added a column to every run for the test the page opens on by itself; it now has one only for a test you type in **Follow test**, titled "Value of" that test.
- The app name, version and help button overlapped the page when the sidebar was narrow; the version, then the help button, now hide.

## v0.4.6: Datalog page and trace fields (2026-11-25)

### Added
- **Datalog** page under Data: it was the Part Datalog tab of Records, and is now a page of its own. While parts are marked, **Marked parts** lists them: click one to add it, or **Add all marked** for every marked part in the file. Old addresses still open it.
- **Part Trace**: a filter under each column of Parts (the IDs, the outcome, and per run pass, fail, not tested or a hard bin); the trajectory chart follows them. **Show** lists only the marked parts while a part is marked. A part's right-click menu has **Show this part in** Test Explorer, Compare or Part Trail.
- **Trace fields to compare and filter on**: each field of Settings, Other trace fields, with a test number is a choice of **Compare by** on Test Explorer, **Color parts by** on Match Part and the ANOVA factor, its groups named by it (for example "Loadboard ID 3"), and an entry of **+ Filter** in the side panel.

### Changed
- **Settings, Other trace fields**: one row per ID, with its name and test: **Program version** and **Loadboard ID** (both names can be changed), then **+ Add other ID**.
- **Records** is a page of its own.

### Fixed
- The part trace report followed the first pin of a test when two pins share its number.
- A mark kept an ID that a reader writes when it has none (W0X0Y0, FFFFFFFF), and so marked every part that had it.
- A chart legend hidden from its right-click menu can be brought back in the chart's Settings; **Show all** no longer shows lines a chart hides itself.
- F2 renamed the active file when focus was on another control in Files.
- Part Trace kept its search and the open part when a part was marked, and finds marked parts when wafer, X, Y is written in a custom form.

## v0.4.5: Legend menu, mark names, trace outcome (2026-11-24)

### Added
- **Legend menu**: right-click a chart's legend to hide or show that layer, show it alone, show all, or **Move the legend** (right, left, below or hidden).
- **Name marks by** an ID of your choice, for example CWXY or ULT: **Name by** in the side panel's Marked parts, or right-click a marked part. The chip and the crosses on every chart use that ID; a part without it keeps its first. The right-click menu also copies a mark's IDs, finds it in the files, shows it on another page or unmarks it.
- **Mark this part** on Part Trace: right-click a part, or its line on the trajectory chart, or use **Mark** on the part's card. The part is crossed on every chart of every page and highlighted in the table; the table keeps its search.
- **Outcome** column in the part trace report (never failed, recovered, still bad, not retested, by the same rule as the page), and the followed test's result for each run.
- **F2** renames the file or group in Files; after a click on a file, it renames that file.

### Changed
- **Legend place per chart**: each chart keeps its own; a chart card keeps one for each chart type, so a histogram can have it at the left and a probability plot below.
- **Compare box plot**: each box is labelled with its tag over its name, named as the legends name it (**Box names** in the card's settings).
- **Part Trace**: the notes on the IDs (repeated tests, IDs that disagree, the ID audit, shared parts by pair) are folded under one line of badges below the runs. **Export to Excel** sits beside the search of Parts. The CSV download is gone: the report holds all it had.

### Fixed
- A right-click on a legend entry no longer hides that layer.

## v0.4.4: File order, filter chips and marks (2026-11-24)

### Added
- **Filter chips**: the filters in use show at the top of the side panel, each with a **×** to take it out, plus **Clear all**. With no filter there is no chip. **+ Filter** adds good parts only, bad parts, parts with an alarm, sites, hard or soft bins, the first test of each part, or a custom filter.
- **Marked parts** in the side panel while a part is marked. Marks highlight a part on every chart and do not filter. Click a part to show it on another page, **×** to unmark it; **Undo** stays after the last one goes.
- **Sort Files** by your order, name or test time.
- **Reorder Files and Compare** with the up and down arrows on hover, or drag a file onto the top or bottom edge of another: a line shows where it goes, and a drop in the middle still groups them. Compare entries also move with Alt+Up and Alt+Down.
- **Good parts only** can be switched on or off from Search (Ctrl+K).

### Changed
- **Compare** takes up to 20 files or groups, tagged D1, D2… (D01, D02… with ten or more). With more open it compares the first 20 and says so. Past eight entries the cards above the charts sum up the yields, each entry's yield is listed beside it, the legend over the plot is left out, and repeated colours get square or diamond marks and dotted or dashed lines.
- **Compare filters**: an entry has no filter of its own; the side panel's filters and Filter by apply to every entry.
- **Box plot hover** shows only the statistic under the pointer, on its own box.
- **Banner**: only the page title. The active dataset is at the top of the side panel, where a click switches to another open file.
- **Files** stays at the top of the side bar, at most half the window high, with its own scroll; fold it to free the room.
- **Run tags** R1, R2… (R01, R02… with ten runs or more) on Part Trace and Retest recovery.
- **Part Trace**: the flow chart sits below the parts table and shows only with Experimental on.
- **Synthetic data only**: STDF Cypher was built and tested only with synthetic STDF files made from scratch by `stdf-cypher synthetic-sample`; the README now says so.

### Fixed
- Insight buttons and long card labels wrap in a narrow side panel instead of running off its edge.

## v0.4.3: Legends, Compare drag and warnings (2026-11-21)

### Added
- **Legends** on charts that compare layers (sites, files, groups; not the box plot): **Right** or **Left** over the plot, **Below** the axis, or **Off**, kept when you copy or save the chart. **Legend names** for files and groups: shortened, full, lot and step, or Dataset 1, 2, …
- **Drag into Compare**: drag files or groups from Files onto Compare. **Remove from compare** on their right-click menu takes one out; with fewer than two left, Compare goes back to automatic.
- **Compare warnings**: when tests matched as one differ in kind of result (parametric, multi-pin, functional) or in units, a warning above the charts counts them and the test list marks them ≠. The warning also names each entry's test program when they differ.
- **Overview splits**: **Split the bars by** site, CMOD, lot or file; the automatic choice is marked in the list. **Bins as** switches between Count and %.
- **Figures** in Test Explorer's Statistics picks what each layer shows: mean, sigma, min / max, median, Cp / Cpk and N.
- **Lot Summary** columns resize: drag a heading's right edge, double-click it to fit.

### Changed
- **Check for a new version** runs each time the app opens and stays silent offline; set it to **Check now** only in Settings, Updates. The version beside the app's name shines with a dot while a newer one is out.
- **Histograms and bars** of separate files compare in % of each, of one population (sites, bins) by count; the **%** / **Count** switch in the card header overrides it.
- **Labels** sit beside their controls.
- **Build the lot result** is offered only for a group with two runs or more that the recipe can combine.
- **Chipper** stays with no files open and says how to open some.

## v0.4.2: Compare, Part Trace and panes (2026-11-18)

### Added
- **Chart settings** on every chart card in Test explorer and Compare: bin size, 2D or 3D and depth, lines, opacity and axis range, in one button on the chart.
- **Enter opens a test**: type a test number or name in the test search and press Enter; with no exact match the nearest test opens.
- **Resizable panes**: drag the edge of the test list or the statistics, or minimize either to a strip.
- **Part jumps**: right-click a part on Test explorer, Compare, Part Trace or Part trail and choose **Show this part in** to open it on another page, marked.
- **Part Trace filters**: a filter per run (pass, fail, not tested or a hard bin), for example only the rejects of Run 2.
- **Add to compare** on a file's right-click menu.
- **Files grouping**: a file opened on its own joins the group of its lot ID, or of the file it shares the most part texts with; a merge makes a group of the merged dataset and its files.
- **Hard bins picker** in Lot summary for the bins not retested.
- **Check for a new version** (Settings, Updates): when you click Check now, or once a day by itself. Off by default; only the public releases page is asked.

### Changed
- **Compare** sits under Test explorer and works like it: tests on the left, one test's four charts with a layer per file or group, and the files or groups listed down the right with their statistics. With two Files groups or more it compares the groups, otherwise every file; a choice in Files takes over until **Back to automatic**.
- **Part Trace** (was Trace) traces the files Compare compares. The parts table has a column per run (Run 1, Run 2... with the file on hover) showing the hard bin; the failing tests are on hover and in the right-click menu.
- **Banner**: only the page title and, read only, the dataset, the parts and the filter. The part filter, the parts choice, Search and Help are at the top of the side panel, with icons when it is collapsed. Rename a dataset from its right-click menu.
- **Kill & catch**: the earlier run is the kill run and the later run the catch run; they start on the earliest and the latest file by test time.
- **Experimental**: Correlation, ANOVA, Abnormal parts, Machine learning and Marker search moved there.
- **Lot summary**: colour grades only pass 1 and the final result; later passes are faded and runs left out are grey. Bins not retested default to H2, H5 and H6.
- **Lines** between points are Show or Hide; until you pick, a trajectory has them and a trend does not.
- **Expand** fills the space between the test list and the statistics, and stays expanded when you pick another test.

### Fixed
- Chart cards overlapped after switching 2D and 3D, or lines on and off.

## v0.4.1: Compare, marks and lot recipe (2026-11-18)

### Added
- **Compare for many**: Compare takes two to eight files or groups (a file with a filter, such as site = 3) and puts every test side by side against the first one: each one's mean, spread and fail rate, how far it moved, and a PARTIAL flag when a file lacks the test. The former Compare is now **Marker search** under Investigate.
- **Files selection**: Ctrl+click, Shift+click or **Select** picks several datasets; right-click the selection to compare, merge, group or close it. The banner names the active dataset instead of a picker.
- **Kill & catch** (Investigate, experimental): follows the parts a test killed in a later run back to an earlier run by wafer, X, Y or part text, and ranks the earlier tests that could have caught them, with the best one charted beside the kill test. When too few parts link, or no test stands out, the page says so.
- **Chart cards** in Test explorer and Compare: each chart has a type menu, **Expand** to fill the page (Escape restores it) and **More** (collapse, copy, save as PNG, reset zoom, copy the test's number or name).
- **Copy charts as images** to the clipboard, from the chart toolbar or a card's menu.
- **Lines between points** on trend and trajectory charts, with their width and opacity.
- **Filter by** in Test explorer: good or bad parts, some hard or soft bins (or all but them), some sites, some part IDs (or all but them), the first or the last test of each part, odd or even parts, parts inside or outside the shown test's limits, or a filter of your own, on top of the banner's filter. The filter language gains `first_try`, `last_try`, `odd` and `even`.
- **Marked parts** in Test explorer: right-click a trend or scatter point to mark its part. It is crossed on every chart of the test, and in every other open file it is in (found by wafer, X, Y and part text), until you unmark it. Statistics lists the marks with Undo, Find in files and Clear all.
- **Copy a test's number or name** from any test table (right-click a row) and from chart cards.
- **Lot recipe** (Settings): pick the MIR fields runs must share to be one lot, for example lot, program and the step name in OPER_FRQ. Lot summary and lot results follow it, and a Files group gets one lot result per set of matching runs.
- **Field names** (Settings): rename the MIR fields shown in Lot summary, the lot recipe and Lot details.
- **Lot summary columns**: pick the MIR fields beside each run, now including the step name (OPER_FRQ) and the engineering ID.

### Changed
- **Engineering runs** (MODE_COD E) are left out of Lot summary's final result and of lot results unless you change their row.
- **Test explorer**: Layers by is now **Compare by**. The test you pick follows you to other files that have it.
- **3D** is for histograms only and is the default; the 2D/3D switch and a depth slider sit on each histogram.
- **Resource monitor**: its window shows a card per resource with a usage bar and the last two minutes.
- **Investigate pages** are marked experimental.
- **Chipper** (experimental) wears pixel sunglasses, a handlebar moustache and a chin beard.

### Fixed
- 3D line charts failed to draw, and three-digit colours were misread.

## v0.4.0: Fantastic (2026-11-18)

Codename **Fantastic**. A beta for early users; free for everyone.

### Added
- **Help**: the manual is built in. **Help** at the bottom of the side bar, **?** in the banner or F1 opens the section of the page on screen; its search box finds a word in every chapter, Ctrl+K lists its sections, and it links to this project's releases and issues.
- **Themes**: Workaholic (the new first-start theme) and Struggling, plus six experimental ones: Chill, Industry, Cybergeek (dot matrix, neon and glow), Classy (frosted glass and metal), Retronerd (pastel pop and 8-bit shadows) and Noir (greyscale).
- **Look settings** (Settings, Look): fonts for text and headings (a Nerd font, Cypher Sans, the dot-matrix Cypher Dot or Cascadia Mono), accent colour, glow, glass, corner radius, background texture and chart effects; chart colours as a set or one by one; gradients for heat maps and tables; and the thresholds that colour Cpk, yield and bin cells, with a "rule colours only" mode.
- **Lot details** on Home: set the lot, test step, program, CMOD and mode the app reads for a file, so a file with a missing or wrong MIR joins its lot. The STDF file is not changed.
- **Lot results**: a Files group of runs of one lot, step, flow and program with CMOD T, C, F or R gets the lot's final result as one more dataset, counted as Lot summary counts it.
- **Right-click menus** across the app: open files, switch dataset, go to any page, search, the theme; on a chart, reset zoom and save as PNG.
- **File groups**: datasets from one folder are grouped in Files; drag one onto another to group them, and rename, merge or close a group from its menu.
- **Chipper** (experimental): the helper now has a face that follows the pointer, shows what the app is doing, and mixes tips and sections of the manual in with facts about the data.
- **Resizable side bar and side panel**: drag their inner edge; the widths are kept.

### Changed
- **New icon.**
- **Files pane**: each file shows a short details line (parts as `1.4K`, lot, CMOD, program, step) that shows less as the side bar narrows.
- **Site map**: the layout follows each file's own sites; a layout you set applies to that dataset while it is open, and is no longer saved for every file with the same number of sites.
- **Licence**: from 0.4.0 STDF Cypher is freeware, free to use (also commercially) and to share unchanged; see `LICENSE`. Earlier versions stay under the MIT License. The open-source components keep their own licences, listed in `THIRD-PARTY-NOTICES.md`.

### Fixed
- **Combining files** whose fixed test limits differ (for example two program revisions) kept only the first file's limits; each file's parts now keep their own.

## v0.3.22: Files, monitor and scan records (2026-11-17)

### Added
- **Files** in the side bar: the open files and up to five recent ones, with a filter box; click one to switch to it.
- **Grouped side bar**: pages sit in groups that fold and stay as you left them. Shrunk to icons, the side bar shows one icon per group with a pop-out list of its pages.
- **Side panel** stays as a thin strip when hidden, with its own collapse button matching the side bar's.
- **Helper** (experimental): a dot-pattern character that follows the pointer, with a tip that changes every 10 seconds; a small one sits on the hidden side panel strip.
- **Resource monitor** in the status bar: CPU, memory, GPU and free disk, the app's own use and the whole PC's; hover for details. Settings can turn it off.
- **Scan records (STDF V4-2007.1)**: VUR, PSR, NMR, CNR, SSR, CDR and STR are read and shown in Records; STR filters by test number and appears in a part's record list.
- `synthetic-sample --profile tc --scan` writes scan records for testing.

### Changed
- Records with codes outside the standard are listed by code (for example `UNKNOWN 180/10`) instead of one UNKNOWN entry, and show their contents in hex.

## v0.3.21: New layout, side panel and search (2026-11-17)

### Added
- **New layout**: the top bar is gone. Pages are in a side bar with an icon each, and the arrow at its bottom shrinks it to icons only. Theme, light/dark and the **Experimental** box sit at the bottom of the side bar. A banner at the top names the page and holds the dataset, the population and the part filter. A status bar at the bottom lists the open files, parts, tests, size on disk, lots, steps and the filter in use.
- **Side panel** (button at the right of the banner): **Insights** lists ranked facts about the parts in scope, each from a fixed rule with its number (yield, top fail bin, most frequent first fail, a site or wafer at least 2 points under the rest, tests under Cpk 1.33), with a button to the page that shows more and *Filter to these*. **Scope** shows the dataset, population and filter, and the last ten filters to apply again.
- **Helper** (experimental, top of the side panel): tells one of those facts at a time (click it for the next) and answers a typed question about pages, tests and facts. Nothing leaves the PC.
- **Search** (Ctrl+K): pages and tabs, tests, recent filters and actions.
- **Experimental switch**: the Experimental box turns the experimental pages and the Helper on or off in one click; Settings, Experimental features, picks which ones it takes along. On by default.
- **New pages**: Site map, Part trail and Lot summary. Test explorer gains a 3D histogram and a normal probability plot.

### Fixed
- Settings, theme and side-bar state are kept by the app (`ui-state.json` beside its settings), so they survive a restart of the desktop app. Before, they could reset on every launch. Settings saved in the browser before move over on first start.

### Changed
- Every page is its own file, and Settings, Pages, can switch pages off. Old page addresses still open their page.

## v0.3.20: Label editor and Close all files (2026-11-12)

### Added
- **Label editor** (Settings, Labels): wafer, X, Y and the test label side by side. Each has one row to fill in (what goes before, between and after the numbers, or the test number and name), which writes the template under it; the template can also be typed freely. A check says what is wrong, and examples show the label and whether it reads back to the same die. Wafer, X and Y take any number of digits, X and Y also negative; with nothing between two numbers (`1118126`) X and Y are written as 3 digits. Clear a template to go back to the default.
- **Close all files** on Home: closes every dataset to start fresh. The files on disk are not changed.

### Fixed
- A label that would read back as another die is refused, e.g. a digit right next to a number (`{w}1{x}`).
- Both labels are saved together, so editing one quickly after the other no longer undoes it, and an invalid edit cancels a save still waiting.

## v0.3.19: One Trace page and trusted IDs (2026-11-12)

### Added
- **One Trace page.** The file list and ID checkboxes, run chips to drop runs in and out, **where the fails went** (click a box to list its parts), the followed test's value run by run, and the parts: per run pass / bin and the exact first and last failing test. Search finds part text, WXY, W,X,Y or a part ID in any run; click a part for its results in each run. CSV and the Excel report as before.
- **Most failed test first.** Charts of a test (Trace, Test explorer, Wafer maps, the Match dual view) open on the test most parts fail: the latest file when the files are one lot, else the highest fail rate.
- **Labels** in Settings: how wafer, X, Y and a test are written on every page, in reports and CSV, e.g. `W1_X118_Y126`, `1-118-126`, `1118126`, `T#72199_NAME`, `72199::NAME`, or your own template. Forms that cannot be read back are refused.
- **Part datalog** searches the single WXY test's value.
- **Command line:** `part-trace` takes `--show`, `--wxy-format` and `--test-format`.

### Changed
- **Trusted IDs.** Only PTR wafer, X, Y and PRR part text link parts across files, and wafer, X, Y decides when they disagree. PRR X/Y, the single WXY test and part ID are optional columns that never link (different values show as `a / b`): a single WXY test proved unreliable. ID order: W,X,Y, part text, X/Y, WXY, part ID; saved settings take it once.
- An ID value on several parts of one file (a copied memory, raw X/Y without offsets) is not used to match in that file; those tests are found by their other ID and marked.
- **Retest trace** leaves the Trace page; its recovery analysis is under Experimental as **Retest recovery**.
- Numbers are never written in scientific notation (`24111146`, not `2.411e+7`).

### Fixed
- Parts merged through another file count once, and "Last test only" applies to them.
- The ID audit no longer depends on the label format.
- Files without a lot ID are not taken for one lot.

## v0.3.18: Trusted IDs, saves and UX cleanup (2026-11-12)

### Changed
- **Part trace: the trusted ID decides.** When IDs disagree, wafer, X, Y (read from the part's own memory) decides over WXY, and both over part text (read by a camera as the handler picks the part, so it can land on the wrong part).
  - Same W,X,Y, other part text: one part, with red ID cells and an ID check note giving the other part text.
  - Same part text, other W,X,Y: two parts, side by side.
  - A W,X,Y on several parts (e.g. X and Y without their offsets) decides nothing, and an all-zeros or all-ones W,X,Y (0, 255, 65535, -1) matches nothing.
- **Saving:** every save button asks where with the Windows save dialog (or folder picker) and saves at once, in the last folder used. No path box.
- **Part datalog** shows wafer, X, Y from tests as logged, `W24X111Y146`, without offsets.
- **Records:** one browser by record type; PRR opens as the part table or as raw fields. The part datalog is the other tab.
- **ID pickers:** each page keeps its own choice, and each ID shows how many parts of that file have it. Unit correlation pairs parts with the same pickers as Match parts (was its own part ID / wafer + X/Y choice).
- **Retest trace → Bad candidates** hands over its own candidates (`$rt_bad_candidate`, found over the whole chain) instead of finding them again; `$rt_marginal` is now `$rt_passed_later`.
- **Part scope:** every export uses the part filter and the population and says which parts it writes; raw records, the part datalog, Find a part and Edit & trim say they read the whole file.
- **One editor per setting:** die X/Y tests and offsets and the loadboard test in Settings (pages show the value with a link); file opening options on Home.
- **Find a part** uses the part datalog's search; click a match for its results, add it to the part datalog, or show it in another file side by side.
- **Match parts** (was Match & merge) opens Split with matched / unmatched filled in.
- Settings typed on Merge, split & export are kept when you switch tabs; Home shows a few next steps instead of a list of every page.

### Fixed
- A file dropped on the window is no longer opened twice, and its temporary copy is deleted when its dataset or the window closes (not a day later).

## v0.3.17: Multi-ID part trace and new layout (2026-11-12)

### Added
- **Part trace by several IDs at once.** The Part trace report lists every ID with a checkbox: PRR part text (ULT), the WXY test, wafer, X, Y from tests, then part ID, wafer + X/Y and X/Y. Part text, WXY and wafer, X, Y are ticked when the files have them; untick one to leave it out of matching and of the report.
  - A part is found by any ticked ID, so one fills the gaps of another: an engineering file without part text finds its parts in a production file by WXY or wafer, X, Y, and a part that failed before its WXY test is found by its part text.
  - Each ticked ID is a column of the report, filled from whichever file has it.
  - **IDs that disagree are never merged.** A test with the same part text but another WXY keeps its own row, right after the other, with red ID cells and an **ID check** note. The page warns before the report is written.
- **Overview split by site.** With more than one site, the bin bars show the % of each site's parts and the yield by wafer and file has one bar per site.
- **Find a part** on the Trace page: one part by its ID, in one file or two side by side.
- **Instrument alarms** in GDR or DTR records are decoded and tied to their parts; Overview lists them and the filter field `inst_alarm` selects those parts.

### Changed
- **Wafer, X and Y read as `W12X-2Y25`** instead of `12|-2|25`, since `|` reads as "or" in a filter. On the die basis the ID holds die X and Y. Typing `12, -2, 25` still finds the part.
- **Side bar:**
  - **Explore:** Overview, Test explorer, Wafer maps, Compare and **Trace** (Part trace report, Retest trace, Find a part).
  - **Investigate** (was Statistics): **Drift report** (was Qualification drift), Correlation, ANOVA, Abnormal parts, Machine learning.
  - **Data & files:** Records (part table, **part datalog**, record viewer) and **Edit, merge & export** (Edit & trim, Merge, split & export, Match & merge).
  - **Experimental:** Failure investigation, Bad candidates, Signature check.
  - Old page addresses open their tab.
- Placeholder IDs (all zeros…) keep a row of their own in the part trace instead of sharing one.
- Synthetic sample data is named as such (`synthetic-sample`, `synthetic_samples/`) and has a TC STDF profile.
- **Command line:** `part-trace` takes `--key` more than once (default: part text, `--wxy-test` and `--wxy-tests`) and `--subtract-offsets`.

## v0.3.16 (2026-11-06)

### Added
- **Endurance auto trim.** Leaves out loops so the sites reach the yield threshold. A loop is the k-th part of every site (one touchdown), and a loop left out goes for every site.
  - **Ends:** the loops at the start and end in which any site fails (an unstable start, a degraded end).
  - **Ends, then bad loops between:** also the failing loops between, the loop failing on the most sites still below the yield first, until every site reaches it.
  - The trim leaves out at most 20% of the window's loops by default (0 = no limit). A site that cannot reach the yield within that, such as a broken site, is dropped and the trim runs again without it, so it never decides what the other sites lose.
- **Save trimmed STDF.** The compared sites from their first to last compared loop, without the trimmed loops, as a new STDF. The source file is not changed.
- The Sites sheet and the page show the loops trimmed and the yield of the kept loops; the title lines and Summary sheet list the loops left out.
- **Command line:** `endurance` takes `--trim off|ends|any`, `--max-trim` and `--trimmed-stdf`.

## v0.3.15 (2026-11-06)

### Added
- **Qualification drift page.** Mean drift of every test on every site, `ABS(mean1 - mean2) / (USL - LSL)`, exported to Excel. Each site holds its own looped unit, so each site is its own trial. Drift above 5% is red, Cpk below 1.33 is yellow, and a comment column says why.
- **Endurance check (one file).** The first 25 loops of each site against its last 25. Clean mode skips failing loops (an unstable start, noisy loops) and compares the first and last 25 good loops; a site below 95% yield over the compared span is dropped. The trial window can skip warm-up loops and end after 1,000 loops or 90 minutes, so loops of a run left going too long are left out. A site short of the loop or time target is dropped. Sheets: Drift, Sites, Summary.
- **25x loop compare (old vs new file).** Each site takes its first or last 25 good loops from each file; a site without 25 good loops in both files (unstable or inactive) is dropped, so no removing sites or trimming parts by hand. Tests pair by number and name, else by number and pin. Units that differ only by an SI prefix (mV and V) are converted. Sheets: Mean drift, Sites, Unmatched tests, Summary.
- Both reports show N for each statistic, use the limits of the compared loops for tests whose limits change part by part, and keep test-site rows that have no values on one side.
- **Command line:** `endurance` and `loop-compare`.

## v0.3.14 (2026-11-04)

### Added
- **PTR tests as part IDs, in one order.** Every page that identifies parts now lists PRR part text (ULT), the WXY test (80149), the wafer + X + Y test combination (80100, 80101, 80102), then part ID, wafer + X/Y and X/Y. The first usable one is the default.
- **ID audit in Part trace.** Checks that part text, WXY and wafer, X, Y agree for the same part, in each file and across files: one part text with two WXYs, one WXY or W|X|Y on two part texts, or a WXY that is not its own W|X|Y. A missing value is not a problem, since a part can fail before those tests. The page warns, the part's cell is red in the report, and an **ID audit** sheet lists every test involved. Matching itself does not change.
- **Part trace offers the next ID** when the chosen one finds no shared parts. A file that does not log the chosen tests no longer stops the trace: its parts are left out and counted.
- **Warning for IDs above 16,777,216.** STDF stores PTR results as 32-bit floats, so such a code is rounded and different parts can share it.
- **Command line:** `part-trace` takes `--wxy-test`, `--wxy-tests` and `--offset-tests`.

### Changed
- **Settings:** Part identification is one ordered list with ↑ ↓ and the test numbers in it. Die coordinates and other trace fields have their own sections. A default you saved before stays first.

## v0.3.13 (2026-11-04)

### Added
- **Part trace** (under Investigate): each part's history across STDF files, exported to Excel. One row per part, by part text or another ID, and one group of columns per file: part ID, hard bin, site, first and last failing test. Failing bins are red, and a Summary sheet lists each file with its lot, tester and counts.
- **Shared parts are detected.** Open files that hold the same parts are ticked for you, and Home offers the page. Files can be in any order and from any lot: a part shows in every file that holds it and the other columns stay blank. Sort the files and rename them for the report.
- **Same part twice in one file:** you get a warning, and each extra test takes one more row. For intended repeats, such as an engineering file, tick **Last test only** for that file to keep each part's last test.
- **Command line:** `stdf-cypher part-trace FILES -o trace.xlsx [--key part_txt] [--names A,B] [--last-only all|1,3]`.

## v0.3.12 (2026-11-03)

### Fixed
- **Edit & trim: quota is per site.** The number you enter is the number of good parts taken from each ticked site, in file order. In 0.3.11 it was one total spread over the sites, which was wrong. A site with fewer good parts than the number gives all it has, and the prompt asks whether to drop it (yes or no).
- The quota's wording now says per site.

## v0.3.11 (2026-11-03)

### New
- **Edit & trim: quota pick.** Choose N good parts and they are spread evenly over the sites you tick, taken in file order. Each site's allocation is shown before you apply it. A site with fewer good parts than its share asks whether to drop it (yes or no). With no, the site keeps the parts it has.
- **Edit & trim: one selection.** The selection is shown at the top, with its good, bad and cut-off counts. Three ways to pick (by numbers, by rules, quota) preview their parts before one operation applies them: replace, add to, or take out of the selection. Sites are ticked in the yield table, and the rules and the quota use them.
- **Save with an arrow.** Save only, or Save and open in the app. Merge and extract use the same save button.

### Changed
- Opening files from Home keeps you on Home, so you choose the page yourself.
- Edit & trim: the search only finds parts and no longer changes the selection. The result label reads "all results (incl. cut off and unknown)".

### Notes
- The quota takes parts in file order within each site. Tell us if you want a spread across the file instead.

## v0.3.10 (2026-11-03)

### New
- **Touchdown and loop (experiment, off by default).** Switch it on under Settings, Experiments.
  - **Touchdown:** the parts tested together. Found from the PIR runs of the file when it has them, otherwise from the site order and the test times (the parts of a touchdown finish together). The numbering starts at 1, or at 0 if you set it so.
  - **Loop:** how often the same part ID (or part text) has come up before in the file, e.g. one DUT set tested again on every loop. Choose which one counts, or none.
  - **Records** shows a touchdown summary (sites, parts, good, bad, median test time, loops) and Touchdown and Loop columns.
  - **Edit & trim** shows the same columns and can select by touchdown.
- **Edit & trim: yield by site.** Each site's good, bad and yield, with a Select and an Only this site button. A site more than 10 points below the file's yield is flagged. The file's total is shown underneath.
- **Edit & trim: select by result, site and touchdown.** Good only, bad only or both; any sites ticked (none ticked = all); touchdowns as numbers and ranges (`3-5,9`). The conditions combine.
- **Dummy touchdown file.** `stdf-cypher sample demo.stdf --touchdowns 30 --sites 8` writes a file with the same DUT set on every loop, a weak site 3 and touchdown structure, for trying the experiment without a real file. Add `--no-pir-runs` to test the fallback that has no PIR runs.

### Notes
- The touchdown estimate is not validated on real tester files. The dummy file is the only test data: on it the estimate matched every planted touchdown, with and without PIR runs. Check it against your own records before relying on it.
- Records and Edit & trim show the experiment only while it is switched on.

## v0.3.9 (2026-11-03)

### New
- **Edit & trim.** Keep or remove parts of a file and save the result as a new STDF. The file you opened is not changed.
  - Pick parts by part ID or row number, with ranges and lists such as `1-3,5,2000-2012`, by a filter, or any mix.
  - The dashboard lists every part of the file: click, Ctrl+click and Shift+click pick parts. A summary says how many parts will be written, how many are good and where the part IDs will run.
  - Part IDs stay as they are, or are backfilled to run 1…N.
  - The output is `.stdf`, or `.stdf.gz` when the name ends in `.gz`. It is written to a temporary file and moved into place when complete.
- **CLI:** `stdf-cypher trim FILE --keep 1-3,5 --renumber -o out.stdf`. Use `--remove` instead of `--keep` to drop the listed parts, `-f` to add the parts a filter matches, and `--by row` to count rows instead of part IDs.

### Fixed
- Split: datalog (GDR and DTR records) follows the part before it. The notes of a part that is not written no longer appear in the other outputs.
- Split: a part cut off before its PRR at the end of a file is kept, instead of being dropped.

### Notes
- Bin and pass/fail summaries are regenerated for the parts written. TSR (test synopsis) records are still not written by split or trim.

## v0.3.8 (2026-10-29)

### New
- **Parallel reading.** One file is read on several cores. Records are built in chunks and merged in file order, so the result is the same as a one-thread read. Set the threads with `--threads`, `STDF_CYPHER_THREADS` or Settings > Opening files (0 = one per core).
- **More inputs.** `.bz2` and `.zip` files are read as well as `.gz`. A zip holds one STDF file, and each entry is checked against its CRC-32 and size.
- **xlsx export.** `stdf-cypher xlsx FILE -o out.xlsx` writes every record to an Excel workbook, one sheet per record kind. Sheets continue past 1,048,575 rows.
- **Test list.** Cpk is amber below 1.33 and red below 1.00, and tests with failing parts are shown in red.
- **Box select.** On any chart, the box select lists the parts in the selection, with a CSV download.
- **Limits and datalog.** A PTR whose own limits differ from the test's keeps them per part, and the trend draws them as per-part limit lines. GDR and DTR records are kept with the part they follow and listed in the Overview.
- **Retest trace.** Each trace test has a trace box: untick a test the program does not log. The WXY test is checked against the raw wafer, X and Y, or against die X and Y when set to die.
- **Incomplete files.** A file cut off inside a part keeps that part with its results and no bin or verdict. The Overview shows a Cut off count, and the CLI prints a warning.

### Notes
- The dashboard answers only its own address and page, with a token made at each launch. `serve --host <address>` lets another PC open it.
- Settings saved before this version move a WXY test of `500` to `80149` once.

## v0.3.7 (2026-10-27)

### New
- **Retest trace: ID audit**. WXY and part text should each belong to one part; the audit finds where they don't.
  - **Within a run:** one WXY on parts with different part texts (e.g. a corrupt EEPROM reading all zeros), one part text on parts with different WXYs (a 2D code misread or copied), and placeholder values (all zeros, all ones, one character repeated).
  - **Between runs:** **link changed** (found by WXY, but with another part text than before: camera out of sync or a wrong sort), **key conflict** (its part text is on a row with another WXY, not joined) and **ambiguous** (its own ID is on several parts there, so it is not matched rather than guessed).
  - Shared and placeholder values are kept out of matching in the runs they are found in when the other ID can match instead, so they never merge different parts. Before, 20 parts with WXY 0 would collapse into one.
  - A part keeps its first IDs; a changed part text is flagged, not taken over.
- **How to see it:**
  - An **ID audit** section with counts, a chart of problems per run and a table of them; click a row to highlight its part.
  - An **ID check** column in the parts table, and the part set `$rt_id_issue` in every run.
  - An **ID trail** for the highlighted part: its WXY and part text in every run, how it was found (start, key, link, not joined), bad values struck through and changed ones marked.
- The audit needs a link (**Then link by**) to compare the two IDs; without one, only placeholder values are found.

## v0.3.6 (2026-10-27)

### New
- **Retest trace: Then link by** (default part text): a second ID that keeps following a part where its key is missing.
  - Example: WXY is logged in runs 1 and 2, but the part fails before the WXY test in runs 3 and 4. It is now still found in runs 3 and 4 by the part text it had in the last run it was found in.
  - The link never joins two rows whose keys are both present and different, and never takes a row another part matched by key.
  - A run whose file has no WXY test at all no longer stops the trace; that run is matched by the link alone.
  - Run-1 parts without a WXY are traced by part text and pick up their WXY from a later run.
  - **Matched by** shows how many parts the link found, and the parts table has a **Linked in** column (e.g. `R3, R4`).
  - Pick **nothing (key only)** to trace by the key alone, as before.

## v0.3.5 (2026-10-23)

### New
- **Settings > Part identification and trace**: one section for everything that identifies or traces a part.
  - **Part trace**: wafer, X, Y and X/Y offset tests (for wafer reconstruction), plus a single **WXY** test (wafer, X and Y in one result).
  - **Other trace**: test program revision, loadboard, and any **other IDs** you add (name + test).
  - **Ignore the identification tests in analytics**: one checkbox keeps all of these out of marker rankings, signatures and first-fail picks. It replaces the "Leave out tests" boxes in Settings, Compare, Bad candidates, Signature check, Failure investigation and Retest trace; tests from your old list carry over as other IDs.
  - PRR part ID, part text, X/Y and wafer are always available for tracing.
- **Retest trace**:
  - Clicking a part on a chart highlights it and narrows the parts table to it, without opening the trace or scrolling away. **Trace this part** opens the trace when you want it; clicking a row in the table still traces as before.
  - **Find part** above the flow and trajectory charts does the same from typed text: part key, part text, part ID, WXY, other IDs, or wafer|X|Y (e.g. `1|-7|-10` or `1 -7 -10`). Several matches are listed to pick from.
  - A **trace card** shows the highlighted part's trace fields; pick which ones with **Fields** (e.g. part text and WXY). The choice is remembered.
  - The parts table search matches the same trace fields.

## v0.3.4 (2026-10-22)

### Improved
- **Retest trace**:
  - Click any line or point on the trajectory or run-to-run chart to highlight that part. It gets a thick line (or a ring), the other parts fade, its row is selected in the parts table and its trace opens. Click it again to clear it.
  - A bar above the chart names the highlighted part with **× clear**.
  - **↺ Reset view** clears the highlight, the trace, the table search and every chart zoom.
- **Every view with a clickable table** (Compare, Abnormal parts, Records, Match & trace, Bad candidates, Correlation): click the selected row again, or use **× Clear selection**, to close what it opened.
- Part detail and trace panels have a **× Close** button.

## v0.3.3 (2026-10-22)

### New
- **Merge** (on *Match, merge & trace* and *Merge, split & export*): open files of the same lot and test step are offered for merging. Any parts they share are reported but don't block the merge. Set the file order, and optionally renumber part IDs so each file continues from the previous file's last ID. Then combine them in the app or save one merged STDF.
- **Part datalog**: find parts by part ID, X/Y, part text or die X/Y read from tests. Live top-3 matches add parts and tests in one click, and you can paste a list. Give each part a mark (the label on the physical unit) and reorder the list. Save as readable text or CSV; tests a file lacks print as N/A.
- **Settings** page: file order, retest handling, part identity, tests left out of rankings, loadboard test, the tests that hold die X/Y, chart defaults and theme.
- **Charts**: a bin-size slider on every histogram. Test explorer shows the box plot under the histogram on one axis, and Compare adds box plots of the top tests, A and B side by side.
- **Themes**: Default, Industry, Office and Work, each in light and dark.

### Improved
- The side menu is grouped (Explore, Investigate, Statistics, Data & files), the home page lists every view, and the test list is wider.
- Saving recent files from several windows at once no longer loses the list.

## v0.3.2 (2026-10-22)

### New
- **Retest trace**: follow parts through a chain of up to 8 runs and more, covering reject retests and retests of good parts.
  - Each part's site is shown in every run and in the hover hints.
  - **Pass/fail by test site** summary per run, with a chi-square p-value.
  - Parts that pass the traced test but fail another test or carry an alarm show in yellow.
  - **Bad candidates from the retests of good parts**, with an inline candidate-test ranking and a jump to Bad candidates.
- **Signature check** and **Failure investigation** pages.
- **Test explorer**: tick or untick groups in *Statistics by group* to show or hide them on the charts.
- **Open folders**: drop a folder, drop it on the exe, or use *Open folder…*. Only STDF files are loaded. Opened files sort by test start time or file name (a setting on the home page).
- **Several windows**: every launch of the exe is its own instance with its own files. Recent files are shared safely between windows.
- Sample generator: `--extra-test`, repeatable `--band-test` and `--latent-test`.

### Fixed
- `serve` picks a free port when 8765 is taken.
- Retest trace flow chart no longer shows "undefined" nodes.

## v0.3.1 (2026-10-21)

## What's new in 0.3.1

- **Bad candidates** view: match the bad parts of file 2 (optionally only those failing one test) to the good parts of file 1 by part text, and mark them as `$bad_candidate` in file 1 without splitting anything. It profiles them against the other good parts with:
  - a plain-language summary
  - the focus-test ranking, with charts
  - outlier indicators (robust z, PAT, NNR, Mahalanobis, Isolation Forest, ±3σ count)
  - common factors (site, wafer, wafer zone, stepping-field position, bins, lot, alarms)
  - a stacked candidate-rate wafer map
  - a per-candidate list
- Marker ranking adds **PAT** and **ANOVA** (p, η²), and can leave out identity tests (e.g. `500, 80100-80104`). The Compare tab has a "Leave out tests" field.
- Compare and Bad candidates histograms switch between **% of group** and **counts**.
- Hover notes on every method column, plus a "Methods and how the score is calculated" panel.

## Install

## v0.3.0 (2026-10-21)

Windows x64 build of commit 1d94117. Download `stdf-cypher-0.3.0-windows-x64.zip`, extract it anywhere and double-click `stdf-cypher.exe` (no installer, no admin rights).

New:
- **Marker candidates** in Compare: every test ranked immediately (separation/AUC, ±3σ tails, random forest weighted by model skill; with the same units in a second file also drift, residual and correlation break). Top-10 lists, top-candidate overlays, CSV.
- **Match & trace**: quick filters for good/bad/bin-1 parts failing a test, *Find marker tests*, matched/unmatched datasets → Compare.
- **Filters**: `fail(1013)`, `first_fail = 1013`, `n_fails`.
- **Wafer maps from logged tests** with offsets: defaults 80100–80104, add/subtract offset, flip X/Y.

SHA-256 of the zip in `stdf-cypher-0.3.0-windows-x64.zip.sha256`.

## v0.2.0 (2026-10-21)

Windows x64 build of commit 7f9eb02. Download `stdf-cypher.exe`, copy it anywhere and double-click it (no installer, no admin rights).

Highlights: Records view (part table + raw record viewer), Match & trace across two files (PART_TXT, part ID, X/Y or datalogged PTR keys; part sets, dual charts, unit trace, matched/unmatched split), split by PTR value or part list, dataset rename, good-parts population, axis range / colouring / 2D-3D / opacity chart options, wafer maps rebuilt from logged wafer/X/Y tests.

SHA-256 in `stdf-cypher.exe.sha256`.

