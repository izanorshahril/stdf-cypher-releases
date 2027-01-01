# The window

The page sits between the side bar on the left and the side panel on the right.
The banner names the page and its tab, and the status bar runs along the bottom.
The active dataset and filters stay at the top of the side panel.

## Workspace and Classic

Choose **Classic View** in **Appearance** at the bottom of the left bar, or press Ctrl+K and choose *Switch to the Classic layout*.
In Classic, choose **Workspace** to switch back.
Your choice is kept, and your dashboard, filters and files stay as they are.

**Workspace** is the default layout.
It starts with **Files**, **Data** and **Appearance** on the left and **Chipper**, **Pages** and **Insight** on the right.
**Classic** lists the pages in the side bar and has no movable sections.

### Workspace sections

- **Files** lists open datasets, groups and lot results.
- **Data** opens Records, Datalog and File Tools, with the watched folder and saved sessions when available.
- **Appearance** holds the colour theme, light and dark switch, number format, AI and settings shortcuts, and the Workspace/Classic layout switch.
- **Chipper** shows tips and answers questions when AI is on.
  The button in its bubble opens the full page.
- **Pages** lists your dashboards and groups of pages.
- **Insight** shows what stands out in the lot (see [Insight steps](#insight-steps)).

Drag a section's grip or heading to change the order or move it to another edge of the page, including an empty or collapsed bar (which opens while you hover over it).
A line shows where the section will land; press Escape to cancel.
You can also focus a section's grip and use the arrow keys to move it, or right-click the heading or open **…** and choose **Move to** or a direction.
The top and bottom strips appear only when you put sections there.
Drag the divider beside a section to size it, or drag the edge of a strip to change its height.
Double-click the divider for the default size.
Click a heading to fold or open the section, or drag the divider until it folds.
Sections in the same top or bottom strip fold together.
Choose **Reset layout** in a heading menu to restore the six sections to their starting places and sizes and open them all.

### Dashboard tools
- **Over the Dashboard**, a strip adds a chart with one click; hover a chart's button to see it with your data first.
  A dimmed button says why when you hover it, for example when the files have no wafers.
  **More…** lists every chart, table and card, and **Worth a look** opens the insights that need attention.
  **Slicers** shows the slicers, chart clicks, hidden widgets and the other tools of the dashboard; they always show while a slicer is in use.

### Dashboards

**Dashboard** is your own: what you change on it is kept, as in Classic.
**Add** makes another one (up to 24): blank, a copy of the one on screen, or started from **Summary**, **Yield**, **Bin**, **Test**, **Site** or **Wafer** with the charts your files can fill, the main one largest.
It works with any file, and changing it never touches your own dashboard.
**Keep** on an insight step adds that view the same way.

Changes to an added dashboard are saved as you make them.
Its slices and filter are not, as they belong to one lot, and its test charts show each lot's worst test.
The **⋯** of a dashboard renames, duplicates or deletes it; your own can be renamed and duplicated.
The button with a large and two small boxes on a smaller chart, or **Make this the main chart** in its **⋯** menu, makes that chart the largest.
Ctrl+Z undoes each of these.

### Insight steps

The steps follow the lot from its yield to what fails most, the test behind it, and any site, wafer or weak test that stands out.
With multiple sites or wafers, Insight also tells you when none stands out.
It checks groups with at least 30 parts and 5% of the parts in scope (rounded down) for a yield at least 2 percentage points below the overall yield.
Each step asks a question and answers it in a sentence, with a small chart drawn from the same data, worked out again each time from the open files and the filter in use.
In the small charts a bin pareto leaves the pass bins out, a histogram shows its limits with the results past them in red, the Cpk step shows the lowest Cpks against 1.33, and yield bars start just under the lowest, so read exact values on the full chart.
The steps, their small charts and the dashboards they open are about the lot of the file you selected, also while other lots are open.
A dashboard you added as a step shows every open file in the app.
Click a step to open the charts that show it, then **Back** and **Next** to go through the lot.
A step never filters your data by itself: **Filter to these parts** does, when you click it.

**What changed since the last lot?** compares final yield with the last lot tested before it for the same product and test step, by test start time.
With **Lot history** on, that yield comes from the latest matching file summary.
Otherwise Insight uses open lots, preferring a lot result over its individual runs.
A lot tested in several files, such as a run and its retest, is compared only through its lot result while that is open, because one of those files does not show the yield of the lot.
The bars show the previous lot first and the selected lot second.
The step stays hidden when there is no earlier match or a part filter is active.
The single-lot HTML report leaves this comparison out.

**Add step** over the dashboard puts the view on screen under the current step, and **Add this view** under the thread puts it at the end, with a name you give.
**Clear** takes your own steps away; Ctrl+Z brings them back.
Your steps are kept on this PC for that lot (up to 40 a lot, for the last 20 lots), and a saved session carries them.
A step added while a part filter or slicers were on opens without them, and offers **Use its filter**.

In Workspace, **Add step** beside a Chipper answer keeps the question, the opening sentence and a small copy of the first chart with that lot.
When the dashboard spans several lots, or the answer or an earlier one in the conversation drew on another lot, the button is greyed out: open a lot step and start a **New conversation** before asking, so the answer belongs to just that lot.
You can also add an answer from **Earlier questions** while its lot is selected.
The small chart keeps the original scope, while opening the step shows the lot under the current filter.
Adding and opening the step work locally without asking Chipper again.

**HTML report** saves the thread as a single file you can open offline or send.
It includes the questions and answers, including any Chipper steps you kept, and draws added dashboard charts using only this lot; a trend of the saved lots is left out.
A part filter in use is named under the title.
Review the text before sharing.

## Side bar

In Classic the side bar lists the pages in groups.
In Workspace the **Pages** section lists them.
Click a group heading to fold or unfold it; the app remembers each group.
A flask beside a page means it is still being tried out; Settings, Pages, hides any page.
In Classic the file list under Home takes up to half the window height and scrolls on its own.
Home is at the top, with the version on the same line: click the version to check for a new one. It shines with a dot while a newer version is out.
A narrow sidebar hides the version first and keeps Help and Report a problem in reach.
The **?** button beside the app name opens this manual at the current page, as does F1.
Hover or select the lightbulb beside a heading or setting for its explanation.
**Report a problem**, beside Help, opens a new issue draft in your browser.
Settings is at the bottom.
**Open files** opens the Windows file dialog.
You can also drop files and folders directly onto the window.

The arrow at the bottom shrinks the side bar to icons for sections in Workspace or groups in Classic.
Hover or click a group icon to open its pages in a flyout; the arrow keys and Escape also work there.

Drag the inner edge to change the width, or focus the edge and use the arrow keys.
Drag well past the smallest width and the side bar collapses to its icons; drag back, or drag the edge of the collapsed bar outwards, to open it again at the width you drag to.
The side panel collapses the same way.
Double-click the edge for the default width.
Widths are kept between launches, and a pane you collapsed opens at the width it had.

### Quick settings

At the bottom of the side bar are the theme picker and the light and dark switch (the half-circle button).

## Banner

The banner names the page and its open tab.

## Search

Ctrl+K, or **Search** at the top of the side panel (the magnifier on its rail), finds:

- pages and tabs;
- tests of the dataset, with their Cpk (a test opens on Test);
- recent filters, to apply again;
- STDF record types and their fields, by field name (`part txt` finds PART_TXT on PRR) or by what a field holds (`lot`), which open on Records;
- Chipper's facts about the data in scope;
- actions, such as switching light and dark or hiding the side panel;
- sections of this manual;
- **Ask Chipper:** what you typed, last, when AI is set up (Settings, AI mode); start with `? ` to put it first.

Use the arrow keys and Enter, or click a result.
Only picking **Ask Chipper** sends anything: it opens Chipper, which asks there.
Enter alone never picks it, so a typo with no other match sends nothing: press the down arrow first, click it, or start with `? `.

## Side panel

The side panel on the right starts with **Search** (Ctrl+K), the one search over pages, tests, actions, the manual and Chipper's facts.

Under it are the **active dataset**, the one single-file pages show (click it to switch to another open dataset, or to show it in File), **+ Filter**, and the **filters in use**, each as a chip.
**+ Filter** offers good parts only (or all parts again), bad parts, parts with an alarm, sites, hard bins, soft bins, the first test of each part, the values of the Loadboard ID and of each other trace field of Settings, or a custom filter in the [filter language](05-filters.md); it adds to the filters already in use.
The chips:

- **Good parts only**, when every page uses good parts only;
- each part of the part filter joined by *and*, said plainly where it is a common one (`site in (1,2)` reads **Sites 1, 2**, `pass` reads **Good parts**); a filter with *or* at its top is one chip, since taking one side out would change the rest;
- the page's own **Filter by** (both tabs of Test), marked *page*.

Click a chip's **×** to take that filter out (it brightens on hover); **Clear all**, shown while any filter is on, takes every one out.
Filters are not kept: each launch starts with none.
With no filter in use there is no chip.
A filter can also come from **Filter to these** or from Search's recent filters.
Search also switches good parts only on or off.

In Classic, widgets sit below the filters.
In Workspace, Chipper and Insight have their own sections and Marked parts appears in Pages.

- **Chipper**: a helper that shows facts about the data, tips about the app and sections of this manual (**Read more** opens them).
  Its messages all take the same room: a longer one scrolls inside its bubble, so the panel below stays put.
  With no files open, Chipper offers to open files and folders.
  With AI on (Settings, AI mode), an **Ask** box under Chipper answers questions about the parts in view; the answer is shown as plain text.
  Urgent messages come first, marked **CHECK THIS**: a resource under its limit, and wafer, X, Y settings that look wrong for the open data (most parts missing them, empty placeholder values, many parts on few die positions, or a WXY test that disagrees), with a button to Settings.
- **Marked parts**, while a part is marked: each one as a chip. A mark crosses the part on every chart, in every file it is in, and leaves the other parts as they are: it highlights, it does not filter. Click a part's name to show it on another page, **×** to unmark it; **Undo**, **Find in files** and **Clear all** are under them. After the last one goes, the widget stays on that page with **Undo**. Test (This file) and Compare say how many marked parts their chart shows.
  When the marks hold more than one kind of ID (wafer, X, Y and part text, say), **Name by** picks the one each part is named by, on its chip and on the charts, for example CWXY or ULT; a part without that ID keeps its first. Right-click a chip for the same choice, to copy its IDs, find it in the files, show it on another page or unmark it.
- **Insight**: ranked facts about the parts in scope, each from a fixed rule with its number: yield, top fail bin, most frequent first fail, a site or wafer at least 2 points under the rest, and tests under the Cpk warning threshold. Each has a button to the page that shows more and, where it fits, **Filter to these**.

The arrow at the bottom collapses the panel to a rail of icons.
Click an icon to open its section or widget.
A window 1,100 pixels wide or less starts with the panel closed, and opened there it floats above the page; click outside it or press Escape to close it.

## Status bar

The status bar lists what is open: STDF files, parts, tests, size on disk, lots and test steps, and the filter in use.
When part IDs repeat within a run, it starts with their number; click it to open [ID Check](04-pages.md#id-check).

At the right, the resource monitor shows the CPU, memory and GPU the app uses, and the free share of the disk.
Click the monitor or press Enter or Space to pin the details open.
Do the same again to close them.
Hovering for half a second or tabbing to the monitor opens the details only when a chip is amber.
A chip turns amber when the PC's free share of that resource falls under its limit (5% by default, set in Settings, Resource monitor).
Resource counters work on Windows; other systems show `n/a`.

Beside it, **Messages** keeps the toasts, load warnings and page errors of this session in memory (the newest 500, with equal messages in a row merged and a badge counting unread warnings and errors).
Copy and Save hide folders even in unquoted Windows paths with spaces or punctuation.
Click it to open the log over the page, search or filter by level, jump to an entry's open dataset, or **Copy**, **Save** as plain text or **Clear**; press Escape to close it and return focus to the button.
Local folder paths are cut to file names, and nothing is written to disk unless you click **Save**.

## Chart options

Pages with charts have a bar of options above them; every chart follows, and the choices are kept.

- **Axis range**: **Adaptive** (the default: the results, widened to take in every limit, however far), **Results** or **Limits**.
  For histograms, **Limits** spans every entry's limit lines and both edges of each per-part band.
  With only one limit and every result past it, **Limits** spans the results and that limit.
- **Histogram**: % of each group or counts.
- **Opacity** of bars and points defaults to 100% with one visible series and 60% with several.
- **Legend** of a chart that compares layers (sites, files, groups): **Auto**, **Right** or **Left** over the plot, **Below** the axis, or **Off**.
  **Auto** (the default) puts the legend at the right, or at the left when bars or points sit under the right corner, or below the axis when both corners are taken, the legend has more than eight entries, or it is too big for the plot.
  Untick **Auto position** to have every legend you have not placed yourself take the last position you chose on any chart.
  Tick **All charts** to give every chart the position you choose next, instead of this chart only.
  Charts with only one layer hide the legend by default; tick **Show for 1 layer** to show it (for example to see the sample count n) and move it like any other legend.
  Hover the legend to show its move arrows and hide button, or use the right-click menu or the card's **Settings**.
  A card keeps a position for each chart type, so its histogram can have the legend at the left and its probability plot below.
  The legend position is kept when you copy or save the chart.
  With more than eight files or groups, Right and Left leave the legend out, since it would cover the plot; the statistics beside the charts name each one, and Below still shows it.
  Both tabs of Test also distinguish layers 9 to 16 with square marks and dotted series lines, and layers 17 to 24 with diamonds and dashed series lines.
  The pattern repeats every 24 layers.
  Dashed lines in the limit colour mark the test's limits, and a dotted diagonal on a scatter of the same test marks equal values.
  **Legend names**, when the layers are files or groups: shortened (a long file name is cut in the middle), full names, lot and step (from each file's MIR or the lot details set on Home), or Dataset 1, 2, … Sites and bins keep their names. Compare's box plot names its boxes the same way.
- **Lines** between the points of a chart of parts (a trend, a scatter, a trajectory): **Show** or **Hide**, with their width and opacity. Until you pick, a trajectory has its lines and a trend does not.

## Chart cards

On the chart pages (Test, Yield, Bin, Dashboard, Abnormal Part, Abnormal Test, ANOVA and Kill & Catch), each chart sits in a card with a small header:

- its **grip** (in the 24-column layout) to drag the card to a new position, or focus it and use **Space** to grab, arrow keys to move, **Shift** with arrow keys to resize, **Enter** to drop and **Escape** to cancel;
- its **type menu**, to show the same data another way (a histogram as a box plot, a CDF or a trend, say), at once and without a new calculation;
- **Settings** (the gear): the chart's look, see below;
- **Expand** (⤢), so the chart fills the page, or on Test the space between the tests and the statistics; Escape or the button again puts it back in its grid cell;
- **More** (⋯, or a right click on the header): minimise the card to its title strip, hide it, copy the chart as an image, save it as PNG, or reset the zoom.
- Hover, focus, or click the **Export chart** button to open **Save as PNG**, which asks where to put the file, and, if the browser supports image copying, **Copy to clipboard**.
- Both actions export the displayed chart at twice its on-screen resolution.
- **Include background in chart exports** in **More** applies the current theme's background to both copied and saved PNGs.
- **Save all charts on this page** in **Export chart**, **More**, or a chart's right-click menu saves every visible chart on the current page into one `.zip` archive of numbered, slide-sized PNGs (`01_<page>_<chart title>.png` in reading order) alongside `index.csv` (number, file name, chart title, page, dataset, filter, time saved, and any error).
  Cancelling the save or a write error suppresses the saved chart count.
  Pick **Slide size** in the same menu (`1600 × 900` by default, or `1280 × 720` and `1920 × 1080`); labels scale with the slide, square wafer maps stay centred with their proportions intact, and leaving the page cancels a multi-chart save without affecting the page's charts.
- Charts without a card header have the same export controls in the chart toolbar.
- Exports start transparent, and the background preference is remembered.
- Right-click a bar or point and open **Series appearance** to change opacity, or change the symbol and size on a series of points.

Site and Part Trail keep their workbench layouts and use the same card header on their charts.

### Leave out parts

Right-click a reading chart in Test (This file or Compare), in Simulate, All tests or a single-test Dashboard chart and choose **Leave out parts**.
With the keyboard, open **More** (⋯) and choose the same menu.
On a scatter chart choose the X or Y test by name.
The part filter leaves out the whole part and all its results from every page, yield count and filtered report.
The original files and loaded readings stay unchanged.
Compare applies the filter to all compared files and adds up the counts across the compared entries.

- **Above** and **Below** use the pointer's reading rounded to the precision of the axis. A reading equal to the cutoff stays.
- **Outside the range…** starts with the visible axis bounds and keeps both ends. **Inside the range…** leaves out both ends too.
- **Outside mean ± N sigma…** uses sample standard deviation. **Outside median ± N robust sigma…** uses 1.4826 times the median absolute deviation from the median. Both start at 6.
- **Outside the box fences** uses Q1 − 1.5 × IQR and Q3 + 1.5 × IQR, where IQR is Q3 − Q1.
- **Outside the limits** uses the recorded failures and the original limits of that test. **This part** selects the individual source row on a part marker.

The sigma and box bounds come from the parts the chart shows.
The counts take every part of the part filter and the good-parts choice, also those that a hidden layer, a slicer, **Filter by** or a missing pair on a scatter keeps off the chart.
Reading rules keep parts without a reading of the selected test.
Statistical bounds are fixed when you choose them, rounded outwards to six significant digits.
A zero count disables the action, and the app refuses an action that would leave no parts.
Use the entries ending in **…** to enter other bounds and see a fresh count.

Remove an individual chip with **×**, or choose **Put all parts back** to remove only the chart exclusions.
**Undo** in the notification or menu and **Ctrl+Z** outside fields and dialogs step back through the last 20 chart exclusions across pages.
On Simulate, All tests, **Ctrl+Z** still undoes limit changes.

### Chart grid and size

Chart decks on Test (This file and Compare), Yield, Bin, Abnormal Part, Abnormal Test, ANOVA and Kill & Catch use a 24-column snap grid with 40 px rows and 12 px gaps.
When the window is under 760 px wide or the chart deck has less than 640 px of space, cards flow one per row at full width in reading order, with moving and resizing off.
Each card defaults to 12 by 8 cells (two per row; wide cards such as a site-split trend default to 24 by 8) with a minimum of 6 by 6 cells.
Drag a card's bottom-right corner handle to resize it, or drag its header grip to move or swap it without overlapping other cards.
Every move and resize saves immediately per page and slot (surviving test changes, reloads and new files) and shows an **Undo** toast.
Minimised cards occupy a single row while keeping their saved height, and hidden cards take no cells and show a **Show** button to bring them back.
Small cards automatically simplify to compact size tiers (hiding axis titles, plot toolbar or legend as needed so charts stay inside their boxes).
On chart pages, choose **Reset layout** in a card's **More** menu to restore the page's defaults, with **Undo**.
On the Dashboard, choose **Reset to automatic**.

A card's **Settings** gear opens one properties panel beside the card (when there is room) with up to four sections, each shown only when the chart supports it and each with its own **Reset**: **Layers** (legend position and names, layer colours, series appearance), **Statistics** (normal curve, box mean and ±σ, statistic markers), **Style** (bins, 2D or 3D, depth, % or counts, bar labels, pareto top and direction, lines between points, opacity, axis range, and value-axis low end), and **Reference lines** (per-chart horizontal or vertical lines at a finite value with an optional label, drawn in a theme token colour, included in PNG and slide exports, and excluded from statistics).
Press **Escape** to close the panel and return focus to the gear button.

A card's **Settings** include histogram bin size, **2D** or **3D** for bars and histograms, point and line appearance, opacity, and axis range.
Histograms start in 3D and other bars start in 2D.
**Depth** sets the separation between 3D layers and defaults to ×0.5, with ×0 putting every layer in one plane.
Box plots show the mean and ±σ diamond by default, with **Mean / σ** controlling its visibility.
Distribution charts (histogram, box, trend, CDF and probability) offer **Markers** for mean, median, mode, min, max, ±3σ and Q1 / Q3, defaulting to mean and median.
**Marker style** sets how they are drawn, on every chart: **On each layer** (the default), **Full lines**, a fine dotted line across the plot for each marker of each layer, lighter and thinner than the limit lines, or **Off**, which keeps the ticked markers for later.
On each layer, a box plot carries small shapes on each box for the mean, mode and ±3σ; its median, quartiles, min and max are what the box itself already shows.
A histogram, CDF or probability chart has a thin strip above the plot with one row per layer on the same value axis, and a trend has the same strip at its right edge, with one column per layer: a light band from Q1 to Q3, a thin line out to ±3σ and a shape for each other marker.
Point at a shape for the exact values; with one layer the chart also writes them out, as many as fit.
Above four visible layers, **Full lines** uses the strip or box markers for that chart and keeps your saved choice.
Above eight layers the strip shows overall statistics in one row or column.
Use **Marker layer** in **Quick controls** or **Layers** to pick a layer by touch or keyboard.
Choose **All layers** to clear the choice.
Hover shows details without changing the strip or the exported image.
Markers beyond the value axis are not drawn, but the strip's hover still lists their values.
**Mean shape**, **Median shape** and so on pick each marker's shape (diamond, square or circle, filled or open, bar or cross) and **Marker size** its size.
Bin size, 2D/3D, opacity and legend position can be set per chart.
In **Style**, turn on **Log scale** for a histogram, box, trend or CDF to compare ratios on the value axis.
Each chart starts on a linear scale.
The title counts readings at or below zero that the log chart leaves out, and the switch is disabled if no reading is positive.
Log histograms use equal steps in logarithms and flat bars.
Log and stacked histograms omit the normal curve.
Choose **Stacked** under **View** for layered histograms and bin charts.
In percent mode each segment shows its share of all parts across the layers, including parts outside the displayed bins in the denominator.
Hover shows the layer and the total for that bin.
**Reset zoom** returns each axis to its first drawn range, including any chosen low end and reversed direction.
The number beside the **Bins** slider shows how many bins the histogram uses in either view, both in card settings and above standalone histograms.
**Normal curve** starts off and applies to histograms throughout the app and reports saved from Reports.
In a Qualification lot report, **Q** marks the selected lot and **S1** to **S5** mark standards in table and chart order.
**≠** marks a cell that differs from Q, **Δ pts** means Q minus the standard mean in percentage points, and dashed lines mark recorded limits.
Each curve uses all readings in its group for the mean and standard deviation, follows the bin width and counts or percent, and hides with the group.
Groups with fewer than three readings or zero standard deviation have no curve.
Enter a whole number from 2 to 500 and press Enter or leave the field to set a custom count.
Cards remember this count across reloads.
When the source supplies fewer fine bins than requested, the field shows how many it could draw and its tooltip shows the request.
Move the slider to use its preset sizes again, or choose **Default** to restore automatic binning.
Tick **All charts** beside 2D/3D or opacity to set it for every chart instead.
**Dynamic opacity** is one setting for all charts and starts on; it changes only layers drawn over one another (overlaid histograms and bars, and 3D), never side-by-side bars, boxes or points.
With several visible series, it steps evenly from 25 percentage points above the opacity setting at the back to 25 points below it at the front, with a ceiling of 100% and a floor of 15%.
It works on 2D overlays and 3D bars and histograms.
The header of a card has the quick controls people reach for most.
A choice of two is a switch with the current one pressed: **%** or **Count**, **Dots** or **Lines**, **Mean/σ** or **Box only**, **2D** or **3D**.
A choice of three or more is a button with its name and value that opens a menu: **Range** (**Adaptive**, **Results**, **Limits**) and **Markers** (**On each layer**, **Full lines**, **Off**; Off keeps the markers you ticked).
The **Quick controls** button (two sliders) lists every control of the chart, with **Normal curve**, **Legend** and **Opacity** too, and says whether each applies to this chart or to every chart.
Under **Customise header…**, enter a preset name and choose **Save** to keep the current order and visible controls in your settings profile.
Use the same name to replace a preset.
Choose a preset and a chart type, then **Apply** to restore it or copy it to that type.
Only controls supported by the receiving chart appear.
Choose **Customise header…** there, or at the end of **Settings**, to tick which controls the header shows and to order them with the arrows, for this type of chart or for all types; **Reset** gives the default back.
By default a histogram shows Bars, Range and Markers, a box plot Markers, Range and Mean/σ, a trend Lines, Range and Markers, and CDF and probability plots Range and Markers.
On a narrow card an icon replaces the name first, then the last controls move under **Quick controls**, which shows how many (**+2**); the first one stays longest, on a very narrow card as one button whose tooltip names what the next click picks.
Lines between points default to 0.5 px (the minimum width in Settings), while any width you already chose is kept.
Clicking a point or bar on a chart filters the first matching table right under it in the same section and shows a removable **From chart** filter chip on that table; clicking the chip or the same point again clears it.
Charts with no matching table under them in their section (such as Test in its docked workbench) keep their own click behaviour.
Non-bar charts (scatter, trend, box, probability, wafer and site maps, Sankey) stay 2D.

Click the resource monitor at the right of the status bar to see a card for each resource.
Each card shows the app's share, the whole PC's share, the low limit and a graph of the last two minutes.
When the app warns about other copies, their count appears in amber before CPU.
As with a low resource, you can then hover over the monitor or tab to it for details.
Under the cards, **Housekeeping** lists what the app keeps on this PC, its settings and its cache, each with its size and **Open folder**.
It also lists other copies of the app on the PC's fixed drives: each one's version (older, same, newer or a preview build), its drive and folder, its size and date, **Open folder** and **Delete**.
Release zips (`stdf-cypher-0.4.15-windows-x64.zip`) older than this version, or of a preview build, are listed too, marked **zip**, when they hold the app's exe; the zip of this version or a newer one is never listed.
**Delete** asks first, then sends only that exe or zip to the Recycle Bin when available.
With two or more such copies, **Delete all** asks once, then sends every copy that is not newer than this app to the Recycle Bin; newer copies stay.
When Windows refuses, the note says why: the copy is running, the file is read-only, or the folder needs administrator rights.
If the drive's Recycle Bin is off, Windows asks before deleting the exe permanently.
If a listed copy was moved, replaced or changed since the search, **Delete** and **Open folder** refuse it; look again to refresh the list.
In the desktop app the search runs in the background a few seconds after the app opens, for up to two minutes.
It warns once when another copy is older or a preview, or when there are several; **Don't look again** turns the search off.

## Panels

On both tabs of Test and on Site the boxes around the charts are panels you arrange, as on a dashboard; more pages follow.

- The dock buttons in a panel's head put it on the left, on the right or at the bottom.
- Drag a side's inner edge, or the bottom's top edge, to resize it; a double click gives the default size back.
- Drag it well past its smallest size to minimize its panels to a strip, and drag the strip's edge back to open them.
- The minus button in a panel's head minimizes it to its title bar, and the other panels on that side take the room.
  Click the title bar or **+** to open it again.
- A side whose panels are all minimized becomes a narrow strip with their titles; a click opens them all.

Where each panel sits, its size and whether it is minimized are kept for each page.

## Tables

Every table works the same way, on every page:

- **CSV** saves the rows shown as a file, and **Copy** puts them on the clipboard to paste into a sheet; the search and the column filters apply, and so do the columns shown.
- **Test #** matches part of a test number, so `10` finds `10`, `100`, `1001` and `2100`.
  Use `=10` for an exact test number, `>1000` for a comparison or `100..200` for a range.
  Numeric measurements such as **Fail %**, **Cpk** and **N** use exact matching for a number typed by itself.
- A click on a header sorts by that column, again reverses it.
- Drag a header's right edge to make the column wider or narrower; a double click fits it again.
- A right click on a header: **Highlight cells…** frames the cells that pass a rule written as a column filter (`>1.33`, `<=5`, `1..2`, `!text`), **Clear the highlight**, **Fit the width**, and, where the table has a **Columns** menu, **Move left**, **Move right** and **Hide this column**.
- Right-click a shaded cell or its column heading and choose **Edit cell colour rule** to change its shared thresholds.
- The same thresholds and sample colours appear in Settings, Formatting, Conditioning.
- Focus a table heading and press Enter to sort or Shift+F10 to open its menu.
- In tables with selectable rows, use the arrow keys to move between rows and Enter to select a row.
- A right click on a row copies the cell, the row, or the test the row is about.
- **Columns** lists the columns shown first, in their order, then the others.
  Tick a column to add it at the end; drag a column's grip (⠿) to move it, or press Alt+Up or Alt+Down on it.
  A header dragged sideways moves its column too; the first column stays first.
  **Default columns** goes back to the page's own.
- A column the rows leave empty is hidden while it is (**Columns** marks it *(empty)*) and shows again when rows fill it.
  Until you pick, a table also shows the alarm columns wherever the data has alarms.

Widths, highlights and the columns' order are kept for each table that keeps its columns.

Tables that compare files, layers, bins or tests also have a **Cards** / **Grid** switch above them.
**Grid** is the table: one line per row, to compare down a column.
**Cards** shows each row as a card with every value named, so a row with many columns is read without scrolling sideways.
Search, filters, colours, clicks and right-click menus work the same in both.
Cards have no headers, so **Sort** above them picks the column and its arrow turns the order round.
The choice is kept for each table.

### Test tables

Test tables draw from the same common columns under **Columns**, in the same order, around the page's own:

- First the test's facts: **Test order**, **Test #**, **Test name**, **Units**, **Low limit** and **High limit**.
  **Test order** is 1 for the first test the file runs, then 2, and so on, whatever the test numbers, so test 10000 can come before test 6000; sort by it to read the tests in flow order, or filter it (`<100`) for the start of the flow.
  It is where the file first runs each test, so a test only some parts run is placed where it first runs.
- Then the page's own columns.
- Then what the parts selected did on the test: **N**, **Mean**, **Sigma**, **Min**, **Max**, **Median**, **Cpk**, **Fails**, **Fail %**, **HBin**, **SBin**, **Alarms** (the parts whose result carried the tester's alarm flag) and **Instr. alarms** (the instrument alarm records in the datalog that name the test's number).
  They follow the page's filter and the dataset the table is about (each run on Kill & Catch); filter the alarm columns with `>0` for the tests that raised any.
  Pages choose which columns to offer.
  Compare, for example, offers Test # and Test name alongside its own shift and fail columns.

A page's own column of the same name keeps its own meaning (Abnormal Test's **N** counts the results it compared), and a page column with another meaning (Site's **All sites %**) replaces the common one.

## Right-click menus

A right click anywhere offers: undo and redo (naming the step, when available), open files, switch dataset, go to any page or tab, search, refresh, the side bar and panel switches, light or dark, and the theme.
On a chart it adds **Reset zoom**, **Save chart as PNG**, **Copy chart as image** and **Include background in chart exports**.
A click on a legend entry hides or shows that layer and a double click shows it alone, as in any chart; a right click on the legend never hides a layer, it opens the legend's menu: hide or show that layer, show it alone, show all, its **Layer colour** (see Look), or **Move the legend** of this chart (right, left, below or hidden).
Files, groups and Chipper have menus of their own.

Shift + right click, or a right click in a text field or on selected text, keeps the browser's own menu.

## Undo and redo

**Ctrl+Z** undoes and **Ctrl+Y** (or **Ctrl+Shift+Z**) redoes recent analysis changes across pages in one order, keeping up to 100 steps in memory.
Both also appear in Search (**Ctrl+K**) and the right-click menu, naming the next step (for example `Undo: hide Site 3`).
In a text field the keys keep their normal editing meaning.

Covered:

- the part filter, **Good parts only**, parts left out and a page's **Filter by** (clearing all filters is one step);
- hidden and highlighted layers and layer colours;
- chart options from the gear panel, quick controls and applied presets (a slider drag is one step);
- chart type, card size, card position, hide, minimise and layout reset;
- Dashboard edits and Chipper actions, joined into the same order of steps.

Not covered: opening or closing files, app settings such as themes, exports and AI agreements.

Each step belongs to its file and page.
Undoing a step made on another page or file shows a short toast and stays on the current page.
Closing a file drops its steps, and a step that no longer applies is skipped with a plain message.

## Small screens

On a page up to 1,600 px wide, such as a full HD laptop at 125% or 150%, the side bar and the side panel start as icons.
The panels beside the charts fold to a strip when the charts would have less than about 1,000 px; click a strip to open it.
What you open or fold there is kept apart from a larger screen, so a laptop on a dock keeps both arrangements.
**Charts**, at the right of the page title, or Ctrl+\, folds both bars and the page's panels; the same button, Ctrl+\ or Escape brings them back.
`[` and `]` still step through the tests while their list is folded.

## Keyboard

| Key | Does |
|---|---|
| Ctrl+Z | Undo the last analysis change outside text fields (on Simulate, All tests, undoes limit edits while any are on its stack). |
| Ctrl+Y / Ctrl+Shift+Z | Redo the last undone change outside text fields. |
| `[` / `]` | Previous / next test in the selected list’s displayed order, or by test number on dashboard charts. Inactive while typing, with modifiers or with a dialog open. |
| `Q` | With the chart card focused, open Quick controls. Use Tab or Shift+Tab to move, Space or Enter to choose and Escape to close. |
| `L` | From the focused card, go to the layer checkboxes or the chart's Layers settings. Use Tab to move and Space to toggle a layer. |
| `J` / `K` | From the focused card, move to the next or previous visible chart. Use Tab to focus a card. |
| `[` / `]` in Gage R&R | Step through the filtered tests in table order and update the study charts. |
| Enter / Escape | In Simulate, All tests, apply the edited limit / restore its last value. Leaving the field also applies it. |
| Space | In Simulate, All tests, toggle a focused **Use** checkbox. |
| Ctrl+Z | In Simulate, All tests, undo a step outside input fields, including **Use none** and **Use all** (last 20 steps). |
| Ctrl+O | Open files |
| Ctrl+Shift+N | New window (desktop app) |
| Ctrl+K | Search |
| Ctrl+\ | Charts: fold both bars and the page's panels, or bring them back |
| F1 | Help for this page |
| F2 | Rename the file or group in Files, or the active dataset |
| Escape | Close a menu, the search, a flyout or the floating side panel, or leave Charts |
| Arrow keys | Move in menus, flyouts and the search; resize a focused pane edge |
