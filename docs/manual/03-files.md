# Files and datasets

A **dataset** is what the pages work on: one STDF file, or several files combined.
Files chooses the active one; the top of the side panel names it.

While files open, a bar shows how much of them is read: the file, whether it is being unpacked (a `.gz`, `.bz2`, `.Z` or `.zip` file) or read, the percent and size, the time so far and, for several files, which one.
Once every byte is read, the bar stays full while the dataset is built.

## File pane

**Files** lists the open datasets.
A lot result is one row, with its runs under its arrow, whichever folder they came from.
Another dataset of several files shows them under its arrow, and the active dataset is marked.
Click a dataset to switch to it: it becomes the active dataset, named at the top of the side panel, and the pages show it.
The Dashboard covers every open file, so it stays as it is, unless its filter names a file or it shows an insight step.
In Workspace you can move and size [Files](02-layout.md#workspace-sections).
In Classic the list stays above the pages and takes up to half the window height.
A longer list scrolls on its own.

## Order

**Sort** at the top of the list lists the files in **your order**, by **name** or by **test time** (the start time in the file).
Your order starts as the order the files were opened in.

- Hover a file or a group for its up and down arrows (Tab reaches them too): a file moves among the other files of its group, or among the files and groups at the top; a group moves as a whole. A group's lot result and merged dataset stay at its top.
- Drag a file onto the top or bottom edge of another: a line shows where it goes, and it is put there, in that file's group or on its own.
- Moving a file while the list is sorted by name or time sorts it in your order from then on, starting from the order shown.

Compare's automatic entries follow this order (the first entry is the reference).
Your order lasts while the app window is open.

## Selecting several

- **Ctrl+click** adds a dataset to the selection or takes it out; **Shift+click** adds every dataset between the last one picked and this one.
- **Select**, next to the filter box, shows a tick box on every dataset and group.
  **Done** hides the boxes.
- **Ctrl+click**, **Shift+click** or the group tick box selects every row of the group.
  Repeat the action to clear the group from the selection.
- With two or more selected, a bar above the list offers **Compare** and **Merge into one dataset**; **…** adds **Group them**, **Close** and **Clear the selection**, and so does a right click on any selected dataset.
- Compare takes the selection as its entries, in the order they were picked.

Under each name is a short details line: by default lot, environment, CMOD, yield and parts (`1.4K` is about 1,400).
The environment (such as `AMB` or `QA-HOT85`) comes from the step name or the flow, as set in [Settings, Auto lot](07-settings.md#environment).
**Info** above the File list or Home's **Open datasets** opens the same field picker, with Lot first when selected.
Click outside the picker or press **Esc** to close it.
**Default** goes back to the five, and **Clear all** shows none.
A narrow list shows fewer fields but keeps the first two.
Hover a dataset for all of them in full.

The filter box matches file names, paths, lots, steps and group names.
In Classic, the **Recent** group starts folded and remembers whether you expand it for the rest of the session.
Filtering reveals matching items even while the group is folded.
Reopen up to five recent files and five recent folders from the group, or forget them from their right-click menu.
The same menu and **Show all > Clear recent** on Home empty the whole list without touching files on disk.
When the side holding Files is collapsed, use its Files icon to reach the list.

## Groups

Datasets from the same folder form a group named after the folder; a dataset alone is listed on its own.
Dropping several folders on the window groups each folder's files.
In the **Auto** row, **group** groups by folder, lot and part text.
Untick it to keep the groups you make yourself.
**Lot** builds matching lot results automatically when **group** is on.
Turning off **group** closes the lot results built automatically and keeps those built from a group's menu.
**Rename** applies the [Auto rename template](07-settings.md#auto-rename) to open single-file datasets.
Turning it off restores the file names of datasets named automatically.
The gear opens Settings at [Auto lot](07-settings.md#auto-lot) when there is room for it.
Each file, group or lot result that Compare compares carries its tag (D1, D2… for files, G1, G2… for groups, L1, L2… for lot results) left of its name; one taken out of Compare loses it, and the others are numbered again.
A file opened on its own, from another folder or dragged in later, joins the group of the open files of its lot ID; without a lot ID in common, the group of the file it shares the most part texts with.
A folder's group keeps the name you give it: files opened from that folder later join it.
A lot result and its runs stay together: moving one moves them all.
Files of one lot that are each on their own form a group named after the lot.
A file you placed or took out by hand stays where you put it.
**Merge into one dataset** makes a group of the merged dataset, listed first, and the files it was made of; no lot result is built for that group.

- Drag a dataset onto the middle of another to group the two.
- Drag a dataset onto a group to add it; onto the top edge of a group's heading to put it just above the group, on its own.
- Drag a dataset onto *Drop here to take it out of its group* to take it out and put it at the end of the list.

Groups are labels in the app only: no file is moved, copied or renamed.

Right-click a dataset to switch to it, open it on a page, compare it or add it to Compare, rename it, edit its lot details, move it to a group, show it in its folder or close it.
Right-click a group to fold, rename, merge, build its lot result, ungroup or close it.
**F2** renames the file or group that has focus in Files; after a click on a file, it renames that file, the active dataset.
An F2 dataset name takes precedence over Auto rename.
A file's tooltip names its run type.
For an unmapped code, click **Choose run type** or use **Run type** in the dataset's right-click menu.
That menu also lets you override a mapped code for an individual run.
An **ID** badge means that part IDs repeat within a run; its tooltip gives the number, and [ID Check](04-pages.md#id-check) lists the parts.

## Lot results

Open runs that share the fields under Settings, **Auto lot** (Lot, Program and Environment by default) get one more dataset, marked **LOT**, if their run types make a valid recipe.
Runs are matched as Summary matches them, whichever group (folder) each is in; the lot result goes to the top of its first run's group.
Run types come from the [configured MIR field and codes](07-settings.md#run-type), with CMOD T, R, C and F as the default codes.
Runs of two environments (or other matched values) get one lot result for each.
Engineering runs (MODE_COD E) can show their run type in Files and are left out of lot results unless ticked under **Include** on Summary.
A run type changed on Summary, and a run ticked or unticked there, change the lot result too, so the lot result, the Dashboard's Run type and CMOD slicers and Summary's last row always agree.

- Pass 1 is the first run (T) with its continuations (C); each retest of rejects (F) starts the next pass; a 100% retest (R) starts the count over.
- Every good part of every pass is kept.
- A bad part in a bin that is not retested (**Bins not retested** on Summary) is kept from whichever pass.
- Every other bad part is kept from the last pass only, because the earlier ones went on to a retest.

These are the parts the Summary counts as the lot's final result, so its yield matches.
A lot result shows `G*` as its display CMOD by default (configurable in **Settings → Auto lot → Lot result CMOD**), so you can slice or compare lot results separately from real CMOD G files without changing any saved STDF.
The runs stay open on their own.
Each window sees the lot results it builds with its recipe.
Tabs on the same server reuse a result when the open runs, match fields, run types and exclusions agree.
Renaming a shared lot result changes its name for every tab using it, and named part sets on the result are shared too.
Reloading the tab or briefly losing its connection keeps its lot results, including those built with **Auto lot** off, if the tab reconnects within 10 seconds.
A duplicated tab gets its own claims, so closing it does not release the original tab's lot results.
After the grace period and any in-progress lot build, the app releases the disconnected tab's claim to each result.
A result is freed once every tab that used it has released its claim.
The lot result is built when the group first matches, and built again when a run is added to the group; **Build the lot result** in the group's right-click menu builds it again; the menu offers it only for a group with two runs or more that the recipe can combine.
Closing a run closes its lot result.
Use **Settings → Auto lot** or the **lot** checkbox in the File pane to turn off automatic builds.
Turning it off also closes the lot results it built, so pages such as the Dashboard show the runs again; one built with **Build the lot result** stays, and turning it back on builds the others again.

## Lot details

A file with a missing or wrong lot, step, program, CMOD or mode in its MIR can still join its lot.
The **Edit** button in the Files list or on Home opens **Lot details**.
Its columns are the File list's details fields (**Info**), so Home and the File list show the same values; counts and SDR fields are left out.
Lot, step (TEST_COD), program, CMOD and mode can be changed when shown; add a field under **Info** to see it here.
An edit to a field that is not shown stays in force.
An **SDR** section in each row holds the equipment recorded for each site's group.
An outlined box shows an override, which applies to the whole file.
Clear an override or use **Reset** to restore the file's recorded values, also of fields not shown.
The app stores these edits separately from the STDF file and uses them in Summary, the File pane and the part filter.
**Edit lot details** in a dataset's right-click menu opens the same.
After a change, a lot result the change undoes (a CMOD changed, say) is built again.
Other windows showing an invalidated lot result refresh their file lists and show a notification that the old result closed.
While an analysis is still reading the file, saving waits a few seconds and then says so, with nothing changed; save again when it finishes.
Another app window uses the new values for files it opens after the change.

## Combining and merging

Files opened together can be combined into one dataset under **Opening options** on Home.
Files of the same lot and test step are offered for merging on **File Tools, Merge**, where they can also be saved as one merged STDF.
See [Pages](04-pages.md#merge-split--export).

## Order of opened files

**Order of opened files** on Home sorts files by test start time (the default, with file time as a fallback), by file name, or as given.
Part Trace starts with the runs from Compare, which follows the File list in automatic mode.

## Renaming

The pencil button next to the Dataset picker, or *Rename* on Home or in the File pane, renames a dataset.
The new name shows wherever the app names the dataset or its file: the File pane, chart titles and legends, Compare, Match Part, Summary, lot results built from it, Drift and exported tables.
The file on disk keeps its name, and so do the recent files on Home.
Renaming a dataset of several files names the dataset only; each file in it keeps its own name.

## Closing

Close a dataset from Home or its right-click menu, or use **Close all files** on Home to start fresh.
The files on disk are not changed.

## Dropped files

In the desktop window, dropped files and folders are read in place, as from Ctrl+O, and Recent lists them.
A dropped folder's files are grouped under its name in the desktop window as well.
A browser tab gets a dropped file's contents but not its path, so there a dropped file is opened from a copy in `%LOCALAPPDATA%\stdf-cypher\uploads`.
The copy is deleted when its dataset is closed or the window closes; a copy left by a crash goes a day later.
Ctrl+O, Recent files and files dropped on the `.exe` are read in place.
Uploads are stored up to 8 GB each.
