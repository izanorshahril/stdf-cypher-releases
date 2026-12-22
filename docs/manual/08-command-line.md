# Command line

Run from a terminal, `stdf-cypher.exe` is a command-line tool.
`stdf-cypher --help` lists the commands and `stdf-cypher <command> --help` lists the options for one.
With no command it opens the desktop app, the same as a double-click.

```
stdf-cypher lot1.stdf lot2.stdf.gz          # desktop app with these files open
stdf-cypher report lot1.stdf lot2.stdf -o r.html
stdf-cypher compare lot1.stdf lot2.stdf
stdf-cypher split lot1.stdf --by hbin -o out/
```

## Common options

| Option | Does |
|---|---|
| `-f`, `--filter EXPR` | Only the parts matching a [part filter](05-filters.md) |
| `--dedup first\|last` | Keep the first or last test of a retested part |
| `--no-ftr`, `--no-mpr` | Skip FTR or MPR records |
| `--threads N` | Threads for loading; the saved setting applies by default and 0 uses one per core |
| `-o FILE` | For commands that print a table: write the full table as CSV instead of the top rows |

Use a command's help to see the options it accepts.
`split` rejects `--dedup`, and `extract` and `trim` load all parts to preserve the source record order.
Use `--filter-a` and `--filter-b` to scope `compare` and put the filter in each group expression for a named `split`.

## Commands

| Command | Does |
|---|---|
| `app [FILES...]` | The desktop app |
| `serve [FILES...] [--port PORT] [--host HOST] [--merge] [--no-open]` | The dashboard as a web server, at 127.0.0.1:8765 by default |
| `info FILES... [--json]` | MIR, record counts, yield, bins, yield by site and wafer |
| `dump FILE [--rec PRR,PTR] [-n N]` | Records as JSON lines |
| `xlsx FILE -o out.xlsx` | Every record in an XLSX workbook, one sheet per record kind |
| `prr FILES...` | The part table with source rows, raw flags, status and first-failure information |
| `tests FILES... [--json]` | Per-test statistics and status counts, with unrounded typed JSON available |
| `export FILES... -o out.csv [--tests 1000,1010] [--missing-tests null]` | A parts by tests matrix, with optional source-specific missing-test metadata |
| `observations FILES... -o out.jsonl [--tests 1000,1010]` | Per-execution raw and interpreted test information with source provenance |
| `audit manifest.json -o out [--resume]` | Several exports per source, plus selection provenance and optional comparison SVG |
| `split FILE --by FIELD [-o DIR]` | One STDF per value of a part field |
| `split FILE -g NAME=EXPR... [--rest NAME] [-o DIR]` | One STDF per named group (first match wins) |
| `extract FILE -f EXPR -o out.stdf` | The matching parts as a new STDF |
| `trim FILE (--keep SPEC \| --remove SPEC) [--by id\|row] [--renumber] -o out.stdf` | Keep or remove parts by ID or row (`1-3,5,2000-2012`) |
| `compare A B [--filter-a EXPR] [--filter-b EXPR] [--match-by key\|num\|name] [--html r.html]` | File A against file B |
| `group FILES... -s EXPR [--vs EXPR]` | A group of parts against the rest |
| `correlate FILE --with FILE2` | Tester-to-tester correlation of the same parts |
| `correlate FILE [--method pearson\|spearman] [--threshold 0.8]` | Test-to-test correlation (Pearson by default) |
| `correlate FILE --target pass\|TEST` | Drivers of fail or of a test |
| `anova FILES... [--factor FACTOR]` | ANOVA, Kruskal-Wallis and Levene, by site by default |
| `anomaly FILES... [--only-passing]` | Abnormal-part screening |
| `ml pca FILES... [--clusters K]` | PCA and k-means |
| `ml explain FILES... [--target pass\|hbin\|sbin\|site\|TEST]` | Random-forest drivers (pass by default) |
| `report FILES... [-o report.html] [--title T]` | An interactive HTML report in one file; it carries its chart library and opens without internet |
| `part-trace FILES... -o out.xlsx` | Each part's history across files in an XLSX workbook |
| `id-check FILES... [--json]` | Check which IDs cover the parts in each file and overlap across files |
| `kill-catch EARLY.stdf LATER.stdf [--catch-test T] [--json] [-o out.csv]` | Rank earlier tests against parts that failed a later test |
| `endurance FILE -o out.xlsx` | Endurance check of a looped file |
| `loop-compare OLD NEW -o out.xlsx` | Loop compare of an old and a new test program |
| `synthetic-sample OUT` | A made-up STDF file for demos and tests. `--stop-before-id N` makes `N` parts fail before the traceability ID tests and is unavailable with `--touchdowns`. With `--retest-bins`, use `--first-stop-before-id N` to match a different early-stop count in the first run. |
| `ops list [--json]` | The app's operations, for scripts and AI agents |
| `ops describe NAME` | One operation: its parameters (JSON Schema), effect and an example |
| `ops run NAME [FILES...] [-s KEY=VALUE]... [--params FILE\|-] [--compact] [--html FILE] [--png FILE] [--bundle FILE]` | Run one operation, print JSON and optionally export a visual report |
| `skill [--out DIR]` | Print the agent skill or write it to a skills folder |

`split` uses `split_out` when you leave out `-o`.
`report` uses `stdf_report.html` when you leave out `-o`.
With `ops run`, `--html FILE` saves an offline page of the operation's charts, tables and key figures.
`--png FILE` captures the report in a headless browser and can be used with `--html FILE` to keep both files.
`--bundle FILE` saves the loader settings, run selection, chart data and insights behind the result as one JSON file.
Keep bundles private because they can contain file names, lot and test identifiers, and measured values.
Use `ops run site_reject_compare run1.stdf run2.stdf` to compare each site's yield and first-fail rejects from run to run.
Add `-s expected_sites=1,2,3,4` to list sites with no finished parts as unobserved, with no yield instead of 0%.
Use `ops run dashboard_auto run1.stdf run2.stdf -s preset=site_reject` for a dashboard layout of the same comparison.
`--png` caps capture height at 16,000 px and prints a note on standard error pointing to `--html` when a long report may be cropped.
Set `STDF_CYPHER_BROWSER` to a compatible browser executable if automatic discovery fails.
The operation's JSON still goes to standard output, and the export paths go to standard error.
The HTML and PNG shorten folder paths in path fields, text, and figure titles or labels to file names, while the JSON preserves the full paths.
Use distinct paths for the input files, the operation's output file and the report files.
`part-trace` links by wafer, X and Y as logged, then by part text by default.
Use `--key` to set the linking IDs and `--show` to add display-only ID columns.
`part-trace --wxy-tests 80100,80101,80102` sets the wafer, X and Y tests.
`--offset-tests 80103,80104` adds X and Y offset tests for the ID audit, and `--subtract-offsets` takes those offsets off instead of adding them.
The default link uses the logged values.
`--wxy-format 'W{w}_X{x}_Y{y}'` formats displayed coordinates.
`endurance` has no loop or time cut by default on the command line; set `--max-loops` or `--max-minutes` to end the trial window earlier.

## Part ID preflight and Kill & Catch

```text
stdf-cypher id-check early.stdf later.stdf
stdf-cypher id-check early.stdf later.stdf --key part_txt --wxy-tests 80100 80101 80102 --json
stdf-cypher kill-catch early.stdf later.stdf --catch-test 1000 --key w_x_y:80100,80101,80102 --top 20 -o ranking.csv
stdf-cypher kill-catch early.stdf later.stdf --catch-test 1000 --wxy-tests 80100 80101 80102 --offset-tests 80103 80104 --subtract-offsets --json
```

`id-check` reports physical part counts, usable IDs and duplicate values per file, along with detected test candidates.
A suitable key covers at least 95% of parts in each file, connects the files through shared parts and has no detected duplicates or conflicts.
A partial key, a key with conflicts or a key whose overlap is unverified is uncertain.
A key with no usable values or a PRR file index is unusable.

`kill-catch` reads one STDF file per side, earlier first.
Text output and JSON show the earlier candidate counts and any advice for verifying unlinked caught units, including when to retest with continue-on-fail and open the result as the later run.
With no explicit keys, `--ids auto` requires a single suitable shared ID and prints the candidates on standard error when it cannot choose.
`--ids settings` uses the saved Default profile's Part identification settings.
Use `--key` more than once to pass several ID specs, or build a wafer/X/Y spec with `--wxy-tests W X Y`.
For `kill_catch` operation JSON and the direct `--key` flag, use commas inside a spec such as `w_x_y:80100,80101,80102`.
For `ops run -s keys=...`, use semicolons within a spec because that option splits the list of keys on commas.

Without `--catch-test`, the command uses the later test failed by the most parts.
`--filter` scopes both runs, `--test` adds evidence about an earlier test, and `--analyse-missed` includes evidence for linked caught parts missed by the kill set.
The text summary shows the first 10 ranked tests by default, and `--top` sets the ranking limit for text, JSON and CSV.
`--json` includes the operation result, including `attribution_note`, and adds `ids_used`.
The link summary counts repeated rows for the chosen ID, including retests, and reports caught parts left unresolved by conflicting ID values.
Each run's ID tests are left out of its own ranking or automatic catch-test selection.
In a hypothesis, **Match** compares the number flagged with the number caught, and **Could explain** uses known hits and unlinked catches to cap the count.
The **Symptom group** number identifies tests connected through overlapping flagged parts.

## Status and measurement exports

The legacy `tests.fails` (JSON `stats.fails`) counts finite matrix values outside the catalog limits.
The matrix keeps the last result of each test on a part.
`numeric_out_of_limits_count` uses the limits effective for that matrix result.
Each of `recorded_fail_count`, `alarm_count`, `invalid_count`, `not_executed_count` and `unknown_count` counts a part once when any of its records for the test has that status.
The counts overlap and are not a partition of `n`.
Recorded failure requires a valid TEST_FLG verdict with the fail bit set.
Invalid covers unreliable, aborted, timed-out, or invalid parametric results and nonfinite measurements, while unknown requires a record with no valid verdict.
MPR record flags apply to every result logged by that record, and the numerical check applies to each pin separately.
The `verdict_scope` field identifies MPR record verdicts, and the datalog result column evaluates pin measurements against their effective limits; a pin with no limit takes the MPR's recorded verdict.
Instrument alarm records in GDR/DTR have their own count in the API.
`part_datalog` in `csv_long` format includes the raw flags and alarm text for flagged executions in a JSON array per part/test row.
`info --json` reports confirmed pass, confirmed fail and unknown totals independently of bin counts.

Explicit matrix requests require each listed test in every source by default.
When one request resolves to different test keys across sources, request the exact keys as separate columns.
With `--missing-tests null`, requested columns retain their order, missing cells are empty and standard error includes one JSON record with schema `stdf-cypher/matrix-missing/v1`.
Match its `missing_tests` entries by `source_index` and `column_index`, where the latter indexes only the test columns.
A blank cell outside that list has no finite matrix value for that part.
Use `observations` to distinguish a missing record from an execution flagged as invalid or not run.

`observations` writes an `stdf-cypher/observations/v1` JSON Lines header, source records and observation records.
`source_index` indexes the supplied files, `source_row` indexes the part in its input before filtering or deduplication, and `row` indexes the loaded dataset.
All three indices are zero-based.
Use source SHA-256 and source row to reconcile exports on Windows.
The digest covers the supplied file bytes, including compression, and is null on platforms without the native SHA-256 backend.
`part_id` and `part_txt` are logged strings, and neither establishes a cross-source match.
`test_key` identifies a catalog entry and `execution_ordinal` is zero-based within a source row and test key.
A test explicitly selected but not observed on a part gets one row with a null ordinal and a missing reason.
With no test selection, the export includes all captured executions.

`result`, `lo` and `hi` use the logged unit and full stored float precision.
`raw_result` preserves a finite raw measurement even if the result is flagged as invalid.
FTR generates the Boolean measurement 1 or 0 when the verdict is available.
Raw scale fields have not been multiplied into the logged numeric values.
Multiply the logged value by `display_multiplier` for `display_units`, or by `canonical_multiplier` for `unit_id`.
For example, A with `res_scal` of 3 displays in mA, and Ohm and Ohms share the `ohm` identifier.
Each captured execution gives its effective limits, with `limits_logged` distinguishing explicit limits from inherited defaults.

## Audit manifest

Save a JSON manifest and run `stdf-cypher audit manifest.json -o audit-out --resume`.
Relative source paths resolve from the manifest directory.

```json
{
  "schema": "stdf-cypher/audit/v1",
  "max_source_bytes": 536870912,
  "max_matrix_bytes": 536870912,
  "comparison": { "test": "1000", "by_site": true, "width": 1400 },
  "sources": [
    {
      "id": "initial",
      "path": "initial.stdf",
      "role": "full_population",
      "population": "synthetic_lot",
      "identity": ["w_x_y:80100,80101,80102"],
      "tests": ["1000", "1010"],
      "outputs": ["info", "prr", "tests", "matrix", "observations"]
    },
    {
      "id": "rerun",
      "path": "rerun.stdf",
      "role": "targeted_retest",
      "population": "synthetic_lot",
      "identity": ["w_x_y:80100,80101,80102"],
      "outputs": ["info", "tests"]
    }
  ]
}
```

The audit processes one source dataset at a time and streams table artifacts.
`max_source_bytes` limits input container size and `max_matrix_bytes` limits the estimated dense value and limit matrices.
Execution capture, identity bookkeeping and chart data require additional memory.
Each source can specify a `filter`, an `omit` reason, the ID of an original in `edited_from`, or an explicit `disposition` of `first` or `last` in input row order.
The default keeps all observations.
Supply one or more `identity` expressions from Part Trace for denominator and conflict counts.
Overlap uses the first configured identity of unconflicted devices and compares only sources with the same explicit population and policy.
The run's `identity.jsonl` gives the resolved primary identity and ambiguity indicator by source row.

Standard error reports per-source progress as JSON.
`audit.json` records included and omitted tests, source selection, UTC timestamps, identity denominators, overlaps and failures.
Each entry's artifact inventory identifies the outputs from the current run, including hashes on Windows.
On rerun, an obsolete generated file is removed when its bytes match its previous recorded hash.
The run's `info.json` reports full source statistics under `source_overview` and gives counts and bins for the selected rows separately.
A partial failure returns a nonzero exit code and leaves successful outputs available.
After an interruption, resume verifies input and artifact SHA-256, executable version and digest, and operation parameters before reusing a completed source.
Filters with an external `@list` are evaluated afresh on resume.

The optional top-level `comparison` renders box plots in manifest source order and writes `comparison.svg` and `comparison.json`.
Each source can also provide a `chart` with the same options for a single-source figure.
Chart options include `title`, `by_site`, `width`, `height`, a fixed `axis` as two numbers, `font`, `classification` text and `marked_ids`.
An optional `theme` supplies all eight colors as hex strings, using `background`, `text`, `grid`, `box_color`, `limit`, `alarm`, `failure` and `matched`.
Combined figures use canonical units, linearly interpolated quartiles and whiskers reaching the observed values within 1.5 IQR of the box.
Squares mark numeric violations and triangles mark alarms with a plottable result.
The chart footer reports points excluded by a fixed axis and alarms with no numeric value.
Marked identities connect across runs only when each applicable run has one selected observation for the identity.
SVG text remains text and the sidecar retains the chart data and selection.

## Examples

```
# one file per part ID, only parts 1 to 100
stdf-cypher split ft.stdf --by part_id -f "part_id in (1..100)" -o parts/

# named groups; everything else goes to "other"
stdf-cypher split lot.stdf -g "site12=site in (1,2)" -g "fails=not pass" --rest other -o out/

# keep parts 1-3, 5 and 2000-2012 and number them 1 to N
stdf-cypher trim lot.stdf --keep 1-3,5,2000-2012 --renumber -o lot_trim.stdf

# golden units listed in a text file
stdf-cypher extract lot.stdf -f "part_id in @golden_ids.txt" -o golden.stdf

# is site 3 different from the other sites?
stdf-cypher group lot.stdf -s "site = 3"

# passing parts that are outliers
stdf-cypher anomaly lot.stdf --only-passing -o suspects.csv

# synthetic data: a lot, a shifted lot and the same lot on a second tester
stdf-cypher synthetic-sample lotA.stdf
stdf-cypher synthetic-sample lotB.stdf --lot SYNTH_B --seed 2 --shift 0.6
stdf-cypher synthetic-sample lotA_t2.stdf --meas-noise 0.3 --tester-offset 1.5
```

## Operations for scripts and agents

`ops` runs the same operations the app's pages run, with JSON in and JSON out, so a script or an AI agent can use STDF Cypher as a tool.
The files open as datasets 0, 1, ... in the order given; most operations take `ds` (0 by default) and `filter`, and the global `-f` fills `filter`.
Each STDF member of a ZIP gets a dataset ID in archive order before the next input file.
Use `-s key=value` for individual parameters, or pass a JSON object in a file or on standard input (`--params -`) to avoid shell quoting problems.
A value set with `-s` takes precedence over the one in the JSON object.
The result goes to standard output and messages to standard error; an unknown or wrong parameter is an error with a non-zero exit code.
A part of the request an operation passes over, such as a way to search whose test is not given, is listed under `skipped` in the result and noted on standard error.

```
stdf-cypher ops list
stdf-cypher ops describe find_parts
stdf-cypher ops run find_parts lot.stdf -s q=W1X2Y0 -s by=part_id,test_xy -s wafer_test=80100 -s x_test=80101 -s y_test=80102
stdf-cypher ops run abnormal_tests lot.stdf -s inside=true   # results inside limits only
stdf-cypher ops run part_history lotA.stdf lotA_retest.stdf -s q=LOTA-W01-X0Y0 -s keys=part_txt -s test=1000
stdf-cypher ops run kill_catch earlier.stdf later.stdf -s early=0 -s late=1 -s test=7066   # why 7066 ranks, or why it does not
stdf-cypher ops run id_detect lot.stdf -s ds=0   # tests that look like part IDs
```

`part_history` gives each traced part's results in every file, from oldest to newest, up to `limit` rows.
Untraced parts are included in per-run counts only.
`part_trace_detect` says which files hold the same parts.
`stdf-cypher skill` prints an agent skill (SKILL.md) that teaches an AI agent these operations and their workflows; `--out DIR` writes it to `DIR/stdf-cypher/SKILL.md`, in the skills folder of the agent you use.

The generated command and operation reference is `docs/dev/CLI.md` in the source repository.

Splitting, extracting and trimming copy the selected records and regenerate bin and part summaries.
Use a separate output file or folder to keep the source file.
