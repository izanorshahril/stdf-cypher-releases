# Pages

Pages use the dataset, population (all parts or good parts only) and part filter at the top of the side panel where they apply.
Raw records, the Datalog, Find a part and File Tools, edit work on the whole file.

A page or tab has its own address, such as `#data/trim`, and old addresses such as `#parttrace` still open their page.
Use Settings, Pages to hide a page in the **Pages** section in Workspace or the side bar in Classic.

## General

### Home

Home opens files (dialog, drag and drop or recent files) and lists the open datasets, each with **Analyse**, **Rename** and **Close**.
**Close all files** starts fresh; the files on disk are not changed.
With nothing open, choose **Open files** or **Open folder**, or drop files and folders anywhere in the window.
The side bar starts collapsed and expands when the first file opens unless you have chosen to expand or collapse it yourself.
**Opening options** controls file order, retest handling and combining files.
The button says **Changed** when any choice differs from the defaults.
By default files open separately, in test start order (file time if missing), with every retest kept.
Choose file name or as given for the order, keep only the first or last test of each part, or combine the files you open into one dataset.
Each dataset card has **Edit**, for the lot, test step, program, CMOD and mode the app reads for its files (see [Files and datasets](03-files.md#lot-details)).
**Recent** appears when there is history and lists up to four available files, newest first.
Choose **Show all** for older files, folders, opening up to five recent files together, removing individual entries and **Clear recent**.
Choose **Show** to see missing entries or **Clean up** to forget only those entries after confirmation.
Neither action changes files on disk.
When files are open, expand **Start by task** for links to analyse a file, compare files, check a retest, make a report or use tools.
Opening files from Home keeps you on Home.

**Saved sessions** on Home (and **Save session…** / **Open session…** in the File pane and right-click menu) stores a named comparison setup in `ui-state.json` beside the app's settings, without storing part values.
A session records the open files (path, size and modified time), their order, groups, Compare reference, active file, part filter, scope, user lot details, page, tab and per-page choices.
Opening a session previews found, changed and missing files before opening anything or closing currently open files, lets you point missing files to a new folder, and drops and lists any filter or choice whose file or test is no longer present.
If you close open files, restore reloads files whose size or modification time changed since opening.
If you keep them, the summary names any stale readings it reused.
ZIP member names are case-sensitive.
Restore rebuilds the active lot result from its runs and saved recipe or names the fallback file.
The active dataset's filter parser checks file indices and test references.
A damaged settings file is copied to `ui-state.json.bad-<time>` before starting fresh.
If the file cannot be read or backed up, saving stops.
Sessions can be renamed or deleted with undo; newer-version or damaged records are refused with a reason and left as they are.

### Help

This manual.
The list on the left opens a chapter; the search box finds a word in every chapter.
Press F1 or click **?** beside the app name for help on the current page.
Under the chapters, the project, release and problem-reporting links open in your browser.

### Settings

Shared settings kept on this PC, one editor for each (see [Settings](07-settings.md)).

### Chipper

Select **Open full page** in Chipper’s side-panel widget to use a wider Ask box and read longer answers.
Chipper shows the same question, answer and **Undo** in both views.
Chipper remembers the conversation, so a follow-up such as “and site 3?” works.
Ask it how a value or a limit is calculated: when lookups are on, it reads this manual and answers with the app's own formula ([How values are calculated](10-calculations.md)).
To ask about a picture, paste it into the Ask box or select the picture button beside it.
**Picture attached** and a small copy confirm that Chipper has it, and **×** takes it out again.
It goes with the next question only, and the answer then says **Sent with a picture**.
**Earlier questions** lists the last 50 questions and answers; click a question to put it back in the box.
**New conversation** forgets them, so the next question starts without them.
The conversation is kept in memory only: it is never saved, each window has its own, and closing or reloading the window ends it.
**Back** returns to the page you opened Chipper from.
Every page that uses one shows its value with a link back here.

## Overview

### Dashboard

All open files at a glance, made from their data: the key numbers, the hard bins, yield by site (soft bins with one site), the tests that fail the most parts, yield by wafer, file and lot when there are several, and histograms of the two tests that fail most (the identity tests of Settings left out).
The dashboard counts each source once, using Auto lot results first, then datasets made with **Merge into one dataset**, then the remaining files.
File layers follow the order of the Files list.
Tests match across files by test number and name, and a test missing from a file contributes no parts from that file.
**Site map** shows the Site page values in the same layout across the open files.
Choose the value in the heading, then the test or bin if needed.
Use the gear and **Edit layout** to arrange the sites.
Use **+** for sparklines on a common scale by start date when there are at least three days and room to draw them.
Click a site or use Tab, arrow keys and Enter to select it.
Ctrl adds to the selection and a second click clears it.
An empty site has no parts in the selection.

**Volume map** sizes tiles by the part count and colours them by the Yield rule.
Final results count under the first run of a retested lot.
Choose the fields in **Parts by Tester then Product**, or remove the second field for one level.
Each level shows up to 24 tiles including **Other** when needed.
Hover for the full label, parts and yield, or click to select that field.

Choose **Edit groups…** in the bin picker, select hard or soft bins, name a group, tick its bins and save.
A bin belongs to at most one group of its type.
Choose an existing group to rename or delete it, and use Undo to restore it.
The bin chart, **Rejects by bin** and bin table offer groups once defined.
Ungrouped bins stay separate.
Selecting a group selects its bins.
Saved dashboards carry their own groups.

**Hard-bin wafer map** shows one wafer at a time with the same coordinates as the Wafer page.
Choose the wafer in the card heading.
On a bin pareto, **All** and **Fails** in the chart's header show every bin or leave the pass bins out, so the fails stand out.
It changes only that chart: no data is filtered, and percentages stay of all parts.
In the Workspace layout the main chart is the largest, a strip above adds charts, and **Add** makes more dashboards (see [The window](02-layout.md#workspace-and-classic)).
Widgets sit on a 24-column snap grid at 760 px and wider, and stack into 1 column under 760 px without changing the saved layout.
Drag any widget by its header grip to move it, or drag its bottom-right corner handle to resize it down to its kind's minimum size.
Small widgets show a simpler chart without axis titles, legend or plot toolbar, and wrap key numbers across rows.
Dropping a widget more than 65% over another widget of the same size swaps their places; otherwise overlapped widgets push down and float up to remove gaps.
With the keyboard, focus a widget's grip, press **Space** to grab it, use the arrow keys to move one cell, hold **Shift** with the arrow keys to resize, press **Enter** to drop, or press **Escape** to put it back.
Every move or resize saves immediately and shows an **Undo** toast.
Under 760 px, moving and resizing are off and the grips and corner handles are hidden.
Use **Add widget** to open the gallery, or point at an empty grid spot and choose **Add here**.
Browse by question or family, or search for a widget.
Each tile names the visual it draws (Bar, Line, Scatter, Histogram, Table, Card and so on), and the type picker adds it to a name that does not already say it, such as **Trend (Scatter)**.
Recommendations describe the loaded data and stay the same while you slice; the preview shows the current slice.
Tiles that need a different data shape show the reason they are unavailable.
Choose **Add now** to use the defaults, or **Configure & add** to set the title, fields, and Small, Default, or Full width size.
In the gallery, press **/** for search, use the arrow keys to move between tiles, press **Enter** to configure, **Ctrl**+**Enter** to add, or **Escape** to close.
Use **Reset to automatic** to drop your saved layout.
The dashboard holds up to 24 widgets, including hidden widgets, notes, and section headers.
Each widget has a header with a grip and a **More** menu.
Chart cards with choices read like a sentence in their header, such as **Yield First and final Line by Start date, compare by Program** or **Hard bins Pareto Bar**.
Select any underlined word in the sentence to open its picker, use the arrow keys, **Home**, **End** or typing to choose an option, press **Enter** to apply, or press **Escape** to close and return focus.
Each picker shows how many values a field has, greys out choices that cannot be used with a short reason, adds a search box for long lists, and offers **Apply to all cards** to update every compatible card in one undo step.
Use **+** at the end of the sentence to add options that fit the card, such as **Compare by**, **Total parts**, **Rejects by bin**, **Overlay tests** or **Swap X and Y**, and **×** beside an added word to remove it.
In a narrow card, secondary words collapse into a **+N** menu and the gear and expand buttons move under **More**.
A custom title you type appears as a small line above the sentence; PNG exports, reports, printing and screen readers use the plain-text caption of the sentence.
Drag a card by its grip or empty header space; clicking a word never starts a drag.
From **More** you can select **Open full page** to jump to that view's dedicated page (carrying any active dashboard slice to the app-wide part filter), **Minimise** (or **Restore**) to collapse the widget to its title strip while keeping its saved height, **Hide** to move it out of the grid, or **Remove** to delete it with an **Undo** toast.
Hidden widgets appear in the **Hidden (N)** button in the bar, where you can restore any widget or show all hidden widgets.
Select the first word of a chart sentence to switch to another available figure, and use the gear button for chart settings such as 2D/3D, count/percent and axis range.
**Simulated test** shows a delta, a match, a formula or new limits from [Simulate](#simulate).
In a histogram, box plot, trend, CDF or probability plot, select the test name in the sentence to search by test number or name.
Use **Failing**, **Low Cpk** or **Same units** to narrow the results.
Add a test chart directly from the gallery to start on the focused test, the top failing test if there is no focus, or the first test if there are no failures.
Add **Yield** or **Bins** and select the axis word in the sentence to change the horizontal axis.
Choose lot, site, wafer, file, start date, step, program, tester, loadboard or part order.
When grouping by start date, the same picker offers **Start date** (each run), **Day**, **Week** (starting Monday), **Month** and **Quarter**, pooling counts across runs in each period.
Runs without a start time appear under **Unknown** at the end.
The menu keeps your current choice and offers other axes that vary in the selected data.
Select the style word to switch between **Bar**, **Line** and, for **Bins** over an axis, stacked **Area**.
Start date and part order start as lines, and the other views start as bars.
Start date places each run in time order.
For final yield, a retest group counts under its first run (and that first run's period), even if another tester ran the retest.
Click a file, start date, period or tester on a first or final yield chart to select the complete set of files behind that point.
Lines by lot, step, program, tester or loadboard follow the earliest start in each group.
Click a bar or point to select its category where a slicer is available.
Changes are saved with the dashboard and support **Undo**.

On **Yield**, choose **Every run** to count every part record in the selection.
**First pass**, **Final** and **First and final** use the same runs and exclusions as the number cards.
A missing first pass leaves a gap.
If a retest cannot be assigned to the original site or wafer, or the loadboard varies by site within a run, grouping by that field shows **First pass !** with the reason in its tooltip.
On **Yield** by any axis other than part order, use **+** to add **Total parts** (counting each part once by its first run) or **Rejects by bin** (the five largest failing hard bins and Other as stacked % of total parts, equal to 100 % minus yield).
Select the added bar word to place the bars **Behind** the lines or in a strip **Below** the plot, or to split **Total parts** by another field.
Comparison panels share a single strip below the plots so the total appears once per category.
Quick switches appear beside the heading when they fit.
Use the sliders button, **⋯** then **Quick controls**, or press **Q** with the card focused to reach all switches.
Hovering a category on a combo chart shows the yield, parts or rejects, and the up-to-three bins that changed most against the previous category.
Hovering a legend entry or stack segment dims the other series without redrawing the chart.
On **Bins**, choose **Hard bins** or **Soft bins** and select **Pareto** for ranked counts.
With a grouping axis, stacked bars, lines or areas show each of the five largest bins as a percentage of all parts in each group.

Use **Compare by** in the sentence (or **+** to add it) to split test charts, **Yield** and **Bins**.
Its picker offers **Overlay**, **Panels** (small multiples with shared axes, at most six, the rest pooled as Other) and, on **Yield** and **Bins**, **Difference from** a chosen baseline group (or the largest group) in percentage points.
Overlaid histograms draw as step outlines so overlapping groups stay readable, and when comparing **First and final** yield by a group, each group uses one colour with first pass solid and final dashed.
It offers fields that vary among the parts shown, including Run type, Environment, Step, Step name, Program, Tester, SDR equipment and trace fields.
Run type follows the Summary run settings and overrides, and a continuation counts with the run it continues: the first run or the retest before it.
Test charts use finite readings, and Test scatter uses paired readings.
A saved field with a single remaining value stays selected and is labelled **(one value)**.
On bin paretos and yield bars, each group gets a bar for the same bin or category, and the category itself is omitted from the menu.
Bin percentages use each group's part count, and a bar click selects its bin or category across all groups.
Yield trends compare lines at the same part-order windows, or at the same percentage through each file when several files are open.
With a Compare by field and a single file, a hard or soft bin trend shows one line per group for the most common bin in the current slice, named in its chart title.
With multiple files, **Part order** shows bin shares in windows within each file.
Turn on **Overlay** in a histogram, box plot or trend and pick two to six tests for one series per test on a shared scale.
The picker starts with **Same units** on, and overlays of tests with different units show a note below the chart title.
Compare by is disabled during an overlay, and chart selections filter the overlay to the selected parts.
**Test scatter** plots one dot per part with both readings and shows both tests' limits and Pearson r with the paired part count.
When limits vary across the included parts, the scatter shows the lowest and highest value of each limit.
When the view samples dots, its title gives the number shown and Pearson r still uses every paired reading.
Use the **X** and **Y** test pickers in the header, **Swap X and Y**, or **Compare by** to split the dots into groups.
A new scatter starts on the focused test and its strongest correlation partner when available, or the two highest-ranked failing numeric tests when available.
**Correlation matrix** shows signed Pearson r for up to 8, 12, 20 or 30 of the most variable numeric tests, with 12 as the default.
Hover over a cell for the test names and r, or click a cell to open a scatter for that pair or retarget an existing one.
Both widgets follow the Auto slicer and **Filter by**.
Selections from other dashboard charts filter these widgets when interactions are set to Highlight or Filter.
Right-click a point on a trend, probability plot or Test scatter and choose **Mark this part** to show it with a cross wherever it appears in dashboard charts.
Right-click the cross to unmark it.
**Bins** switches to a **Bin table** in the same slot, and the test Pareto switches to **Top failing tests**.
The **Pareto** view in **Bins** and the **Test pareto** show their top 15 entries as horizontal bars, the largest at the top.
Their chart settings offer **Show** (**Top 15** or **All**; the Test pareto lists up to 100 tests) and **Direction** (**Horizontal** or **Vertical**), kept for each chart.
The **Bin table** starts with the pass bin and lists failing bins by part count, with a bar for each bin's share of the selected parts.
Click a bin row to slice by it, or use **Ctrl**/**Cmd**+click to toggle it alongside other bins.
The **Test table** shows test number, name, N, mean, Cpk, fail %, and lower and upper limits.
Select a column heading to sort.
In a narrow widget the limits go first, then N and mean, so the test, name, Cpk and fail % stay in view; use **More columns** to show them all.
**Top failing tests** ranks up to ten tests by first failures and shows each test's yield loss as a share of the selected parts.
Click a row in either test table to save the focused test with an **Undo** toast.
Click the focused row again, or choose **Clear focus** from the Test table's **More** menu, to clear it.
Tables and slicer lists keep their scroll position when the dashboard redraws, and the selected row stays in view.
From a row's actions, choose **Filter the app to parts first failing this test** to apply the current slice and the first-failing test to the app filter.
Use **Follow focused test** in a test chart's **More** menu to link it to the focused test.
Test charts added while a test is focused follow it by default and show it in the picker.
Picking a different test stops the chart from following the focus.
The **Site × bin matrix** shows each site's yield and the shares of its parts in failing hard bins.
Click a failing-bin cell to slice by its site and hard bin together, keeping the other slice fields; click it again to clear that site and bin.
Use **Ctrl**/**Cmd**+click to add a cell's site and bin to the slice.
With more than eight sites, the widget shows a site map in site-number order.
Click a site to slice by it, or choose **Show matrix** to save the matrix view for that widget.
For a lot result, the tables and slicers count each die by its final result.
Use **Single number** to show a measure and, while the dashboard is sliced, its change from the unsliced baseline.
Its sparkline shows the measure by file when there are several files, or by wafer.
When the data has retests, final-result measures are shown by wafer, because each earlier run keeps only part of its parts in the final result.
**Number rows** shows first-pass yield, final yield, recovered parts, and the lowest site yield when a first run and its retest are both present.
A retest file on its own shows parts, yield, sites and files, as it has no first pass to recover parts from.
The number cards and the run slicer use the Lot Summary settings: matching fields, run types, included runs, and the bins and tests that are not retested.
A lot result keeps the settings it was built with.
The number cards cover one of three scopes, from the app filter and the slice together:
- All runs: every run of each retest group is in scope, and the cards show the original first-pass yield and the final result.
- First pass only: exactly the first-pass runs of each group are in scope.
  The cards show their first-pass yield, and the final figure counts only the parts these runs keep in the final result, labelled **Kept in final result**.
- Part of a group: any other set of runs, such as one retest.
  First-pass yield is left blank, and the final figure is again **Kept in final result**.
**Yield against goal** uses the Yield rule in Formatting unless you enter a goal, and shows the difference in percentage points.
The **Insight card** ranks findings for the current selection.
Open a finding's actions to slice to its parts or apply its clause to the app, focus its test, or open its page, as available.
Resize the card to reveal more findings.
Use a **Section header** to label related widgets; its grip and **More** menu appear on hover or keyboard focus.
The **Auto slicer**, between the toolbar and grid, shows varying fields in collapsible **Lot**, **Process**, **Equipment**, **Test**, **Part** and **Other** groups, each title on the line of its fields.
Its **Run type** and **CMOD** follow Summary: a run type corrected there, a run included or left out there, and the lot results built from the runs Summary puts in one lot (the hint beside **Auto slicer** says so).
**Fields** picks the fields it shows.
Tester type, Operator, Handler type, Load board ID, DIB ID, Sublot, Product, Step, Probe card ID, Contactor ID, Part ID and Test number start off, and **Default** restores that list.
A field with a selection stays shown while it is off.
A field appears when its values differ across open files, site groups or parts.
The equipment fields follow the head and site of each part, and MIR and SDR labels use the aliases in **Settings > Field names**.
Run type uses the configured rules and per-run overrides, and the MIR Mode has a slicer of its own when it varies.
The Test number choices count parts that logged each test.
Part slicers use the IDs and labels from **Settings > Part identification**.
Enable **Part ID (file index)** in **Fields** to slice by the PRR index.
The Other group uses enabled tests and their names from **Settings > Other trace fields**.
Each slicer chip opens a checklist popover with part counts, **All** and **None** buttons, and a search box when there are more than 12 values; use the arrow keys and **Space** to toggle options and **Escape** to close the popover.
Add a **Slicer list** or **Slicer chips** widget and choose a field that varies in the loaded data to put its slice controls on the grid.
With two or more files, **Run slicer** lists files by test start time and shows their run types and part counts.
On a lot result, a run's count is the parts it keeps in the final result, shown as **in final result**.
Click a run to select that file in the Auto slicer, or **Ctrl**/**Cmd**+click to add another run to the selection.
Saved File slices identify the original files when you reopen them in a different order.
Click a value to toggle it, use **Clear** to reset that field, and use the list's search box to find values.
A selected value that the other slice fields leave with no parts stays in the list, pressed, with a count of 0.
Parts with no value for the field (no wafer) are listed but cannot be sliced.
Slicer counts reflect the app filter and selections in the other slice fields.
Dashboard slicers are a dashboard-only layer ANDed with the app-wide part filter in the side panel, save immediately with an **Undo** toast, and show each tile's unsliced baseline beside the Key numbers.
Use **Filter by** in the Auto slicer to show good or bad parts, choose bins, sites, parts or retest positions, or enter a custom part filter.
The inside and outside limits choices use the focused test and appear when a test is focused.
They read that exact test or pin and exclude parts with no numeric reading.
Filter by applies to every widget and the slicer counts.
Starting the app clears Filter by, chart selections, slicer values, and focused tests while keeping the widget layout.
When the open files change, the Dashboard keeps selections whose targets still exist and shows a toast for any that it clears.
A chart whose own test is in none of the open files takes one of the tests most parts fail, also when the app starts again.
A dashboard you kept under a name keeps its tests; only the one on screen changes.
The other pages let go of a test or a filter in the same way, and the part filter is cleared when no part of any open file matches it.
Clear it from its chip alongside the slicer chips.
Remove individual slicer chips with **×**, or select **Clear all** to drop the dashboard slice.
Click a hard bin, soft bin, site, wafer, file or lot yield bar to select its parts within the current slice.
Each bin bar selects the bin number, name and pass flag shown for that definition.
Use **Ctrl**/**Cmd**+click to add or remove values from the same chart.
Click the sole selected bar again, press **Escape** while focused in the grid, or use **×** on the selection chip to clear it.
**Apply to the app** adds the dashboard slice, Filter by choice and chart selection to the app-wide part filter.
**Apply to the app** and **Open full page** switch to the dataset that holds the selected files when necessary.
Both actions are unavailable when a file slice spans several datasets or matches no open file.
If a redraw fails, the toolbar shows the error with **Retry** and the widgets are dimmed: they still show the last data drawn.
**Clicks** defaults to **Highlight**, which draws the selected parts over the faded totals in bars and histograms.
Widgets that cannot highlight filter to the selected parts.
Choose **Filter** to show only selected parts, or **Off** to disable clicks wherever the page default applies.
Slicers always filter the dashboard.
Open **Interactions** in the toolbar or a clickable widget's More menu to set how individual targets respond to a source chart.
The relationship diagram lists the clickable charts on the left and every widget on the right: a solid line filters, a dashed line highlights, and no line means the widget ignores that chart's clicks.
A thick line is a link you set; a thin one follows the page mode.
Point at a chart to see its lines and a one-line summary, click it to pick it, then click a widget on the right (or use its dropdown below) to choose Filter, Highlight, None or Page default.
**Reset** returns all targets for that source to the page default.
The **Fail Pareto** and **Linked test** sections appear below the grid when parts are selected.
Select a test in the Fail Pareto to view its histogram, trend, and box plot for the same parts.
With AI and app changes enabled, select **Ask Chipper** and describe a dashboard to generate, such as “Generate a dashboard with yield by site and a histogram of test 1000.”
Chipper replaces the layout with widgets from the catalog, and **Undo** restores the previous dashboard.
Once changed, the dashboard is yours and is used for every file; **Reset to automatic** drops it.
A widget the file cannot show (a test it lacks, yield by wafer with one wafer) is listed above the widgets.
**Copy spec** copies the dashboard as JSON, and **Paste spec…** uses one: the same spec `stdf-cypher ops run dashboard_view` draws (docs/dev/CLI.md).

### Summary

Every opened file as one run of its lot, in test order: good, bad, total and yield, the yield of each site and the parts in each hard or soft bin.
**Columns** picks the MIR and SDR fields shown beside them, in one list grouped as **Run**, **Equipment** and **Results**.
Mode, CMOD, environment, engineering ID, tester, station, program, rev, start and finish are shown by default, along with equipment fields that hold values.
**Settings > Field names** renames the MIR and SDR columns.
**Lot matching** ticks the fields runs must share to be one lot, the same setting as **Settings > Auto lot**; a change counts the lots again and rebuilds their lot results, and **Default** restores the app's fields.
**Values** switches every number column between % and Count; its hint says what each means.
Sites show yield % or good parts, bins their share of the run (the fail rate of a fail bin) or their parts, and tests the share of the run's parts that first failed them or the count of those parts.
**Bins** starts at Hard and can show soft bins or hide bin columns.
Hard and soft bin headers use HB and SB.
**Hide HB1 / SB1** is on at first and hides only bin 1.
**Sites** in Columns shows a column per site, on at first.
**Tests** in Columns stays off until you confirm the warning about wide tables, and is asked again on each visit.
**Download CSV** holds the columns and values shown, with each header naming its unit (% or a count).
**Download Excel** holds the same table as a workbook that keeps the colours: the rules of **Settings > Formatting** become Excel conditional formatting, so a value you change there is coloured again.
The colours are those of your theme on white cells; a later pass is faded and a run left out is grey, as on the page.
They belong to the cells, so filter the sheet rather than sort it.
Use **Jump to tests** on a lot to reveal its first test column.
The table and both downloads include only test numbers recorded as a first failure on a rejected part.
Each column counts the rejects whose first failing test had that number.

- The last row of a lot is its final result after the retests, with the first-pass yield.
- Runs are put in passes: pass 1 is the first run with its continuations, each retest of rejects starts the next pass, and a 100% retest starts the count over.
- A run's type comes from [Settings, Run type](07-settings.md#run-type) and can be changed per row.
- **Include** controls whether a run contributes to the result independently of its run type.
  Engineering runs (MODE_COD E) start unchecked.
  Choose a type for an unmapped run before it can contribute.
- Runs belong to one lot when they share the fields under Settings, **Auto lot**.
  By default these are Lot, Program and Environment.
- A bad part in a bin listed under **Bins not retested** (hard bins 2, 5 and 6 by default) is a final bad part from whichever pass.
  Select hard bins, soft bins, or both in **Bins not retested**.
  A bad part counts if either bin matches, even when only the other bin type is displayed.
  **Clear** removes all selected bins.
- Enter test numbers under **Tests not retested**, separated by commas or spaces, then select **Apply**.
  A reject is kept from any pass when its first failing test matches the list or either of its bins is listed.
  This applies to the summary and to built lot results even when test columns are hidden.
  Clear the input and apply to remove the test rule.
- Drag the right edge of a column's heading to change its width; double-click it to fit again. Widths are kept.
- Colour grades the yields and bad bins of pass 1 and of the final result. A later pass is faded, since its yield is not the lot's, and a run left out is grey.

Parts are counted, not matched between files (Part Trace matches them), and the part filter does not apply.
When failing parts of an earlier pass are left out without a retest result in a later pass, Summary, the lot result's note, Yield, Compare files and the general report warn that the final yield may read too high and link to **Bins not retested**.
When the runs share wafer + X/Y, die X/Y or part text, that warning counts missing parts by matching; otherwise it subtracts later-pass results from earlier dropped fails, which a retest file with extra parts can hide, and says which way was used.
Each later result can account for one earlier failure.
Repeated die positions within a pass make the match ambiguous, so the warning gives a lower bound.
Compare groups keep the missing count stored with each lot result.
The table downloads as CSV.

### Yield

The yield of the open file, and of the files you compare, on one page with a switch: **This file** or **Compare (N)**.
**Compare** is greyed out until two files are open and says how many entries it compares.
**Compare** opens by itself when the runs of a lot (a first pass and its retest) are open together; once you pick **This file** or **Compare**, the page keeps your pick until what is compared changes.
The side panel's part filter applies on both sides, and Compare remembers **Split by site** and hidden layers when you switch away.
Each side restores its scroll position when you return to the same results.

### Yield, this file

The file's facts (parts, yield, cut-off parts, tests, wafers, sites, retests, lot and program), one yield chart, the source files and the alarms.
With a part filter or **Good parts only**, the Parts tile shows a selected count and the Yield tile uses those parts and their passes.
When the part filter leaves no parts, Yield shows **no parts**.
The chart opens on **Yield trend**: the yield in consecutive windows of parts in test order.
A dataset of several files (a lot result, a merged file) has one line per file, each over its own parts, so a first pass and its retest are two lines.
Its picker has the other yield charts, **Yield by site**, **Yield by wafer** and **Yield by file**; the one you pick stays.
Yield by wafer and by file have their own **Compare by**.
The Source files table lists each file by name, with its lot, sublot, product, program, node, step, temperature and byte order.
When the Alarms page is on, a line says how many alarm records the file has, with **Open Alarms**; otherwise instrument alarms and the datalog records (GDR, DTR) are listed here with their parts.
The old address `#overview` opens this tab.

### Yield, compare files

The files, groups or lot results you compare, tagged D1, D2… for files, G1, G2… for groups, and L1, L2… for lot results as on Test, Compare; the first entry is the reference.
Choose them in Files (**Compare**, **Add to compare**) or on Test, Compare; the part filter of the side panel applies to every entry.
The switch moves to **Compare** by itself when a lot's first pass and its retest (a run whose CMOD is F, or with no CMOD a retest code, or set as a retest in Summary) are open together.
- **Layers**: one chip per entry in its chart colour; click it to hide or show the entry in the charts, ◎ to show it alone, ☆ to make it the reference. Hidden entries keep their tag and colour, and the tables still list them.
- **Yield trend** draws every run (file) behind the entries as its own line in its entry's colour.
  A retest is dotted.
  Its picker switches between **Yield per window** and **Cumulative yield**.
- **Yield against the reference**: each entry's yield as a bar, with how many points it is above or below the reference.
- **Split by site** (beside the layers, shared with Bin and Test): every entry per test site, tagged by entry and site (for example D1·S3 or G1·S3) in the legend, the hover and the tables.
  The trend uses each part's position in the whole run, so a site that finishes halfway through the run ends at 50%.
  When the files tested on more than one head, a site is its head and site, so site 3 of head 2 is H2S3 (D1·H2S3) and never mixed with site 3 of head 1.
  Up to 8 lines the trend draws them over each other; up to 6 entries and 16 sites it draws one small chart per site on the same axes, colour for the entry, and names the entries a site lacks; past that the trend shows the runs unsplit and **Yield by entry and site**, a grid with an entry per column and a site per row, has the sites.
  A **By site** table lists each entry at each site with its change from the reference at the same site.
- **Entries**: parts, pass, yield and the difference from the reference in points; an entry the part filter leaves empty shows "no parts", never 0%.
- **Runs**: each run's file, lot, step, kind of run, start time, parts and yield.
A Files group uses its lot result when one is available.
Otherwise a group of several runs is shown as **Counted as a lot**.
The totals add each lot's final parts using Lot Summary's matching fields, run types and non-retest settings.
The trend and Runs table show each run as it was tested.

### Bin

The bins of the open file, and of the files you compare, on one page with a switch: **This file** or **Compare (N)**.
**Compare** is greyed out until two files are open and says how many entries it compares.
**Compare** opens by itself when the runs of a lot (a first pass and its retest) are open together; once you pick **This file** or **Compare**, the page keeps your pick until what is compared changes.
The side panel's part filter applies on both sides, and Compare remembers **Split by site** and hidden layers when you switch away.
Each side restores its scroll position when you return to the same results.

### Bin, this file

The hard and soft bin Paretos, the Fail Pareto by test, the hard and soft bin trends, the stacked bin map, the Tests table and the bin tables.
On a single file, the hard and soft bin trends show rates in consecutive windows in part order; each shows up to five of the most frequent bins.
Use any chart card's picker to switch figures, or its width button to span both columns.
Each Pareto card has its own **Top**, **Compare by** and **Orientation**, starting at ten bars and horizontal.
The Fail Pareto defaults to first-fail yield loss as a share of all selected parts.
Choose **Fail contribution** under **Rate** for each test's share of rejects.
When comparing groups, rates use the selected parts or rejects in each group.
Use **Show** to switch among first-fail rejects, out-of-limit parts, recorded-fail parts and alarms.
The Tests table uses the Test (This file) layout and adds yield loss, fail contribution and out-of-limit counts.
Right-click a test in the chart or table and choose **Open on Test** to change pages.
Turn on **Drill-through** to select a bin and filter the Fail Pareto, then select a test to see its histogram, trend, and box plot under **Linked test**.
Select a bin by clicking its bar or using **Drill into** on its chart, and select a test by clicking its bar or using its button in the table.
A split bin selection includes the selected bin across all groups.
The linked figures include every measured value for the test in the selected scope.
Clear the bin chip to keep the test and restore the current dataset scope, or use **Clear selection** to clear both.
Bin and Dashboard remember the switch separately, and changing the dataset or base filter clears the selection.
Open **Bins** on the hard or soft bin chart to show or hide those bins, with **All**, **None**, and **Hide pass bins**.
**Bins as** switches between counts and percentages for that chart.
The bin tables keep every bin.
The Dashboard offers a separate hard-bin map with a wafer picker.

### Bin, compare files

The hard and soft bins of the files, groups or lot results you compare, tagged D1, D2… for files, G1, G2… for groups, and L1, L2… for lot results as on Test, Compare; the first entry is the reference.
Bins are matched by number, and each one is a share of that entry's own parts, so files of different sizes compare fairly.
- **Layers**: as on Yield, Compare: hide or show an entry, show it alone, or make it the reference.
- **Share of parts**: the 15 failing bins with the largest share, as grouped bars with up to four entries and as a bin by entry grid with more; the pass share is the yield, on Yield. A bin that any file judges as failing stays in, even when another file calls it a pass. Its picker switches between hard and soft bins.
- **Change against the reference**: how many points each entry's share of a failing bin is above or below the reference, as grouped bars with up to four entries and as a grid with more.
- **By site** (with **Split by site**, shared with Yield and Test): one bin's share of each entry's parts at each site.
  Its picker lists the failing bins.
  It overlays small comparisons, uses a panel per site for up to six entries and 16 sites, and shows an entry-by-site grid for larger comparisons.
  Hover over a missing result to see **not tested**.
- **Hard bins** and **Soft bins** tables: every bin, pass bins first, each entry's share and its change from the reference; an entry the part filter leaves empty shows "no parts".
A ⚠ marks a bin the files name differently or disagree on pass or fail; **Differs** lists each entry's name for it.
A Files group uses its lot result when one is available.
Otherwise a group of several runs is shown as **Counted as a lot**, and its hard and soft bins count the final parts selected by Lot Summary's rules.
The part filter of the side panel applies to every entry.

### Test

**This file** shows the open file's parts, and **Compare (N)** shows the files or groups you compare.
To try new limits, use [Simulate](#simulate).
Switching sides carries over the selected test using Compare's **Match tests by** setting, which defaults to number and name.
If the other side has no matching test, it shows a short note.
This file asks you to pick a test, and Compare opens its usual fallback test.
Each tab keeps its own **Filter by**, and marked parts show on both.
**Compare** is greyed out until two files are open and says how many entries it compares.
**Compare** opens by itself when the runs of a lot (a first pass and its retest) are open together; once you pick **This file** or **Compare**, the page keeps your pick until what is compared changes.
The old addresses `#explorer`, `#multichart` and `#compare` open the matching tab.

### Test, this file

#### Calculated tests

Choose **Calculated test** beside Tests, enter a name and a formula, then check the preview and choose **Add test**.
Open the same control to edit or remove one of up to 16 definitions in the window.
Saved sessions keep the definitions.
A part filter may name a calculated test on the Test pages, **Compare**, **Correlation**, **Simulate**, **Pins** and **Instruments**.
Each file needs the exact recorded keys used in the original file.
Open the form to see missing keys, counts and warnings for the current file.

Try `T1001 - T1000`, `T2000 / T2001` or `(T1 + T2) / 2`.
Use a unique number with T, a unique name or a double-quoted key such as `"1:Voltage[3]"` for duplicate numbers and MultiPin pins.
Strings use JSON quoting.
Formulas support numbers, parentheses, unary minus, `+ - * /`, `abs(x)`, `min(x,y)`, `max(x,y)`, `log10(x)` and `sqrt(x)`, up to 512 bytes and 32 levels.
Use numeric recorded tests only.
The suggested unit follows sums, differences, min, max and abs when inputs share a unit.
Enter a unit to override it.
Check mixed units yourself because the formula uses the recorded values without conversion.

The preview counts all part records before filters, including each retest separately.
Every input must be finite on that same record.
Missing inputs, division by zero, invalid domains and overflow count as missing and are excluded from the mean and sample standard deviation.
The calculation uses double precision and stores the result at the same precision as recorded readings.
Choose the **calc** row to chart it with the usual filters, compare files, map values or explore correlation.
In the correlation matrix enter `calc:Delta` for a calculation named Delta, even if the formula contains a comma.
Hover over the row for the formula, which also appears in chart and table exports.
Optional low and high limits are for chart lines and capability only.
Calculated readings do not change verdicts, failure counts, bins, yield or written STDF files.

#### Test charts and statistics

The tests on the left, the charts of one test in the middle and the statistics of each layer on the right.

- **Lock test** (on by default) keeps the chosen test and the filters of the test list when you open another file.
  When that file has no such test, a **no test** note says so and the page shows the test most of its parts fail; the locked test comes back with a file that has it.
  When no open file has the test any more, as after changing to another product, the page starts again on the new file.
  Untick it to open each file on the test most of its parts fail, with the list filters cleared.
- The Cpk column is shaded by the Cpk rule (see [Look and themes](06-look.md#conditioning)); failing tests are red.
- Four chart cards: histogram, trend, box plot and normal probability plot.
  Each card's type menu switches it to any of these or the CDF.
  **Expand** fills the middle of the page with one while the tests and statistics stay beside it.
  Use **More → Span two columns** for a wider card in the grid, or **Hide chart** and its **Show** button to remove and restore a chart.
- Each card's settings button holds the axis range and its own opacity, plus the legend when the chart has one.
  Bar charts and histograms offer 2D or 3D with depth (and histograms add bin size), plus % of group or counts where applicable.
  Box plots offer **Mean / σ** (and the **Mean/σ** / **Box only** header switch) to show or hide the mean and ±σ diamond.
  Charts of points offer lines with adjustable width and opacity.
  Bin size and legend position are kept per chart.
- **Columns** shows or hides Test order, Test #, Test name, Units, Low limit, High limit, N, Mean, Sigma, Min, Max, Median, Cpk, Fails, Fail %, HBin, SBin, Alarms and Instr. alarms.
  Test is always shown first.
  **Columns** also offers three opt-in normality and capability columns, off by default and computed only when ticked: **Normal? (p)** (Anderson-Darling test with mean and sigma estimated from the data), **Cnpk** (percentile capability from linear-interpolated P0.135, median and P99.865) and **Cpk - Cnpk** (sort descending to see where normal Cpk overstates capability most).
  A small p-value means **Not normal**; a large p-value means **No sign against normal** (never proof that the data are normal).
  With more than 5,000 readings, tiny departures produce a small p-value, so inspect skew, excess kurtosis and the normal probability plot alongside it.
  Do not rely on Anderson-Darling for quantized or coarse-stepped readings (8 or fewer distinct values), constant readings or fewer than 8 readings, where the check returns blank with the reason.
  Do not use **Cnpk** on small samples or varying limits: it requires at least 1,000 readings, at least one fixed limit and a positive percentile spread, with no fitted distribution or extrapolation.
  **Default columns** restores Test, Fail % and HBin, with the alarm columns when the data has those alarms.
  A column without values is marked empty in the list and stays hidden until it has values.
  HBin and SBin are the bin most of the parts this test failed first went to.
  Drag a column header's right edge to widen it (double-click to fit).
  **CSV** saves the filtered list with all its test fields and statistics, including hidden columns, and adds the normality columns and methods once computed.
- The histogram's **%** / **Count** switch in its card header defaults to counts for one lot, including when grouped by file, and to % of each file when comparing files from several lots.
  The app saves a separate preference for each context across windows.
- The swatch beside each layer in **Statistics** shows its histogram series colour from the theme or palette.
  When comparing by site, sites 1 to 64 keep the same palette slots as you filter the parts.
  Custom layer colours can change the drawn colour.
- **Figures** above the layers in Statistics picks what each layer shows: Fails (the failure count, total results and fail share), mean, sigma, Min / Max, LL / UL (the limits), median, Cp / Cpk and Skew / Kurtosis by default; N, quartiles, robust σ and **Normality / Cnpk** can be added.
  With two layers or more, **Cards** / **Grid** beside it switches between a block per layer and one table with a line per layer.
  In the grid a click on a header sorts the layers by that figure, combined figures such as Min / Max get a column each, and **CSV** and **Copy** take the table out.
  Test and Compare share the choice.
  When **Normality / Cnpk** is ticked, each layer shows its Anderson-Darling result, percentile capability Cnpk (with Cpk - Cnpk), any unavailable reason, and the large-sample note when N > 5,000.
  On Test, select **Trimmed statistics** in **Figures** to compare the count, mean and sample sigma of all finite readings in each layer with those kept after trimming.
  Set **Trim per tail (%)** to a whole percentage from 0 to 49 (default 5).
  Each layer drops that percentage of its lowest and highest readings, rounding the count down separately at each end.
  For example, 5% of 43 removes two low readings and two high readings, leaving 39.
  Equal values are trimmed by count, and sample sigma needs at least two readings.
  Trimming leaves the chart, capability, normality results and pass/fail counts unchanged.
  A long test name is cut to fit; hover it for the whole name.
- Dashed limit lines mark the test's lower and upper limits where available.
  Labels stagger when they would overlap and reposition as you zoom or resize, with each line still marking its exact value.
  When a limit varies across the plotted parts, the histogram and the dashboard histogram widget show a shaded band with dashed edges from the smallest to the largest limit.
  Split by file, each file draws its own limits, labelled with the file's name.
  On a trend, they step with the part when its limits vary.
  The box, cumulative and probability charts then draw no limit line, and Statistics says **vary by part** for the test and for each layer whose own parts differ.
  Dotted or dashed series lines and different marker shapes also help distinguish later layers.
- A filter box sits under every column. Numbers take `>1.33`, `<=5`, `!=0` or a range `1..2`; text is contained (`!text` for rows without it). Type a test number or name under Test and press Enter to open it; with no exact match, the nearest test by number or name opens and the page says so.
- The dock buttons in the head of the test list and of Statistics put each on the left, the right or at the bottom. Panels on one side share its height; two at the bottom sit side by side. Drag a side's inner edge (or the bottom's top edge) to resize it, double-click it for the default, or minimize the side to a strip with its button; click the strip to bring it back.
- **Compare by** starts at test site.
  It also offers no split, good or bad, alarm, head, hard bin, soft bin, wafer, file or lot, loadboard, site by loadboard, and the trace fields set in Settings.
  Use the layer ticks or **All** and **None** in Statistics to show or hide layers on the four main charts.
- **Filter by** keeps some parts, on top of the part filter of the side panel: good or bad parts, some hard or soft bins (or all but them), some sites, some part IDs (or all but them), the first or the last test of each part, odd or even parts, parts inside or outside the limits of the test shown, or a filter of your own. The test list follows it, except inside and outside, which change only the charts.
- **Scatter against** adds a scatter of a second test.
- **Control chart** starts collapsed below the charts and computes only when opened.
  Choose **X-bar / R** (two stacked panels using standard A2, D3 and D4 constants) or **EWMA** (exact time-varying limits with configurable lambda and width L) in test-end (PRR) order.
  The chart counts and excludes parts without a closing PRR before forming either kind of subgroup.
  Differences within floating-point rounding error count as ties at the centre and limits.
  Subgroups can be a fixed size (2 to 10 consecutive parts, never crossing file boundaries) or one touchdown when a single original source file has multi-site touchdowns; incomplete touchdowns are left out and counted.
  Filter to one site or view all sites (with a note that site differences widen ranges), freeze limits on the first K subgroups (default 25) or use all subgroups ("same data, for a look only"), and export marked subgroups as CSV or an HTML report.
  If a site disappears or touchdown grouping becomes unavailable, the chart recalculates with **All sites** or **Fixed size**.
  The table previews up to 500 marked subgroups.
  Both downloads include every marked subgroup.
- Right-click a test in the list, or the test's name in Statistics, to copy its number, its name or both. A chart card's **More** menu copies them too.

#### Marked parts

Right-click a point of the trend or the scatter and choose **Mark this part**.
The part is crossed and labelled on every chart of the test, and it stays marked when you pick another test or switch to another file.
A mark keeps the part's wafer, X, Y and part text (Settings, Part identification), so it finds the same physical part in the other files, its retests too; a row must agree on every one of those IDs both files have.
A part with neither stays marked in its own file only.
A part that has both shows both on its card in Statistics, and a file that has only one of them still finds it.
Marking the same part again from another file keeps one mark and adds the ID that file has.

Statistics counts the marked parts on the chart.
**Marked parts** lists them in **Pages** in Workspace or the side panel in Classic.
**Find in files** lists the open files the parts are in and opens one.
**Undo** takes back the last change and **Clear all** unmarks every part.
Right-click a cross to unmark that part, copy its ID or find it in the other files.
The crosses use the first ID in Settings order or the one you pick with **Name by** in Marked parts.
Right-click a point or a cross for **Show this part in**: Compare, Part Trace or Part Trail open with the part marked; Part Trace looks it up, Part Trail opens at its touchdown.
Marks last until the app closes.

A chart of a test opens on the test most parts fail.
The test you pick stays when you switch to another file: the same test number and name, or the same number.
When that file does not have it, the page says so and shows no test, and the test comes back when you switch to a file that has it.

### Test, compare files

Files or groups of files side by side, laid out like Test (This file): every test on the left, the charts of one test in the middle with one layer per entry, and the entries on the right.

- **What is compared**: with two Files groups or more, each group (and each file outside a group); otherwise every file.
  With groups, **Compare each** switches between each group and each file.
  A Files group uses its lot result when available.
  For other groups, Compare counts the final parts of each lot using the matching fields, run types and non-retest settings from Lot Summary, as on Yield and Bin.
  The automatic entries follow the order of the File list.
- **Up to 20 entries.** With more files or groups open, Compare takes the first 20 as File lists them and says so above the charts; a selection of more than 20 compares its first 20, with a note that stays until the entries change.
- With more than eight entries, the cards above the charts show the reference's yield, the lowest and highest yield and the tests that moved; each entry's yield is listed beside it on the right.
  An empty entry shows **no parts** and has no yield difference from the reference.
- **Filter by** works as on Test (This file), on every entry's parts; the test list, its columns and filters and the dock buttons work as there too.
- **Columns** starts with Test and **Worst fail %**, the highest fail rate of the test over the entries.
  The comparison columns **Flag**, **Most σ** and the reference **Fail %** column (for example **Fail % D1** or **Fail % G1**) are off by default so the test list loads quickly when there are many tests.
  Turning on any of them asks first because computing per-test comparisons across all entries takes extra processing time, then fetches the full comparison for the rest of the session (off again after the app restarts).
  The selected test's shift and flag are always computed on demand when you view it.
- A choice in Files takes over: **Compare** on a selection, **Compare with** or **Add to compare** on a file's or group's right-click menu, a file or group dragged onto this page, or a change on this page.
  **Remove from compare** on the same menu takes one out again; with fewer than two left, Compare goes back to automatic.
  These Files actions are shared by every Compare (Yield, Bin and Test): **Compare** and **Compare with** open the Compare of the page on screen, else Yield's.
  **Back to automatic** returns to the groups or files.
- When tests matched as one differ in kind of result (parametric, multi-pin, functional) or in units, a warning above the charts counts them and the test list marks them ≠.
  Compare names the units and skips shifts across different units without converting readings.
  With fewer than five readings on either side, a matched pair with readings on both sides is INSUFFICIENT and has no verdict.
  A pair with readings on just one side is PARTIAL.
  Two constant groups with different values and at least five readings each count as a SHIFT.
  **Most σ** shows a dash when no shift in pooled standard deviations can be measured.
  Each side uses its own limits for failures, including limits that change by part.
  Histogram Cpk uses each entry's fixed limits and is unavailable when those limits vary.
  Shift as a percentage uses the reference entry's fixed limit range.
  The warning also names each entry's test program when they differ.
- A **lim** mark (Limits differ) marks a test whose lower or upper limits differ between entries.
  Hover over the mark to see the limits of each entry, in the result format.
  An entry without the test is left out of the comparison.
  The histogram draws a limit that every entry shares once, in the limit colour.
  When limits differ, each value is drawn once: a limit of one entry in its series colour with its tag, such as `UL D2`, and a limit that several entries share labelled with their tags, such as `UL D1 D3`, or with a count, such as `UL (4 files)`, whose tags show on hover.
  The chart places the lower and upper labels together to avoid overlap as you zoom or resize.
  Each limit side shows up to three labels, with `+N more` listing any remaining limits on hover.
  The other charts draw limit lines only when all entries with results share the limits.
- **Compared** on the right is one compact card with the mode label, **Compare each** (when groups are open), **+ Add**, the selected test's limits and flag, a list of the entries (files D1, D2…, Files groups G1, G2…, lot results L1, L2…, numbered within each letter and zero-padded like D01 when a letter has ten or more; the first entry is the reference), and a vertical statistics block for each entry below it.
  Inline icon buttons on each entry strip hide or show the entry in the charts (◉ / ○), show it alone (◎), make it the reference (☆ / ★), reorder it (hover arrows, drag onto the top or bottom half of another row, or focus the row and press Alt+Up or Alt+Down) and leave it out (×).
  Hidden entries keep their tag and colour and stay dimmed in the list and statistics; **Show all** restores them.
  **Figures** above the statistics blocks picks the lines each entry shows, sharing the same saved choice as Test (This file), including Fails, the distribution statistics, Yield with its difference from the reference, and Shift in pooled σ.
- When comparison columns are on, the test list is sorted by how far a test moved from the reference, with a SHIFT or SPREAD flag (the worst over all entries), and **CSV** downloads every test with each entry's mean, shift in sigma and fail %.
  Type a test and press Enter to open it.
- The four chart cards work as on Test (This file): histogram, trend (each entry's parts one after another), box plot, probability plot or CDF, with settings, Expand and More.
  Right-click a trend point to mark its part.
- **Split by site**, shared with Yield and Bin, adds a card for the selected test's mean and standard deviation at each site.
  It overlays up to eight layers, draws a panel per site for up to six entries and 16 sites, and otherwise shows a mean heatmap with entries across and sites down.
  Layers are tagged by entry and site (for example D1·S3 or G1·S3, or D1·H2S3 when the parts span multiple heads).
- The box plot labels each box by its tag (D1, G1, L1, D01…) over its name, as the legends name it (the card's Settings, **Box names**), and names one statistic at a time, the one nearest the pointer, with the entry's full name (min, lower fence, q1, median, mean ± σ, q3, upper fence, max).
- **Shift against Cpk** (collapsed below the workbench) plots every test and compared entry with signed shift from the reference in pooled σ on X and the entry's own Cpk on Y, coloured by entry.
  Guide lines mark the Cpk threshold from Settings, Look and a configurable shift threshold (default ±1.5 σ), and the table underneath lists tests in the moved-and-low-Cpk corner ordered by largest absolute shift, with CSV export.
  Clicking any point or corner row opens that test; extreme values are clipped to the plot range and drawn as diamonds while keeping true values in hover and the table, and tests without a Cpk or shift are counted by reason beside the chart instead of being drawn at zero.
- **By family** (collapsed at the bottom) groups related tests by an editable regex rule and compares each family on a common unit-scaled axis across test environment, test step, program revision, lot, or a named regex capture.
  File groups use Compare's Lot Summary retest matching, capture splits count distinct parts and keep conflicting tests as separate rows named by test number, and test-specific Filter by choices (inside or outside one test's limits) are noted as unapplied in the summary and exports.
  This conflict check also applies when matching by test name.
  Splits with fewer than 10 results are greyed as few parts and left out of the ranking, tests with incompatible units split into separate families, and **CSV** and **HTML report** export all rows, warnings and per-family charts offline.

The filters of the side panel and Filter by apply to every entry alike; an entry has no filter of its own.
Ranking marker tests, group against the rest and drift are on [Marker Search](#marker-search).

### Site

In a single file, the yield, bad-part rate and bin cells can show a sparkline for their metric where the site has results.
The sparklines share a vertical scale, shown when you hover a cell.

One value per test site, with the sites placed as they sit on the handler or probe card.
**Value on each site** starts at Yield %.
It can show bad parts %, parts or bad parts, the share or count of a hard or soft bin, the mean, median, sigma, Cpk or out-of-limit share of a test, or the mean test time.
Bars on top and at the side give the same value for each column and row of sites.
Counts use the magnitude gradient, while rates and test values use the better or worse gradient centred on the value over all sites.
For rates and test values, a dotted line on the bars marks that all-sites value when it is available.
The map uses **Site N** in every occupied cell if all those labels fit, or just the site numbers throughout.
The selected metric appears in every cell with parts if all those values fit, or is left out of the map throughout.
An empty site can show **blocked** or **no parts** when there is room and metric labels are on.
Hover over a cell for its full site label and value or status, or read the site numbers and values in the **Values** table.
Hover over a bar to see its value when the label does not fit.

The automatic map uses site IDs declared in Site Description Records (SDR) and any additional IDs found in part records.
It rounds their numbered span up to the smallest power-of-two capacity that fits.
Numbering starts at 0 if SDR or a part record includes site 0; otherwise it starts at 1.
Without SDR, a file with only site 15 uses a 16-site map, and a file with sites 0 and 2 uses a 4-site map.
Four sites use `1 2` over `4 3`, or `0 1` over `3 2` with zero-based numbering.
Eight and sixteen sites use two rows from the middle out, with sixteen as `13 9 5 1 4 8 12 16` over `14 10 6 2 3 7 11 15`.
The automatic layout uses four rows for 64 sites, with up to 16 sites across.
Places with no recorded parts appear as blocked in the automatic map.
The part filter changes the values shown while keeping the layout and recorded site IDs.
In a custom layout, only omitted sites that actually recorded parts are appended below the layout.
**Layout** changes the rows, columns and site in each place for the open dataset.
Leave a place blank for no site, click **Apply** to redraw or **Reset** to restore the automatic layout.
The app keeps one layout per set of sites for the Site page and Dashboard, including after reopening files.
Use the minus button on **Layout** to hide its editor, or on **Values** to hide the values table.
Click the remaining title or strip to reopen it.
Both panels can dock left, right or at the bottom and resize from the edge.
**By site**, under the map, lists the bins or the tests with a column for each site: the share of the site's parts in the bin or outside the test's limits, or the parts (**%** or **Parts**).
It starts at **Bins** and **%**, with a filter under each column and a **Columns** menu.
Click a bin to map its share (or count if a bin count is already mapped), or a test to map its outside-limits share (or keep the current test metric).
With more than eight sites, column headings use S and the site number, padded to the width of the highest site number.

### Wafer

**Wafer** starts at the gallery of all wafers and can show one wafer.
Every map spans the die positions of all the parts in view, so a wafer tested only in part is drawn at the same scale as the full ones, with its untested area left empty.
**Color by** starts at hard bin and can show soft bin, pass or fail, or the value of the test you pick.
**Coordinates** starts at PRR X/Y and the WIR when the file has wafers, or die X/Y from tests otherwise.
In die X/Y mode, **Apply OXY** uses the configured offsets by default, while **flip X** and **flip Y** turn the map (see [Settings](07-settings.md#die-coordinates-from-tests)).

Expand **Zones** (collapsed by default) to screen centre, middle and edge rings, four quadrants, ring-by-quadrant zones, a **Stepper field**, or **Bad neighbourhood** across the wafer or gallery in view.
The gallery and zones use the first 24 eligible wafers in the same order and report how many were omitted.
Repeated PRR wafer names include the file and wafer index.
Zone centres and radii come from the extent of all unfiltered die positions of each wafer so a filter never moves a zone.
X and Y are scaled separately, so the rings follow a round wafer also when its dies are not square.
Dies on a ring border belong to the inner ring, and the quadrant rule follows the map's display orientation.
A **Stepper field** (reticle shot) is the small rectangular grid of dies printed together in one exposure as the stepper moves across the wafer.
STDF files do not store the field size or offset, so get the columns and rows in dies (1 to 50, not both 1) and the origin offset from the mask or wafer-map setup.
**Try offsets** looks for failures concentrated in some fields more than others.
It includes partial fields when more than half the expected dies have a verdict.
Each of 99 deterministic shuffles moves failures only among judged dies in the same ring, one die wide, around that wafer's unfiltered centre.
An offset must beat the best shuffled result both in clustering and in how far its score rises above the average offset score.
To screen out broad patterns, the average score must also be less than 60% of the candidate's score.
These checks can miss a single small failed exposure.
A local patch, arc or sharp gradient can mimic a failed exposure, and sparse rings can leave too few ways to shuffle.
The same failing position in every field can give similar field yields and escape this check.
Stepper field screening shows two views of the same dies: **By position in field** (whether one spot inside the field fails across the wafer) and **By field** (whether one whole shot failed), reporting whole and partial edge fields separately and using floor division so negative coordinates align cleanly.
A flagged position earns **Repeats** when it fails in at least half the fields with a verdict there, in at least 3 fields, including at least one interior field.
An interior field is complete on the unfiltered map and has a neighbouring field on all four sides.
For pooling, compare each unfiltered coordinate set with the wafer having the most positions.
Count missing and extra positions together and allow up to 1% of that grid, rounded down, with at least one difference allowed.
If any wafer exceeds that tolerance, the results stay separate.
A repeating position points at the mask or the stepper only as a possibility and still needs process or mask confirmation.
Each zone shows dies, known verdicts, good, bad, yield and the difference in points from the rest of the wafer; zones below the minimum die count are listed apart as **Too few dies** and are never flagged.
Zone or field borders draw on the map, clicking a row dims the other dies, and **CSV** and **HTML report** export the table and exclusions.

**Bad neighbourhood** flags passing dies that sit among failing neighbours within 1 to 3 rings.
Each passing die scores the weighted share of failing dies among judged neighbours present in the radius, with equal weights or inverse Euclidean distance weights.
Missing sites are never counted as fails, partial or untested dies are neither pass nor fail, and retested positions use the final result matching the wafer map.
Set the ring radius, weighting, fail-share threshold, minimum judged neighbours present, and whether all fail bins or chosen hard or soft bins count.
  A die needs at least 3 judged neighbours by default, so one failing neighbour at the edge does not flag it alone.
Flagged dies are outlined on the map without resetting your zoom, summarised with count, yield before, yield after and yield cost, listed in a table with **CSV** export, and can be added to the app's marked parts.
This is a screening rule to review, not a recommendation to scrap.

Choose a file in **Compare with** to compare two wafers, including two wafers from the same file.
The reference starts in the current dataset.
Both wafers use the active part filter and the same coordinate source, including any enabled test offsets.
Review the lot and wafer IDs, coordinate ranges, missing X/Y, repeated positions and overlap before choosing **Compare wafers**.
If either ID is missing or the IDs differ, **Compare positions** compares locations only and cannot establish that both runs tested the same dies.
Under **Align candidate**, reflection negates an axis before the integer shift is added.
Display flips affect only the drawing.
**Swap** reverses the comparison and alignment.

Each position counts once, even if several rows have those coordinates.
Repeated positions are **Duplicate** and keep every source row in the table.
Positions on only one wafer stay separate, even when a retest includes rejects only.
On matched positions a partial row or missing verdict makes the result unknown.
A fail changing to a pass is **Recovered**, and a pass changing to a fail is **Degraded**.
For equal verdicts, the selected hard or soft bin determines **Bin changed**, **Unchanged** or **Missing bin**.
Choose a count to highlight those positions and filter the table.
The first two columns use aligned coordinates, followed by each side's original coordinates, verdicts, bins, source files and zero-based source rows.
If the coordinates are too spread out to draw, the table is still available.
**Visible rows CSV** saves the selected category and **Full HTML report** includes all positions, alignment, populations and exclusions.
**Exit comparison** returns to the gallery or single wafer.

### Pins

Experimental.
Shows which pins have the most rejected parts, from the pin records of the STDF file.
Each tile gives the share of tested parts that failed a test of that pin, and the number of rejects.
A part counts once per pin, however many of the pin's tests it failed.
A pin with no executed test is hatched and has no value.
Pins without rejects fold into one line at the end.

Click a pin to see its tests first in the table and one bar per site with its channel.
Click a test to light up its pins, also when the test never fails.
Ctrl+click adds to the selection, and the figures and bars then cover everything selected.
Click again, or press Escape, to clear.
A channel opens **Instruments** with its group selected, and **Back** returns.
If the figures cannot be read, the reason stands beside the selection with **Retry**.
With the keyboard, use the arrow keys to move and Enter to select.

**Pins** in the table shows how many pins a test has, and how the app knows them.
**File** means the file records them, as multiple-result and functional records do, and **Name** means the test name holds the pin name as a whole word.
**Signal** is a weaker link, used when neither of these gives a pin.
It takes the resource ending off a pin name, such as `VBAT` for the pin `VBAT_AB_DGT` with the physical name `X.ab_dgt`, and finds the signal in the test name.
The file does not say which resource such a test used, so a reject counts for every pin of the signal.
With several files open, a test name is read with the pins of the test's own file; a file without pin records uses those of the others.
When a functional test reports its failing pins, only those pins count the reject.
To set the pins of a test yourself, choose **Pick pins…** in the row's menu; the table then shows **Picked**.
Picked pins are saved with the settings for that test and program, and replace the other links until you choose **Remove picked pins**.

### Instruments

Experimental.
Shows the rejects of each group of tester channels on each site, so a fault on one board or one site stands out from a bad pin.
**Group by** offers what the file has: the resource (physical name), the channel group, the channel type or the pin group.
The channel group is the part of the channel name before its last separator, such as 22 for `22.1`, or all but the last two digits when the names have the same number of digits, with or without letters after them.
At least nine in ten names must follow the pattern, and a name that does not is a group of its own.
The page starts with the resource, or with the channel group when that gives fewer groups or when most links are by **Signal**, since such a test counts for every resource of its pins.
A choice that would say nothing is greyed with the reason.

A cell counts the parts of that site rejected by any pin with a channel of the group there.
**Total** counts them over all sites.
When all pin records of a file name one site although parts ran on several, the records count for every site.
Click a group or a cell to see its pins and tests, and click one of the pins to open it on **Pins**.

## Diagnose

### Drift

Shows whether the readings move from the first parts of a run to the last ones, or between two files.
Every test at every site is ranked by its drift; the chart shows the chosen one.

Drift is the change of the mean in percent: `100 × ABS(mean2 - mean1) / (USL - LSL)`, or divided by the absolute mean of the first group when **Drift in percent** says **of the first value**.
With a mean of zero, or without both limits, the drift stays empty and the comment gives the reason.
A drift above **Threshold %** (5 at first) is red, and so is a Cpk below **Least Cpk** (from the Cpk warning rule).

The chart has three views: **Over the run** shades the two groups of one site and draws their means and the limits, **All sites** lays the sites over each other, and the last one sets the two groups side by side as boxes.
Click a test in the table to see its chart.

**Report** saves the setup, the sites, every test and the charts of up to twelve tests above the threshold (at least the first three) as HTML, **Excel** the same as a workbook, and **Excel, every test** one row for each test and site with its statistics.
Reports, **From a page**, makes the same reports from the setup of this page.
The part filter applies; **Good parts only** does not, since the yield needs every part.

### Drift, one file

For one file of the same units tested over and over: the first good parts of each site against its last good ones.
**Parts at each end** is 25 at first.
**More** holds what decides which parts count:

| Setting | At first | |
|---|---|---|
| Compared parts | First and last good parts | Or the first and last as they are, which must all pass. |
| Leave out first | 0 | Parts at the start of each site. |
| Most parts, Most minutes | 1,000 and 90 | Where the run ends; 0 for no end. |
| Least yield % | from the yield warning rule | A site below it is not compared. |
| Trim | No trim | Leaves failing parts out for every site at once, at the ends or anywhere, until the sites reach the yield. |
| Trim at most % | 20 | A site that needs more is not compared. |

**Sites** lists what was compared at each site, and why a site was not.
**Save compared parts** writes a new STDF from the first compared part of each site to its last, without the trimmed ones.

### Drift, two files

For the same units on an old and a new test program: as many good parts of each site from both files, the first or the last ones.
Tests pair by number and name, else by number and pin when that is unique.
Readings of the new file are shown in the units of the old one.
The detailed workbook also has the signed sigma change, `100 × (SD new - SD old)` divided by the limit range or the old sigma.
Rename a file to change its name in the reports.

### Drift, baseline

- **Golden lot baseline**: **Save as baseline** writes a versioned, checksummed JSON summary of an approved lot (aggregate test statistics, bins, yield, metadata, tolerances, filter and population; never part values or part IDs). **Use a baseline** checks a later lot against that file without reopening the old STDF, converting compatible SI units (such as mV and V), warning when product, program, step or temperature differ, refusing damaged or newer-version files, and exporting CSV or HTML reports with the baseline identity.

  Golden converts compatible readings within each lot before calculating statistics and marks incompatible units as not comparable.
  For part IDs, part text or marked sets, the summary and report show the count and a filter digest.
  Keep the selection separately to reproduce it.
- **Lot history**: tracks yield (final or first pass), a chosen hard bin share, or a test's Cpk or mean over time by product and step when **Lot history** is turned on in Settings.
  Currently open lots are marked on the chart, and usual-range limits (I-MR: mean +/- 3 sigma) are drawn once at least 5 lots are in the series.
  Baselines over 16 MiB are refused before writing.

### Revision Comparison

Choose a reference and a candidate.
Each side can be a file, a saved lot result or a file group with one program and revision.
Groups use the default lot rules, so select a saved result for custom run assignments.
Use **Swap** to reverse the comparison.

**Changes** compares recorded identities, units and limits across the complete files.
A test seen on one side may have been skipped on the other.
Use **Unresolved** to review possible renames or renumbering and pair or reject tests.
Decisions last for this comparison and can be undone.
Choose **All tests** to inspect an unchanged test or select a row to see its source limits and available distributions.

**Impact** applies the part filter to measured results and shows yield differences in percentage points.
Check population warnings before interpreting changes in coverage, test time or capability.
**Bins** compares hard and soft bin definitions and counts, with percentages taken over complete binned parts (excluding partial records and, for soft bins, missing soft bins).
CSV exports the visible rows and HTML includes the complete comparison and mapping decisions.

Choose **Show → Release check** to see which tests need review before replacing the reference program.
The check uses the same pair decisions, part filter and retest rules as **Impact**.
Product, step, mode and run basis must match.
The reference pools all its lots, while each candidate lot is checked separately, up to ten lots.
Files with the same lot ID share a result, and each file without a lot ID counts as a separate lot.

**Fail %** is 100 × parts flagged as failing this test / parts tested on it.
**Fail rate** flags a candidate rate above 0.2% when **Fail drift %** = 100 × (candidate rate − reference rate) / reference rate also exceeds 30%.
At zero reference failures, drift is undefined and any positive candidate rate meets the drift condition.
Functional tests use only the fail rate.

**Mean** and **Sigma** use finite readings from parts that passed the program, converted to reference units.
For each statistic the change is 100 × |candidate − reference| / reference width, with sample sigma using divisor n − 1.
The width is upper minus lower limit, or twice the distance from the reference mean to a single limit.
Either change above **Shift %** (10 by default) flags the test.
Missing, varying or nonpositive reference widths prevent these checks.
**Min readings** defaults to 30 tested parts on each side for fail rate and 30 good readings on each side for shifts.
Sigma always needs at least two readings.
The four settings last for this window.

**Check** means at least one lot raised a flag.
Otherwise an incomplete comparison shows **Cannot compare** (including different kinds or incompatible units) or **Too few**.
Only fully judged pairs without flags show **OK**.
The table puts the most flags first and breaks ties among flagged lots by the largest candidate fail percentage or shift.
**Limits changed** covers all candidate lots.
Select a pair to see its recorded details and the result for each lot.
Ask Chipper “Which candidate lots need review before release compared with the reference file?”

### Part Trail

Every part in the order it was tested: a column for each touchdown and a row for each site.
A good part is green, a bad part red, and an empty place means the site tested no part in that touchdown.
Each cell shows the hard bin, soft bin, first or last failing test, part ID, part text, test time or a test value; click a part for its results.
The grid starts at hard bin and shows 100 touchdowns at a time; **Touchdowns shown** also offers 50 or 200.
Use the arrows to move through the run.
**Find part** searches by part ID, wafer X/Y (for example `3,-2` or `W24X111Y146`), part text or WXY (also available from **Ctrl+K** search).
It jumps to the matching touchdown, highlights every occurrence of the part on the grid, scrolls to it and opens its results; when a part appears more than once, use the previous/next arrows in the status bar to step through its occurrences.
The searched part stays tracked when you switch datasets (using the same strong-ID matching rule as Part Trace when wafer/X/Y or part text is present, or the search query otherwise) and reports clearly if it is absent from the selected dataset or hidden by the active part filter.
Beside the grid are the yield, the lot and equipment header, bad parts by bin and the site-to-site yield.
Right-click a part to mark it or show it on Test (This file or Compare) or Part Trace; marked parts have a ring and a cross.
STDF does not number touchdowns, so they are estimated, and Records names the same number; **Touchdowns start at** numbers them from 1 (the default) or 0.

Expand **Site occupancy** in **Lot and equipment** to check how often each site appears across the whole file, before filtering.
A dot in the grid means the part was filtered out.
Select a missing count to list gaps, then select a range to focus its first empty cell.
**First** is the first affected touchdown and **Longest** counts consecutive missing touchdowns.
**Occupancy CSV** includes the site list, how it was chosen, the estimate method and the raw counts.

Each site counts once per estimated touchdown, including cut-off starts.
The denominator is the number of expected sites times all touchdowns, including a short final touchdown.
Duplicate records and slots outside the chosen list are shown separately.
The expected sites come from the site description record (SDR) or, if absent, are inferred from the sites seen in the file.
If the SDR repeats or omits a recorded site, choose **Use SDR** or **Use recorded** to resolve the difference.
Use one original file with one head and a stable site list.
A gap means no part was recorded for that slot and does not measure downtime.

Expand **Multisite efficiency** beside **Site occupancy** to see active sites per touchdown, the mean, and empty site places split into sites missing throughout, sites off for a stretch (3 or more touchdowns), short last touchdowns and other gaps (the four parts sum to the total empty places).
When part test times are recorded, each touchdown's time is estimated as the longest part test time among its sites (excluding index and handling time) using all-pass touchdowns only, because stop-on-fail shortens failing parts.
Parallel efficiency (`1 - (Tn - T1) / ((n - 1) * T1)`) is calculated only when you enter a single-site test time or pick a single-site file (warning when programs differ); values outside 0–100% are shown as they are with a note.
With at least 30 timed all-pass touchdowns, effective time per part compares present use against all sites filled from observed medians only.
Each site is identified by its head and site number, including in the single-site reference.
Savings use each file's own full capacity and weight its estimate by the number of timed parts.
If a file with timed parts has no fully occupied timed all-pass touchdown, the saving is unavailable.
Touchdowns never cross files on lot results or merged datasets, and **Efficiency CSV** saves the counts, timings and method. It always covers the whole file: the part filter is not applied, because hidden parts would look like empty places.

### Part Trace

The same physical parts across files, as charts, a parts table and an XLSX workbook.

- The runs are the files Compare compares (a lot result stands for its group's files), in their order (R1, R2…, or R01, R02… with ten runs or more). Tick or untick a run to choose them yourself; **Follow Compare** goes back.
  A file taken out of Compare leaves the runs at once, and right-clicking a run's column in Parts offers **Remove** (out of Compare too while the runs follow it).
- **Follow test** draws the value of one test in every run.
  **Most failed test** restores the automatic choice.
- **Last test only** on a run keeps each part's last test there.
- Outcomes: recovered, still bad, not retested, never failed. Click one to show only those parts.
- **Untraced parts**, at the bottom of the page, lists the parts without a usable linking ID, including parts that stopped before the ID tests and parts with placeholder IDs such as all zeros.
  The table shows PRR part ID, site, HBin, SBin, result, first failing test, number of tests run and any logged partial ID fields.
  Above each run's table a count line reconciles every part in that run (for example `Run 1: 160 parts = 158 traced + 2 untraced` and `Run 2: 5 parts = 3 failed before + 1 first seen here + 1 untraced`).
  When an earlier run has untraced parts, later untraced parts and parts first seen in the later run show a hint (never a merge) noting that they may be one of the earlier run's untraced parts.
- **Matched Parts** lists each part's IDs (named by their short names in Settings, such as CWXY and ULT; an ID no part has is left out), its outcome and a column per run, R1, R2 and so on, with the part's hard bin in green (pass) or red (fail). Hover a column's name for its file, and a cell for the failing tests, the followed test's value and repeats. The search finds part text, WXY, `W24X111Y146`, `24, 111, 146` or a part ID.
- **Columns** above Parts adds each run's **Part ID**, **HBin**, **Site**, **1st fail** and **Last fail**, as the workbook lists them.
  They start off, since the bin chips already tell how a part did.
- The workbook export beside the search of Parts writes the part trace report below.
- A filter under each column of Parts narrows the table: text for the IDs, the outcome, and for each run pass, fail, not tested or one hard bin: only the rejects of R2, say.
- **Show** lists the parts that failed in a run or all parts, and, while a part is marked, only the marked parts.
- Right-click a part or a point on the trajectory chart and choose **Mark this part**.
  A cross marks it on charts in every file it belongs to and the table highlights it.
  Use **Unmark** on its menu to remove the mark.
  Hover over a cross for the site in that file, or over its entry in **Marked parts** for the original site and file.
  Closing a file, or Close all, unmarks the parts no open file still holds; a part still in another open file stays marked there.
- The same menu has **Show this part in** Test (This file or Compare) or Part Trail, on the followed test, with the part marked, and copies its failing tests.
- **Where the fails went** (experimental, at the bottom) draws the parts that failed in at least one run as a flow from run to run. Click a box to list its parts in Parts above.
- **Across steps** (collapsed by default, shown when open files hold two or more test steps) follows each part across test steps per lot using the same ticked identity settings (`step_trail` op).
  Steps start ordered by earliest test start time and can be reordered; files without a step are listed as unknown step and left out of the missing-step result.
  A full retest replaces earlier runs at that step.
  The notes count parts seen only in superseded runs per step before filtering.
  Several runs of a step collapse to one cell showing the lot-result final run and run count, with server-side paging, category counts (all steps, missing earlier, failed then moved on, bin changed, ambiguous, no usable ID), a bin-to-bin table between two chosen steps, full-category CSV and an HTML report.

The workbook export on Parts writes one row per part with its IDs and outcome, and one group of columns per file: part ID, hard bin, site, first and last failing test, and, titled **Value of** the test, the result of a test you typed in **Follow test**.
The test Part Trace opens on by itself is not exported: the report stays at five columns per file.
It holds every traced part of the ticked runs, whatever the table shows.
**Identify parts by** picks the IDs; only wafer, X, Y from tests and PRR part text link parts across files, and the others are extra columns.
When they disagree, wafer, X, Y decides, because it is read from the part's own memory.
**Notes on the IDs**, folded under the runs, gathers what needs a look: repeated tests of a part, IDs that disagree or sit on several parts, the **ID audit** and the shared parts of each pair of files; its line shows a badge for each, and a click opens it.
The workbook has an ID audit sheet and a Summary sheet.

**Find a part**, on this page, looks one part up by any ID.

### Retest Recovery

Follows parts through a chain of runs (R1, a retest of its rejects, and so on; R01, R02… with ten runs or more), matched by part text by default.
Choose and reorder the runs.
**Then link by** starts at part text and can use another ID or be turned off.
**Start with** takes the rejects of run 1 by default, or all its parts, fails of the traced test or a custom filter.
**Trace test(s)** can follow several tests.
It shows per run how many parts were due, retested, recovered or failed, a Sankey of where run 1's fails went, a trajectory chart and a run-to-run scatter.
The **ID audit** finds IDs shared by different parts and placeholder values.
**Recovery by failing value** finds a hard-bad zone, which **Use as hard-bad range** sends to Bad Candidate.
It starts with the first failing value, at most 10% recovery and at least 10 parts per zone.
You can use each retest value and keep the observed range, widen it to the nearest recovered part or add a tolerance.

### Kill & Catch

Parts that fail a test in a later run (caught), traced back to an earlier run of the same parts: which earlier test could have killed them?

- **Runs**: the earlier run (kill) and the later run (catch). They start on the earliest and the latest file by test time (MIR START_T), of the Files selection when it holds two or more files; ⇄ swaps them.
- **Mode badge** beside the Kill heading: **Traced** when enough caught parts link, **Guess** when the ranking is a guess, **No prediction** when nothing ranks.
  The hint symbol beside it holds the notes and warnings; it lights amber for a guess and red when nothing ranks or parts lack an ID.
- **ID warning**, beside the run pickers, appears when any part in either run has no ID under the IDs of **Part identification** (Settings), placeholder IDs such as `W0X0Y0` or `FFFFFFFF` included: for example "PF: 12 of 14 parts have no ID with your settings".
  When a test in that run looks like an ID (one distinct value per part, or wafer, X and Y tests), a **Use** button puts it first in the ID order of the current settings profile and runs the analysis again.
  It also says how many caught parts do not link.
- The status line says how far the caught parts could be attributed: traced with an earlier failure or alarm, linked without an earlier failure or alarm, no ID match, or no caught parts.
  Per-file part indices cannot link runs, and conflicting ID values are excluded from links and attempt grouping.
  The status reports caught parts left unresolved by ambiguous IDs.
  It also reports linked parts with no result on the catch test, which are left out of the control group.
  When no parts link, the note describes missing or placeholder IDs and IDs absent from the earlier run.
  No ID match is not evidence that no earlier test failed.
- When the caught parts ran on one site of the later run, the status line says so, for example "Both caught parts ran on site 3 in PF": check the socket or contactor before a test limit.
- **Catch side** (left): the later run's tests and the chart of the catch test, caught parts against the others.
  Each side's charts default to counts for a single lot and percentages when that run spans multiple lots.
  A summary line above the charts gives the caught count, for example "7070: 2 of 14 later parts caught".
  **Later results** counts the test's results in the later run, every attempt included; **Caught** counts the parts that failed it on any attempt, and the table sorts by it.
  The page opens on the test failed by the most parts across their attempts, with the later run's identity tests excluded when **Ignore the identification tests in analytics** is on.
  A passing retry of a caught part stays in the caught chart group.
  Click another test to change the selection.
- **Kill side** (right) ranks the earlier run's tests against the other parts that link to both runs, in three tiers.
  **Failed** comes first: at least two caught parts failed the test, their fail rate is at least 10 percentage points higher, and the one-sided Fisher test passes a 5% Benjamini–Hochberg threshold across the earlier tests.
  **Alarm** comes next: the same rule on alarms, counting the result's alarm flag and any instrument alarm (GDR or DTR) that names the test. A few random alarms across the run do not pass it, so they never outrank a real drift.
  Failure rates use tested parts, and alarm rates and site totals also include parts that raised an alarm without a result.
  When the test logs neither values nor valid pass or fail verdicts, the ranking cannot identify skips.
  **Abnormal** values come last, by value separation.
  The **Tier** column names each test's tier; its filter picks one tier.
- **Score** is the Kill score, from 0 to 1, banded by tier so that sorting by it keeps the tiers in order: 0.80 to 1.00 for Failed (by the excess share of caught parts that failed), 0.60 to 0.79 for Alarm (by the excess share that alarmed), and below 0.60 for Abnormal (separation times the share of caught parts the test measured, so a test that ran on few of them counts for less).
  **Sep** is the separation itself: the one-sided `|2 × AUC − 1|`, or the two-sided separation (each value's distance from the other parts' median) times 0.95, whichever is larger, so caught parts that spread both ways count too.
  Shift σ and Beyond 3σ % show the shift in robust sigma and the share beyond 3 sigma; AUC is one click away under Columns.
  The table keeps this order until you sort it by a column.
  The chart opens on the top test when it is in the Failed or Alarm tier, or when its Kill score is at least 0.236 (separation 0.4 over every caught part).
  Click any test to chart it.
- **Guard band**, above the Kill charts when the parts are traced: the limit on the charted test that best separates the caught parts from the other linked parts, how many caught parts it would have killed, and how many other linked parts it would have killed with them (the overkill), on the value each part last tested with.
- **Multi-test kill set** appears when the traced ranking makes a prediction.
  It fits cuts for the top 30 training-ranked tests and requires Youden's J of at least 0.10.
  It starts with the highest-ranked qualifying cut, then adds the cut that catches the most parts still missed, up to five rules.
  Each cut must add at least as many training catches as other training parts killed.
  The chart guard band uses all linked parts and an unrestricted Youden cut, so rule 1 may use a different test or limit.
  A part is caught when its last earlier-run reading meets any cut.
  Each row shows added and cumulative catch, how many linked caught parts lack a reading for that test, and how many good parts the individual cut would kill.
  Good parts passed their last later-run attempt and never failed the catch test.
  Displayed counts cover all linked parts, and the summary counts each good part killed by any rule once.
  With no confirmed good parts, overkill cannot be judged.
  When possible, the set holds out an earlier-run lot, a wafer within a lot, or a file before ranking the training tests and fitting cuts.
  A qualifying group holds out at least one caught part and 20 confirmed good parts, leaves enough caught and other linked parts for training, and keeps all attempts of each part together.
  At the first usable grouping level, the app prefers groups with at least three caught parts and looks for a group close to a quarter of each cohort.
  Files from the same lot's retest passes stay together.
  The summary shows held-out catch and combined overkill side by side.
  It reports that held-out catch cannot be measured if setting aside caught parts would leave too few for training or split retest attempts.
  Select **Analyse missed parts** to score up to 50 missed linked caught parts, with a count of any remaining parts.
  Each row shows up to five tests with an absolute robust z-score of at least 3 from the earlier-run median, using the Abnormal Part scorer.
- When one site (or wafer) of the earlier run holds clearly more of the caught parts than of the other linked parts (the same Fisher and Benjamini–Hochberg rule), a note under the Kill heading names it: check the socket, contactor or wafer before a test limit.
- **Caught failed** and **Others failed** count each part once if it failed the test on any earlier attempt, including a recorded failure without a value. **Caught alarms** (shown when any part alarmed) and **Others alarms** (under Columns) count alarms the same way.
  **Passed on retest** (shown when any part has one) counts, for caught and other parts, those that failed and then passed the same test on a later attempt.
  **Not tested** appears when a linked part has no outcome across its attempts for a test that logs an outcome somewhere in the run.
  For a multi-pin test, a pin counts as tested when it has a result or a failure recorded for that pin.
  A usable value or a valid pass or fail verdict counts as an outcome for any test type.
  The column reports caught and other parts separately.
  Sep, AUC, Shift σ and Beyond 3σ % use each part's last attempt; the Kill chart draws a part that failed on an earlier attempt at that attempt, and says so above the chart.
- Every attempt counts only when the attempts are in the earlier run's dataset: open the first-pass file and its retest file merged into one dataset (a retest file opened on its own is a separate run).
  When each part has only one attempt in the earlier run, for example with the retest file opened on its own or with a dedup option, a note under the Kill heading says so.
- **Kill on the left** (beside the run pickers) swaps the two sides, so the earlier run comes first as on Trace; the choice is kept. **Catch on the left** puts them back.
- Kill & Catch compares selected part text and memory wafer, X and Y across all selected rows in both runs, including the source files of merged runs.
  If several memory keys are configured, it uses the one with the most distinct values shared across runs, then the one with readings on the most rows, then the first key in Settings order.
  It tries the other configured keys on the parts left over, starting with the key that links the most of them.
  Set up those IDs in **Part identification** in Settings.
  The PRR part ID is a file index, and bare X/Y requires an explicit same-wafer choice.
  Matching part text can link runs and group retries when the device stops before logging wafer, X and Y, or when it logs a different value that cannot be assigned to another part.
  When the readings indicate that part text is numbered per run, Kill & Catch warns and leaves it out of the analysis.
  When the text is doubtful, the warning gives the number of checkable texts that disagreed with wafer, X and Y, and text alone cannot link a part.
  When a memory ID is selected and parts link by text alone, a warning appears if no shared text or memory ID could be compared using both readings.
  Matching wafer, X and Y can identify a part when its text is missing, as can happen during a manual retest.
  A part whose text and wafer, X and Y point to different known parts stays unresolved unless the other run contains the same combination of both readings.
  A disagreement in the PRR wafer and coordinates can block a match based on one ID.
  Agreement in both part text and memory wafer, X and Y supports the match even when the PRR coordinates differ.
  The status line shows how many parts each ID linked when more than one ID was used, and how many parts linked by text had different wafer, X and Y readings.
  A warning names any key ignored because one value would group too many attempts into a single part.
- When caught parts cannot be traced, **Earlier-run candidates** lists candidates from the earlier run and ranks earlier tests on them.
  The status counts caught parts whose IDs disagree or could not be trusted.
  **Possible earlier parts** shows up to 20 candidate pairs for those parts, with **same part text**, **same W,X,Y**, or both as the reason.
  **Already linked** marks an earlier part that was matched to another later part, which makes it the less likely one.
  A possible match still needs verification before it can be treated as a link.
  The same failure rule compares candidates with the other earlier parts, and Abnormal Test scoring ranks the remaining tests.
  **Flag** says why a test is there, in this order: **FAIL**, significantly more candidates failed it than other earlier parts; **ALARM**, significantly more candidates alarmed on it; **PART**, a candidate's value is abnormal; **OK**, none of these.
  When a caught part has no usable ID, the section shows the total earlier parts, how many were ruled out by a later match, and how many candidates remain against the number of unlinked caught parts.
  Candidates with an ID appear first, with separate labels and counts for IDs that were seen again but blocked and IDs that were never seen again.
  Candidates with no usable earlier ID follow.
  **Include earlier parts that passed** (beside the run pickers, on by default) decides whether earlier parts that passed can be candidates.
  Parts never sent to the later run also remain candidates, and later parts outside the caught group with no usable ID can account for some of the unmatched earlier IDs.
  Equal counts give a lead when the candidates with IDs could account for the unlinked caught parts after excluding parts first seen in the later run.
  Select a test in the candidate ranking to chart the untraced candidates against the other parts in the earlier run.
- When the analysis is uncertain and caught units lack a usable ID, the status area can suggest retesting those units with continue-on-fail turned on so they reach the wafer, X and Y tests, then opening the result as the later run.
  The same advice applies to caught parts whose IDs disagree or could not be trusted, to verify the readings.
  The advice names any offset tests required by the configured WXY key.
  If the ID tests already ran and returned an unusable value, the retest may still fail to read the ID.
  If neither run logs every test required by any configured memory ID, check **Settings**, **Part identification**.
  When a caught unit has an ID the earlier run never saw, check whether the earlier file is the right run and whether it is complete.
- When too few caught parts can be linked, for example because they failed in the later run before the tests that hold their ID, the ranking is a **guess**, and the page says so.
  Every earlier test that flags at least one part is ranked; earlier parts linked to a later part that was not caught are left out of the count.
  A part is flagged by its strongest reason, in this order:
  - **Has fails**: it failed the test on any attempt; **Fail-to-pass retest** marks one that then passed it on a later attempt.
  - **Has alarms**: it alarmed on the test.
  - **Beyond 4σ**: its value is more than 4 robust sigma (1.4826 × MAD) from the median of the earlier run.
  - **Beyond 4σ at its site**: more than 4 robust sigma from the median of its own site, for sites with at least 8 readings, so a part odd only for its site is found even when the whole site is shifted.
  - **Near limit**: it passed within 10% of the limit range of a limit (10% of the robust spread for a one-sided limit).
  A test whose values have no spread flags nothing by value.
  **Site median shift** marks a test, not a part: its median on one site sits more than 3 robust sigma from the medians of at least two other sites.
  Each site needs at least 8 readings, and the peer medians must have a positive robust spread.
  **Match** compares counts alone using `2 × min(flagged, caught) ÷ (flagged + caught)`: 1 when the test flags as many parts as were caught, 0.67 for 2 flagged against 1 caught.
  **Could explain** is the smaller of the flagged count and the sum of **Known hits** (flagged parts linked to caught parts) plus caught parts still unlinked.
  A top-ranked test that could explain zero caught parts stays in the table without a prediction.
  **Extra flags** is the flagged count minus **Could explain**.
  The table keeps the first 50 tests and every test with a Match of at least 0.33, ordered by Match, then reason, then test order.
  A test that flags more than half again or less than half as many parts as were caught is a **near-miss**, with the reason (for example "flags 2, 1 caught"): it stays in the table rather than disappearing.
  When several tests share the best Match, none is picked: the count alone cannot choose between them.
  Tests with overlapping flagged parts form a **Symptom group** when the shared parts are at least half of the union of their flags.
  Tests in the same group can share flags directly or be connected through other tests in the group.
  Select a test to see the parts it flags (up to 20, with site, X/Y, value and reason, each with **Mark**), and its chart of flagged parts against the others; **Flagged by multiple tests** lists parts that several ranked tests flag.
  When no part fails the catch test, the Kill ranking and charts clear and a warning says why.
- **Kill filters**, above the Kill table, narrow what is loaded without a new analysis: by reason, **Near-misses** or **Exact matches**, **Only unmatched candidates** (earlier parts with no link), **Same site as caught**, and **By site**, which splits the table counts and the chart by site.
  In traced and candidate rankings, **By site** shows distinct flagged parts out of the parts with a test outcome or alarm at each site.
  The filters reset when the runs change.
- Each ranked test explains itself: hover a row, or select it, for a sentence such as "7066: 2 earlier parts failed it, 2 caught; could explain 2 of 2, 0 extra".
  The hint symbol lists the method: the Match formula and floor, the sigma multiples, the site minimum, the near-limit share and the traced thresholds.
- In traced mode, a warning appears if the Failed and Alarm tiers are empty and no abnormal-value test reaches a Kill score of 0.236. There is no prediction then: pick a test to chart it.
  When neither the Failed nor the Alarm tier has a test, fewer than 10 caught parts link, and some test failed or alarmed on two of them, a note explains why two parts give limited evidence.
- Scripts and agents run the same ranking with `stdf-cypher ops run kill_catch earlier.stdf later.stdf -s early=0 -s late=1` (see `stdf-cypher ops describe kill_catch`).
  Add `-s analyse_missed=true` to return the Abnormal Part drill-down.
  Add `-s test=7066` to explain one earlier test even when it is not ranked (with the reason it was left out), and `-s top=10` to bound the ranking.
  `stdf-cypher ops run id_detect run.stdf -s ds=0` lists the tests of a run that look like part IDs.
  Bare X/Y requires `allow_xy=true` as well as an explicit `xy` key.
  Use it only when both runs tested the same wafer.

The part filter of the side panel applies to both runs.
Both runs use the same chart cards as Test (This file), two per side (a histogram above a trend), so the screen holds four; each card's kind can be changed.
Right-click a point on either trend to mark its part, or choose **Mark** beside an untraced candidate.

### ID Check

The parts of one run that share an ID: two units with the same ID, or one unit tested twice without a retest flag.
The list shows every open run with its status, and a click on a run lists its repeated IDs with the part, site, touchdown, bins and result of each.

- **Repeated**: at least one ID is on two or more parts of the run.
- **Looped** means at least five different IDs repeat and at least half of all IDs repeat, rarely in the same touchdown.
  These runs give no warning.
- **Clean**: every ID is on one part.
- **No ID**: no part has one of the IDs set in Settings, Part identification.

**Same touchdown** marks an ID on two sites at once: that cannot be one unit, so the reading or the programmed ID is wrong.
Touchdowns are estimated from the order of the parts in the file.
A part the tester flagged as a retest (PART_FLG) replaces its earlier test on purpose, so it is counted under **Retests** and not as a repeat.
**ID** picks the ID to check by; **Auto** takes the first ID of Settings that at least half of the parts have.
A combined ID kept in one test can round to the same number as another ID.
At 16,777,216 and above, the check leaves out repeats that another ID tells apart.
**Mark** crosses the parts on every chart (at most 50 marks), and **Copy IDs** copies the repeated IDs.
Each file is also checked after it opens: a file with repeated IDs, and its lot, get an **ID** badge in Files, and the status bar shows the count, which opens this page.

### Alarms

Instrument alarms and the other records of a file (datalog text and generic data), each with the parts it belongs to: the part of the site it names, or every part being tested when it names no site ("all parts being tested (N)").
A record written between parts has **No linked part**.
**Alarms** shows the alarm records and **All records** every record; **Group by** counts them by alarm ID, instrument or pin, test, site, part or record, and a click on a group shows its records.
An alarm belongs to a part, during a test, on a pin; a test shown as **≈** is inferred: the alarm was logged on a measurement or suite, and the test is its first.
Click a record to see the records written around it and its part's results.
Tick records and choose **Mark selected**, or **Mark shown** for the parts of every record found (at most 50 marked parts in all), to see them crossed on the charts; **Use as filter** keeps those parts on every page.
Right-click a record to show its part on another page, and from a marked part's menu choose **Show this part in > Alarms** to see that part's records here.
Yield shows how many alarms a file has, with **Open Alarms**.

### Failure Investigation

#### Quick leads

Open **Quick leads** to compare parts without setting up a case.
It starts with the open raw files, the current part filter and bad versus good parts.
Choose files, a hard bin, a soft bin or a failed test number (all pins), or enter your own group filters and press **Rank leads**.
Use a lot result on its own, without its source files.
Clear the part filter if it leaves only good parts.

The last attempt wins before filtering, using wafer and X/Y or, failing that, part text.
Rows without either identity stay separate.
Runs follow file start time, run name and original row order.
Distinct first runs keep same-named wafers separate, while a declared retest can replace a matching part in the same lot.
The failing group wins ties between filters.
Earlier attempts, cut-off records, filtered rows, missing verdicts and parts outside both groups make up **Neither**.
Ranking needs 5 failing and 20 reference parts.

Each row compares the failing share for one value with the share among other known values.
Run order uses up to 20 equal slices of the compared parts.
Test rows compare each outer 5% of the pooled readings with the rest, keeping ties together.
Only recorded readings or known functional verdicts enter that comparison.
Missing readings can reflect stop-on-fail.
AUC is the chance a failing reading exceeds a reference reading, giving half credit for ties.
An AUC near 0.5 can still go with extra failures in both tails.

**Strong** lists increased shares by the lower end of their 95% Newcombe-Wilson interval in percentage points.
Intervals describe individual comparisons.
The adjusted p value uses Benjamini-Hochberg across all one-sided Fisher comparisons, including both test directions.
**Weak** keeps increases with adjusted p above 0.05, a lower bound at or below zero, or fewer than 5 failing or 10 reference observations.
Tests used by the filters, failures sharing the chosen hard or soft bins and the first failing test appear apart from the ranking.
**Joined leads** compares strong leads sharing at least 80% of the smaller set of failing parts.
Within-group notes describe the observed direction only when every level allows a comparison.
These are leads to check, not proof.

Select a lead for a page of supporting parts from both groups.
**Set part filter** uses all supporting source rows, including other pages, and opens the current page of parts' first dataset.
**Open Site**, **Open Wafer** or **Open Test** takes you to that dataset for inspection.
The **CSV** and **HTML report** beside the counts include all results, group definitions, files, exclusions, method and overlap notes.
If the scan exceeds 200 million part/test pairs or the overlap checks are too large, choose fewer files.

#### Case steps

One case for a failure that spans lots: issue lots, clean lots, files to screen, the failing test, the part identity and the loadboard test.
Set the issue lot's first run, the retest on which good parts failed and any retests of those rejects.
**Good parts are** starts at `pass`.
The recovery window starts at the lot with the most hard-bad parts and uses its observed range.
You can choose a lot, widen its range to the nearest recovered part or add a tolerance.
**Save** keeps the case in app settings, and **Save as…** writes it as a file where you choose.
**Load** can reopen its files from a saved case or a case file path.
Five steps reuse it: the retest and recovery window, bad candidates, commonality across lots, a signature learned from the first issue lot, and a screen of the other files.

### Correlation

- **Unit correlation**: the same parts on two testers, paired by their IDs. Tests with different units are named and skipped without conversion. Eligible tests are CORRELATED, OFFSET or UNCORRELATED, with a bin-agreement matrix.
  Pick an ID for each file; the starting thresholds are r of 0.9 and offset of 5% of the limit range.
- **Test-to-test**: a Pearson or Spearman matrix with the strongest pairs.
  It starts with Pearson, up to 60 tests and a minimum absolute r of 0.7; you can supply a test list.
  Any scatter of two tests also offers **Parts ellipse** (off, 90%, 95% or 99%) in its chart options under **Statistics**, drawing a bivariate normal region expected to hold that share of parts (one per group in its colour) from all shown pairs when at least 10 non-singular pairs are present.
- Choose **Functional failure matrix** under **Analysis** for the current dataset and part filter.
  The initial selection takes up to 30 functional tests by failure count.
  Choose up to 100 and set the minimum number of complete rows with both verdicts known.
  A recorded failure wins over a repeated pass.
  The conditional percentage uses rows where A failed and B had a verdict.
  Phi measures association from −1 to 1 and is unavailable for a constant outcome.
  A dash means unavailable or below the minimum, and zero is an observed value.
  Select a cell to inspect parts, swap direction, check missing verdicts or mark a part.
  Vector names come from recorded failures and may be absent.
  Expand **Failure coverage** to rank tests by sole failures across the applied selection, even when the minimum jointly tested hides all pairs.
  A failure is **sole** if every other selected test passed, **shared** if another failed, and **unresolved** if no other failure was recorded and at least one verdict is missing.
  The three counts add up to the test's failures.
  Stop-on-fail can hide later outcomes, so zero sole failures cannot establish that a test is safe to remove.
  Select a nonzero count to see matching parts, mark a part or download the current page.
  **Coverage CSV** exports all selected tests and their counts, and the HTML report includes both coverage and pairs.
  Expand **Test redundancy & skip replay** (collapsed by default) to inspect parametric and functional tests together for unique, shared and unresolved catches, greedy covering sets, and skip replay with per-test time savings pre-filled from TSR `TEST_TIM` when the file carries it (typed values override the file).
  Pins of one multi-pin record count as one test record (shown with its pin count), so pins never cover each other and skipping any pin skips the record.
  A failing result on a good-binned part is not a catch; catches and replay outcomes count only bad parts, and every test is judged against all non-ambiguous tests in each file even when the table is narrowed by kind.
  A test with zero unique catches, at least the minimum failing bad parts (default 5) and complete evidence is labelled caught nothing alone in these files, never safe to remove; stop-on-fail gaps are counted as not enough evidence in the same summary line.
  Tick tests to replay skipping them on the same or separate check files (changing **Choose from** clears ticks until redundancy is run again); skipped keys missing from a check file are reported per file, and parts caught only by a same-name test under another number are counted as unknown.
  Replay checks each source in a merged file separately and lists renumbered catches in the table and exports.
  A renumbered test contributes no time saving unless you tick its own key.
  Optionally enter per-test times in ms (one box per ticked test, or paste/load two-column text by test key or unique test number; window-only, since STDF stores no per-test time) to compute per-part time removed from what each replayed part actually executed, total and mean per part, share of recorded part test time over timed parts, lower-bound notices for untimed skipped tests, warnings when entered times exceed recorded part test time, and a parallel-site note when several sites are present.
  Enter one time for a multi-pin record, shared by all pins.
  A test that ran with an unknown verdict still contributes time, without changing which tests count as catches.
  Separate the key and milliseconds with a tab, semicolon or comma and quote fields containing the separator.
  Use a tab or semicolon for decimal commas.
  Changing **Choose from** or **Check on** clears entered times.
  Changing ticks keeps the times and clears the old replay.
  Review escaped and unknown bad parts page by page, and export full matching parts (up to 10,000) with all warnings and entered times as CSV or HTML reports.
  Stop-on-fail can hide joint outcomes.
  Export all included pairs as CSV or HTML, or download the current page of parts.
- **Target**: tests ranked by their correlation with fail or with another test.
  It starts with Spearman and offers Pearson.

### ANOVA

One-way ANOVA (F, p, eta squared), Kruskal-Wallis and Brown-Forsythe/Levene for every test, against site, head, wafer, file, bin, X, Y, the loadboard or any test's value.
P-values are corrected with Benjamini-Hochberg.
**Factor** starts at site and **Min parts / group** at 5.
Click a test for its group means and box plots.

### Gage R&R

It opens on the runs of the active lot.
Choose up to 32 files in trial order, then **Run study** to separate measurement variation from part variation.
The part filter applies first.
Auto uses wafer and die coordinates when available in every file, otherwise part text.
A lot result cannot be part of a study, as it repeats the readings of its runs.
Choose a matching key explicitly for logged IDs or other identifiers.
Each identity test must match by number and name in every file.
Only use part ID if its numbers really identify the same parts across trials.
Group by file, tester node, load board, site or custom label (equal labels combine files), up to 32 appraisers.
One appraiser measures repeatability alone.

By default a part must pass every trial.
For each numeric test, keep the first r finite readings per part and appraiser, in file and test order.
Choose r ≥ 2 to retain the most readings with at least two complete parts, breaking ties toward more trials.
Fewer than ten parts or three trials triggers a warning.
Functional tests, missing tests and incompatible units are skipped.
Gage uses the limits shared by the retained readings.
If they vary, the warning shows the nominal limits used for tolerance.
These come from the first file unless it states a different unit, in which case they come from the first retained reading’s file.

**ANOVA** fits crossed random effects with p parts and a appraisers.
Repeatability variance EV² is the error mean square E.
With interaction mean square I, interaction variance is (I − E)/r, appraiser variance is (MS appraiser − I)/(p × r) and part variance PV² is (MS part − I)/(a × r).
Negative estimates become zero.
When the interaction F test gives a probability above 0.25, combine its sum of squares and degrees of freedom with error, use that pooled mean square for E and I, and set interaction variance to zero.
With one appraiser use E for I.
Reproducibility AV² adds appraiser and interaction variances.

**Average and range** uses EV = mean cell range / d2(r), AV² = max(0, (range of appraiser means / d2*(a))² − EV²/(p × r)) and PV = range of part means / d2*(p).
For a normal sample with unit variance, d2 and d3 are the mean and standard deviation of its range, and d2* = √(d2² + d3²).
The range chart upper control limit is mean range × (1 + 3 × d3(r)/d2(r)).

GRR² = EV² + AV² and total variation TV² = GRR² + PV².
Percentages use 100 × k × component / tolerance or 100 × component / TV.
Set k to 6 (default), 5.15 or another positive value.
Tolerance is high minus low, or twice the absolute distance from the mean to a lone limit.
Without positive tolerance the grade uses total variation.
By default GRR through 10% is acceptable, through 30% marginal and above that unacceptable.
Change both bounds under **Result thresholds**.
Distinct categories (NDC) = max(1, floor(1.41 × PV / GRR)), blank when GRR is zero.

The worst test opens first; tests without a tolerance come after the others.
Select a result count to filter the tests, or a test row to inspect its charts.
The reading, range and box charts show up to 60 parts, spread evenly from the lowest mean to the highest, while the estimates use all retained parts.
Crossing mean lines suggest interaction.
Click a part marker to look it up in Part Trace.

### Abnormal Part

Five detectors combined into one score per part: robust z (median and MAD), static PAT limits, wafer nearest-neighbour residual, Mahalanobis distance and Isolation Forest.
Each detector starts enabled; robust k, PAT k, NNR k and the forest cutoff start at 6, 6, 5 and 0.62.
Turn on **passing parts only** to screen just the good parts, then click **Detect**.
Each part lists its top contributing tests.
Pick a wafer for the anomaly map when several are available, or click a flagged part for its results.
The **Unit** column shows CWXY when the configured tests have results for the part, then ULT (part text) or another configured identity.
It shows **No ID** when the row has no usable identity.
The Part ID index is available separately through **Columns**.
Use the table's **Columns** menu to show the individual identifiers.
For Wafer, X and Y, **Coordinates** can use CWXY with STDF records as a fallback, or use the STDF records throughout.
Choose a **Chart test** for its histogram, trend, box plot and probability plot by site.
Tick one or more rows and click **Mark selected**, or click **Mark shown** to mark all rows matching the table search, up to the session's 50-part limit.
The marks appear under **Marked parts** in Pages in Workspace or in the side panel in Classic.
**Use as filter** immediately applies a part filter for the listed flagged parts.

### Abnormal Test

**Site score** shows the worst Site misalignment score against the first eligible head and site.
**Repeated readings** lists unusually long runs of identical numeric readings at a head and site in one file.
Missing readings and other sites do not interrupt a run.
The minimum length is 5 and can be lowered to 3.
The check skips values that are common in the file, constant tests and tests whose readings often repeat by nature, such as a wafer number or die position.
Click a run to open the test.
You can also add this table to a report.

The tests where one part reads off from the other parts, or one site from the other sites, also in a file of a few parts.

- **A part** is held against the other parts of its site, or of the whole file when its site has fewer parts than **Parts a site needs** (5 by default): its distance from their median, in their sigma.
  Each part is left out of what it is measured against, so in a file of six parts the odd one does not hide itself.
  **Part σ** is that distance made fair across file sizes: with few parts to go by it counts for less (a Student t prediction), and among many parts the largest by chance is not off (the chance is scaled by the number of parts of the test, also when each part is read against its own site, so more sites do not mean more flags).
  Among many parts, the sigma is that of the bulk of them, so a few far parts (opens, shorts) do not widen it and hide themselves.
  So 2.5 means about the same in a file of six as in one of thousands; plain parts flag a test about once in a hundred.
- **A site** is held against the other sites: its median's shift from the median of the other sites' medians, in the sigma within a site; **Spread ×** shows when a site spreads more than the others.
- A part is off past **Part off at, σ** (2.5 by default), a site past **Site off at, σ** (1.5), and both only when the gap is at least **Least gap, % of limits** (1%) of the limit range, so a tight test does not flag a wobble no one would see.
  A test without both limits takes the gap as a % of its median, or of the spread of its values when the median is 0.

**Within the limits only** (off by default) takes only the results inside the limits that apply to each part, so the page finds passing parts that read a bit off rather than the parts the tester already failed; left off, every result counts.
**Defaults** restores the four thresholds and the limits-only choice.
The tests list shows, for each test, the **Odd part ID** and **Its site**, and the **Odd site**; filter **Its site** with `=7` for the tests whose odd part is on site 7.
It puts flagged tests first (**Flag**: PART, SITE or both) and shows only those at first; its filter under Flag shows them all.
Click a test to open four chart cards by site with the same controls as Test (This file).
The trend rings the parts furthest off, and right-clicking a point marks it across the app.

### Match Part

Finds the same physical parts in two files by part text, wafer and X/Y, or datalogged tests, and makes a `$name` part set in both.
The key picker also offers PRR Part ID as a manually selected file index.
If the file has no usable identity, pick one in **Settings > Part identification**.
Pick each file, its ID and its filter separately.
A repeated ID is a retest of one part, and its last test is paired.
An ID that several dies of one file share, such as wafer, X and Y tests read without their offset tests, names no single part: those parts are left unpaired, and a note says how many.
Such dies are told apart by the wafer, X and Y of their part records, so a file without them, such as most final test files, cannot be checked this way.
Correlation, Bad Candidate, Failure Investigation and Kill & Catch leave them out too.
From there: find marker tests, make matched and unmatched datasets, open Split with the groups filled in, the **dual view** (test X of file A against test Y of file B over the same units), and all results of one matched unit side by side.
The dual view starts by colouring parts by A's pass or fail and lets you change the field and which file supplies it.

### Marker Search

Which tests set one population apart from another: file A against file B, or a group of parts against the rest of one file (optionally with drift against a second file of the same units).
It starts in file mode if several datasets are open and group mode otherwise.
Use separate filters for A and B, or enter the group and an optional reference filter in group mode.
Tests match by number and name by default; you can match by number alone or name alone.
**Marker candidates** ranks every test by several signals at once: separation, tails, PAT, ANOVA, drift, correlation break and a random forest. Tick the **Score methods** that count; the ranking follows at once without running again.
Below it: box plots of the top tests, a volcano plot, bin deltas and the full two-way table (mean and median shift in sigma and in % of the limit range, sigma ratio, Welch t-test, Kolmogorov-Smirnov and Benjamini-Hochberg q-values).

### Signature Check

Learns a failure signature from the bad candidates and screens other files with it.
Pick the first file, candidate set and population filter, or carry them over from Bad Candidate.
**Leave out $marginal** omits that set from the analysis.
Each test gets the threshold rule that best separates the candidates from normal parts.
A **reference pool** of good parts (clean lots, parts that stayed good on a 100% retest, confirmed good parts) prunes rules that raise false alarms.
All three sources start enabled and can be unticked separately.
Add clean lots, run and retest pairs, or files to screen as needed.
**Rules in the signature (max)** starts at 5.
The signature is built step by step and never does worse than its best single rule.
Rules are also shown as part filters, such as `t[1290] > 20.723`.

## Predict

### Limit Screening

Which tests can take a tighter limit, or a relative test, without losing yield.
**Yield loss** finds the tests worth it over many lots; **Validate**, under Simulate, checks the tests once they are in the program.
**Report** and **Excel** save it, and Reports, **From a page**, makes the same from the setup of the page.

### Limit Screening, yield loss

Shows which tests survive new limits before anyone sets them: every test is judged by one method, and the page shows how much yield each would take over many lots.
Open the lots first; 50 or more with a good population give a reliable answer.

The work goes in this order.

1. Choose the method, then set **K** and the **Target loss %**, for example 0.1 or 0.3.
2. Choose **Pick within target**, or tick tests one by one.
3. Read the yield loss of the picked tests together, above the chart. A part that several tests reject counts once.
4. Put the limits or the relative tests in the program. **Validate**, under Simulate, checks relative tests and names the picked ones that have none yet.

| Method | How a reading is judged |
|---|---|
| From a file | Check good parts against imported limits, keeping any tighter recorded side. |
| Static PAT | Median ± K robust sigma of the good readings of all these lots together. |
| Dynamic PAT | The same for each lot, each wafer or each site of a lot. |
| Mean ± K sigma | Mean and sample sigma of the good readings of all these lots together. |
| Johnson | The points of a fitted curve that match ± K sigma, from the good readings of all these lots together. |
| Dynamic PAT, all units so far | Against the running mean and sigma of its file and site, as a relative test (pseudo ESD) does in a test program. |

[How values are calculated](10-calculations.md) gives the formulas.
Each method keeps its own settings and picks.
The limits are judged on the lots they were set from, so later lots can lose more.

| Setting | What it does |
|---|---|
| Files | The files counted. Unless you choose others, the first runs (mode T, R or C) of the program in view. |
| K | The sigma multiplier. A test can have its own in the K column. |
| Compare K | Up to 8 more K, each with its loss in a column of its own. |
| Not judged | All units so far: how many good parts at the start of each file only build the mean and sigma. |
| Min readings | The other methods: the fewest good readings that limits are set from. |

For Static and Dynamic PAT, **Robust sigma** uses 1.4826 × median absolute deviation (MAD) by default or (Q3 − Q1) / 1.349 for IQR.
Earlier setups and scenarios keep MAD.

Choose **K from data** for Static PAT or Mean ± K sigma to pool finite readings from passing parts in the selected files.
**Normal** uses the Anderson-Darling test at 5%, with too few readings or distinct values marked as unavailable.
The center and sigma are the median and selected robust sigma for Static PAT or the mean and sample sigma for Mean ± K sigma.
For each s from 3 to 6, p is the probability below −s on the standard normal curve.
With q the linearly interpolated sample quantile, K low = (center − q(p)) / sigma and K high = (q(1 − p) − center) / sigma.
A dash means fewer than 1 / p readings or no usable spread.
**Furthest** uses the minimum and maximum instead, so the fitted limits include every good reading before rounding and capping.
Click either number to apply both sides to that test, or use Undo to restore the previous K.
The table stays open while you set more tests.
The **K** column shows low / high when they differ.
Typing one number sets both sides and clearing it restores the common K.
**Lowest K in target** compares only equal-sided settings.
Ask Chipper “What low and high K match the three-sigma tails of my passing readings with Static PAT and IQR?”

With all units so far, each site of a file keeps a mean and sigma of its own, and only good parts enter them.
A part is rejected when it lies K sigmas or more from the running mean, itself included, and a rejected part does not enter the mean and sigma of later parts.
A reading outside the recorded limits of its test does not enter them either.
With the other methods, a reading already outside its recorded limits is not counted as a loss, and a new limit looser than the recorded one keeps the recorded one.

| Column | What it shows |
|---|---|
| Result | **Within** or **Above** the target, or **Cannot judge** when no part could be rejected: too few parts, readings that never change, or no curve that fits. Rest the pointer on it for the reason. |
| New LL, New UL | The limits, where all lots share them. |
| Loss % | The good parts the test would reject, as a share of all parts. |
| Loss % at 9, 12, … | The loss at each K compared. A dash means that no part could be rejected at that K. |
| Lowest K in target | The lowest K tried that could reject parts and whose loss meets the target. |
| Worst lot | The lot that loses most. Click it to list the tests that reject parts in it, or click a lot in the chart. |
| Judged % | The share of readings that could be rejected: for all units so far those late enough in their file and site for that K, for the others those in a group that has limits. At a low share, a small loss says little. |

With all units so far, at K 6 the 38th part of a site is the first that can be rejected, at K 15 the 227th.
Click a test to see its trend, with the rejected parts marked, in its worst lot.

The chart shows the loss by lot, by site, or as a map of both; the dashed line is the target.

**Load limits** switches to **From a file** and picks the enabled tests that matched.
Each new lower limit is the greater of the file and recorded lower limits, and each new upper limit is the lesser of the two upper limits.
A blank or open side keeps any recorded bound.
Loss % = 100 × distinct passing parts newly outside at least one picked limit / selected parts.
**Save limits** writes the picked tests, or all judged tests if none are picked, for methods with fixed limits.
Ask Chipper “How many passing parts would be lost with a new low of 2 and high of 4 on test 1:T?”

**Export CSV** saves two files, for the picked tests or for all when none is picked: one with a row for each test and a column for each site, one with a row for each lot and site and a column for each test.
Methods with one pair of limits for all lots add a third file with the new and the recorded limits of each test.
**HTML report** saves one page with the charts, the summary, the lots above the target and the tests, and the trend of the worst test in up to ten of those lots.
Print that page from a browser to get a PDF.

### Simulate

**Scenario** simulates one result, **Formula** builds a formula from blocks, **Validate** checks every relative test the program recorded, and **All tests** tries new limits on many recorded tests.
None of them changes the file, its results or any other page.

### Simulate, scenario

A scenario is a result, the limits that judge it and, if you want, a recorded test to check it against.

**Result** is one of these.

| Result | What it computes for each part |
|---|---|
| Recorded test | The readings of one test. |
| Delta (A − B) | Test A minus test B; the arrow button swaps them. |
| Matching (max − min) | The largest minus the smallest reading of 2 to 8 tests. |
| Formula | Arithmetic on tests, such as `max(T1010, T1020) - T1030`, written as for a calculated test; `min` and `max` take two or more values. |
| Running deviation (σ) | How many running sigmas each unit of a reference test lies from the running mean. |
| Predicted (experimental) | A straight-line fit of one test from 1 to 5 others. |

A part that lacks one of the readings has no result and counts as **Missing**.
Units are never converted, and a note says when the inputs have different units.
Under **From**, a formula can start from a formula saved on the Formula tab or from one of the window's calculated tests.
**Edit as blocks** opens it on the [Formula tab](#simulate-formula).

A formula can also be several lines of plain steps that carry values from one unit to the next:

```text
keep n, sum

n = n + 1
sum = sum + T1000

if n < 10
    return 0
end

return T1000 - sum / n
```

**Running deviation example** fills in the correct running deviation of the current test and checks it against itself, so every later change to it shows as differing units, from the first one on.
**Spreadsheet example** fills in the formula of the spreadsheet once used for this check, column by column, against the correct running deviation.
Checked against a recorded relative test, a formula with steps follows the units that the program counted, when that agrees better; a note gives their number.

* `keep` names the values that carry over; they start at 0 for each site of each file. `keep n = 1` starts at 1.
* `if`, `else if`, `else` and `end` choose between steps; `and`, `or`, `not`, `==`, `!=`, `<`, `<=`, `>` and `>=` compare.
* A unit that fails the program gets its result but changes no kept value.
* `^` is a power, and `abs`, `sqrt`, `log10`, `log` (natural), `exp`, `min` and `max` are available; loops are not.
* `#` starts a comment.
* The steps end with `return` and the result.

Lines of a C++ test program can be pasted as well, with their types, `;`, `{ }`, `&&`, `||`, `? :`, `+=` and comments.
An index such as `mean[site][i]` is ignored, because each site has values of its own, and all numbers are decimals, so `1 / 2` is 0.5.
Two numbered places of one name, such as `a[0]` and `a[1]`, are refused, as are casts that drop decimals, such as `(int)`.

**Run** or Ctrl+Enter applies a change; a mistake is named with its line.
A unit without a reading of one of the tests is skipped and changes nothing.

**Save as calculated test** below the statistics keeps a delta, a matching result or a formula as a calculated test.

**Running deviation (σ)** makes a new test from a reference test, as a test program does with a relative test (pseudo ESD).
Its value is (reading − running mean) / running sigma, with the unit itself in the mean and sigma; it is 0 for the first unit and while all readings are equal.
**K** stands under **Limits**: a unit whose value reaches it is rejected and stays out of the running set, and so does a unit outside the limits of the reference test.
Leave **K** blank to use the limit of the test in **Check against**, or 6 without one.
Each site of a file has a set of its own, because sites vary in their own way.
Only units that pass the program enter the set; the others still get a value.
The reference test has a chart of its own above, whose trend shows the running mean and the range in which a unit is accepted; the relative test stands below, with ± K.
To validate a relative test that the program records, choose it under **Check against**.
A running program cannot know yet which units fail a later test, so some of them can be in its set.
When the recorded values show that, the result counts the units that the program counted, and a note gives their number.
Values count as equal within 0.002, or more for a unit whose reading is too coarse for that.
**First at** names the first unit that differs, because a wrong mean or sigma carries on to the units after it.
The **Units** tab lists the reading, running mean, running sigma, relative and recorded value of each unit, and marks it **Correct** or **Incorrect**; it can be saved as CSV.
The **Formula** tab works the formula through with the numbers of one part, and **Copy code** copies the steps.
With n units in the set before, the steps are:

```text
newMean  = (1 - 1/(n+1)) * mean + x/(n+1)
newSigma = sqrt((n-1)/n * sigma^2 + (x - mean)^2 / (n+1))
relative = (x - newMean) / newSigma, or 0 when newSigma is 0
```

Parts left out by a filter are left out of the running set too, so compare without a filter.

A prediction is fitted on every second complete part and scored on the others, so **R²** and **RMS error** come from parts the fit has not seen.
It needs at least 30 complete parts.

The tests a result is made from stand above it, each in a small chart of its own: A and B of a delta, every test of a matching or a formula, and the tests of a prediction.
They follow the chart type and the split.
Drag a chart by the handle before its name to the left, right, top or bottom of another, or focus the handle and use the arrow keys; a row holds up to four.
The arrangement is kept, and a double-click on a handle puts all charts back.
**Add to dashboard** keeps the charts in the same arrangement.
**Update card** changes the cards added together, or just the one card for older dashboards.
Both buttons wait for a result from the current scenario.
In the trend of a running deviation, its test shows the running mean and the range in which a unit is accepted.

**Check against** compares the result with a recorded test, for example the delta that the program already measures.
Choose the test; the two then have a chart each, **Simulated result** and **Against**.
They sit beside each other when there is room, otherwise one below the other.
When the units differ, the line above the chart says **Units differ**, because such values cannot be equal; units are not converted.
Otherwise the line above the chart then says **Matches** or how many parts differ, the largest difference with its part, and how many verdicts change.
Two values count as equal when rounding alone can explain their difference, because STDF stores readings in single precision.
Each part is compared within its own rounding, carried through the formula; point at **Equal** to see the usual size.
Where rounding can bring a divisor or a logarithm to 0, a part counts as equal only without any difference, and a note gives the number of such parts.
A prediction counts as equal within 3 times its RMS error.
The recorded limits of the check test apply, and the simulated verdict takes the place of that test's own.

**Limits** has eleven methods: as set, static (limits that stay fixed) and dynamic (limits that follow the lot).
Static limits are meant for past lots; fitted on the lot they judge, they learn from that lot too.
[PAT and its other names](10-calculations.md#pat-and-its-other-names) explains the terms.

| Method | Limits |
|---|---|
| Recorded | Those in the file. |
| Typed | Your own; blank keeps the recorded side and `none` removes it. |
| Static PAT | Median ± K robust sigma of all passing parts. |
| Mean ± K sigma | Mean and sample sigma of the passing parts. |
| Johnson | The points of a fitted curve that match ± K sigma of a normal distribution. |
| Percentiles | The low and high percentiles you set. |
| Target Cpk | Limits that give the Cpk you ask for. |
| Dynamic PAT | Median ± K robust sigma for each lot, wafer or site with enough passing parts. |
| Dynamic PAT, last 30 units | The mean of the last 30 good units ± K of their sigma. |
| Dynamic PAT, all units so far | The mean of all good units so far ± K sigma, in test order. |
| Moving mean, % of limits | The mean of the last 10 good units ± a percentage of UL − LL. |

Limits are fitted on the passing parts in view, and every part in view is judged by them.
For Static and Dynamic PAT, choose **MAD** (default) or **IQR** under **Robust sigma**, with the same formulas as Yield loss.
K goes up to 1000.
A computed side that would be looser than the recorded side keeps the recorded value, and a note says so, with the lots, wafers or sites it holds for when not all.
Typed limits are used as they are.
For a recorded test, **Load limits** sets that test’s limits to **Typed** in one undo step.
**Save limits** writes that test alone.
A moving or grouped fit needs a single pair of limits to save.
In a histogram, drag **LL** or **UL**, move the focused handle with the left and right arrow keys, or right-click to set a limit; the method becomes **Typed**.

**Moving mean, % of limits** and **Dynamic PAT, last 30 units** go through the parts in test order, for each site of each file.
They compare a unit with the **Last** good units before it, 10 or 30 unless you change it (2 to 200), and start once there are that many.
The unit itself is not in the mean, a rejected unit does not enter it, and neither does a unit outside the recorded limits.
**Moving mean, % of limits** needs both recorded limits, because its limit is a percentage of the range between them.
After a lasting shift, both can go on rejecting, because no rejected unit moves the mean.

**Dynamic PAT, all units so far** goes through the parts in test order and starts again at each site of each source file.
It keeps the mean and sigma of the units that passed and rejects a unit whose distance from the mean is K sigma or more.
A rejected unit leaves the running set, and so does a unit outside the recorded limits.
By default the unit being judged counts in its own mean and sigma.
Its distance can then never exceed (n − 1) / √n sigma, so with K = 6 no unit before the 38th can be rejected.
Clear **Unit in its own mean and sigma** to judge each unit against the earlier ones only, from the third unit on.
The recorded limits hold throughout, and the trend draws the limits each part was judged by.
A red cross marks each part outside its limits on every simulated trend.

**Johnson** suits skewed or bounded results, where mean ± K sigma fits badly.
It fits the bounded, the unbounded and the lognormal curve of the Johnson family and keeps the one nearest to the data.
It needs at least 100 readings.
No limits are given when the data has two clear peaks, when readings lie outside the fitted range, or when the largest distance between the curve and the data (the Kolmogorov-Smirnov distance) is more than 0.9 / √n, or 0.02 for large samples; the recorded limits then stay.
The distance is taken at both edges of each value, which reach halfway to its nearest neighbour, so many readings held at one value count against the fit while a coarse resolution alone does not.
A note says when the limits lie beyond the readings and are extrapolated, which is usual at 6 sigma.

**Yield** counts as on **All tests**: a part is lost, recovered or unproven, and the range excludes and includes unproven parts.
A new result without a check adds a test, so it can only lose parts.

The tabs below the chart hold the rest.

- **Statistics**: the simulated and the recorded result side by side, then one row for each site or lot when the chart is split, and one for each group of fitted limits.
- **Differing parts** or **Changed parts**: up to 200 parts, the largest differences first.
  Click a part to open it in Part Trace, or choose **Mark shown**.
- **Compare limits**: every method on this result, with the limits, the parts lost, the parts outside, Cpk and yield; click a row to use it.
- **Saved scenarios**: the scenarios kept with **Save…** for this test program.
  Click one to open it, or tick two or more to compare them.

Saved scenarios are kept in Settings under the program name, and a saved session holds those of every open file's program.
Ctrl+Z and Ctrl+Y undo and redo each change.

**Add to dashboard** puts the scenario on the active dashboard as **Simulated test** cards, one for each chart, with their own copy.
Select a word in the card's heading to change the result, the tests, the check, the limits, the chart or the split.
The card follows the dashboard's slicers and covers all open files.
**Open in Simulate** in its More menu loads the card's scenario, and **Update card** then writes your changes back.

### Simulate, formula

Builds a formula from blocks, with the simulated result and the same formula as text beside it.
It has a scenario of its own, so nothing on the Scenario tab changes until you choose **Use in Simulate**.

| Block | What it does |
|---|---|
| Set value | Gives a name a value, such as `delta` the value `T1010 - T1020`. |
| If, If / else | Runs the blocks inside it only when the condition holds. |
| Keep value | Names the values that carry over to the next unit; they start at 0, or at the number given. |
| Return | Ends the steps with the result. |
| Note | A comment. |

Click a block in the list to add it, or drag it into place.
Drag a block by its name to move it, also into or out of an If; from the keyboard, Alt+Up and Alt+Down move it, Alt+Right and Alt+Left move it into and out of an If, and Delete removes it.
Click a block's name to choose it, and new blocks go after it; choose an empty place in an If to fill it.

**Examples** fill in a complete formula on the test in use: delta, matching, ratio, offset and gain, mean of tests, drift from the first unit, step from the last unit, running mean, smoothed value and the three dynamic limits that work from unit to unit.
Moving mean, % of limits and Dynamic PAT, last 30 units keep the last 10 and 30 good units in `u1`, `u2` and so on, and open with ± 10% and ± 6 as limits; change those under **Limits** too when you change them in the formula.
The Dynamic PAT, all units so far example is checked against the correct result, so a change that makes it wrong shows at once.

**Math as** shows the arithmetic inside the blocks as text or as blocks of its own, with a choice for each sign and test.

**Text** holds the same formula as Pseudocode, C, C++, Java or VB.
It can be edited there too: a change reaches the blocks and the chart shortly after you stop typing, or at once with Ctrl+Enter.
A mistake is named with its line, and the last good formula stays in use.
A unit whose arithmetic has no answer, such as the root of a negative number, gets no result.
To bring in code from a test program, paste its lines without the function around them and without loops, then choose its style: it is read in the style you choose.
Every style gives the same result, because the formula always runs as the same plain steps.

Kept values start again at each site of each file, and a unit that fails the program does not change them.
**Save…** keeps the formula by name for this test program, under **Saved**.
A saved formula can be the result of a scenario, and **Check against** holds it against a recorded test.

### Simulate, validate

Checks that a program follows the formula: all relative tests of a file are checked at once, in place of a spreadsheet for each.
Every unit of every test is compared with the correct result, worked out here from the readings of its reference test.

The list fills itself.
A test is taken as a relative test when its name holds the word *relative*, when *REL* stands beside the name of another test, or when its readings are the correct result of another test.
Its reference is found the same way, by name and by readings.

| Column | What it shows |
|---|---|
| Result | **Matches** when every unit agrees, **Differs** when one or more do not, **No reference** when none was found, **No readings** when no unit has both. |
| Reference | The test it was checked against. Click it to choose another; the arrow button beside a chosen one pairs automatically again. |
| K | The K of the running set, from the test's own limits, or 6 when it has none. Type another to replace it. |
| Units, Differ | How many units were compared, and how many of them do not agree. |
| First wrong part | The first unit that differs, with its recorded and its correct value. A running value goes wrong from one unit on, so look here first. |
| Largest Δ | The largest difference of any unit. |
| Spreadsheet | What the spreadsheet formula says of the same units: **Matches**, **Differs** with the number of units, or **#DIV/0!** with the number of rows that have no value. Click it to open that formula against the recorded test on the Scenario tab. |
| Note | **Follows** names the test the readings really come from, when the program computed a relative test from another reference than its name says. **Failed left out** counts the units that the program had already failed, so they are not in the running mean. |

**Tolerance** is the largest difference that still matches.
Leave it empty for the usual one: 0.002, or what the rounding of the reading can do where that is more.
A file keeps each reading and each result rounded to about 7 digits, while the program works out its result before that, so a correct test can still be a very small amount off.
With the usual tolerance, a reading at least one rounding step from the earlier mean cannot give a result more than 0.002 on the other side of zero.
Type a larger one when the program rounds its results further, or 0 to see every difference; **Largest Δ** shows how much a test needs.
It is kept for the test program, and a test opened from the list is checked with it too.

Some programs keep one count for all their relative tests: a unit that fails one of them, or fails before them, is in the running mean of none.
Others count for each test alone.
Each test is checked both ways when it has such units, and the way that agrees with more of the recorded values is shown.

A difference in the spreadsheet alone need not mean the program is wrong.
The sheet decides which readings to keep using every reading so far, including those it rejected.
It leaves a rejected unit out of its own average.
After a rejection it can keep a unit that the correct calculation rejects, so later units can differ too.
Two equal readings in a row at a site give #DIV/0! on that row and every row after it.
It uses the tolerance you type, otherwise 0.002, and the K of the row.
On the Scenario tab, **no result** counts units with a recorded value and all inputs present where the formula gave no number.

**All**, **Differ**, **Match** and **Not checked** choose the rows shown.
**Relative tests** adds tests the list did not find: type a number or part of a name, tick the tests, or choose **Add all** to take every match.
The cross at the end of a row takes a test out.
Click a test's name to open it on the Scenario tab, with its chart, its running mean and every unit.

Each site has a running mean of its own, which starts again at each file.
The list, the references and the K values are kept for this test program, so the next STDF of the same program is checked as it opens.
A filter that leaves out units also leaves them out of the running mean; a note says so.

### Simulate, all tests

**All tests** is the former **Test > What-if limits**.
Use it to try limits on many tests at once without changing the file, its results or any other page.

Choose **Dynamic PAT** in **Mode**, then **Run dynamic PAT** to check every numeric test independently of your editable proposals.
Split by wafer (default), lot or site, or use **None** to fit all selected parts together.
The current filter and population apply, with each selected part record counted once, including any retained retests.
Each group uses finite readings from passing parts, with limits at the median ± K × 1.4826 × median absolute deviation (K defaults to 6).
The limits shown never go beyond the widest logged limits of the group's passing parts, and each part also keeps its own logged limits when they vary.
The filter and population decide which parts set the limits, are judged and count in the yield, so with good parts only **Yield now** is always 100%.
Groups with fewer than the minimum readings (default 100), at most eight distinct values, zero spread, missing group identity or incompatible limits are skipped.
Tests with conflicting units are skipped.
Avoid small groups and coarse tests, and check for real wafer shifts that the specification already allows.

**Tail gap** is off by default.
Beyond either quartile, a gap toward the centre strictly greater than 1, 2 or 3 interquartile ranges flags that reading and all readings farther out on that side.
Flags alone never change limits or yield.
Yield uses all selected records as its denominator and subtracts each newly rejected pass once across tests.
Unjudged passes retain their recorded outcome and are counted separately.
These parts passed the program; whether they are bad is not known.

Select a test to inspect its groups, then select a flagged part to mark it.
The parts list shows the first rejecting test and first detached reading in test order.
The CSV buttons and HTML report include all results for the run, regardless of table search or the selected test.
For scripts, use `stdf-cypher ops run limits_dpat lot.stdf -s split=wafer -s minimum=100 -s k=6 -s tail=0`.

Return to **Edit and suggest** to change static limits.
The part filter and **Filter by** apply together.
Every pass through the tester counts separately unless you pick the first or last test of each part.

Edit **New low** or **New high** in the test list, or the two fields above the chart, and press Enter or leave the field.
The page opens on the test most parts fail.
Escape restores the applied value, blank keeps the logged side and `none` removes it.
Equal readings are inside, with limits rounded to the same precision as the readings.
For varying limits an edited side applies to every part and the untouched side follows each part.
Cp and Cpk use the limits shared by the selected readings.
If the logged or proposed limits vary, the corresponding capability values are blank.
MultiPin pins are separate tests and functional tests have no editable limits.
If selected readings have different units, suggestions skip the test and manual changes are refused.
When you change the filter, a proposal applies only to the same test key and units.
**Alone** shows the yield change in percentage points if only that test changed.
**Lost only here** counts good parts that would stay good if you switched off just this change.
When several changes lose the same part, the first new failure in test order gets the first-failure count and none gets an exclusive loss.

In **Suggest limits**, leave **Round outward by** blank for automatic rounding or enter a positive step in each test's units.
For example, a step of 0.05 rounds a proposed low of 1.23 down to 1.20 and a high of 1.87 up to 1.90.
The same step applies to every selected test, so check the units before applying it across tests.

1. In **Suggest limits**, choose **Static PAT** and **All tests**, then **Apply**.
   PAT uses the median ± N × robust sigma of selected good parts (N defaults to 6 and robust sigma is 1.4826 × the median absolute deviation from the median).
   It rounds outward, adds missing limits and keeps any tighter logged side across the whole dataset, including parts outside the filter.
   Applying PAT replaces earlier proposals for the requested tests, clearing those it skips.
   One **Undo** restores all of them.
   Tests with no tighter proposal count as **logged limits are tighter**.
2. Edit limits or clear **Use** beside the chart or in the table to keep a proposal out of the calculation without losing its values.
   **Use none** and **Use all** affect only changes in the rows shown.
3. Read **Yield loss** by file, lot, wafer or site and choose **Save limits** to write the changes to CSV.
   Multiple source files default to file groups, a single file to no grouping.
   Wafer groups distinguish lots as in Summary.
   The first 2,000 groups appear in selection order, with a total over all groups.
   Select a group to narrow the listed changes together with the outcome filter, and click its chip to clear it.

| Outcome | What it means |
|---|---|
| Lost | A passing part falls outside a new limit. |
| Recovered | Every recorded failure clears and all expected results are present. |
| Unproven | Every recorded failure clears but expected results are missing. |
| No change | All other parts, including those without a verdict or with a fail verdict and no recorded failing test. |

A failure clears only if a reading outside its logged limits comes inside.
A tester flag inside the logged limits remains a failure.
Testing may have stopped at the first failure, so a cleared part cannot be assumed to pass the missing tests.
Expected tests have results on at least 95% of passing parts in the same source file before filtering, or on any part if none passed.
A result needs a finite reading or an executed test with a known verdict.
Yield divides good parts by all selected parts.
The lower end excludes unproven parts and the upper end includes them.
Click an outcome to filter the first 2,000 changes, then click a part to mark it and open Part Trace.
**Estimated bin changes** lists the hard (H) and soft (S) bins whose count changes.
They use the most common bins for the first failing test, or for good parts on recovery.
The bins and Pareto use the recorded first failure if it still fails, otherwise the first failure in test order.
Missing evidence gives **No bin known** and unproven parts keep their bins.

Select a test to see readings inside both sets of limits, newly outside, newly inside and outside both.
Right-click the histogram to set a side at that point.
For other rules, use **Suggest limits** for this test, the filtered list, changed tests or all tests, using good parts or all selected parts.
Choose median ± 6 robust sigma, mean ± 6 sigma, target Cpk (mean ± 3 × target × sigma, default 1.33), percentiles (default 0.1 and 99.9), or move both sides by a percentage of the range (default 5%, negative tightens).
Suggestions round outward using four significant digits of sigma or range.
Cpk in the list covers all selected parts, so limits suggested from good parts can show a little less than the target.
Except for PAT, only logged sides are filled unless you choose a single unlimited test.
Skipped counts explain missing limits, functional tests, fewer than 20 readings or zero sigma.
Moving both sides by a percentage needs both limits but no readings.

#### Target Cpk in All tests

With all three options off, Target Cpk keeps the original calculation, including suggestions wider than the recorded limits.
With any option on, it only tightens recorded sides.
**Only above Cpk** compares each side separately, using Cpl = (mean − low) / (3 × sample sigma) and Cpu = (high − mean) / (3 × sample sigma).
A side at or below the threshold stays recorded.
Leave it blank to consider every side.
Under **Smallest half width**, add a unit and a positive value for each minimum to keep in settings.
The half width is the larger of 3 × target × sample sigma and the largest matching minimum after SI conversion.
Under **Same limits for**, choose **Tests of a family** to use the pattern from Test > Compare, or **Every file** to fit matching test keys separately across open files with the same filter.
Sharing takes the lowest proposed low and highest proposed high, converting compatible units first.
The common pair rounds outward in the first member's units, using the smallest converted sigma for automatic rounding.
Members keep their own suggestions if units or sides differ, a protected or recorded side would be violated, or a shared side would finish above **Only above Cpk**.
The table shows why, with the deciding rule in low / high order and each side's old and new capability.
Recorded limits take precedence over width and outward rounding.
**Undo** restores all proposals together.
Ask Chipper “Which sides would change at a target Cpk of 1.33 with Only above Cpk set to 2 and a minimum half width of 50 mV?”

**Undo** keeps 20 steps, including resets and a whole import.
Edits follow matching test keys and units in this window until it closes.
**Save limits** writes a CSV of changes with columns `test,name,units,low,high,new low,new high,use`.
The last column is `yes` or `no`, with older seven-column files treated as all `yes`.
All tests, Scenario and Yield loss read the same CSV, including quoted cells and files separated by semicolons or tabs.
Column order and capitalization do not matter.
The new sides can also be called `New LL` and `New UL`, `NewLSL` and `NewUSL`, or `new_lsl` and `new_usl`.
**Load limits** matches by test key, then number and name, then number alone if unique in both lists.
An omitted unit uses the recorded unit, and compatible SI prefixes convert automatically.
A blank keeps the recorded side and `none` removes it, subject to the recorded bounds in Yield loss.
The count shows enabled rows used.
Open **Unused rows** for reasons, including ambiguous tests, duplicates, incompatible units, invalid numbers, reversed bounds and switched-off rows.
All tests keeps switched-off proposals for later use.
Undo restores the previous limits in one step.

### Statistical Bin Limits

Assign whole lots to history or independent evaluation.
Use files from one product, program, revision, step and mode.
Select a saved lot result for custom retest assignments.
Choose yield, hard bins or soft bins, then choose a lot or wafer and first or final pass.
Preview the population to check exclusions and available bins.
Automatic bin selection covers rejects.
For a pass or unclassified bin enter its number and choose a direction.

Each eligible group contributes one rate.
Estimation settings control the historical yield floor, minimum groups, percentile, outlier multiplier, resampling count and seed.
The default minimum is 50 groups.
Compare the full and trimmed history estimates before reviewing evaluation flags.
The floor applies to whole historical lots before the part filter, and trimming applies only to history.
Zero median absolute deviation leaves a series untrimmed.
**Outlier cut-off (robust σ)** sets how far from the median a lot must be to be left out of the trimmed estimate; the default is 6, the usual practice, and a larger value keeps more unusual lots.
Margins are observed rate minus limit in percentage points.
The experimental defaults are unvalidated and resampling cannot establish an unseen tail.
Use CSV for limits or observations and HTML for the settings, exclusions and results.

#### Control chart

In Statistical Bin Limits, set **View** to **Control chart** and select whole lots for history and later evaluation.
Choose pass yield, one hard or soft bin number, or a numeric test from the first history file, then **Draw chart**.
The same run selection, part filter, exclusions and historical yield floor apply.
Each point counts equally, even when the number of parts differs.
For a test mean, n counts finite readings with matching units and Parts counts all selected parts.
Groups without readings are excluded.

Points are equally spaced in order of earliest contributing file start (UTC), with ties ordered by history before evaluation, lot ID and wafer ID.
Wafers from the same file share its start time.
Groups with a missing contributing start time are counted and excluded.
The upper chart shows individuals and the lower chart shows absolute differences between neighbours.
The first history point has no moving range (MR).
The first evaluation MR uses the last history point, and runs continue across the dotted boundary.
Only history sets the mean and sigma (mean historical MR divided by 1.128).
Individual limits are the mean ± 3 sigma and MR limits are zero and 3.267 times mean MR.
Rate limits beyond 0–100% show as **none**.
Below 20 history points the limits are provisional.
Below two or with zero mean MR there are no limits or flags.

Only **Beyond 3σ** starts on for individuals.
Enable nine on one side of the mean, six rising or falling, or two of three beyond 2 sigma on the same side.
Comparisons are strict, so equality with a threshold never counts as beyond it.
A point on the mean breaks a side run and equal neighbours break a trend.
Crosses mark the last point of each matching window and any MR above its upper limit.
Hover or read the table for the rule names.
**Points CSV** exports all plotted points and **HTML report** includes settings and exclusions.
For scripts, run `stdf-cypher ops run control_chart synthetic_samples/plain/demo/synthetic_demo_lotA.stdf -s ids=0 -s group=wafer -s floor=0`.

### Bad Candidate

Parts good in file 1 that are bad in file 2 (optionally failing one test), matched by part text, become `$bad_candidate` in file 1 and are profiled against the other good parts.
A file-1 filter defines good parts (hard bin 1 by default), and you can pick an ID for each file.
For a failing test, choose fails it, fails it first or fails only it.
A value range for the failing test (in the test's display unit, such as `10..20` mA) keeps only hard fails; fails outside it are `$marginal`.
**Include marginal fails as candidates** is off by default.
Good parts that pass file 2 become `$confirmed_good`.
Use **Extra filter** to narrow file 2 further and **Mark them as** to change the candidate set's name.
**Die X/Y** uses PRR coordinates when available by default and can use coordinates from tests instead.
The page ranks focus tests and shows outlier indicators, common factors and a wafer map of the candidate rate.

### Machine Learning

PCA with k-means clustering, and a class-balanced random forest that predicts pass and fail, hard bin, soft bin, site or a test value.
PCA starts coloured by cluster, with automatic cluster count and up to 150 features.
You can set a cluster count or colour by pass or fail, site, hard bin, wafer or file.
The forest starts with pass as the target, 100 trees and a maximum depth of 12.
It shows feature importance, ROC AUC, a decision threshold tuned on out-of-bag data and a confusion matrix or predicted-versus-actual plot.

## Data

### Records

Every STDF record of the dataset: the file map at the top draws how the file is built, and the table under it lists the records by type, paged.
A record opens from either: pick it in the map, or pick its type in **Record type** and click its row.
The record card explains what the record does and where it appears in the file.
Open **Record reference** for practical examples, how the app uses the record, and the types and meanings of its fields, including optional fields absent from the selected record.
**Reference** opens the same for the record type in the table, in a compact card under the table that follows the type you pick.
Hovering a column header in the table tells what that field holds.
**Search** (the box under the controls) is the page's one search, and what it applies shows as chips under it, each with **×** to remove it and **Clear all** for every one:
- a field, when you do not remember its record: its name (`hand id`, `part txt`) or what it holds (`lot`); every record with such a field is listed, and a pick lists that record type with the field's column marked and its reference open under the table;
- a record type, by abbreviation or full name;
- a part: `#12` is part #12 of the part table, `3,-2` an X,Y, and other text a part ID, part text or WXY as on Datalog; its chip has arrows to step to the previous or next part.
  For WXY text, parts found by the configured W, X, Y tests are listed first.
- a test, by number or name, for PTR, MPR, FTR, STR and TSR.
  One Test item stands for every test with that number, and digits with no test row offer `Test number N`.
- text, to filter the rows of the page shown (or of the part table).
  With a text chip, the pager tells how many rows of the page match.
Fields come first, except for text that looks like a part (`#12`, `3,-2`, `W24X111Y146`) or a number, which lists parts or tests first.
Use the arrow keys and Enter, or click; Escape closes the list, and Backspace in an empty box removes the last chip.
A chip the record type shown does not use (a test on MIR) stays dimmed until you pick a type that does.
Use **Ctrl+K** to find a reference by record abbreviation or full name, even when that record type is absent from the current file.
Ctrl+K also finds a field when you do not remember its record: type its name (`hard bin`, `PART_TXT`) or what it holds (`temperature`), and every record with such a field is listed.
Picking one does what **Search** does.
PRR opens as the part table (part text, alarms and first fail, with the part filter applied); click a part for its results and its raw PIR to PRR records.
**Touchdown and loop per part** (off by default) adds a touchdown summary and estimated touchdown and loop columns.
Choose where touchdowns start (1 or 0) and how loops are counted.
Automatic mode uses repeated part text.
You can explicitly choose the Part ID file index, part text or no loops.
**PRR as** switches to raw fields.
**rows** beside the page arrows starts at 200 and offers 100, 500 or 1,000.
For a combined dataset, **File** picks which source file to read.
Records inside a part (PIR, PTR, MPR, FTR, STR and PRR) show its **part #** and **part ID** first.
Click a record for its part's results, or to list only that part's records.
Unknown records are listed by type and subtype, such as `UNKNOWN 180/10`, with a hex preview.

**File map.** How the current file is built, drawn from your own data.
**Hide file map** shrinks the page to the table; **Show file map** brings it back.
The file shows as a row of blocks in file order, each as wide as its share of the file's bytes: setup records (FAR, ATR, MIR, SDR and the pin maps), wafers (WIR, WRR, WCR), part blocks (PIR, the test records, PRR), summaries (TSR, HBR, SBR, PCR), the end (MRR), notes (DTR, GDR) and private or unknown records.
**2D** and **3D** switch between flat bars and blocks.
Click a block for what it holds, its record types with counts and bytes, and a fact from the file, such as the first failing part or the bin with the most parts.
The click also lists the block's first record type in the table, unless the table shows one of its types already.
The block names sit above the blocks, and the picked block drops toward the row under it.
That row, joined to the picked block by two lines, breaks it into its record types (for the setup: FAR, MIR, SDR and the rest; for the part blocks: PIR, PTR, PRR and the rest), each as wide as its share of the block over the full width, so a small type is still easy to see.
It follows **2D** and **3D**, and the record type the table lists is lifted.
Click a record type in that list to show its records in the table; the block of the type the table shows is marked.
The touchdown count is Part Trail's estimate, and the most part records open at once is shown separately.
Zoom in a step at a time; the line above the blocks goes back.
**Part blocks** offers the first part, the first failing part and the largest part block; **Search** finds any other part.
Zooming into a part sets the table's part chip to it, and a part picked in **Search** or the part table zooms the map to it; **Whole file** lists every part again.
When the page is too narrow for both, the map's card moves under the table.
A part shows its records from PIR to PRR, records of one type in a row as one block; a block with a failing test is drawn in the fail colour.
Click a record in the map, or a row of the table, to see its fields (a table row's JSON is under **Raw JSON**): each field is a block as wide as its bytes, and the record's bytes show as hex, 16 to a row, coloured by field.

**File check.** A collapsed section above the file map that runs only when opened, screening the whole source file (the part filter is not applied) before you rely on its numbers.
It checks record structure (MIR, MRR, PIR/PRR and WIR/WRR pairing, and PCR, HBR and SBR totals against counted PRRs), test number and name conflicts (multi-pin records are not flagged as duplicates), inverted, equal or mid-file changing limits and units, constant, coarse-step or non-finite parametric readings, pass/fail disagreements between parts, tests and limits, and missing or repeated part IDs and die coordinates.
File check pairs parts by head and site and checks whether the part's head has an open wafer at the end of the part.
If any contributing PCR omits GOOD_CNT, **Not checked** explains why the good count cannot be compared.
The short list shows one example per kind with its count and links to flagged tests.
**Show all** displays up to 200 findings per kind and says when the list is capped.
**Download CSV** includes every finding.
A clean file shows **No problems found** together with what was checked and what could not be checked; a lot result explains that it has no STDF records of its own.
Click a field or a byte for the field's type, offset, length, value and meaning; fields a record leaves out at its end are listed, since STDF lets a record stop early.
**Previous record** and **Next record** step through the file.
Byte offsets count in the STDF the app reads: after unpacking a compressed file, and in the STDF a file is turned into when it is not STDF itself.
With AI turned on, **Ask Chipper** asks Chipper to explain the record type; the question names the record type and its field names, no values from the file.
Without AI, the explanations shown are built in.

### Datalog

The results of the parts and tests you pick, with their limits, shown as you pick them.

**Parts** takes a part ID, a chip ID (`W24X111Y146`, `24, 111, 146`, or part of it: `Y146`, `X111 Y146`, `W24 Y146`), part text, a WXY code or PRR X/Y (`3,-2`, `W01 3,-2`); click a match to add it.
Paste a list with one part on each line to add them all.
**First 5 fails** adds the first failing parts, and **Marked** every marked part of this file.
Drag the parts into the order they are printed in, and type a mark for the label on the unit.
**Search in** picks the IDs the search looks in, in the order PID, CWXY, ULT, TWXY, PXY (the short names of Settings, Part identification); PID, CWXY and ULT are on at first.

**Tests** are all, only those a chosen part fails, or the ones you pick.

The result is shown side by side with one column for each part, one part each, or as text; a failing reading is red and bold.
In the text, each part also lists the datalog records (DTR, GDR) that belong to it: the part of the site a record names, or every part being tested when it was written; an alarm shows the test it names.
**Save** writes text, a CSV with a row for each part, or a CSV with a row for each result.
A long result is cut on the page and says so; the saved file has everything.
When merged files give a test different units, the unit stands beside each value.

### File Tools

Makes new files from the open ones; the file you opened is never changed.
Each tab reads from left to right: the files, what to do, and what comes out, before anything is saved.
The save buttons ask where to put the file, in the last folder used; **Save and open** also opens it.

### File Tools, edit

Tick one or more files and change them in one go; each gives one new STDF.

- **Parts**: **All**, **Remove fails**, **Choose parts** or **Good per site**. The last two work on one file at a time.
  - **Choose parts** lists the parts. Find them by part ID or row (`1-3, 5, 2000-2012`), part text, result, filter or site, tick them, and remove them or keep only these. Shift+click ticks a range. A site button shows its yield.
  - **Good per site** keeps the first good parts of each site, as many as you type; **Leave out sites with fewer** drops a site that cannot give that many.
- **Part IDs** stay as they are, or are numbered 1 to N.
- **Lot details (MIR)** and **Equipment (SDR)** show each field's value now and take a new one. The × empties a field. The SDR of one site group can be changed alone.

**Result** shows the parts, the fails removed and the yield before and after, for every file.
Several files go into one folder, with the text of **Added to the name** behind each name.
Records that are not changed stay as they are, and an ATR in the new file says what was changed.
When parts are left out, the bin and pass or fail counts are written again for the parts that stay, and the test synopsis (TSR) is left out.
Touchdowns can be chosen too, once **Touchdown and loop per part** is ticked on Records.

The `edit` command does the same: `--good-only`, `--mir lot_id=LOT2`, `--sdr hand_id=H9`, or `--sdr 2:hand_id=H9` for site group 2 alone.

### File Tools, merge

Files of the same lot and test step are offered with one button; any others can be ticked.
Drag the files into order, or use the arrows: the header of the first one opens the merged file.
Part IDs stay, or continue from file to file.
**Result** says how many parts two files share, each part once however many files hold it; a merge keeps both results.
Parts are compared by PRR wafer and X/Y, else by the W, X and Y tests set in **Settings > Part identification**, else by part text.
With the W, X and Y tests, the page also says how many parts have no reading, as those cannot be compared.
**Combine in the app** makes one dataset without a new file.

### File Tools, split

Writes one STDF for each hard bin, soft bin, site, head, wafer, pass or fail, part ID, part text, X/Y or result of a test, for a pasted list of parts, or for groups of your own.
A part goes to the first group it matches.
Only the parts of the part filter are written.

### File Tools, convert

- **ATDF, CSV or Excel to STDF**: choose the file with the button under the list.
- **STDF to ATDF**, the readable text form of an STDF: choose an open file.

STDF stays the only format the app opens; the others are turned into a new STDF first.

A table has one row a part with a column for each test, or one row a reading.
The page works out the headings and what each column holds; correct any of them in **Columns**, or leave a column out.
Rows with the test numbers, units and limits are found too.
The columns are kept when you save, and the next table with the same headings is read the same way.
Lot details above the table are used; type the ones it lacks.

Nothing is made up: **Not in the file** lists what the table lacks and how that is written, before you save.
A cell without a number stays without a reading, and the page counts these cells after saving.
In a table with one row a reading, a part whose test comes a second time is written as a part tested again.
Part and wafer IDs must use Latin characters, as STDF holds no others; in other texts such a character becomes `?` and is counted.

An STDF comes back from ATDF with the same readings.
What ATDF cannot say is counted after saving: the number of a reading marked invalid, a limit taken away within the run, and the record types added in 2007.

The `convert` command does the same: `stdf-cypher convert lot.csv -o lot.stdf --mir lot_id=LOT2`, with `--show` to see how a table is read and `--match FILE` to give the columns.

### File Tools, export

A CSV with all or chosen tests, one row for each part, or the parts of the part filter as a new STDF.

### Reports

Choose **General**, **Lot inquiry**, **Compare two files**, **Yield of two versions**, **Site misalignment**, **Qualification lot** or **Tester migration** under **Data > Reports**.
Include each dataset only once in a report.
Choose an output separate from every open input and its archive, including linked copies of the same file.
Closing an input cancels the report even during preparation.
For multiple datasets, Reports and Qualification apply the part filter once after merging them in the chosen order.
For example, `file = 1` selects the second source file in that order.
**Data** offers the current file or, when Compare has at least two individual files without their own filters, those files in Compare order.
The current filter and population apply to each file.
Add the **Characterization** section to compare parameters across temperature, voltage or revision conditions from test-condition names in one file or across several open files.
By default (`auto`) the app proposes the condition that varies; each parameter gets a summary row ranked by lowest Cpk, a box or mean-with-spread chart with limits drawn, and a per-condition table (limits, N, mean, sigma, min, max, Cpk low, Cpk high, Cpk, fails and worst condition).
Conditions with different units or limits are shown as they are and never pooled, missing conditions are marked missing, Cpk from fewer than 30 parts is marked as based on few parts, functional tests are listed apart, and parameters beyond **Most parameters** are counted in the lead and Messages.

**Qualification lot** uses the unfiltered entries in Compare order, including files in groups.
**Tester migration** compares an Old side and a New side across an 11-item checklist (test list, yield, bins, mean shift, spread and Cpk, matched parts, sites, repeatability, good-part test time, failure coverage and wafer zones).
By default it splits open files by tester (node name and tester type); when that gives other than two groups, assign each file to Old or New on the page (or pass `--old <N>` on the command line).
It counts each part once by Lot Summary rules (keeping repeated readings for Repeatability), states when other things also changed besides the tester, marks each item `Agrees`, `Differs`, `Not enough data` or `Not assessed`, and adds a detail section for each item that differs or has too little data.
When a retest holds fewer results than the failing parts it replaces, the report says how many parts are missing and does not judge yield and bins: name the bins that are not retested under **Bins not retested** on Summary.
This also applies to previously built lot results.
Test list shows changes of limits or units within either side.
Same parts needs at least five paired readings per common numeric test for agreement.
Soft-bin percentages and intervals use only parts with a recorded soft bin, with missing counts shown separately.
Choose the first dataset with **Qualification lot** or put it first on the command line.
**Lots compared** groups sources by the lot ID shown on Home, treating each blank ID as a separate file.
Lot results count final parts and ordinary files count every loaded pass.
If more than `standard_lots` candidates have parts (default 5, range 1 to 5), only the newest lots matching the first lot’s step and program are used, by earliest known start in each lot.
The report names omissions and skips the comparison without a standard.
**Yield** compares Q with the range and unweighted mean of standard yields and breaks Q down by wafer or file.
When only some parts have wafer IDs, **No wafer** counts the rest.
**Bin comparison** flags a non-passing hard or soft bin above every standard share and combines bins below `min_share` (0.1%) in every lot.
Conflicting pass and fail definitions stay visible and count as flags regardless of share.
**Tests that differ** matches test number and name including pin, skips different units and pools finite standard readings.
Fail percentage counts tester failures or readings outside their own limits among those readings.
It flags increases exceeding both 0.2 points and 30% of the standard rate, any change in limits, absolute shift above 1 or spread ratio above 1.5.
Robust sigma is 1.4826 times the median absolute deviation.
Shift divides Q minus standard median by standard robust sigma, and ratio divides Q robust sigma by standard robust sigma.
At zero standard sigma both are undefined and the median difference must exceed 1% of the limit span to flag a shift.
Cpk uses the nearer limit’s signed distance from the mean divided by three sample standard deviations, with fixed limits only.
The first 50 flagged tests appear unless **List every test** is on.
Repeated sections use their own thresholds, with the first visible test section setting the verdict and distribution selection.
**Distributions** stacks up to 12 flagged tests’ charts (maximum 30), using good parts by default or all parts.
Each bar shows a percentage of the lot’s selected readings, including those outside the chart in the denominator.
The shared range covers the limits and central 99.8% of readings, or the standard mean plus or minus six sample standard deviations without limits.
For JSON use `qual_compare {"ds":0,"with":[1,2],"options":{"standard_lots":2}}`.

**Yield of two versions** groups by program and revision, lot or file and follows Summary’s lot matching, run roles and retest exclusions.
The first two versions in file order share a chart of up to 15 tests ranked by the largest first-failure count in any series.
Lighter bars show first pass.
Recovered parts are final good minus first-pass good.
Change compares final yield with the first version in percentage points.
Check Messages for extra versions, runs that were not counted and unexpected totals.
It needs the lot's runs: a lot result holds only final parts, so the section is skipped there.

**Site misalignment** compares heads and sites with at least five readings each.
The score adds the absolute differences in median and robust sigma (1.4826 times the median absolute deviation), as a percentage of the distance between the limits.
The reference is the lowest eligible head and site, or the medians of the other sites’ medians and robust sigmas.
Low, medium and high sensitivity list scores from 3, 2.5 and 2 respectively.
The first 12 ranked tests get histograms by default.
Messages counts tests missing limits, tests with equal or reversed limits and tests with too few eligible sites.
It names tests skipped because units differ or the readings do not share one fixed pair of limits.

Wafer grids omit parts with distant X or Y coordinates and show a warning.
A grid above four million cells is skipped.

While a report builds, the page lists each section as done, now or waiting with the elapsed time and a **Cancel** button.
Leaving the page keeps the report running, and returning shows its progress again.
Closing a dataset it reads or cancelling stops it without replacing an existing report file.
One report runs at a time per window.
The counts still include these parts.

A grey section shows why it will be left out.
Machine Learning depends on the data and is evaluated when you save.

Set a title and intro, tick the sections to include and open **Options** to change a heading or setting.
Titles accept `{lot}`, `{product}`, `{program}`, `{step}` and `{date}`.
Drag a section by its handle or focus the handle and press Up or Down.
Choose **Note** and **Add section** to add plain text.
You can include the same section more than once, up to 40 sections.

**Save as mine** names a copy in the current settings profile, which holds up to 50 types.
Use **Save changes** to update your own type, or **Undo** after deleting one.
**Export** saves a JSON type for another profile or the command line.
**Import** checks the type before adding it.
**Save report** writes an offline HTML file and offers to open it.
**Save as PDF** uses Edge or Chrome to print the same sections.
Printing the HTML file also uses a light A4 layout with a contents page and the first 200 rows of each table.

Choose **Add to report** from a chart toolbar or card menu, or **+ Report** beside a table's CSV button.
Follow the link to **Reports** to rename, annotate, move or remove the snapshots in **Added items**.
Charts keep the visible layers, zoom, bins and units at the time you add them.
3D views and the site map become pictures in the colours of your theme.
Tables keep the visible columns and the first 2,000 rows in the current search and sort order.
Each caption identifies the file, filter and time.
The collection holds up to 40 items and 30 MB in this window and disappears when you close it.
A saved type remembers the section alone.
Reports skip it when the collection is empty.

Lot inquiry counts the passes in the selected dataset and names the runs for a final lot result.
It ranks first failures across selected parts and can limit statistics and value maps to good parts.
Each value map shows the first wafer with readings for that test.
Stacked maps count distinct wafers per die position and bin, using the union of tested positions for each lot and product.
Files without lot IDs stay separate.
Files without coordinates omit maps and explain why in Messages.
