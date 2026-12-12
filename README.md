# Recurve

*Tumor growth curves, regression and recurrence from caliper measurements.*

Recurve turns mouse tumor measurement spreadsheets into growth curves, survival
curves, group statistics and tables. You give it caliper measurements - a
length and a width per tumor per session - or one value per tumor per session,
such as an imaging volume or a bioluminescence signal. You get back a folder of
PDF figures and a run log that says what was read and what was left out, plus
CSV tables and Excel workbooks if you ask for them.

It is built for studies with a deinduction (DI) day 0: for example, tumors
driven by an inducible oncogene that is switched off, then followed through
regression, minimal residual disease and recurrence. Studies without a
deinduction date also run, but give mainly the curves: days are then counted
from the first measurement, and the growth rates, the survival curves and the
readouts measured from deinduction are listed as not tested. Recurve is a
point-and-click Windows program, so no code is needed.

With deinduction dates, one run gives you:

- one page per animal with every tumor's curve, your notes on the points and
  your recurrence calls marked;
- group mean curves and every tumor's trajectory, by group;
- growth, regression and regrowth rates, doubling times and landmark times,
  such as the days to confirmed non-palpable;
- recurrence-free survival from your recurrence calls, and regrowth-free
  survival read from the measurements alone (Kaplan-Meier, log-rank tests,
  hazard ratios);
- rank-based group comparisons that report the size of each difference with
  a 95% interval, not only a p-value;
- a quality-check report, and a plain-language definition of every term.

Recurve checks the data before it analyzes it. By default, a problem that
could mix up animals, tumors or dates stops the run with a message saying what
is wrong and where: the sheet row where it can, otherwise the animal, tumor or
date. A blank cell means "not measured" and is never read as a zero, and your
spreadsheet is never changed.

To start, unzip the Windows program, click Create example spreadsheet, choose
the example as the input, then click Check my file and Run. On a desktop PC, a
study of about two dozen animals runs in about a minute. Recurve is free
research software under the MIT License, tested on Windows 11. It has
not been validated for regulated work (such as GLP), it never makes a
recurrence call itself, and its Holm adjustment covers the pairs of groups on
one page, not the many readouts of a run.

## How it works, in one picture

<p align="center">
  <img src="docs/images/overview.png" width="900"
       alt="Diagram of the Recurve workflow: your spreadsheet, then Check my file, then Run, then a new folder of PDF figures, logs and optional tables; an optional recurrence caller feeds your calls into the run.">
</p>

*Check my file shows how your spreadsheet will be read and writes nothing; Run
checks the data, analyzes it and writes everything into a new folder.
Recurrence calls are optional and always made by you.*

More detail: [How Recurve works](docs/HOW_IT_WORKS.md).

## Why use it

By hand, each study means computing volumes, lining every animal up on its own
day 0, building Kaplan-Meier tables and copying values into Prism readout by
readout. Recurve computes the volumes, the day-0 alignment, the survival curves
and the group statistics in one run, checks the sheet first, and logs what it
did. With **Save raw data**, the numbers behind the figures come out ready to
paste into Prism.

**Easy to start**

- **No code.** Choose a spreadsheet, choose an output folder, click Run. On a
  desktop PC, a study of about two dozen animals runs in about a minute.
- **Reads a plain table as it is.** Any sheet with one row per measurement can
  be read: common headings (mouse_id, Ear tag, side, flank) are recognized, and
  otherwise you tell Recurve once which column is which (**Columns…**). It also
  reads its own template, the same table as a CSV, and three fixed layouts: one
  paper form, one date-by-tumor grid and one database export.
- **Check my file before you run.** It reports the layout it recognized and
  why, what each column was taken to mean, how many animals, tumors and
  measurements it found, the groups, where day 0 came from, and anything that
  would stop or change a run. It writes nothing and usually takes seconds.
- **An example to copy.** **Create example spreadsheet…** writes a
  ready-to-fill workbook with a few example rows, plus an example
  recurrence-calls workbook.
- **Plain-language help.** Every run writes `definitions.txt`, which explains
  every term on every page and every table column, and **Info / Help** in the
  window explains every option.

**Careful with your data**

- **Checks for mix-ups.** The same animal, tumor and date entered twice, a
  measurement with no animal, a tumor label outside the study's set (such as
  "Lefy" in a Left/Right study), a date or number that cannot be read, a
  negative length or width, or two recurrence calls that disagree are errors.
  A date that looks like a typo in the year, a reading that spikes and comes
  straight back, or Left and Right that look swapped from one session on are
  warnings. Messages name the sheet row where they can, otherwise the animal,
  tumor or date.
- **Nothing is quietly changed.** A recorded zero means "not palpable"; a
  blank means "not measured". Readings are used as written. The few fixed rules
  Recurve does apply (for example, a tumor with no reading on the deinduction
  day takes its last reading from the 3 days before) are documented and named
  in the run log.
- **A record of every run.** Each run writes a new folder, and its log gives
  the version, the main settings (such as the input format, volume formula,
  landmark size and day 0), and what was read, left out and why, animal by
  animal. Re-running the same file with the same settings gives the same
  numbers: there is no random resampling.

**Useful analyses**

- **Recurrence calls stay yours.** The built-in recurrence caller shows one
  tumor at a time, blind to group and ear tag by default, suggests nothing, and
  saves your calls into a copy of your workbook (or a separate calls file when
  the input cannot take a sheet). Or record calls in a simple sheet.
- **Survival without calls, too.** Regrowth-free survival counts the days from
  deinduction until a tumor that has fallen below a landmark size (default
  3 x 3 mm) is measured at or above it again, from the measurements alone.
  Tumors that never fall below it are left out, by name.
- **Effect sizes, not only p-values.** Each comparison reports the size of the
  difference with a 95% interval, applies a Holm multiple-comparison
  adjustment across the pairs of groups on a page, and says when the group
  sizes cannot reach p < 0.05.
- **Two tumors per animal, checked on your data.** Recurve measures how
  strongly an animal's tumors move together, reports the effective number of
  independent tumors, and gives per-animal versions of survival, recurrence
  timing, post-recurrence rates and total burden.
- **Your numbers, ready to re-plot.** With **Save raw data**, the numbers
  behind every figure go into Excel workbooks laid out for pasting into
  GraphPad Prism or Excel, with the animal and tumor of every value named.

## Example output

<p align="center">
  <img src="docs/images/gallery.png" width="900"
       alt="Six example figures from Recurve's output on synthetic data: a per-animal page, group mean curves, Kaplan-Meier curves with numbers at risk, a group comparison, a waterfall plot and a heatmap.">
</p>

*A few of the PDF figures one run writes, from synthetic example data
(invented animals and values). The waterfall and heatmap need the Additional
readouts option.*

<details>
<summary><b>Larger examples</b> (synthetic example data)</summary>

<p align="center">
  <img src="docs/images/per_animal_curve.png" width="850"
       alt="Example per-animal page from synthetic data: two tumors' volumes on a log scale over days after deinduction, with notes on the points and the user's recurrence calls marked as dashed lines.">
</p>

*One page per animal: every tumor's curve, the notes typed in the spreadsheet,
the deinduction day and your recurrence calls (RR = right tumor recurred,
RL = left). This is the log-scale page. Synthetic example data.*

<p align="center">
  <img src="docs/images/survival_curve.png" width="650"
       alt="Kaplan-Meier curves from synthetic data: regrowth-free survival for three groups, with a number-at-risk table and pairwise statistics below.">
</p>

*Regrowth-free survival (Kaplan-Meier, per animal): days from deinduction until
the animal's first tumor that shrank below 3 x 3 mm is measured at or above
that size again, read from the measurements alone (RgFS50 = median
regrowth-free time). Log-rank tests (Holm-adjusted between pairs), hazard
ratios with 95% intervals and the number at risk. The same page is drawn for
recurrence-free survival from your calls. Synthetic example data.*

<p align="center">
  <img src="docs/images/group_comparison.png" width="800"
       alt="Group comparison page from synthetic data: tumor burden after deinduction for three groups, each tumor a dot with mean and SEM, p-values for each pair and a text block of effect sizes with 95% intervals.">
</p>

*A group comparison page: every tumor drawn as a dot with the mean and SEM, a
Kruskal-Wallis test across groups and Mann-Whitney U per pair (Holm-adjusted).
Under the plot, per pair: the Hodges-Lehmann shift (the median of all pairwise
differences, which the page calls the median difference) and the
rank-biserial r, each with a 95% interval, then a Welch check. Rank tests do
not assume a normal distribution, but they do count each tumor as an
independent observation. Synthetic example data.*

<p align="center">
  <img src="docs/images/group_means.png" width="650"
       alt="Line chart from synthetic data: mean tumor volume with SEM error bars for three groups over days after deinduction.">
</p>

*Group mean tumor volume over time: the mean with SEM error bars, tumors pooled
in 3-day bins; the legend gives the number of tumors per group. Synthetic
example data.*

<p align="center">
  <img src="docs/images/response.png" width="850"
       alt="Two synthetic-data figures: a waterfall plot of each tumor's final percent change from its volume at deinduction, colored by group, and a heatmap of every tumor's volume over time with unmeasured days in gray.">
</p>

*With Additional readouts: a waterfall of each tumor's final change from its
volume at deinduction, and a heatmap of every tumor over time (gray = not
measured). Synthetic example data.*

</details>

## Download

- **Windows program** (tested on Windows 11; Windows 10 is untested):
  download `Recurve-1.0.0-windows.zip` from the Zenodo record
  (DOI: [10.5281/zenodo.25098960](https://doi.org/10.5281/zenodo.25098960))
  or the [GitHub release page](https://github.com/hamzat000/recurve/releases),
  unzip it and double-click the `.exe` inside. The zip holds only the program,
  `README.txt` and `LICENSE.txt`. Nothing to install. The program is not
  code-signed, so Windows may say "Windows protected your PC": click "More
  info", then "Run anyway". Each start takes a few seconds while it unpacks
  (the first one a little longer). For a desktop shortcut on Windows 11,
  right-click the `.exe`, click "Show more options", then "Send to" >
  "Desktop (create shortcut)".
- **Manual:** `Recurve-1.0.0-manual.html`, a separate download from the same
  two pages (it is not in the zip). It shows how to read the figures and, in
  its final part, how the readouts and statistics are computed. Open it in a
  web browser.

## Quick start

1. Start Recurve (the `.exe`, or a desktop shortcut to it).
2. Click **Create example spreadsheet…** and save it. This writes a
   measurements workbook and a recurrence-calls workbook, both holding a few
   EXAMPLE rows so you can see the layout.
3. Choose the example measurements workbook as the input spreadsheet, and an
   output folder.
4. Click **Check my file** and read what it found. It writes nothing. On the
   example it notes a couple of things worth knowing, such as an animal with
   no measurement after day 0; that is expected.
5. Click **Run**. The results folder opens when the run ends (or click
   **Open results folder**). Read `log_qc_report.txt` first, then the PDFs;
   `definitions.txt` explains every term.

<p align="center">
  <img src="docs/images/window_check.png" width="816"
       alt="Recurve's main window with a synthetic example workbook chosen, showing the Check my file report: the layout it recognized, counts of animals, tumors and measurements, the groups, and warnings about one animal without a deinduction date and a possible left/right swap.">
</p>

*Check my file on a larger synthetic study of 24 animals
(the built-in example gives a much shorter report): it names the layout it
recognized and the cells that identified it, counts what it found, and lists
what is worth knowing, such as a possible Left/Right swap, which is reported,
not changed. Top banner cropped.*

The example has only a few rows, so its figures are nearly empty.
For your own study, delete the EXAMPLE rows and enter your data in the same
workbook, or choose your existing spreadsheet and click **Check my file**. The
[quick start guide](docs/QUICKSTART.md) walks through both, with recurrence
calls and the options worth knowing.

## What you need

A spreadsheet (`.xlsx` or `.xlsm`, or a `.csv`, `.tsv` or `.txt` file) giving,
for each tumor at each session, the animal, the tumor (Left/Right, or up to
twelve labels per animal), the date, and either a length and width in mm or
one value. Each animal's deinduction date and group can be in the measurements
file or in a small animals table; one deinduction date for the whole study can
also be typed in the window. Recurrence calls are optional.

The simplest input is one row per measurement, as in the template Recurve
writes (a `measurements` sheet and an `animals` sheet):

| animal_id | tumor | date | length | width | note |
|---|---|---|---|---|---|
| M001 | Left | 2025-03-06 | 3 | 2 | s |
| M001 | Right | 2025-03-06 | 0 | 0 | np |
| M001 | Left | 2025-03-13 | 4 | 3 | |

| animal_id | di_date | group | exclude |
|---|---|---|---|
| M001 | 2025-03-06 | control | |

A length and width of 0 and 0 mean not palpable; blank cells mean not
measured. Your own headings can be used instead (**Columns…**).

The five layouts Recurve recognizes by itself are that template, the same
table as a `.csv`, `.tsv` or `.txt` file, and three fixed layouts: one
paper-form transcription layout of repeated session blocks (`style1`), one
date-by-tumor grid layout (`style2`), and the RDB_Export of one specific tumor
database (other labs can ignore it). Old `.xls` files must be saved as `.xlsx`
first. Details: the [quick start guide](docs/QUICKSTART.md#use-your-own-data)
and the user manual.

**Single-value studies:** set "What one measurement is" to `value` and give a
`value` column in place of length and width, in the template, a CSV or a mapped sheet. Give the unit and
a detection limit so that "gone" and "recurred" mean something for your
signal.

**Recurrence calls** are made by you, never by the program. Record them in a
calls sheet (`animal_id, tumor, recurrence_date, call, note`; a
`recurrence_day` column of days after day 0 works in place of the date, as in
the example calls file), or make them in Recurve's own recurrence caller
(**Call recurrences...**).

## What you get

Each run writes a new `run_<date>_<time>` folder:

| In the run folder | What it is | When |
|---|---|---|
| `log_qc_report.txt` | The run log, the quality checks, and the exact version and main settings used | Always |
| `definitions.txt` | What every term means and how it was measured | Always |
| `per_animal_curves/` | One page per animal, in each scale chosen | Always |
| `group_comparisons/` | Group curves, comparisons, proportions, survival and regrowth curves | Always (survival curves need deinduction dates; regrowth-after-recurrence pages need calls) |
| `significant_results.pdf` | An index of every statistical page with p < 0.05 (Holm-adjusted where a pairwise test is adjusted), with copies of those pages | When at least one page has p < 0.05 |
| `tables/`, `response/` | Every CSV table and `palpation_results.xlsx`; waterfall, spider and heatmap pages | **Additional readouts** |
| `parametric_analyses/` | A separate folder of parametric versions: Welch tests, Barnard's exact test and a Weibull survival model, with a report of whether their assumptions hold | **Make assumptions for parametric statistics?** |
| `Raw_data/` | The numbers behind every figure, one Excel workbook per kind of figure | **Save raw data (Prism-ready Excel files)** |

- The per-animal pages are drawn in volume and size by default (a log-scale
  page is optional).
- `significant_results.pdf` is a shortcut into the figures, not a list of
  findings: it gathers pages from many readouts, and no correction is made
  across them. The original pages stay where they are.
- The rank-based results are the main results. Comparison pages also print
  a short Welch check under them; the parametric folder is an optional
  companion.

Three more options, all off by default, change what is analyzed. **Select
specific groups** analyzes only the groups you choose; the others are used for
nothing, and tests across groups then use only the groups chosen.
**Only compare groups vs. a single reference** compares each group with one
reference group (normally the control) instead of every pair; choose it before
you look at the results. **Save raw data (Prism-ready Excel files)** adds
`Raw_data/` (above).

## The analysis, step by step

1. **Read and check.** Recurve detects the layout, decides the day/month order
   of dates once per column, and runs its data checks before any analysis.
2. **Day 0.** Days are counted from each animal's own deinduction date (from
   the first measurement when there is none).
3. **Volume.** A caliper length L and width W become a volume,
   (pi/6) x L x W^2 by default or 0.5 x L x W^2, with L the larger of the two.
4. **Curves and rates.** Per-animal and group curves; per tumor, growth,
   regression and regrowth rates, doubling times, landmark times, burden
   (area under the curve) and maximum volume.
5. **Recurrence and survival.** Kaplan-Meier recurrence-free survival from
   your calls and regrowth-free survival from the measurements, per animal and
   per tumor, with log-rank tests and hazard ratios.
6. **Group statistics.** Kruskal-Wallis and Mann-Whitney U tests with Holm
   adjustment and effect sizes with 95% intervals, with a short Welch check on
   the comparison pages; proportions (such as complete response) with Wilson
   and Newcombe intervals and exact tests.

[How Recurve works](docs/HOW_IT_WORKS.md) explains each step in a page; the
methods, the final part of the manual, give the formulas and rules.

## Limits

- **Platforms.** The download is a Windows program; there is no macOS or
  Linux build. Only Windows 11 is tested; Windows 10 is untested. The program
  is not code-signed, and there is no installer and no automatic update.
- **Design.** Readouts and labels are built around a deinduction day 0 (the
  pages say "days after deinduction", DI). Without deinduction dates, a study
  gives mainly the curves.
- **Input.** Recurve does not read every spreadsheet: it reads the five layouts
  above (three of them fixed layouts) and any sheet with one row per
  measurement (through **Columns…**). Other layouts must be rearranged into one
  row per measurement first. The paper form and the grid hold Left and Right
  tumors only. No `.xls`, `.ods` or Google Sheets files, and no direct database
  connection.
- **Recurrence.** Recurve does not detect recurrence; every recurrence call is
  yours. Regrowth-free survival is the measurement-only alternative.
- **Statistics.** The Holm adjustment covers the pairwise tests on one page,
  not the many readouts of a run. Per-tumor analyses count each tumor as an
  observation; Recurve reports how strongly an animal's tumors move together
  and gives per-animal versions of survival, recurrence timing,
  post-recurrence rates and total burden, but does not correct per-tumor
  p-values for it. Survival tests assume censoring unrelated to outcome.
  Caliper volume is an ellipsoid approximation, and rates from a few coarse
  palpation readings are best compared between groups rather than between
  animals.
- **Status.** Recurve is research software. It has not been validated for
  regulated work (such as GLP), and it does not replace your judgment or a
  statistician's.

## Documentation

- [Quick start guide](docs/QUICKSTART.md): from download to first results,
  then your own data.
- [How Recurve works](docs/HOW_IT_WORKS.md): the analysis, step by step.
- **Info / Help** in the window: every option and output, in plain language.
- The manual (`Recurve-1.0.0-manual.html`, a separate download from the
  Zenodo record or the GitHub release page): how to read the figures, and in
  its final part, the methods: how the readouts and statistics are computed,
  and the rules behind them. Open it in a web browser.
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each release.

## Contact

Report problems by opening an issue at https://github.com/hamzat000/recurve/issues, attaching the
`log_qc_report.txt` from the run's folder (a free GitHub account is needed). It records the exact version and the main settings of the run.

## How to cite

If you use Recurve in published work, please cite the archived release:

> T., Hamza (2026). Recurve (version 1.0.0). Zenodo.
> https://doi.org/10.5281/zenodo.25098960

[`CITATION.cff`](CITATION.cff) gives the same citation details in a
machine-readable form. In a methods section, name the version you used; every
run's `log_qc_report.txt` records it.

## License

- Recurve (the program, the manual, the READMEs, `CHANGELOG.md` and
  `docs/`): MIT License, see [`LICENSE`](LICENSE).
- Third-party components bundled in the Windows program (Python, numpy, scipy,
  matplotlib and others) keep their own licenses, collected in
  [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt). In the zip,
  `LICENSE.txt` holds the MIT license followed by these notices.

Recurve is research software, provided as is, without warranty. It is not a
medical device. Check its results against your own judgment of the data.
