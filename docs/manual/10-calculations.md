# How values are calculated

This chapter gives the formula behind each common value.
Every value uses the finite readings of the parts in view, after the part filter.
In the formulas x is a reading, n the number of readings, LL and UL the low and high limit, and K a multiplier you choose.

## Mean and sigma

```text
mean  = sum(x) / n
sigma = sqrt(sum((x - mean)^2) / (n - 1))
```

Sigma is the sample standard deviation, with n - 1.
It needs two readings; with one, tables show 0.

## Robust sigma

```text
robust sigma = 1.4826 * median(|x - median(x)|)
```

It is the median absolute deviation (MAD), scaled so that it equals sigma for a normal distribution.
A few outliers hardly move it, so the PAT limits use it.

## Median, quartiles and percentiles

The readings are sorted, and a value between two readings is interpolated:

```text
position = (n - 1) * q, counted from 0
```

q is 0.5 for the median, 0.25 and 0.75 for the quartiles, and 0.01 for the 1st percentile.
This is the usual method of NumPy and of `PERCENTILE.INC` in Excel.

## Cp and Cpk

```text
Cp  = (UL - LL) / (6 * sigma)
Cpk = min((mean - LL) / (3 * sigma), (UL - mean) / (3 * sigma))
```

With one limit, Cpk uses that side alone and there is no Cp.
Without a limit, or when every reading is the same, there is neither.
Sigma is the overall sample sigma of the readings, so lots, sites and drift all count in it.

## Yield

```text
yield % = good parts / parts * 100
```

A part is good or bad by the pass flag of its record in the file, not by judging its readings again.
Final yield counts each part once, with its result after retest; [Pages](04-pages.md) says how retests are joined.

## Fails of a test

A reading fails when it is below LL or above UL.
A reading equal to a limit passes in these counts.

## Skew and kurtosis

```text
skew     = mean((x - mean)^3) / s^3
kurtosis = mean((x - mean)^4) / s^4 - 3
```

Here s is the population standard deviation, with n.
Both are 0 for a normal distribution.

## PAT and its other names

Part average testing (PAT) rejects parts that lie far from the others, although they are inside the limits.
Its many names say what is looked at, or what the limit is set from.

| Term | Meaning |
|---|---|
| PPAT | Parametric PAT: looks at the readings. SPAT and DPAT are both PPAT. |
| SPAT | Static PAT: limits from past lots, fixed until the next review. |
| SPL | Statistical parametric limits: any limit calculated from past readings and then kept. SPAT is the SPL that uses median ± 6 robust sigma, though some tools set it from mean ± K sigma of the good parts, which is a method of its own here; Johnson, percentiles and target Cpk are other rules for an SPL. |
| DPAT | Dynamic PAT: limits from the lot or wafer under test, so they move with it. |
| ESD | Extreme studentized deviate: how many sigmas a reading lies from the mean. |
| Pseudo ESD | ESD during test, against all good units so far. In the app: Dynamic PAT, all units so far. |
| Relative test | A test that compares a unit with the units before it. It can mean any of the last three rows of the next table. |
| Delta, matching | A comparison of tests within one unit, not of units. |
| GPAT | Geographic PAT: looks at positions, and rejects good dies beside a cluster of failing ones on a wafer. Bad neighbourhood on the Wafer page comes near to it. |
| ZPAT | GPAT over several wafers on top of each other: a position that fails on many wafers. The app shows stacked maps but rejects nothing by them. |
| NNR | Nearest neighbour residual: a reading against the dies around it. In Abnormal Part. |
| SBL | Statistical bin limits: the share of parts in a bin, not a reading. |

So SPAT is both a PPAT, because it looks at readings, and an SPL, because its limit comes from the past.
DPAT is a PPAT but not an SPL.

DPAT has several forms, which differ in the units they learn from:

| In the app | Learns from | Also called |
|---|---|---|
| Dynamic PAT | The whole lot, wafer or site, after test | DPAT |
| Dynamic PAT, last 30 units | The good units just before, during test | ESD relative test |
| Dynamic PAT, all units so far | Every good unit before, and the unit itself, during test | Pseudo ESD relative test |
| Moving mean, % of limits | The mean of the last 10 good units; its width comes from the limits, so it is not a PAT | Relative test |

DPAT at final test can also start from a baseline of the first parts of a lot and set its limits again as the lot goes on; the app does not simulate that form.

Limits that move and a reading given in sigmas are the same rule: LL < x < UL with limits at mean ± K sigma rejects the same units as - K < (x - mean) / sigma < K.

## Static PAT and dynamic PAT limits

```text
limits = median ± K * robust sigma
```

Static PAT fits all passing parts together; dynamic PAT fits each lot, wafer or site of its own.
K is 6 unless you change it.
A side that would be looser than the recorded limit keeps the recorded limit.

## Mean ± K sigma, target Cpk and percentile limits

```text
mean and sigma: mean ± K * sigma
target Cpk:     mean ± 3 * Cpk * sigma
percentiles:    the readings at the low and the high percentile
```

They are fitted on passing parts, on the Simulate page.
Mean ± K sigma and target Cpk set only the sides that have a recorded limit, or both when there is none.

## Johnson limits

A curve of the Johnson family (bounded, unbounded or lognormal) is fitted to the readings.
The limits are the readings that the curve turns into - K and + K of a normal distribution, so skewed data gets limits that are not symmetric.
There are no limits when the curve fits badly (by the Kolmogorov-Smirnov distance), or when the data has two clear peaks.

## Moving mean, % of limits (relative test)

```text
relative % = (x - mean of the last 10 good units) / (UL - LL) * 100
```

It starts at the 11th good unit, and its limit is a percentage that an engineer chooses, 10% unless you change it.
It depends on how wide the recorded limits are.

## Dynamic PAT, last 30 units (ESD)

```text
relative = (x - mean of the last 30 good units) / sigma of the last 30 good units
```

The extreme studentized deviate (ESD) tells how many sigmas a reading lies from the mean.
Here it uses a window that moves with the lot, so it follows slow changes, and it starts at the 31st good unit.
A unit more than K sigmas away is rejected; K is 6 unless you change it.
After 30 units that hardly vary, it can reject a good unit.

Sources:

- B. Rosner, "Percentage Points for a Generalized ESD Many-Outlier Procedure", Technometrics 25(2), 1983, pages 165-172: the ESD test on a whole set.
- B. Surette, T. W. Kelly, J. E. Martin and B. Tan, "Rolling average test", patent application US 2010/0070211 A1, 2010: a moving window of passing units, with 30 as the example, and a limit in sigmas.

## Dynamic PAT, all units so far (pseudo ESD)

Pseudo dynamic ESD: it is based on ESD and counts all good units so far instead of a window.
It judges each unit in test order against the running mean and sigma of the units kept before it.

```text
newMean  = (1 - 1/(n+1)) * mean + x/(n+1)
newSigma = sqrt((n-1)/n * sigma^2 + (x - mean)^2 / (n+1))
limits   = newMean ± K * newSigma
```

Here n is the number of units kept before this one, and the unit counts in its own mean and sigma.
A unit K sigma or more away is rejected and leaves the running set: the next unit uses the mean and sigma from before it.

## Running deviation (relative test, pseudo ESD)

```text
relative = (x - newMean) / newSigma, or 0 when newSigma is 0
```

newMean and newSigma are those of Dynamic PAT, all units so far, of a reference test.
The unit passes when - K < relative < K, and only a unit that passes enters the running set.
The value can never exceed (n - 1) / sqrt(n), with n units including this one, so at K = 6 no unit before the 38th can be rejected, and at K = 15 none before the 227th.

## Yield loss of new limits

```text
loss % = good parts that the new limits or the relative test would reject / parts * 100
```

For several tests together, a part that more than one test rejects counts once.
With PAT, mean and sigma or Johnson limits, a reading already outside its recorded limits is not counted.

## Delta and matching

```text
delta    = A - B
matching = max(readings) - min(readings)
```

Delta subtracts one test from another in the same part.
Matching is the largest reading minus the smallest of the chosen tests in the same part.

## Comparing two groups

Welch's t-test compares two means without assuming equal sigmas:

```text
t = (meanA - meanB) / sqrt(sigmaA^2 / nA + sigmaB^2 / nB)
```

The two-sample Kolmogorov-Smirnov test uses the largest distance between the two cumulative curves, so it also notices a change of shape.
