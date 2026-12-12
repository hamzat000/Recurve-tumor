# Recurve quick start

From download to a first run in a few minutes, then your own data. No code is
needed. Every option is explained in **Info / Help** in the window; this page
covers only what you need to start.

## 1. Get Recurve

- **Windows:** download `Recurve-1.0.0-windows.zip` from the Zenodo record
  (its DOI is under [Download](../README.md#download) in the README) or the
  GitHub release page, and unzip it anywhere, for example in Documents.
  Nothing to install. The zip holds the program, `README.txt` and
  `LICENSE.txt`. The manual, `Recurve-1.0.0-manual.html`, is a separate
  download from the same pages.

## 2. Start it

- **Windows:** double-click the `.exe` in the folder. Each start takes a few
  seconds while the program unpacks (the first one a little longer). The
  program is not code-signed, so Windows may show "Windows protected your PC":
  click "More info", then "Run anyway". For a desktop shortcut on Windows 11,
  right-click the `.exe`, click "Show more options", then "Send to" >
  "Desktop (create shortcut)".

The window opens with the three steps written at its top: choose your
spreadsheet, choose where to save, click Run.

## 3. Run the example

1. Click **Create example spreadsheet…** and save the file (by default
   `palpation_template.xlsx`). A recurrence-calls example,
   `recurrence_calls_template.xlsx`, is written beside it.
2. Next to **Input spreadsheet**, click **Browse…** and pick the example
   workbook. An output folder is suggested next to it; change it if you like.
3. Click **Check my file**. It reads the file and reports what it found. It
   writes nothing and never changes your file. On the example it notes a
   couple of things worth knowing, such as an animal with no measurement after
   day 0; that is expected.
4. Click **Run**. The results folder opens when the run ends (or click
   **Open results folder**).

<p align="center">
  <img src="images/window_check.png" width="816"
       alt="Recurve's main window with a synthetic example workbook chosen, showing the Check my file report: the layout it recognized, counts of animals, tumors and measurements, the groups, and warnings about one animal without a deinduction date and a possible left/right swap.">
</p>

*Check my file on a larger synthetic study of 24 animals (the built-in
example gives a much shorter report): it names the layout it recognized and the
cells that identified it, counts what it found, and lists what is worth
knowing, such as a possible Left/Right swap, which is reported, not changed.
Top banner cropped.*

The example holds only a few rows for three invented animals (one of them
marked excluded), so its figures are nearly empty. Its job is to show the
shape of the input and of the results folder.

## 4. What to read first

Each run writes a new `run_<date>_<time>` folder inside the output folder, so
runs never overwrite each other. Open, in this order:

1. **`log_qc_report.txt`**: the version and the main settings used, what was
   read, what was left out and why, and the result of every data check.
2. **`per_animal_curves/`**: one page per animal. Look at a few to see that
   the data were read as you expect.
3. **`group_comparisons/`**: group curves, comparisons, proportions and
   survival curves.
4. **`definitions.txt`**: keep it open beside the figures. It explains every
   term on every page and every table column.
5. **`significant_results.pdf`**: an index of the pages with p < 0.05, written
   only when some page has one (the tiny example has none). It is a shortcut
   into the figures, not a list of findings: it gathers pages from many
   readouts, and no correction is made across them.

## Use your own data

### You already have a spreadsheet

1. Choose it as the input spreadsheet and click **Check my file**.
2. If it names a layout and says nothing would stop a run, click **Run**.
3. If a column it needs was not found, click **Columns…** and say which of
   your columns is the animal, the tumor, the date, the length and the width
   (or the value). This works for any sheet with one row per measurement. The
   choice is saved in a small file beside your spreadsheet, so you do it once;
   the spreadsheet itself is not changed.

Recurve recognizes five layouts by itself: its own template (a measurements
sheet and an animals sheet), the same table as a `.csv`, `.tsv` or `.txt`
file, and three fixed layouts: one paper-form transcription layout of repeated
session blocks, one date-by-tumor grid layout, and the export of one specific
tumor database. A sheet in another layout needs one row per
measurement before **Columns…** can read it. Old `.xls` files must be saved as
`.xlsx` first.

### You are starting a new spreadsheet

Use the example workbook from step 3 and delete its EXAMPLE rows first:
example rows left in are analyzed with your animals.

- **`measurements` sheet:** one row per animal, tumor and date:
  `animal_id, tumor, date, length, width, note`. Lengths and widths are in mm.
  Write `0` and `0` for a tumor that could not be felt; leave both cells blank
  if it was not measured. Tumors are usually Left and Right; any labels work,
  up to twelve per animal.
- **`animals` sheet:** one row per animal: `animal_id, di_date, group,
  exclude`. `di_date` is the deinduction date (day 0). Write a reason in
  `exclude` to leave that animal out (no, 0, false and keep do not count), and
  the run log names it.
- **One value per tumor instead of a length and width** (an imaging volume, a
  photon flux): replace `length` and `width` with one `value` column and set
  **What one measurement is** to `value`. Then give the unit and the level at
  or below which a tumor counts as gone.

Dates can be written in most common ways (2025-03-07, 03/07/2025,
7-Mar-2025, or real Excel dates). Ambiguous slash dates are read month first
unless the column shows otherwise, decided for the whole column.

### Recurrence calls (optional)

Recurrence-free survival needs your calls; Recurve never makes them.
Regrowth-free survival, read from the measurements alone, needs none. Two ways
to give calls:

- **A calls sheet:** `animal_id, tumor, recurrence_date, call, note`, with
  `call` 1 (recurred), 0 (not recurred by that day) or `exclude`. The tumor
  column is optional (leave it out for the first recurrence per animal), and a
  `recurrence_day` column of days after day 0 works in place of the date. Put
  it in your workbook as an extra sheet, or in a separate file chosen under
  **Recurrence calls (optional)**. An animal with no call is censored at its
  last measurement. In the per-tumor curve, an animal with only some of its
  tumors called is left out, by name, unless the sheet lists only
  recurrences.
- **The recurrence caller:** click **Call recurrences...**. It shows one tumor
  at a time with its measurements, blind to group and ear tag by default, and
  suggests nothing. Mark where a tumor recurred (R), did not recur yet (N) or
  is censored (C). **Save a copy with these calls...** writes a copy of your
  workbook with the calls added as a sheet (or a separate calls file when the
  input cannot take a sheet, such as a CSV); your original is not changed.

<p align="center">
  <img src="images/caller.png" width="800"
       alt="Recurve's recurrence caller in blind mode: one synthetic tumor's size over time after deinduction, its list of visits, and buttons to mark where it recurred, did not recur yet, or is censored.">
</p>

*The recurrence caller: one tumor at a time, blind to group and ear tag by
default. You decide where a tumor recurred; Recurve suggests nothing. Here the
call shown was read from the synthetic study's calls sheet and waits to be
confirmed. Synthetic example data.*

### Options worth knowing

All of these are off by default. **Info / Help**, section 6, explains each one.

- **Additional readouts:** adds every CSV table, one Excel workbook, and
  waterfall, spider and heatmap pages. It changes no result.
- **Save raw data (Prism-ready Excel files):** adds a `Raw_data` folder with
  the numbers behind every figure, laid out for pasting into GraphPad Prism or
  Excel.
- **Select specific groups:** analyzes only the groups you tick; the others
  are used for nothing.
- **Only compare groups vs. a single reference:** compares each group with one
  group you pick (normally the control) instead of every pair. Choose it
  before you look at the results.
- **Make assumptions for parametric statistics?:** adds a separate folder of
  parametric versions (Welch tests, Barnard's exact test, a Weibull survival
  model) with a report of whether their assumptions hold. Without it,
  comparison pages already print a short Welch check under the rank result.
  The rank-based results stay the main results.

The landmark size (default 3 x 3 mm) and the regrowth-rate size window
(default 5 x 5 to 9 x 9 mm) are set in the same Options box.

## If a run stops

By default, a problem that could mix up animals, tumors or dates stops the
run before any figure is drawn. The message names the problem and where it is:
the sheet row where it can, otherwise the animal, tumor or date. The run's
`log_qc_report.txt` says the same. Fix the
spreadsheet and run again; **Check my file** reports anything that would stop
a run before you start one. Warnings do not stop a run: they are listed in
`log_qc_report.txt`, and the readings are used as written.

If something still looks wrong, write to the contact address in the
[README](../README.md#contact), attaching the run's `log_qc_report.txt`.
