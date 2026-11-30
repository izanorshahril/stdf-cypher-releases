# Command line

Run from a terminal, `stdf-cypher.exe` is a command-line tool.
`stdf-cypher --help` lists the commands and `stdf-cypher <command> --help` lists the options for one.
With no command it opens the desktop app, the same as a double-click.

```
stdf-cypher lot1.stdf lot2.stdf.gz          # desktop app with these files open
stdf-cypher report lot1.stdf lot2.stdf -o r.html --offline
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
| `prr FILES...` | The part table, with the first failing test |
| `tests FILES...` | N, mean, sigma, min, max, Cpk and fails per test |
| `export FILES... -o out.csv [--tests 1000,1010]` | A parts by tests matrix |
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
| `report FILES... [-o report.html] [--offline] [--title T]` | An interactive HTML report in one file; with `--offline` it carries its chart library and opens without internet, otherwise the page loads the library from a public CDN |
| `part-trace FILES... -o out.xlsx` | Each part's history across files in an XLSX workbook |
| `endurance FILE -o out.xlsx` | Endurance check of a looped file |
| `loop-compare OLD NEW -o out.xlsx` | 25x loop compare of an old and a new test program |
| `synthetic-sample OUT` | A made-up STDF file for demos and tests. `--stop-before-id N` makes `N` parts fail before the traceability ID tests and is unavailable with `--touchdowns`. With `--retest-bins`, use `--first-stop-before-id N` to match a different early-stop count in the first run. |
| `ops list [--json]` | The app's operations, for scripts and AI agents |
| `ops describe NAME` | One operation: its parameters (JSON Schema), effect and an example |
| `ops run NAME [FILES...] [-s KEY=VALUE]... [--params FILE\|-] [--compact]` | Run one operation and print its result as JSON |
| `skill [--out DIR]` | Print the agent skill or write it to a skills folder |

`split` uses `split_out` when you leave out `-o`.
`report` uses `stdf_report.html` when you leave out `-o`.
`part-trace` links by wafer, X and Y as logged, then by part text by default.
Use `--key` to set the linking IDs and `--show` to add display-only ID columns.
`endurance` has no loop or time cut by default on the command line; set `--max-loops` or `--max-minutes` to end the trial window earlier.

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
Use `-s key=value` for individual parameters, or pass a JSON object in a file or on standard input (`--params -`) to avoid shell quoting problems.
A value set with `-s` takes precedence over the one in the JSON object.
The result goes to standard output and messages to standard error; an unknown or wrong parameter is an error with a non-zero exit code.
A part of the request an operation passes over, such as a way to search whose test is not given, is listed under `skipped` in the result and noted on standard error.

```
stdf-cypher ops list
stdf-cypher ops describe find_parts
stdf-cypher ops run find_parts lot.stdf -s q=W1X2Y0 -s by=part_id,test_xy -s wafer_test=80100 -s x_test=80101 -s y_test=80102
stdf-cypher ops run abnormal_tests lot.stdf -s inside=false
stdf-cypher ops run part_history lotA.stdf lotA_retest.stdf -s q=1 -s keys=part_id -s test=1000
```

`part_history` gives each traced part's results in every file, from oldest to newest, up to `limit` rows.
Untraced parts are included in per-run counts only.
`part_trace_detect` says which files hold the same parts.
`stdf-cypher skill` prints an agent skill (SKILL.md) that teaches an AI agent these operations and their workflows; `--out DIR` writes it to `DIR/stdf-cypher/SKILL.md`, in the skills folder of the agent you use.

The generated command and operation reference is `docs/dev/CLI.md` in the source repository.

Splitting, extracting and trimming copy the selected records and regenerate bin and part summaries.
Use a separate output file or folder to keep the source file.
