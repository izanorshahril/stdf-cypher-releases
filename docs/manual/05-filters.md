# Part filter

One expression language picks parts everywhere: in **+ Filter** at the top of the side panel, on pages that take a filter, and in the `-f` option of the commands.
The side panel shows the filter as chips, each with a **×** to take it out, and the status bar shows it whole.
Pages and exports that work on the whole file or count whole runs say so.

## Syntax

| What | Example |
|---|---|
| Fields | `part_id file head site x y xy hbin sbin pass fail part_status wafer lot sublot num_test test_t part_txt index retest alarm inst_alarm first_fail first_fail_key n_fails loadboard site_loadboard odd even` |
| Test values | `t[1000]` (test number), `t["VDD_LEAK"]` (name), `t["1000:VDD_LEAK"]` (key) |
| Comparison | `=  ==  !=  <  <=  >  >=` |
| Sets and ranges | `hbin in (2, 5..9)`, `site not in (3)`, `t[1000] between 0.1 and 0.4` |
| Regular expressions | `wafer ~ "W0[1-3]$"`, `part_txt !~ "RETEST"` |
| List file | `part_id in @ids.txt` (one value per line, `#` comments allowed) |
| Logic | `and or not ( )`, also `&& \|\| !` |
| Flags | bare `pass`, `fail`, `retest`, `alarm` (a test with the TEST_FLG alarm bit), `inst_alarm` (an instrument alarm in a GDR or DTR) |
| Failed tests | `fail(1013)`, `fail(1013, 1020)`, `first_fail = 1013`, `first_fail_key = "1013:IDD"` (that test only, when tests share a number), `fail(1013) and n_fails = 1` |
| Test status | `recorded_fail(1013)`, `numeric_out_of_limits(1013)`, `alarm(1013)`, `invalid(1013)`, `not_executed(1013)`, `unknown(1013)` |
| Part sets | `$match`, `not $match and pass` (sets made by Match Part, Bad Candidate and the other pages) |
| Tests of a part | `first_try` (the first test of each part, retests left out), `last_try` (its last test), found as the retest option on Home finds them |
| Order | `odd` (the 1st, 3rd, 5th... part), `even` (the 2nd, 4th...) |

Use `part_status = unknown` for parts without a valid PRR verdict.
Bare `fail` selects confirmed part failures and `not pass` includes unknown parts.
Test status expressions accept several test references and select parts for which any reference meets the condition.
The flags can overlap, so a recorded failure can also match `alarm(1013)` while its numeric result remains inside the limits.

## Examples

| Filter | Parts |
|---|---|
| `site in (1,2) and hbin != 5` | sites 1 and 2, except hard bin 5 |
| `not pass and wafer ~ "W0[1-3]"` | bad parts of wafers W01 to W03 |
| `t[1000] > 0.35` | test 1000 above 0.35 |
| `fail(1013) and n_fails = 1` | parts that failed only test 1013 |
| `part_id in (1..100)` | part IDs 1 to 100 |
| `loadboard = 2` | parts tested on loadboard 2 |
| `$bad_candidate` | the bad candidates found on Bad Candidate |
| `last_try and pass` | good parts, each part's last test only |

## Tips

- Wafer, X and Y from tests are written as one ID with letters, `W12X-2Y25`, because `|` reads as "or".
- Search keeps the last ten filters for reuse.
- **Filter to these** on an Insight applies the filter for you.
- A filter with a mistake makes the page show the error in its place; correct it, or click Clear.
