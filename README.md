# Recurve: Tumor Dynamics Analysis

*Tumor growth curves, regression and recurrence from your tumor measurements.*

Recurve converts data from mouse tumor measurement spreadsheets into growth
curves, survival curves, group statistics, and tables. Each reading can be a
single value per tumor per session from any readout, such as an imaging volume
or a bioluminescence signal, or a caliper length and width. The software
creates a directory of pdf figures and a run log that notes kept and omitted
data. CSV tables and Excel workbooks are optional.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25098959.svg)](https://doi.org/10.5281/zenodo.25098959) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Platform: Windows](https://img.shields.io/badge/Platform-Windows-blue.svg)](#download)

Recurve is a Windows program that doesn't need coding. It is best suited for studies with a
day 0, like a therapy start or an inducible oncogene being turned off (deinduction) to
monitor regression, minimal residual disease, and recurrence. Depending on your
experiment, you may choose some other meaning for deinduction (DI) day / day 0.
Studies without a deinduction date work but mostly create curves, with fewer applicable analyses.
In such cases, the first measurement is the start point, and growth rates, survival curves, and
results measured from deinduction are marked as not tested.

**Recurve works in two main steps. Please check the first one yourself.**

1. Your input spreadsheet is converted into Recurve's "tidy" table format. This
   step carries the most user-to-user variance, especially if you don't use the
   provided template. Before you use the results, open `tidy_measurements.csv` in
   the results folder and make sure it matches your spreadsheet.
2. The tidy table becomes your results. Every curve, rate, and test is calculated
   from that table, combined with your recurrence calls and settings. This step has
   been well checked:
   - Over 10,000 numbers compared with R
   - Eight analyses repeated in GraphPad Prism
   - Published examples from R, SAS, Stata, NIST and textbooks reproduced
   - Over 50 simulated studies recalculated by separate code
   - Nearly a hundred test files run before release

These checks provide evidence that Recurve is behaving as intended but do not
guarantee that behavior is appropriate for your specific study and questions -
that's up to you to decide.

With deinduction dates, one run gives you:

- one page for each animal with every tumor curve, your notes, and recurrence
  calls;
- group mean curves and individual tumor curves sorted by group;
- rates for growth, regression, and regrowth, plus doubling times and landmark
  times (e.g., days to confirmed non-palpable);
- survival without recurrence from recurrence calls and survival without
  regrowth from measurements (Kaplan-Meier, log-rank tests, hazard ratios);
- rank-based comparisons of groups giving each difference's size and its 95%
  interval, in addition to a p-value;
- a quality-check report and plain-language definitions for every term.

Recurve checks your data before starting analysis. By default, errors that might
swap animal, tumor, or date information will halt the process and show a message
pointing to the row, animal, tumor, or date with the problem. Empty cells are
recorded as "not measured" instead of zero. Your original spreadsheet isn't modified.

Extract the Windows program, click **Create example spreadsheet**, choose the
example as input, then click **Check my file** and **Run**. A study involving
roughly 24 animals completes in about a minute on a desktop PC. Recurve is free
research software under the MIT License and has been tested on Windows 11. It is
not validated for regulated work like GLP. The software does not perform a
recurrence call; its Holm adjustment applies to the group pairs on one page
instead of all readouts from a run.

## How it works, in one picture

<p align="center">
  <img src="docs/images/overview.png" width="900"
       alt="Diagram of the Recurve workflow: your spreadsheet, then Check my file, then Run, then a new folder of PDF figures, logs and optional tables; an optional recurrence caller feeds your calls into the run.">
</p>

*Check my file* shows how the program will read the spreadsheet and writes no
files. **Run** examines the data, performs an analysis, and saves the results to
a new folder. Recurrence calls are optional and always yours to make.

[How Recurve works](docs/HOW_IT_WORKS.md) explains each step, and the manual's
methods section gives the formulas and rules.

## Why use it

Manual analysis requires volume calculation, animal alignment to day 0, creating
Kaplan-Meier tables, and transferring data to Prism. Recurve automates volume
calculation, day-0 alignment, survival curves, and group statistics in one run.
It validates the sheet first and logs all actions. Use **Save raw data** to
export values ready for Prism.

**Easy to start**

- **No code.** Select a spreadsheet and output folder, then click Run. A study
  of roughly 24 animals takes about a minute on a desktop PC.
- **Reads a plain table as it is.** Recurve reads any sheet with one measurement
  per row. It finds common headings like `mouse_id`, `Ear tag`, `side`, and
  `flank`; otherwise you map the columns once in **Columns…**; it also accepts
  its own template, that table as a CSV, a value grid (one row per animal, one
  column per date or study day), and three fixed layouts: a paper form, a
  date-by-tumor grid, and a database export.
- **Check my file before you run.** It shows the layout, column meanings,
  animal/tumor/measurement counts, groups, day 0 source, and any issues. It
  writes no files and usually takes seconds.
- **An example to copy.** **Create example spreadsheet…** makes a workbook for
  data entry with sample rows and a sample recurrence-calls workbook.
- **Plain-language help.** Each run saves `definitions.txt` to clarify terms and
  columns. **Info / Help** in the window describes every option.

**Careful with your data**

- **Checks for mix-ups.** Recurve flags errors including duplicate entries (same
  animal, tumor, and date), measurements missing an animal, tumor labels outside
  the study set (e.g., "Lefy" in a Left/Right study), unreadable dates or
  numbers, negative lengths or widths, and disagreeing recurrence calls. It
  issues warnings for year typos, sudden spikes that return immediately, or
  swapped Left/Right readings. Messages identify the sheet row, animal, tumor,
  or date.
- **Nothing is quietly changed.** A zero means "not detected"; a blank means
  "not measured". Recurve uses readings as written. Documented rules (e.g., for
  a tumor with no deinduction day reading, the last reading within the 3 days
  before is used) appear in the run log.
- **A record of every run.** Each run creates a new folder. The log lists the
  version, main settings (input format, volume formula, landmark size, and day
  0), and details what was read or excluded for each animal. Repeating the same
  file and settings yields the same numbers because no random resampling occurs.

**Useful analyses**

- **Recurrence calls stay yours.** The internal recurrence tool displays a
  single tumor at a time, concealing the group and ear tag automatically, and
  offers no suggestions. It stores calls in a copy of your workbook or, if
  the input sheet is unavailable, a separate calls file. You may also enter
  calls manually in a sheet.
- **Survival without calls, too.** Regrowth-free survival calculates the number
  of days after deinduction until a tumor measured below the landmark size
  (default 3 x 3 mm) on or after day 0 reaches that size. This calculation uses
  only measurements. Tumors that never fall below the landmark are left out of
  this readout and listed by name.
- **Effect sizes, not only p-values.** Each comparison gives the size of the
  difference with a 95% interval, uses a Holm multiple-comparison adjustment for
  all group pairs per page, and shows if group sizes are too small to reach p <
  0.05.
- **Multiple tumors per animal, each animal counted once.** Tumors of one animal
  are not independent. By default one tumor stands for each animal, and every
  page says which: the largest at day 0, or the first to recur or regrow. You
  can count every tumor instead; Recurve then calculates tumor correlation and
  the effective number of independent tumors, and adds p-values that count
  animals.
- **Your numbers, ready to re-plot.** The **Save raw data** option exports the
  numbers for every figure into Excel workbooks formatted for GraphPad Prism or
  Excel, with every animal and tumor named.

## Example output

<p align="center">
  <img src="docs/images/gallery.png" width="900"
       alt="Six example figures from Recurve's output on synthetic data: a per-animal page, group mean curves, Kaplan-Meier curves with numbers at risk, a group comparison, a waterfall plot and a heatmap.">
</p>

Example PDF figures generated from synthetic data. The `waterfall` and `heatmap`
plots require the **Additional readouts** option.

<details>
<summary><b>Larger examples</b> (synthetic example data)</summary>

<p align="center">
  <img src="docs/images/per_animal_curve.png" width="850"
       alt="Example per-animal page from synthetic data: two tumors' volumes on a log scale over days after deinduction, with notes on the points and the user's recurrence calls marked as dashed lines.">
</p>

Each animal page shows every tumor curve, spreadsheet notes, deinduction day,
and recurrence calls (RR = right tumor recurred, RL = left). A `*` marks a tumor
that stands for the animal on other pages. Shown here: the log-scale page.
Synthetic example data.

<p align="center">
  <img src="docs/images/survival_curve.png" width="650"
       alt="Kaplan-Meier curves from synthetic data: regrowth-free survival for three groups, with a number-at-risk table and pairwise statistics below.">
</p>

*Regrowth-free survival (Kaplan-Meier, per animal):* Time elapsed after
deinduction until the first of the animal's tumors measured below the user-set
landmark tumor size (e.g., 3 x 3 mm) on or after day 0 is later recorded at that
size or larger. This uses measurements only (`RgFS50` = median regrowth-free
time). It includes the medians and hazard ratios with 95% intervals, the number at
risk, and Holm-adjusted log-rank tests between pairs, with an exact p for small
groups. Another page shows recurrence-free survival using your calls. *Synthetic
example data.*

<p align="center">
  <img src="docs/images/group_comparison.png" width="800"
       alt="Group comparison page from synthetic data: tumor burden after deinduction for three groups, each animal a dot with mean and SEM, p-values for each pair and a text block of effect sizes with 95% intervals.">
</p>

The group comparison page displays each animal as a point (here its largest
tumor at day 0) alongside the mean and SEM. It runs a **Kruskal-Wallis** test across groups and **Mann-Whitney
U** tests for each pair (**Holm**-adjusted). Under the plot, every pair lists
the **Hodges-Lehmann** shift (labeled **median difference**) and the
**rank-biserial r** with 95% intervals, along with a **Welch** check. At 3
against 3 and 3 against 4 the group sizes allow only a 90% and a 94.3% interval
for the median difference, and the page says so. These rank tests do not require
a normal distribution and treat every point as a separate observation. Synthetic
example data.

<p align="center">
  <img src="docs/images/group_means.png" width="650"
       alt="Line chart from synthetic data: mean tumor volume with SEM error bars for three groups over days after deinduction.">
</p>

**Group mean tumor volume over time**: mean with SEM error bars, where readings
are pooled into 3-day bins. Each animal is shown by its largest tumor at day 0.
The legend displays the count for each group. Synthetic example data.

<p align="center">
  <img src="docs/images/response.png" width="850"
       alt="Two synthetic-data figures: a waterfall plot of each animal's final percent change in tumor volume from deinduction, colored by group, and a heatmap of tumor volume over time with unmeasured days in gray.">
</p>

*Additional readouts:* A waterfall plot showing the change in final volume since
deinduction and a heatmap by time (gray represents missing data), each animal
shown by its largest tumor at day 0. *Synthetic example data.*

</details>

## Download

- **Windows program** (tested on Windows 11; Windows 10 untested):
  Get `Recurve-1.1.0-windows.zip` from the [GitHub release
  page](https://github.com/hamzat000/Recurve-tumor/releases) or the Zenodo
  record ([DOI:
  10.5281/zenodo.25098959](https://doi.org/10.5281/zenodo.25098959)). Extract
  the folder and launch the `.exe`. This zip file includes the software,
  `README.txt`, and `LICENSE.txt`. No setup is needed. If you see "Windows
  protected your PC", select "More info" and then "Run anyway". The program
  needs a few seconds to unpack at startup. To make a Windows 11 desktop
  shortcut, click the `.exe` with the right mouse button, choose "Show more
  options", and then "Send to" > "Desktop (create shortcut)".
- **Manual:** Get `Recurve-1.1.0-manual.html` from those same links. It is
  excluded from the zip file. View it using a web browser to see how to
  interpret figures and see the methods for readouts and statistics.

## Quick start

1. Start Recurve via the `.exe` or desktop shortcut.
2. Click **Create example spreadsheet…** and save it to make a measurements
   workbook and a recurrence-calls workbook with sample data.
3. Pick the example measurements workbook as your input spreadsheet and choose
   an output folder.
4. Click **Check my file** to review the findings. It writes no files. The
   example notes expected issues, such as animals with no measurement after day
   0.
5. Click **Run**. When finished, the results folder opens (or click **Open
   results folder**). View `log_qc_report.txt` before the PDFs;
   `definitions.txt` defines all terms.

<p align="center">
  <img src="docs/images/window_check.png" width="816"
       alt="Recurve's main window with a synthetic example workbook chosen, showing the Check my file report: the layout it recognized, counts of animals, tumors and measurements, the groups, and warnings about one animal without a deinduction date and a possible left/right swap.">
</p>

**Check my file** for a synthetic study involving 24 animals. It produces a
longer report than the built-in example. The report names the recognized layout,
identifies the specific cells used, totals findings, and lists key details
including a potential Left/Right swap. The program shows these results without
modifying the data. The top banner is cropped.

The example has few rows and creates sparse figures. Remove the EXAMPLE rows to
add your data to this workbook. Alternatively, choose your current spreadsheet
and select **Check my file**. The [quick start guide](docs/QUICKSTART.md)
describes both ways and main options.

## What you need

Supply a spreadsheet (`.xlsx`, `.xlsm`, `.csv`, `.tsv`, or `.txt`) with the
animal ID, tumor label (e.g., Left/Right, or up to twelve labels per animal),
date, and either a length and width in mm or a single value for each tumor at
each session. You may put animal deinduction dates and groups inside the
measurements file or a separate small animals table; otherwise, enter one
deinduction date for the entire study in the window. You may choose to include
recurrence calls.

The simplest input puts each measurement in its own row, following the Recurve
template with `measurements` and `animals` sheets:

| animal_id | tumor | date | length | width | note |
|---|---|---|---|---|---|
| M001 | Left | 2025-03-06 | 3 | 2 | s |
| M001 | Right | 2025-03-06 | 0 | 0 | np |
| M001 | Left | 2025-03-13 | 4 | 3 | |

| animal_id | di_date | group | exclude |
|---|---|---|---|
| M001 | 2025-03-06 | control | |

Measurements of 0 for length and 0 for width indicate not palpable; empty cells
indicate not measured. You may use your own headings instead (**Columns…**).

Recurve identifies six layouts: that template, the same table saved as a `.csv`,
`.tsv`, or `.txt` file, a value grid (one row per animal, one column per date or
`Day 7`, one number per cell; set "What one measurement is" to `value`), plus
three fixed formats: `style1` (repeated session blocks), `style2` (date-by-tumor
grid), and RDB_Export (ignore if not from that specific database). Convert old
`.xls` files to `.xlsx` before use. See the [quick start
guide](docs/QUICKSTART.md#use-your-own-data) and user manual for details.

A table with no tumor column is read as one tumor per animal, named `Tumor`. If
it has a column Recurve does not read (such as weight), open **Columns…** and
confirm that every animal has one tumor. A table with day numbers and no dates
needs each animal's day-0 date in the file, or the Day-0 date typed in the
options.

**Single-value studies:** click **Show all options** and set "What one
measurement is" to `value`. In the
template, CSV, or mapped sheet, provide a `value` column instead of length and
width, or use a value grid. Provide the unit and detection limit so "gone" and
"recurred" are defined for your signal.

**Recurrence calls** are always yours to make. You may record entries in a
calls sheet (`animal_id, tumor, recurrence_date, call, note`; a
`recurrence_day` column of days after day 0 works in place of the date, as in
the example calls file) or use the **Call recurrences...** tool in Recurve.

## What you get

Each run writes a new `run_<date>_<time>` folder:

| In the run folder | What it is | When |
|---|---|---|
| `log_qc_report.txt` | Run log, quality checks, version, main settings, and every other setting that differs from the config file defaults | Always |
| `tidy_measurements.csv` | Your measurements as Recurve read them, one row each, to compare with your spreadsheet | Always |
| `definitions.txt` | Definitions of terms and measurements | Always |
| `per_animal_curves/` | One page per animal for each chosen scale | Always |
| `group_comparisons/` | Curves for groups, comparisons, proportions, survival, and regrowth | Always (deinduction dates are required for survival curves; calls are required for regrowth-after-recurrence pages) |
| `significant_results.pdf` | Index and copies of all pages where p < 0.05 (using the Holm-adjusted p for adjusted pairwise tests) | If any page contains p < 0.05 |
| `tables/`, `response/` | CSV tables, `palpation_results.xlsx`, waterfall, spider, and heatmap pages | **Additional readouts** |
| `parametric_analyses/` | Welch tests, Barnard's exact test, Weibull survival model, and assumption reports | **Make assumptions for parametric statistics?** |
| `Raw_data/` | Numbers for every figure in one Excel workbook per figure type | **Save raw data (Prism-ready Excel files)** |

- Per-animal pages use linear volume and size scales by default; a log-scale
  page is available.
- `significant_results.pdf` links to figures from multiple readouts rather than
  listing findings. It does not apply corrections across readouts. Original
  pages stay in place.
- The primary results are the rank-based results. Comparison pages have a brief
  Welch check; the parametric folder is optional.

**Tumors analyzed** sets which tumor stands for each animal. The default counts
every animal once, by its largest tumor at day 0 for growth, size and response
and, when there are recurrence calls, by the first tumor to recur or regrow for
recurrence and regrowth. **Every tumor (per site)** counts each tumor. See
**Info / Help**, section 6.

Three more options, off by default, modify the analysis. **Select specific
groups** includes only the chosen groups and removes others from group tests.
**Only compare groups vs. a single reference** compares each group to one
reference (usually the control) rather than every pair; enable this before
viewing results. **Save raw data (Prism-ready Excel files)** creates the
`Raw_data/` folder mentioned above. **RMST (no PH assumed)**, also off by
default and under **Show all options**, adds restricted mean survival time comparisons, which do not assume
proportional hazards, to the survival pages.

## Limits

- **Platforms.** This software runs on Windows. No versions exist for macOS or
  Linux. Only Windows 11 is tested; Windows 10 is not tested. The program lacks
  a code signature, an installer, and automatic updates.
- **Design.** Data labels use a day 0 for deinduction (the pages state "days
  after deinduction", DI). If a study lacks deinduction dates, it mainly
  provides curves.
- **Input.** Recurve processes the six layouts above (three are fixed) plus
  sheets where each measurement has its own row (through **Columns…**). Convert
  other layouts to one row per measurement first. The paper form and grid store
  Left and Right tumors only. It does not accept `.xls`, `.xlsb`, `.ods`,
  `.numbers`, or Google Sheets files or direct database links.
- **Recurrence.** Recurve does not identify recurrence; you must label every
  recurrence. Regrowth-free survival is the alternative based on measurements
  alone.
- **Statistics.** The Holm adjustment applies to pairwise tests on one page, not
  many readouts of a run. Each animal counts once by default. With **Every tumor
  (per site)**, each tumor is an observation in per-tumor analyses.
  Recurve then shows the strength of correlation between an animal's tumors and
  provides per-animal versions of survival, recurrence timing, post-recurrence
  rates, and total burden. The per-tumor p-values are not corrected for it; the
  page also gives p-values that count animals. With "first to recur", most pages
  hold only animals that recurred, which are selected groups.
  Survival tests assume censoring is independent of outcome. Caliper volume is
  an ellipsoid approximation. Rates from a few coarse palpation readings are
  better compared between groups than between animals.
- **Status.** Recurve is research software. It is not validated for regulated
  work (such as GLP) and does not substitute your judgment or a statistician's.

## Documentation

- [Quick start guide](docs/QUICKSTART.md): from download to your first results.
- [How Recurve works](docs/HOW_IT_WORKS.md): step-by-step analysis.
- [How the results were checked](docs/VALIDATION.md): the tests behind the numbers,
  and their limits.
- **Info / Help** in the window: plain language descriptions of every option and
  output.
- The manual (`Recurve-1.1.0-manual.html`, separate download from Zenodo or
  GitHub): figure interpretation and the methods for computing readouts and
  statistics. Open in a web browser.
- [`CHANGELOG.md`](CHANGELOG.md): release change history.

## Contact

Report problems by opening an issue at
https://github.com/hamzat000/Recurve-tumor/issues. Include the
`log_qc_report.txt` from the run's folder; it shows the exact version and main
settings. You need a free GitHub account.

## How to cite

If you use Recurve in published work, please cite the archived release:

> T., Hamza (2026). Recurve: Tumor Dynamics Analysis (version 1.1.0). Zenodo.
> https://doi.org/10.5281/zenodo.25098959

[`CITATION.cff`](CITATION.cff) provides machine-readable citation details. State
the version used in your methods section; each run records the version in
`log_qc_report.txt`.

## License

- Recurve, the manual, the READMEs, `CHANGELOG.md`, and `docs/` are governed by
  the MIT License: see [`LICENSE`](LICENSE).
- Other software used in the Windows program, such as Python, numpy, scipy, and
  matplotlib, keep their original licenses in
  [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt). The zip file includes
  these notices and the MIT license inside `LICENSE.txt`.

Most plot colors are from Paul Tol's colorblind-safe schemes
(https://sronpersonalpages.nl/~pault/).

Recurve is research software offered as is, without warranty. This is not a
medical device. Compare the output to your own assessment of the data.

Recurve is independent academic software and is not affiliated with any
company or product.
