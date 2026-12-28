# Part filter

One expression language picks parts everywhere: in **+ Filter** at the top of the side panel, on pages that take a filter, and in the `-f` option of the commands.
The side panel shows the filter as chips, each with a **×** to take it out, and the status bar shows it whole.
Pages and exports that work on the whole file or count whole runs say so.

## Syntax

| What | Example |
|---|---|
| Fields | `part_id file head site x y xy hbin sbin pass fail part_status wafer lot sublot num_test test_t part_txt index retest alarm inst_alarm first_fail first_fail_key n_fails loadboard site_loadboard odd even` |
| Test values | `t[1000]` (test number), `t["VDD_LEAK"]` (name), `t["1000:VDD_LEAK"]` (key) |
| Chart readings | `not t[="1000:VDD_LEAK"] > 3.395` compares at stored reading precision. The equals sign requires an exact key. A missing key gives no reading. |
| Chart keys | `t[="7:A","8:A" in "mV"]` takes the first available exact key and converts compatible units. In these quoted keys and units, `\x22` means a double quote and `\x5c` a backslash. |
| Chart failures | `not fail(="7:A")` leaves out only failures with a finite reading of that key. |
| Chart marker | `not source_row("0123456789abcdef") = 12` leaves out row 12 (counting from zero) of the original file identified by the chart. |
| Tests logged for a part | `tested(1013, 1020)` (any listed test number or name) |
| Configured part IDs | `part_key("tests:5100") = "42"`, `part_key("w_x_y:80100,80101,80102") = "W12X-2Y25"` |
| SDR equipment | `hand_id = "H01"`, `card_id in ("PC-01", "PC-02")` |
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
Equipment filters use the part's file, head and site, including any file-wide override in Lot details.
The SDR text keys are `hand_typ`, `hand_id`, `card_typ`, `card_id`, `load_typ`, `load_id`, `dib_typ`, `dib_id`, `cabl_typ`, `cabl_id`, `cont_typ`, `cont_id`, `lasr_typ`, `lasr_id`, `extr_typ` and `extr_id`.
When more than one site group covers a part, a test such as `hand_id in ("H01", "H02")` matches if any applicable value matches.
The Dashboard's file-level MIR and Run type slices translate to the matching file indexes in each dataset.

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
