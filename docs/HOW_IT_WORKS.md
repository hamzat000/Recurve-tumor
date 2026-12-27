# How Recurve works

This page explains how Recurve processes spreadsheets. It is written for
scientists. Each section ends with a reference to the formulas and rules in the
methods section of the manual. The methods are Part 2 of the
`Recurve-1.1.0-manual.html` manual, which is a separate download from Zenodo or
GitHub. Part 1 of that manual explains how to read the figures.

<p align="center">
  <img src="images/overview.png" width="900"
       alt="Diagram of the Recurve workflow: your spreadsheet, then Check my file, then Run, then a new folder of PDF figures, logs and optional tables; an optional recurrence caller feeds your calls into the run.">
</p>

## 1. Reading the spreadsheet

Recurve recognizes six layouts and reports which one it chose: its native format
(an animals sheet plus a distinct measurements sheet with a single row for each
measurement), the same table saved as a `.csv`, `.tsv` or `.txt` file, a value
grid (one row per animal, one column per date or study day), `style1`
(paper-form transcription of repeated session blocks), `style2` (a date-by-tumor
grid), and a specific tumor database export. Other sheets with a single row for
each measurement are processed after you set the column mapping (**Columns…**).
The same study gives the same results in every layout. Every measurement belongs
to a named animal, tumor, and date. The day/month order for slash dates is set
once per column instead of per cell.

Without a tumor column, each animal is read as one tumor. Reading stops if there
is a column Recurve does not read (it could be naming the tumor; confirm in
**Columns…**), or on signs of two tumors: two rows on one date, ids that differ
only by the side (101L and 101R), or a second sheet of measurements. Two tumors
measured on different dates cannot be told apart, so a note says how the table
was read. Without dates, a day number is added to the animal's day-0 date.

**Check my file** runs only this step to display the layout, column definitions,
the number of animals, tumors, and measurements, the groups, the day 0 source,
and any criteria that would halt or modify a run. No output is generated.

## 2. Checking the data

Recurve validates your data before analysis.

**Errors**

By default, errors halt the process. Errors occur if data is duplicated, lacks
animal IDs, is not a valid number or date, or has inconsistent recurrence calls.
Recurve shows the error type and its spot (the sheet row, animal, tumor, or
date).

**Warnings**

Recurve notes issues for you to check, like year errors in dates, large
measurement jumps, or "Left" and "Right" labels that appear swapped from one
session onward.

Recurve does not change any data. It uses measurements as entered. Pages that
flagged issues (e.g., doubtful dates or unequal follow-up) could distort carry a
caveat line.

A recorded zero means "not palpable". A blank means "not measured" and is not
read as a zero.

*Methods: section 1, Quality control.*

## 3. Day 0 and the study clock

The timeline starts at the individual deinduction (DI) date (day 0) for every
animal; values before DI are negative. The program takes the date from the
measurements file, a small animals table, or the window for a whole study. Most
readouts fall into one phase (growth before DI, regression after DI, or
recurrence), while burden and maximum volume cover the full record.

- Studies lacking a deinduction date will run but mostly show curves. Days start
  at the first measurement. Growth rates before DI and readouts after
  deinduction are "not tested," and survival curves are omitted. When every
  animal has the same day 0, type it in the window.
- If a deinduction date exists for some animals but not all, those without one
  are considered never deinduced. They appear in growth readouts but are
  removed, by name, from all readouts starting from deinduction.
- A tumor's day-0 value is its reading on day 0. If missing, the program uses
  the final reading from the 3 days before and records each case in the run log.
- You may enter an injection date per animal to add the time from injection
  until the landmark size is reached.

*Methods: section 2.*

## 4. From caliper readings to volume and size

A caliper length L and width W become a volume, with L the larger of the two
numbers:

- V = (pi/6) x L x W^2 (the default), or
- V = 0.5 x L x W^2 (selectable).

Some readouts use **size**: the diameter of a sphere of equal volume,
(6V/pi)^(1/3), in mm. A straight line matches **size** better than volume when a
tumor diameter increases at a steady rate. The caliper volume is estimated as an
ellipsoid instead of a measured volume.

For single-value studies, Recurve uses the values as provided in your specified
unit and detection limit. Recurve omits readouts requiring a real diameter
unless you state the values represent volumes in `mm³`.

*Methods: section 2, Volume, day 0 and groups.*

## 5. Curves

- **Per animal:** one page per animal showing all tumor curves, sheet notes for
  each point, the deinduction day, and recurrence calls.
- **Per group:** average volume with SEM across time (readings pooled in 3-day
  bins) and all individual paths for each group, one per animal by default.
- **Response** (with Additional readouts): a waterfall plot, a spider plot, and
  a heatmap showing the percent change from the day-0 value, for one tumor per
  animal by default.

Each group keeps one color on every page, from a colorblind-safe palette (up
to seven groups).

*Methods: section 5.*

## 6. Rates and landmark times

Tumor series are divided into three parts: growth prior to DI, regression
following DI, and the period of regrowth after a recurrence call. Each part is
measured in three ways:

- **Log-linear rate:** A linear fit of `ln(volume)` vs day from palpable
  readings. Slope `k` is the specific growth rate per day; `ln 2 / k` shows
  doubling time (negative for a halving time). Rates need at least three
  palpable readings; otherwise a reason is given.
- **Linear rate on size:** A linear fit of size (mm) vs day in mm/day. This fit
  accepts zero readings, but the log fit cannot.
- **Landmark times:** Time points instead of slopes, like time to confirmed
  non-palpable (two consecutive zero readings) and `T50` and `T90` (time to
  reach 50% and 90% loss of the day-0 volume).

For each tumor, it also calculates: volume at `DI`, minimum after `DI`, maximum,
tumor burden (the area under the volume curve for the full record and after
`DI`), and a regrowth rate over a chosen size window (default `5 x 5` to `9 x 9`
mm, only after the tumor size drops below the start value).

Coarse palpation readings yield unreliable rates, and pre-DI rates change
depending on the measuring schedule. Evaluate rates across groups to adjust for
shared effects rather than looking at individual animals.

*Methods: sections 3 and 4.*

## 7. Recurrence and survival

**Which tumor stands for each animal.** Tumors of one animal are not
independent, so by default every animal counts once on the group pages, and
every page says which tumor it uses:

- **Growth, size and response:** the animal's largest tumor at day 0.
- **Recurrence survival, recurrence rate and days to recurrence:** its first
  recurrence in any tumor. Animals with more tumors tend to recur earlier, so the
  groups should carry similar numbers of tumors.
- **Growth after recurrence, and regrowth:** its first tumor to recur or regrow
  when there are recurrence calls, otherwise its largest tumor.

All animals on a page follow one rule. Using the first tumor to recur for some
animals and the largest for the others would create differences between groups
that recur at different rates, even with no real effect. **Tumors analyzed** in
the options changes the choice. With "first to recur", the pages of growth,
size and response show only the animals that recurred. These are selected
groups. **Every tumor (per site)** counts each tumor.

**Recurrence is your call.** Recurve never decides tumor recurrence. You can
enter data in a calls sheet (animal, optional tumor, day or date, and 1
recurred, 0 not yet, or exclude) or use the recurrence caller. The recurrence
caller displays a single tumor at a time, hides the group and ear tag by
default, and provides no hints.

Animals without a call are censored at their final measurement. For the
per-tumor curve of **Every tumor (per site)**, animals with only some tumors
called are omitted by name unless
the sheet contains only recurrences.

Recurve uses your calls to create **recurrence-free survival** Kaplan-Meier
curves showing the duration between deinduction and the first recurrence. It
provides a plot per animal (and, with **Every tumor (per site)**, per tumor)
with the number at risk.

**Regrowth-free survival** requires no manual calls. It counts the days from
deinduction until a tumor measured below the landmark size (default 3 x 3 mm) on
or after day 0 next reaches that size. A tumor that was never at that size
before is counted too. Tumors with no regrowth are censored at their final
measurement. By name, the program excludes tumors that stay above the landmark
size throughout the post-deinduction period. This metric is computed from
measurements alone.

Both use the log-rank test with Holm-adjusted p-values between pairs of groups.
Hazard ratios and 95% intervals are provided in both log-rank and
Mantel-Haenszel forms. An option adds the restricted mean survival time (RMST),
which does not assume proportional hazards; if two curves cross, the page says
so. With one value per animal, the page gives 95% limits for each median and,
for small groups (up to about 10 animals each), an exact log-rank p for each
pair. Regrowth curves match at the time of recurrence of each tumor shown.

**Are an animal's tumors independent?**
The per-tumor analyses of **Every tumor (per site)** treat every tumor as a
distinct data point. This assumes
tumors on one animal act as if they belong to different subjects. Recurve tests
this in your data. It calculates rank correlation and Cohen's kappa for
recurrence-free time if tumor names are provided and at least six animals are
present. It also finds intraclass correlation results on the per-tumor
comparison pages when possible, along with the effective number of independent
tumors per animal. The per-tumor p-values are not adjusted. When animals carry
several tumors, the page also gives p-values that count animals; the drawn band
and the hazard ratio limits still count tumors. If the groups differ in how many
tumors an animal carries, these p-values are approximate, and on the per-animal
survival page animals with more tumors tend to recur earlier. Per-animal
versions are available for survival, recurrence timing, post-recurrence rates
and total burden. These provide the conservative reading when offered.

These methods assume censoring is unrelated to outcome. The data cannot reveal
if an animal was removed due to tumor burden.

*Methods: sections 6 and 7.*

## 8. Comparing groups

- **Measured readouts** (rates, times, burden and so on): Use Kruskal-Wallis for
  3+ sets and Mann-Whitney U for every pair, applying a Holm adjustment for
  pairs on each page. The Mann-Whitney p is exact when a group has 100 or
  fewer values. The Kruskal-Wallis p is exact for small groups (about 3 groups of
  12 or 4 of 4) and otherwise the chi-square approximation; the page says which.
  Each animal (by default) or
  tumor is a dot; the mean and SEM are also shown. Rank tests do not assume
  normal distribution but treat every dot as a separate data point.
- **A Welch check:** Each comparison page shows a Welch test result (Welch ANOVA
  for groups and a Welch test for each pair using log values when all values are
  positive; the difference shown is then the ratio of geometric means).
- **Effect sizes:** Each pair shows the Hodges-Lehmann shift using a 95% Moses
  interval (a normal approximation for large groups; at 3 against 3 and 3
  against 4 the widest possible interval is a 90% and a 94.3% interval, and the
  page names that level), the rank-biserial r with a 95% interval, and the
  chance that a data point in a group is higher than a point in the second
  group. The Moses interval assumes a shift; its coverage is approximate with
  tied values, such as in coarse palpation data. The page notes if the group
  sizes are too small to ever achieve p < 0.05.
- **Proportions** (tumor take, complete response, recurrence and others): Wilson
  intervals per group, Newcombe intervals for differences, Fisher's exact test
  per pair (Holm-adjusted), and the exact Freeman-Halton test for 3+ groups
  (with a chi-square fallback for very large tables).
- **Optional:** Compare every group with a single chosen reference; study
  specific groups; or see a separate folder of parametric versions (Welch tests,
  Barnard's exact test, a Weibull survival model) and its assumption report.
  Primary output remains the rank-based results.

The Holm adjustment covers the pairwise tests on one page, not the many
readouts of a run.

*Methods: sections 8 and 9.*

## 9. What a run writes

Every run generates a `run_<date>_<time>` directory containing the PDF figures,
a `log_qc_report.txt` file with the version, primary and changed settings, data
checks, and reasons for excluded data, `tidy_measurements.csv` with your measurements
as Recurve read them, and `definitions.txt` describing each term for the run's
settings. If a page shows p < 0.05, it also produces
`significant_results.pdf`, an index of those pages that links to the figures
rather than listing results. Users can choose to include CSV tables, a file for
Excel, plots of the response, the parametric folder, and workbooks of raw data
to use in GraphPad Prism or Excel.

Results remain identical when using the same file and settings since the
software does not perform random resampling. Your spreadsheet remains unchanged.

The methods are checked against published examples, separate calculations and an
automated test suite; see [How the results were checked](VALIDATION.md).

*Methods: section 10, Outputs and reproducibility.*
