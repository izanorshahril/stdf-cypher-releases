# Settings

Settings are kept on this PC in `%APPDATA%\stdf-cypher`.
Each page that uses a setting shows its value with a link back here.
Use **Search settings** or choose a section in the left navigation.
Minimize the navigation to keep just the icons.

## Profiles

A profile is a named set of settings that is put on by itself when the open files call for it, such as one program's field names, part identification and theme.
**Default** holds the settings you had before making a profile, and is used whenever no other profile fits.
A profile keeps its own copy of field names, Auto lot, Lot summary columns, run types, Auto rename, part identification, labels, other trace fields and the number format.
It uses Default's look (theme, light or dark, fonts, chart colours and cell rules) until you tick **Appearance and cell rules** in its window.
Opening files, pages, the resource monitor, AI and updates are the same for every profile.

**Manage profiles…** opens the profile window, where the names and rules live, out of view on the Settings page.
There you make a profile (**+ New**, or **New from open files**, which fills in the program), rename, duplicate, delete, import and export profiles.
**When this profile applies** lists its rules: pick a field, MIR or SDR, under the name you gave it in Field names, and type one or more values separated by commas.
Every row must match, and any value in a row counts.
`*` stands for any text, and case does not matter, so `ABC*` matches ABC_FT1 and abc2.
Below the rules, **Matches 3 of 5 open files** lists each open file, with the first rule a file fails.
**Settings this profile keeps** says which sections it holds; an unticked section uses Default's, and a change to it in Settings changes Default.

Each time files are opened or closed, the app looks at every open file (each file of a merged dataset on its own, lot results left out):

- First, it looks for profiles that match every open file; when more than one does, the one with more rules wins, and a tie counts as a disagreement.
- When no profile matches every file, each file picks its most specific match on its own, and Default is used because files match different profiles or some match none.
- When no file is open, Default is used.

A notice says which profile is in use and why, with **Pin** to keep it, **Change** to pick another, or a **Use** button for each profile the files disagree on.
The status bar shows the profile in use; click it for the same choices, **New profile from open files…** and **Manage profiles…**.
A pinned profile stays until you choose **Choose by the open files again** or close every file.
Ctrl+K finds **Use profile** by name.
Each window keeps its own profile in use.
Filters, charts and exports use that window's loadboard test, label formats and automatic file names.
When a window regains focus, it picks up settings saved in other windows, including any sections it inherits from Default.
If another window deletes the profile in use, the window loads Default the next time it gains focus or a save detects the deletion.

The cards on this page edit the profile in use and show a neutral label (`Profile: Default`, `Profile 2`, or **All profiles**) beside their title, keeping real profile names in the profile window.
**Formatting** shows separate pills for **Numbering** and **Conditioning**, so keeping a profile's own number format never detaches its look from Default.
**This page edits** picks another profile to edit; it stays in use until you leave Settings, then the open files choose again (an explicit pin from the status bar, Ctrl+K or the profile window stays after leaving Settings).
A card that uses Default's says so, with a button to give the profile its own copy.
**Reset the profile in use to defaults** (or **Reset Default to defaults**) resets only the sections that profile keeps, leaving Default's settings untouched; **Reset app settings** resets the settings shared by every profile.
Untick **Show profile names in the status bar and notices** to see "Profile 2" instead of a name while sharing your screen.
Exports hold only the profiles' rules and settings; reports and data exports never name a profile.

## Opening files

The number of threads for loading several files and for reading one file (0 is one per core, the default).
The `--threads` option and the `STDF_CYPHER_THREADS` variable set the same thing for the commands.
**Opening options on Home…** takes you to the file order, retest handling and combine options.

## Field names

Set the names used for MIR and SDR fields in Summary, **Auto lot**, Home, Lot details and the Dashboard **Auto slicer**.
The **SDR** section covers the type and ID fields for handlers, probe cards, load boards, DIBs, cables, contactors, lasers and extra equipment.
Lot details shows the equipment recorded for each site's group.
An SDR override applies to the whole file, and clearing it restores the recorded site-group values.
Type a name below a field code such as OPER_FRQ or HAND_ID and leave the box to save.
Press Esc while typing to restore the last saved name.
An empty box shows the default in grey.
Custom names have an accent border and a reset arrow beside the default name.
Point at a shortened name to read it in full.
**Changed only** shows just the custom names counted at the top.
Use the arrow to restore one default or **Reset all** to restore every name after confirmation.

## Auto lot

**Auto lot: build the lot result of each file group** is on by default and mirrors **lot** in the File pane's **Auto** row.
Automatic [lot results](03-files.md#lot-results) require **group** to be on.
**Lot result CMOD** sets the display CMOD name shown for lot result datasets (1 to 24 characters, trimmed; empty restores `G*`).
It is shown in the File pane, Dashboard slicers, Compare by CMOD and other views so you can separate lot results from real CMOD G files, and it is kept per profile with the other Auto lot settings.
It is never written into a saved STDF file, where CMOD is a single character.

### Environment

**Environment** is a field the app works out from the step name (OPER_FRQ) and the flow (FLOW_ID), as some testers keep the test environment in one and some in the other.
It takes the **Words** found in the first of the two that holds any, upper-cased and joined by `-` in the order listed, so `XX-QA-TEST-AMB` gives `QA-AMB`; other words, such as TEST, are left out.
A word ending in `*` also takes longer words (`AMB*` takes `AMB25`); one without it must match whole.
When neither field holds a word, the environment is the step name as it is.
The default words are `QA, AMB*, HOT*, COLD*`, and **Default** restores them.
**Read the flow before the step name** decides which field wins when both hold a word.
The words apply to every profile and to open files at once; lot results are built again.

### Lot matching

Runs must share Lot, Program and Environment by default to belong to one lot.
Tick at least one field, such as lot, program, environment, step name, or a populated SDR equipment field.
For an SDR field, runs match when they have the same distinct equipment values, including any Lot details overrides.
**Default** restores that set; **Uncheck all** clears the boxes so you can tick a new set, which is saved once one field is ticked.
Summary puts such runs in one table, and a Files group gets one lot result for them.
Engineering runs (MODE_COD E) are left out of lot results unless ticked under **Include** on Summary.
A change builds the lot results again.

### Run type

Choose the MIR field that identifies the run type.
The default is CMOD, with T for First run, R for 100% retest, C for Continuation and F for Retest of rejects.
Add, edit or delete codes in the table.
Code matching ignores case and surrounding whitespace.
The File pane labels engineering runs too.
For an unmapped code, click **Choose run type** on the dataset, or override any dataset from its **Run type** menu.
The choice also applies in Summary.

## Auto rename

With **rename** enabled in the File pane's **Auto** row, the app builds short dataset names from patched MIR values.
With only one eligible file open, it keeps the file's own name unless **Rename a single file too** is ticked.
Add or remove fields, drag the chips or use the arrow buttons under each one to reorder them, and edit the separator after each field.
The default template is `{Eng_ID}-{Lot_ID}_{Node_Name}_{Job_Name}-{Environment}-{Mode_Cod}{Cmod_Cod}-{Job_Rev}`.
Its slices use the last three characters of Eng_ID, characters 7–10 of Lot, character 4 onward of Tester and characters 5–6 of Program.
Environment, Mode, CMOD and Rev use their whole values.
A blank slice uses the whole field, `7-10` takes characters 7 through 10, `10-` starts at character 10 and `-3` takes the last three characters.
A `/regex/` uses the first capture group if present, or the whole match.
The preview updates as you edit.
When multiple eligible datasets are open, matching values are dropped and only the separators between retained values appear.
If the shortened name is empty, the app uses the full template or the file name.
Duplicate names gain suffixes such as ` (2)`.
Names are recomputed when you open or close files or change the template.
Manual dataset names take precedence, and turning **rename** off restores the names set automatically to their file names.

## Part identification

One ordered list of the ways to find a part:

1. wafer, X and Y from tests (default tests `80100`, `80101`, `80102`);
2. PRR part text (ULT);
3. PRR wafer and X/Y;
4. PRR X/Y;
5. the WXY test (default `80149`, enabled by ticking its trace box).

Drag a row by its grip or use its up and down buttons to change the order.

The first usable identity in a file is the default on pages that match by one ID.
Choose PRR X/Y without wafer explicitly when you know that its coordinate scope is safe.
Part ID is a PRR file index that can restart in each file and retest.
It stays visible in part rows, the part card and Datalog, and some pickers offer it for manual lookup.
Saved settings keep the order of their other IDs when the index is removed.
If the file has no usable identity, configure a logged ID here before matching.
Change the order with the arrows; the test numbers are set in the list.
Leave a test blank if the program does not log it, or untick **trace** to leave it out of tracing only; an ID not in use says **test blank** or **trace off**.
**Ignore the identification tests in analytics** keeps them out of rankings, signatures and first-fail picks and is on by default.

The WXY test is checked against the raw wafer, X and Y tests as logged.
The wafer, X and Y tests share one **trace** box (ticked by default); the WXY test's box starts unticked.
Its digits read as wafer, then X and Y padded to three digits: `17113138` is wafer 17, X 113, Y 138.

Each page keeps its own choice of ID, and each ID in a picker shows how many parts of the file have it.

**Order by how many parts of the current file each ID finds** (off by default) sorts the list once you tick it and keeps ordering on later visits when Settings opens with a file.
When it is off, each row still shows its part count, and the order is never changed.
When ticked, the IDs the file has come first, the most parts first, and the chip ID, the part text and the WXY code stay above PRR coordinates.
Moving an ID by hand switches the sort off, so the order you set stays.

Each test box but the wafer, X and Y boxes names the test it stands for in the current file as you type, for example `80149 CHIP_WXY`, or says the test is not in this file.
The box also drops down the file's tests by number with their names.
A number shared by several tests shows how many; the first one is used.

### Find tests by name

At the top of Part identification; its hint icon sums up how names match.
When Settings opens with a file, it looks for the wafer, X and Y tests, the X and Y offset tests and the WXY test by their names.
X and Y are tests whose names carry the **ID word** and the axis, such as `CHIP_ID_X`, `ID X`, `IDX`, `ECID_X` or `CHIPID_Y`.
The wafer test is named by `W`, `WF`, `WAF`, `WAFER` or `WFR`, alone or with a number word (`WAFER_ID`, `CHIP_ID_WF`, `WFNO`, `WAFNUM`); without the ID word it is still offered, marked as a name without the ID word.
The ID word may end a longer word (`ECID`), but a word that only starts with it (`IDDQ`) does not count.
The ID word is `id` by default; change it to the word your program uses, such as `chip`, `coord` or `rom`, or leave it blank to match any name with the axis.
The offsets are tests whose names carry `OX` or `OY`, or an offset word with the axis, such as `ID_OX` or `OFFSET_Y`; they never count as X or Y.
The axis matches as a whole word only, so `IDDQ_X1` and `WIDTH_X` do not match.
A test number logged under more than one name is not offered; type its full test key (`number:name`) instead.
When no name carries the ID word, names with a position word such as `DIE_X` or `X_COORD` are offered instead, marked as such.

Opening Settings never changes your saved test numbers: every match is only offered as a button and applied when you click it.
A test that is in the file is shown as such; when a different test's name matches strictly, it is offered beside it.
When a test is blank or not in the file and one or more names match, they are listed as buttons: click one to use it, or type the test.
When no name matches, the row says so and the test is left for you to type.
**Find again** looks once more, for example after changing the ID word.

### Short names

Each ID has a short name, used on mark cards, chart labels, the part card and the ID pickers:
ULT (PRR part text), PID (PRR part ID), TWXY (the WXY code from one test), CWXY (chip ID: wafer, X, Y from three tests, as logged), DXY (CWXY with the offsets applied), PXY (PRR X/Y), WPXY (wafer + PRR X/Y) and OXY (the X/Y offsets).
To rename one, type in the small box before the ID in the list above, for example CID for CWXY (the wafer, X, Y row has a box for CWXY and one for DXY; OXY sits beside Offsets from); leave the box blank for the default.
Two IDs cannot share a name, in any letter case.

### Die coordinates from tests

Under the ID list in Part identification.
The X and Y offset tests (defaults `80103` and `80104`) added to the X and Y tests rebuild die X and Y for Wafer, Bad Candidate and the Datalog.
**Offset** starts at addition and can subtract instead.
The two offset tests share one **trace** box.
**flip X** and **flip Y** turn the map and start off.
Identification does not use the offsets: the chip ID (CWXY) reads its tests as logged.
On Wafer, **Apply OXY** (on by default) adds them; untick it for an older program that logs X and Y already offset.
**Offsets from** takes fixed numbers instead of tests, for a device whose program does not log the offsets, or logs them wrong: type the X and Y offset, the same for every part (for example 12 and -3).
Each choice keeps its own values, so switching back restores the offset tests.

## Labels

How wafer, X, Y and a test are written on the pages, in XLSX workbooks and in CSV files.
Fill in what goes before, between and after each field, or type the template directly with `{w}`, `{x}`, `{y}`, `{num}` and `{name}`.
A check under it says what is wrong, and examples show the result and whether it reads back.
An empty template is the default.

## Other trace fields

IDs a test logs for each part, one per row with a name and a test number, each traced only once its **trace** box is ticked (all start unticked): **Program version**, **Loadboard ID** (no test until you set one) and any other ID you add with **+ Add other ID**.
The first two names are defaults: type another name to use it everywhere, or clear the box for the default.
Untick **trace** for a test a program does not log; it is then left out of tracing only.
Each one with a test number can be compared and filtered on: a choice of **Compare by** on Test, This file (its groups named by it, such as `Loadboard ID 3`), **Color parts by** on Match Part, the ANOVA factor, and **+ Filter** in the side panel.
A traced field with a test number is also a column of the Summary run table, showing each run's most common value; untick it under **Columns** there to hide it.

With no loadboard test set, parts have no loadboard and Retest Analysis leaves the loadboard column and breakdown out.
The loadboard is read per file (the most common value), so parts missing it take their file's board, and a file whose board changes is flagged.
It is the filter field `loadboard`, and a factor in colour-by, ANOVA and Bad Candidate.
A saved profile from an older build that kept the old default loadboard test `5100` has it cleared once on upgrade.

## Pages

Untick a page or tab to hide it in **Pages** in Workspace or in the side bar in Classic.
Pages that depend on it leave with it, and Home, Help and Settings are always available.

## Appearance

Theme, mode, type, accent, effects, chart colours and gradients (see [Look and themes](06-look.md)).

The desktop app fits the screen by default.
On a 1920 × 1080 screen it uses 100% even if Windows uses 200%.
Tick **Follow the Windows display scale** to use the Windows size on every screen.
The desktop window changes at once.
A separate app window opened by the browser uses the new size the next time it starts.
This choice applies to all profiles and **Reset app settings** turns it off.
In a browser tab, use the browser's zoom instead.

## Formatting

### Numbering

**Test results** sets how PTR results are written in tables (values, limits, mean, sigma, min, max and median) and on chart value axes and limit labels: **Compact** (the default: 5 significant digits, and an exponent such as `1.23e-9` below 0.001 or from 1,000,000 up), **Plain** (every digit), **Scientific** (always an exponent) or **Metric prefix** (`1.23 n`, `4.56 k`).
Whole numbers stay in full, as a result can be a code; counts, yields, percentages and Cpk are not changed.
**Numbers** in the header menu (right-click) of a result column in any table sets the same choice.

### Conditioning

The bad, warning and good thresholds of Cpk, yield % and bad parts or bin %, and how cells are shaded (see [Look and themes](06-look.md)).

The axis range and the bars as % of group or counts are set on each chart, in its settings button.
Charts of parts from one lot start as counts, and charts that compare lots start as % of group, so groups of different size share a scale.
Your last choice is kept for each of the two, also after a restart.

## Resource monitor

The monitor at the right of the status bar is always shown (see [Layout](02-layout.md)).
Click it for details at any time.
Hover or tab to it for details only when a low resource or a count of other copies shows in amber.

- **Look for other copies of the app when it opens** is on by default.
  In the desktop app it searches the fixed drives in the background and warns about older, preview or several copies; the resource monitor lists them.
  Turning the search off hides the count.
- **Warn when free falls under** sets a separate threshold from 0 to 50% for CPU, memory, GPU and disk, each starting at 5%.

## Lot history

Off by default.
When turned on, each opened STDF file leaves one small summary record in the app's data folder on this PC: time tested, lot, step, program and revision, product, tester, parts, first-pass and final yield, hard bin shares, and per-test count, mean, sigma, Cpk and fail rate.
Lot details edited on Home are respected, and opening the same file again replaces its record.
A file without its end record (MRR) is not recorded, since its yield is not final.
A test's mean or Cpk is left out for a lot when its unit changed within the file, and its Cpk also when its limits did.
The mean over time uses the latest lot's unit; lots in another unit are left out and counted.
Operator names, part identifiers, single readings and folder paths are never stored.
The store is bounded (default 2,000 lots, oldest first out) and written safely so a crash or another window cannot corrupt older records.
A damaged or newer-version file is set aside with a notice and never overwritten.
Settings show the saved count and size, **Export CSV** and **Clear history**.

## Folder watch

Off by default.
Choose one folder (with optional subfolders) to watch while the app is open.
New STDF files (including `.gz`, `.bz2`, `.z` and `.zip`) that have stopped growing are summarized read-only, one file at a time, at low priority, then listed on Home with parts, yield (flagged using the app's own Yield rule) and top fail bin.
Clicking a file opens it.
Folder watch never opens a page by itself and never changes, moves or deletes files in the watched folder.
  Files already in the folder when watching starts are listed only when they changed within the last 24 hours.
  There is no size limit by default. **Advanced** can skip files over a size you choose (a compressed file counts by its unpacked size) and change how long a file must stay unchanged before it is read.
  A file without its end record (MRR) is marked Incomplete, since it may be cut short or still copying.
  A zip that holds several STDF files shows the first one and says how many there are.
If a network folder becomes unavailable, it shows one quiet message and recovers automatically when the folder returns.
Turning Folder watch off stops it at once.

## AI mode

AI starts off.
Choose an API or command-line provider in Settings, AI mode.
Open **Advanced** and enter up to 2,000 characters in **Extra instructions**, then choose **Save**.
For example, “Answer in Malay and check the knowledge base before expanding product names.”
Chipper sends these preferences with every provider question, including plain questions, but leaves them out of the connection test.
They stay on this computer in the AI settings and apply even after you switch providers, so leave out secrets.
They cannot change the reply format, permit more lookups or actions, or override the rule against inventing data.
In a small context window, Chipper can shorten the reply budget to leave room for your instructions and a lookup result.
Use **Clear** and then **Save** to remove them.
**Show built-in prompt** lets you read and copy the saved rules and preferences locally, even with AI off.
The app generates the lookup and action rules from the saved permissions and current app context.
For an API provider, **Edit connection…** opens a window for the **API address**, the **API key**, the proxy route and, for signed requests, the headers; enter them and **Save** before selecting a model.
The section itself shows only whether an address is set and a key is stored, so they are not on show whenever Settings is open.
For GitHub Copilot, the optional access token is entered in the same window.
**Turn on AI** shows the agreement first: the provider, the full address or program, and what is sent.
**Agree and turn on** accepts it for that provider and address or program and enables Chipper's **Ask** box, app changes and read-only data lookups together.
The Settings view itself does not show the address; **Edit connection…** does.
**Turn off AI** withdraws the agreement.
A signed-in command-line provider can be picked and turned on without a separate **Save**.
For an API, save its address and key settings first.
The API can be OpenAI-compatible (with your key, or none for a server that needs none) or a signed-header custom API (application name, service, token and nonce headers, time in seconds or milliseconds, and an optional persona).
A profile with a retired provider starts with AI off until you pick another.
**Address** and **Model** start at the provider's own.
API addresses can use `https://` or `http://`, including for a server on your company network.
**Connect directly (no proxy)** (beside **API address**, off by default, for OpenAI-compatible and signed-header custom APIs) skips the system proxy for that provider.
Use it when a company proxy script would otherwise send requests for an internal model server, along with your API key, to the corporate proxy; addresses on this PC (`localhost`, `127.0.0.1`, `[::1]`) always connect directly.
Changing this option asks you to agree again.
If an internal `https://` server uses a company certificate, install the root or server certificate in Windows' certificate store: stdf-cypher checks certificates against Windows' store and does not provide a way to turn certificate checks off.
The operating system's credential store holds the **Key**, and the Settings page cannot read it back.
**Forget the key** removes it and turns AI off.
If another window saved AI settings first, **Forget the key** keeps the key and reloads the current settings so you can check them before trying again.
If the settings cannot be saved or Credential Manager refuses the deletion, **Forget the key** reports the failure and keeps the key.
A key belongs to the provider at its whole address (scheme, server, port and path, with the path's letter case): a new address needs its key again, so a key is never sent to a server, or another service on the same server, it was not given for.
Keys stored by 0.4.9-b9 and earlier were kept per server and port, and are asked for again once.
**This server needs no API key** (OpenAI-compatible only) sends questions without an `Authorization` header, for a server on this PC or a gateway of its own; without it, a missing key stops the question rather than being taken for none needed.
**Longest reply, tokens** starts at 1,024 for API providers.
The line under an API provider shows whether a key is stored, missing or unnecessary, and whether you agreed to this address and route.
The **Model** box fills automatically for a signed-in command-line provider or an enabled OpenAI-compatible API with agreement for its saved address and route and a stored key or **This server needs no API key** selected.
**Load the models** refreshes the list, and you can also type a model.
Model discovery sends no question, and the API's `/models` list leaves out a model id that contains the key.
The reasoning-effort list asks for an effort (none to ultra), or leaves it to the model; a provider that does not take one ignores it.
Chipper offers the same model and effort choices under **Ask**, along with **↻ models**.
Changing them there needs no new agreement.
A question sends the question and a summary of the parts in view: the number of parts and the yield, the bins, the sites, the tests that fail most and the lowest Cpk, by test name, with their counts (a wafer is not named).
The initial summary omits file names, lot or wafer IDs, part IDs and measured values.
Changing the provider, any part of its address (scheme, host, port or path) or **Connect directly (no proxy)** asks you to agree again.
For HTTP, Settings and Chipper show the full address and explain that the API key, question summary and lookup data travel unencrypted on the network.
A picture goes to the provider only when you attach it, with that one question and each lookup round of its answer.
The first picture for a provider asks you to confirm where it goes, and changing the provider takes an attached picture out.
A question from the search box (**Ctrl+K**) never takes the picture along.
The picture is drawn anew and made smaller when needed, so details hidden in the file, such as its name or location, do not go along.
Everything visible in the picture does, including names and values.
The signed-header custom API takes no pictures, and some models read only text: describe what the picture shows in words instead.
**Show what a question sends** previews the initial request with the key left out, and **Test the connection** sends only "Reply with the word OK.".
**Let Chipper change the app** lets an answer open a page, change the theme, light or dark, a display or file list setting (below), the part filter, the dashboard (add, update in place, take out, move, resize, hide, show or slice widgets), the Auto slicer **Fields**, or mark parts (with instrument alarms, by a filter, by their IDs, or those whose ID repeats in the run), and rename or close the dataset in view or open a drafted issue in your browser after you confirm.
Ask for a setting in your own words, for example "run long names every 15 seconds", "write results with metric prefixes" or "hide the Gage R&R page".
Chipper may change these, each with Undo:

- The look: fonts, accent, glow, glass, corners, background, chart effect and fill, chart and gradient colours, cell colours and the bad, warning and good levels of Cpk, yield and bad parts.
- How often long names run, the number format, the order of the files, the layout, the side bar, and which pages show.
- Auto rename, whether identification tests are ignored, and the resource warnings.
- Auto group and Auto lot, after you confirm.

It cannot change the AI settings, profiles, updates, folder watch, lot history, or how parts and lots are matched, and it cannot reset anything.

When you specify both a test and an alarm ID, Chipper marks only parts with both on the same record.
Alarm records identify tests by number, so Chipper cannot distinguish tests that share a number.
Choose **Draft feedback locally** or begin a question with `/feedback`, for example `/feedback blank histogram after a site filter`.
Chipper processes this request locally and leaves it out of later questions to the AI provider.
Ordinary AI questions still use the provider and the sharing settings above.
The draft keeps your own words and adds the app version, operating system and counts of files, parts, tests and observed sites.
When the request only points back, as in "report this issue", the draft starts from your question before it.
Edit the title and text in the dialog before anything opens: the issue page is public.
The dialog lists names in the text that come from your open files (such as file, lot, product, program, tester, operator, wafer and test names), file paths and mail addresses, and **Take them out** replaces each with "[name]".
It cannot recognize names that are not in the open files or names of one or two letters, so read the text once yourself.
Opening the browser shares the text with the issue site, and you submit it there.
To add a picture to an issue, paste it into the text box of the issue page.
Under an agreement that covers lookups, it can also open a file of **Recent** after you confirm: Chipper is sent the names of your recent files that are not open, never their folders, and **Undo** closes the file again.
With app changes on, a question also sends the names of the pages and themes and the dashboard's widgets.
Under the new agreement, Chipper can run up to six read-only lookups per question on open datasets.
With lookups agreed and app changes on, **Product hints** includes part type, family, test program (job name) and revision, step, package, design revision and temperature.
Chipper takes up to four distinct values per field, each up to 64 characters, from the first 64 sources in the current dataset or the files shown on Dashboard.
These hints exclude folders, lot IDs, operator and supervisor names and serial numbers.
For tests named in your question, the initial request includes number, name, unit, limits, count, fails, mean, sigma and Cpk from the filtered open file.
Chipper checks the number first, then the name, then a unique part of the name, listing up to five choices for ambiguous matches.
Select **what is sent** to preview the first request.
For questions about products, tests, processes, people or documents, Chipper asks the service to use its own knowledge base or search and identify its source.
If Chipper infers the product from the program name, it should say so.
With app changes on, ask Chipper to plot a test as a histogram, box plot, trend, probability plot or CDF, optionally grouped by a field such as site.
An answer can show two charts, with **Open in Test** and, when available, **Add to dashboard**.
**Undo** removes the answer's charts along with its other changes.
Earlier questions load their plots only when you choose **Show chart**.
To draw a local histogram without contacting the provider, type just a test name or number, such as `test 1000` or `plot 1000`, then choose **Show chart** instead of pressing Enter.
A Kill & Catch lookup on that page uses the displayed analysis's runs, IDs, exclusions, catch test and filter.
The filter expression stays on your computer.
Follow-up requests send the lookup arguments and results to the provider, which may include file names, lot or wafer IDs, part IDs and measured values.
Lookup results omit folders, and operator and supervisor names.
Each result is capped at about 16 KB of JSON, with omissions reported, and Chipper lists the lookups used below its answer.
Each of these requests includes the question's earlier lookup calls and results, with a 128 KB cap.
If Chipper reaches its lookup limit and gives an answer with another lookup, the answer is shown and no app changes are applied.
A question also sends the conversation before it: its questions, answers and, while lookups are agreed to, the results in each question's last request.
Follow-ups reuse the conversation at the same provider and address, and signed APIs also need the same application and service.
The newest turns fit first within the history size limit, with lookup results left out when needed.
**Ask Chipper** about a record type sends no conversation.
**Context window, tokens** under **Reply settings** starts at 272,000 (32,000 to 2,000,000): set it to what your model takes, or lower to leave room or lower the cost.
The reply limit for an API request uses at most half the context window.
When a request would not fit, Chipper leaves out the oldest lookup results first, then cuts the oldest answers short, then leaves out the oldest questions; no AI is asked to do this.
**Context**, under an answer, estimates how much of the window its largest request took, how many earlier questions went with it and whether older parts were shortened.
When a reply is cut off, the part that arrived is shown and nothing in the app is changed; **Longest reply, tokens** under **Reply settings** allows a longer one.
Switching off **Let Chipper change the app** also switches off data lookups; you can turn them back on together under the same agreement.
An older agreement still covers questions and any app changes you agreed to.
Use **Agree to data lookups** or **Agree to app changes and lookups** in Settings, AI mode to extend it.
Every change is checked before it is made (an action Chipper cannot take, a page or test that does not exist, a filter that does not read is refused and listed under the answer), at most five per answer, and one **Undo** under the answer puts all of them back.
**Codex CLI signed in on this PC** uses the command-line tool's existing sign-in.
There are no address or key fields for it, and stdf-cypher never reads the tool's sign-in.
**GitHub Copilot CLI** uses `copilot.exe` as an ACP server with tools disabled and its own temporary working folder.
The question goes on its input, and the app stops the CLI if it reports a native tool call.
It requires version 1.0.115 or later, which the app checks before listing models or MCP servers, checking sign-in, or asking a question.
If the version is older or cannot be verified, update the CLI before trying again.
It runs with an empty settings folder (`COPILOT_HOME`) that is removed after the run, so the tool skips your custom settings and hooks.
The run disables automatic updates and session synchronisation.
To sign in, run `gh auth login` in a terminal and use the same GitHub account that has Copilot access.
Then select **Load the models** in Settings, AI mode to refresh sign-in and the model list.
As an optional alternative, paste a fine-grained personal access token with the **Copilot Requests** permission into **Access token**, select **Save**, then **Turn on AI** to authorize the selected CLI build and check sign-in.
The app keeps that token in Windows Credential Manager and passes it only to the agreed Copilot CLI session.
**Forget the token** deletes it and turns AI off.
Without a stored token, the isolated CLI can sign in through the GitHub CLI (`gh auth login` in a terminal with the same GitHub account) or through the `COPILOT_GITHUB_TOKEN`, `GH_TOKEN` or `GITHUB_TOKEN` environment variables.
Those three variables are forwarded to Copilot runs only (never to Codex runs) when set, and stdf-cypher never reads or logs their values.
If you signed in with `copilot login` and the app still shows **Not signed in**, run `gh auth login` for its isolated CLI session.
Policies and models set centrally by your organisation still apply.
Each MCP server it lists (a plugin's or its own) is turned off by name, and the list is read again to check: if one stays on, nothing is sent.
Settings checks the selected command-line provider when it opens and each time you pick one.
The line under the provider shows **Checking…** during the check and then gives the model count, the fix for a sign-in problem, or **Not found on this PC**.
The check uses `codex login status` or opens and closes a Copilot session without a question.
The page names the program (`codex.exe`), never its folder, so a screenshot of it does not show your Windows user name.
A question runs `codex.exe` from PATH without a shell or a window, in an empty folder of its own, with the question on its input; its tools are off (no commands or code, no shell, apps, plugins, browser or web search, a read-only sandbox, no settings, rules or history of yours), and it is stopped, with anything it started, after three minutes.
Every feature the CLI lists is turned off but its sign-in and proxy, so a tool a newer CLI adds is off too; if the list cannot be read, or lacks the switches for commands and the shell, nothing is sent.
Each MCP server of any of its configurations is turned off and checked the same way.
The CLI adds what it adds to any run of its own: its instructions, yours from its folder (`AGENTS.md`), and the folder it runs in.
**Show what a question sends** shows the program, its arguments and the whole input; agreeing names the program and its build (its size and a SHA-256 of its bytes, read from the file as it is run), so another program, or an update of the same one, asks you to agree again.
A program name that leads to a script or any other file than a program is refused.
If the settings change while a question is out (here or in another window, even AI turned off and on again), it is not sent if it has not gone yet, its answer changes nothing, and a rename you confirm later checks them again; once one does not hold, the rest of that answer is not done either.
An answer that comes after you went to another page (or left it and came back, or opened another of its tabs), or shut Chipper, changes nothing; the answer is still shown.
A window that shows AI settings older than the ones saved (another window changed them) saves nothing, agrees to nothing and asks nothing until it shows the new ones, which it then does.
With AI off, Chipper hides **Ask** and may mention AI settings in its tips.
After enabling AI, check the connection status in Settings if the Ask box needs more setup.
If the provider answers with a redirect to another address, the request stops there and says so: set that address and agree again.
An answer that comes back after you opened another file, or changed the dashboard, does nothing; it lists what it would have done.
If a step cannot be undone (its dataset was closed), the others are, and that step stays under the answer to try again.
AI works only on the PC that runs stdf-cypher: a dashboard served to the network (`serve --host`) does not offer it to visitors.
It works in the window stdf-cypher opens, or from the link `serve` prints when it starts (it ends in `#o=` and a key the page keeps for its tab); the plain address, or a link passed on through a tunnel, shows the dashboard without AI.
AI providers work on Windows for now.

## Updates

**Check for a new version**: automatically each time the app opens (the default), or only when you click **Check now**.
The check reads the latest release of the public releases page and nothing else; nothing about this PC or its files is sent.
When a newer version is out, a prompt offers the download page, **Later** or **Don't ask again**; the version beside the app's name shines with a dot, and this section says which version is out, until you install it.
**Download page** opens the public releases page.
**Ask me when a new version is out** turns the prompts back on after Don't ask again.
Offline, the automatic check stays silent and this section notes in red that the last check failed; **Check now** says why.

**Reset to defaults** restores the shared app settings, including part IDs, offsets and label templates.
The loading-thread setting, chart options, theme and AI settings have their own controls.
