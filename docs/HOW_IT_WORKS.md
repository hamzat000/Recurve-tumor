# How Recurve works

This page explains, step by step, what Recurve does with a spreadsheet. It is
written for scientists, not programmers. Each section ends with the section of
the methods that gives the formulas and rules. The methods are the final part
(Part 2) of the manual, `Recurve-1.0.0-manual.html`, a separate download from
the Zenodo record or the GitHub release page (open it in a web browser); its
first part shows how to read the figures.

<p align="center">
  <img src="images/overview.png" width="900"
       alt="Diagram of the Recurve workflow: your spreadsheet, then Check my file, then Run, then a new folder of PDF figures, logs and optional tables; an optional recurrence caller feeds your calls into the run.">
</p>

## 1. Reading the spreadsheet

Recurve recognizes five layouts and says which one it found and why: its own
template (a measurements sheet with one row per measurement, plus an animals
sheet), the same table as a `.csv`, `.tsv` or `.txt` file, and three fixed
layouts: one paper-form transcription layout of repeated session blocks
(`style1`), one date-by-tumor grid layout (`style2`), and the export of one
specific tumor database. Any other sheet with one row per measurement is read
once you say which column is which (**Columns…**). Every layout becomes the
same internal table: one row per animal, tumor and date. A test checks that
one small synthetic study typed in four of the layouts (template, CSV, paper
form and grid) gives the same measurements, per-tumor readouts and rates.

The paper form and the grid are read from the fixed positions of their
blocks. Once read, every measurement carries its own animal, tumor and date,
so no later step depends on row order. Dates can be written in most common
ways; the day/month order of slash dates is decided once for a whole column,
never cell by cell.

**Check my file** runs this step alone: it reports the layout, what each
column was taken to mean, the counts of animals, tumors and measurements, the
groups, where day 0 came from and anything that would stop or change a run,
and it writes nothing.

*Methods: section 2, Ingest.*

## 2. Checking the data

Before any analysis, Recurve checks the data. Errors are problems that could
mix up animals, tumors or dates, such as the same animal, tumor and date
entered twice, a measurement with no animal, a date or number that cannot be
read, or two recurrence calls that disagree. By default, an error stops the
run with a message saying what is wrong and where: the sheet row where it can,
otherwise the animal, tumor or date. Warnings flag things worth a second look,
such as a date that looks like a typo in the year, a reading that spikes and
comes straight back, or Left and Right that look swapped from one session on.
Nothing is corrected: readings are used as written, and pages that some
flagged problems (doubtful dates, unequal follow-up) could distort carry a
caveat line.

A recorded zero means "not palpable", a real observation. A blank means "not
measured" and is never read as a zero.

*Methods: section 3, Quality control.*

## 3. Day 0 and the study clock

Days are counted from each animal's own deinduction (DI) date, day 0; negative
days are before it. The date can come from the measurements file, from a
small animals table, or, for a whole study, from the window. Most readouts
belong to one phase of the study: growth before DI, regression after it, or
recurrence; burden and maximum volume span the whole record.

- A study with no deinduction date at all still runs, but gives mainly the
  curves: days are then counted from the first measurement, the growth rates
  before DI and the readouts measured from deinduction are reported as not
  tested, and the survival curves are not drawn. If every animal shares one
  day 0, type it in the window instead.
- If only some animals have a deinduction date, the others are treated as
  never deinduced: they are kept for the growth readouts and left out, by
  name, of everything measured from deinduction.
- A tumor's day-0 value is its reading on day 0; if there is none, its last
  reading from the 3 days before is used, and the run log names every tumor
  where this happened.
- Optionally, an injection date per animal adds the time from injection to
  the landmark size.

*Methods: sections 2 and 4.*

## 4. From caliper readings to volume and size

A caliper length L and width W become a volume, with L the larger of the two
numbers:

- V = (pi/6) x L x W^2 (the default), or
- V = 0.5 x L x W^2 (selectable).

Some readouts use the tumor's **size**: the diameter of a sphere of the same
volume, (6V/pi)^(1/3), in mm. If a tumor's diameter grows at a roughly constant
rate, a straight line fits size better than volume. Caliper volume is an
ellipsoid approximation, not a measured volume.

In a single-value study (an imaging volume or signal), the values are used as
given, in the unit you name, with a detection limit you set. Readouts that
need a real diameter are withheld unless you declare that the values are
volumes in mm³.

*Methods: section 4, Volume and the tidy table.*

## 5. Curves

- **Per animal:** one page per animal with every tumor's curve, the notes
  from your sheet on the points, the deinduction day and your recurrence
  calls.
- **Per group:** mean volume with SEM over time (tumors pooled in 3-day bins),
  and every tumor's own trajectory by group.
- **Response** (with Additional readouts): each tumor's percent change from
  its day-0 value as a waterfall, a spider plot and a heatmap.

Each group keeps one color on every page, from a colorblind-safe palette (up
to seven groups).

*Methods: sections 7 and 12.*

## 6. Rates and landmark times

Each tumor's series is split into phases (growth before DI, regression after
DI, and regrowth after a recurrence call), and each phase is measured three
ways:

- **Log-linear rate:** a straight-line fit of ln(volume) against day over the
  palpable readings. The slope k is the specific growth rate per day, and
  ln 2 / k is the doubling time (negative for a halving time). A rate is
  reported only where at least three palpable readings support it; otherwise
  the reason is written out.
- **Linear rate on size:** a straight-line fit of size (mm) against day, in
  mm/day. It can use zero readings, which the log fit must drop.
- **Landmark times:** times rather than slopes, for example the days to
  confirmed non-palpable (two zero readings in a row), and T50 and T90, the
  days to lose 50% and 90% of the day-0 volume.

Also per tumor: the volume at DI, the minimum after DI, the maximum, the
tumor burden (area under the volume curve, over the whole record and after
DI), and a regrowth rate across a size window you choose (default 5 x 5 to
9 x 9 mm, counted only after the tumor has been below the start size).

Rates from a few coarse palpation readings are uncertain, and the pre-DI rate
depends on the measuring schedule. Compare rates between groups, where those
effects are shared, rather than between single animals.

*Methods: sections 5 and 6.*

## 7. Recurrence and survival

**Recurrence is your call.** Recurve never decides that a tumor recurred. You
give calls in a calls sheet (animal, optional tumor, day or date, and 1
recurred, 0 not yet, or exclude), or make them in the recurrence caller, which
shows one tumor at a time, blind to group and ear tag by default, and suggests
nothing. An animal with no call is censored at its last measurement. In the
per-tumor curve, an animal with only some of its tumors called is left out, by
name, unless the sheet lists only recurrences.

From the calls, Recurve draws **recurrence-free survival**: Kaplan-Meier
curves of the time from deinduction to the called recurrence, per animal
(the animal's first recurrence on any tumor) and per tumor, with the number at
risk under each plot.

**Regrowth-free survival** needs no calls. It counts the days from
deinduction until a tumor that has fallen below the landmark size (default
3 x 3 mm) is first measured at or above it again; a tumor that never grows
back is censored at its last measurement. Tumors that never fall below the
landmark size after deinduction are left out, by name. It is computed from the
measurements alone.

Both are tested with the log-rank test (Holm-adjusted between pairs of
groups), with hazard ratios and 95% intervals in two common forms (log-rank
and Mantel-Haenszel). Regrowth curves are also drawn lined up on each tumor's
own recurrence call.

**Are an animal's tumors independent?** Per-tumor analyses count each tumor
as an observation, which is fair only if an animal's tumors behave like
separate animals. Recurve measures this on your data: a rank correlation and
Cohen's kappa on recurrence-free time (when the calls name the tumor and there
are at least six animals), and an intraclass correlation on the per-tumor
comparison pages where it can be estimated, with the effective number of
independent tumors per animal. It does not correct per-tumor p-values for it.
Per-animal versions exist for survival, recurrence timing, post-recurrence
rates and total burden; where they exist, they are the conservative reading.

These methods assume that censoring is unrelated to outcome. Removing an
animal because of its tumor burden, for example, is something the data
cannot reveal.

*Methods: sections 8 and 9.*

## 8. Comparing groups

- **Measured readouts** (rates, times, burden and so on): Kruskal-Wallis
  across three or more groups and Mann-Whitney U for each pair, with a Holm
  adjustment over the pairs on each page. Every animal or tumor is drawn as a
  dot, with the mean and SEM. Rank tests do not assume a normal distribution,
  but they do count each dot as an independent observation.
- **A Welch check:** under the rank result, each comparison page also prints
  a Welch test where one can be computed, labeled as a check (Welch ANOVA
  across groups and a Welch test per pair, on log values when every value is
  positive).
- **Effect sizes:** each pair gets the Hodges-Lehmann shift (the median of all
  pairwise differences) with a 95% Moses interval (a normal approximation for
  very large groups, said on the page); the rank-biserial r with a 95%
  interval; and the probability that a value from one group exceeds one from
  the other. The Moses interval assumes the groups differ by a shift, and with
  tied values, as in coarse palpation data, its coverage is approximate. When
  the group sizes are too small to reach p < 0.05, the page says so.
- **Proportions** (tumor take, complete response, recurrence and others):
  Wilson intervals per group, Newcombe intervals for differences, Fisher's
  exact test per pair (Holm-adjusted) and the exact Freeman-Halton test
  across three or more groups (with a stated chi-square fallback only for
  very large tables).
- **Optional:** compare each group only with one reference group chosen in
  advance; analyze only some of the groups; and a separate folder of fuller
  parametric versions (Welch tests, Barnard's exact test, a Weibull survival
  model) with a report of whether their assumptions hold. The rank-based
  results stay the main results.

The Holm adjustment covers the pairwise tests on one page, not the many
readouts of a run.

*Methods: sections 10 and 11.*

## 9. What a run writes

Each run writes a new `run_<date>_<time>` folder holding the PDF figures, a
run log (`log_qc_report.txt`) with the version, the main settings, the data
checks and what was left out and why, and `definitions.txt` with every term
explained in the run's own settings. When any page has p < 0.05, it also
writes `significant_results.pdf`, an index of those pages (a shortcut into the
figures, not a list of findings). Options
add CSV tables and an Excel workbook, response plots, the parametric folder,
and raw-data workbooks laid out for pasting into GraphPad Prism or Excel.

Re-running the same file with the same settings gives the same numbers: there
is no random resampling. Your spreadsheet is never changed.

An automated test suite checks the methods against reference values where
they exist (scipy, and a published survival example).

*Methods: section 13, Outputs and reproducibility.*
