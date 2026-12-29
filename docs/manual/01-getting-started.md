# Getting started

## Install

Download `stdf-cypher-<version>-windows-x64.zip` from the [releases page](https://github.com/izanorshahril/stdf-cypher-releases/releases), extract it anywhere and double-click `stdf-cypher.exe`.
There is no installer and no admin rights are needed.

The program is not signed, so Windows may show a warning the first time it runs a downloaded copy.
Choose **More info**, then **Run anyway**.
To unblock the zip before extracting it, right-click it, open **Properties** and tick **Unblock**.

The app opens in its own window using the system web runtime.
Closing the window quits the app.
File dialogs belong to the window, and Help links and other sites open in your default browser.
Every button that saves, exports or downloads a file asks where to put it, starting in the last folder used.
If the embedded window cannot open, the app tries a supported browser in window mode, then the default browser.
Set `STDF_CYPHER_BROWSER` to a compatible browser executable to use its window instead of the embedded one.
Windows briefly shows a console window before the app hides it.

## Open files

- The quickest way: drag any mix of STDF files and whole folders from Explorer onto the window. A folder opens every STDF file in it and its subfolders.
- **Open files** at the top of the side bar, or Ctrl+O, opens the Windows file dialog; pick one or more files.
- Files you open are added to the files already open.
- Drag files or folders anywhere onto the window.
- Drop files onto the `stdf-cypher.exe` icon, or set it as the "Open with" program for `.stdf`.
- Reopen a file from **Recent** on Home, choose **Show all** for folders, or expand **Recent** in the File pane.

STDF Cypher reads `.stdf` and `.std` files, also compressed as `.gz`, `.bz2`, `.Z` or `.zip`.
A zip that holds several STDF files opens each of them as its own file; other files in it, such as a readme, are skipped.
A folder opens every STDF file in it and its subfolders; other files are skipped.
A file that is already open is not opened again.

A file cut off inside a part keeps that part, with its results but no bin and no pass or fail verdict.
Yield shows a **Cut off** count, so a lost PRR is never silent.

## Try it without data

The `synthetic_samples` folder holds made-up files, not from a tester:

- three wafer-sort demo files: a lot, a shifted lot, and the same lot tested again on a second tester;
- looped final-test files for the Drift Report.

Each comes in the plain and the custom test-cell (TC) profile.
You can make more with `stdf-cypher synthetic-sample` (see [Command line](08-command-line.md)).

## A first look

1. Open a file.
   Opening files from Home keeps you on Home, where the file is listed under **Open datasets** with **Start by task**; click a dataset or **Analyse** to open **Dashboard**.
   Opening files from another page, from the command line or by dropping them on `stdf-cypher.exe` opens **Dashboard** directly with every open file at a glance.
2. Open **Summary** for the runs and yields, **Yield** for the yield trend, or **Bin** for bins and fail pareto.
3. Click a test in the fail pareto to open it on **Test**.
4. Use **+ Filter** at the top of the side panel to add a filter such as `site in (1,2)`.

## Several windows

Each launch, by double-click or by dropping files on the `.exe`, opens its own window with its own files and pages.
From a window, the **New window** button on Home's row in the side bar, or Ctrl+Shift+N, starts another one with nothing open.
Selecting several files and choosing "Open with" opens them together in one window.
Recent files and saved cases are shared between windows.

## Quit

Close the window.
The app exits by itself a few seconds later.

## The dashboard in a browser

`stdf-cypher serve lot.stdf` starts the same dashboard at `http://127.0.0.1:8765`.
It answers only its own address and its own page: each launch makes a new token that the page sends with every request, so other websites and other PCs cannot read or drive it.
`serve --host <this PC's address>` also accepts that address, so another PC can open it.
Then anyone who can reach that address can open the dashboard and the data it shows, without a password: use it only on a network you trust.
Visitors cannot open, save, choose or drop files, use AI, change settings or close the app.
They see the files that are open by name only, never their folders, and none of the recent files.
On this PC, opening, saving and choosing files works in the window stdf-cypher opens, or from the link it prints when it starts.
