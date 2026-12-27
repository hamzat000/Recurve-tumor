# Recurve quick start

Recurve is ready to use in minutes without any coding. Every option is explained
in **Info / Help**; this page covers only the basics to start.

## 1. Get Recurve

- **Windows:** Get `Recurve-1.1.0-windows.zip` from the Zenodo record (its DOI
  is under [Download](../README.md#download) in the README) or the GitHub
  release page. Extract it to any folder like Documents. You do not need to
  install it. The zip file includes the program, `README.txt`, and
  `LICENSE.txt`. You can also download the manual, `Recurve-1.1.0-manual.html`,
  from those same locations.

## 2. Start it

- **Windows:** Open the `.exe` file from the folder. The software takes a few
  seconds to unpack each time it starts. If a "Windows protected your PC" alert
  appears, select "More info" and then "Run anyway". To make a desktop shortcut
  on Windows 11, select "Show more options" by right-clicking the `.exe`, then
  choose "Send to" > "Desktop (create shortcut)".

In the window, select the input file, pick a destination for the output, and click
**Run**.

## 3. Run the example

1. Click **Create example spreadsheet…** and save the file (default is
   `palpation_template.xlsx`). This also creates
   `recurrence_calls_template.xlsx` in the same folder.
2. Click **Browse…** next to **Input spreadsheet** and select the example
   workbook. You may change the suggested output folder.
3. Click **Check my file**. The program reads the file and reports findings
   without modifying or writing to your file. The example will show expected
   notes, for instance, an animal lacking a measurement after day 0.
4. Click **Run**. The results folder will open automatically when finished, or
   you can click **Open results folder**.

<p align="center">
  <img src="images/window_check.png" width="816"
       alt="Recurve's main window with a synthetic example workbook chosen, showing the Check my file report: the layout it recognized, counts of animals, tumors and measurements, the groups, and warnings about one animal without a deinduction date and a possible left/right swap.">
</p>

**Check my file** for a synthetic study involving 24 animals. The report shows
the layout and the cells it was recognized from, totals the findings, and lists
details such as a potential Left/Right swap. Recurve reports these results
without altering the data. The top banner is cropped.

This example shows a small number of entries for three made up animals (one
noted as excluded), making the figures mostly blank. It shows the input format
and the layout of the results folder.

## 4. What to read first

Each run creates a new `run_<date>_<time>` folder in the output folder to
prevent overwriting. Open its contents in this order:

1. **`log_qc_report.txt`**: lists the version, settings, data included or
   excluded, and all data check results.
2. **`tidy_measurements.csv`**: your measurements as Recurve read them. Make sure
   they match your spreadsheet.
3. **`per_animal_curves/`**: contains one page per animal.
4. **`group_comparisons/`**: contains curves for groups, comparisons,
   proportions, and survival.
5. **`definitions.txt`**: provides definitions for all terms on all pages and
   table columns.
6. **`significant_results.pdf`**: an index of pages with p < 0.05. This file
   only exists if at least one page has a significant result. This file links to
   figures rather than listing findings. It collects pages from several readouts
   without applying corrections between them.

## Use your own data

### You already have a spreadsheet

1. Choose your file and press **Check my file**.
2. Press **Run** if the layout is found and there are no errors.
3. Click **Columns…** to map columns for animal, tumor, date, length, and width
   (or value) if a required column is absent. This applies to every sheet where
   each row holds one measurement. This mapping is kept in a separate file near
   your spreadsheet and does not modify the original file.

Recurve identifies six layouts: its own template consisting of a measurements
sheet and an animals sheet, the same table saved as a `.csv`, `.tsv`, or `.txt`
file, a value grid with one row per animal and one column per date or `Day 7`
(set **What one measurement is** to `value`), and three set layouts: a
transcription of paper forms with repeating session blocks, a grid organized by
date and tumor, and a specific tumor database export. For other layouts, one row
per measurement is needed for **Columns…** to work. Convert old `.xls` files to
`.xlsx` before use.

### You are starting a new spreadsheet

Open the example workbook from step 3. Remove the **EXAMPLE** rows first. Any
example rows left in place are analyzed together with your animals.

- **`measurements` sheet:** each animal, tumor and date has its own row:
  `animal_id, tumor, date, length, width, note`. The `length` and `width`
  columns use mm.
  Enter `0` and `0` if a tumor is not palpable; leave both empty if it was not
  measured.
  Tumors are typically Left and Right, but any labels work, up to twelve per
  animal.
- **`animals` sheet:** Each animal occupies a single row: `animal_id, di_date,
  group,
  exclude`. `di_date` is the deinduction date (day 0). Provide a reason in
  `exclude` to remove that animal (no, 0, false and keep do not count), and
  the run log names it.
- **One value per tumor instead of a length and width** (an imaging volume, a
  photon flux): change `length` and `width` to a single `value` column and set
  **What one measurement is** (under **Show all options**) to `value`. State the unit and the level at or
  below which a tumor is considered gone.

Recurve accepts common date formats (2025-03-07, 03/07/2025, 7-Mar-2025) and
Excel dates. For slash dates with multiple meanings, the month is first unless
other entries in that column indicate a different order. This applies to the
full column.

### Recurrence calls (optional)

You must provide calls for recurrence-free survival. Regrowth-free survival
requires no calls as it uses measurements alone. Two ways to give calls:

- **A calls sheet:** Include a sheet with columns `animal_id, tumor,
  recurrence_date, call, note`. Use `call` values of 1 (it recurred), 0 (it had
  not recurred by that date), or `exclude`. The `tumor` column is optional for
  the initial recurrence of each animal, but growth after recurrence needs it; a `recurrence_day` column (days after
  day 0) can replace `recurrence_date`. Put this in your workbook as a new tab
  or a different file selected under **Recurrence calls (optional)**. Animals
  without a call are censored at their final measurement. In the per-tumor
  curve of **Every tumor (per site)**, animals with only some tumors called are
  omitted by name unless the sheet lists only recurrences.
- **The recurrence caller:** Click **Call recurrences...**. The program shows
  data for a single tumor at once, and it hides the group and ear tag by
  default. Indicate where a tumor recurred (R), has not yet recurred (N), or is
  censored (C). Selecting **Save a copy with these calls...** creates a new file
  that includes the calls as a new tab (or a distinct file for formats like
  CSV); the original file remains unchanged.

<p align="center">
  <img src="images/caller.png" width="800"
       alt="Recurve's recurrence caller in blind mode: one synthetic tumor's size over time after deinduction, its list of visits, and buttons to mark where it recurred, did not recur yet, or is censored.">
</p>

The recurrence caller displays one tumor at a time and masks the group and ear
tag by default. You choose where a tumor recurred; the software offers no
guidance. This example comes from a synthetic study's calls sheet and requires
confirmation. Synthetic example data.

### Options worth knowing

**Info / Help**, section 6, explains each one.

**Tumors analyzed** decides which tumor stands for each animal when animals have
several. By default every animal counts once, because tumors of one animal are
not independent, and every page says which tumor it uses. Choose **Every tumor
(per site)** to count each tumor. With "first to recur", most pages show
only the animals that recurred, which are selected groups.

All of these are off by default:

- **Additional readouts:** Contains the waterfall, spider, and heatmap pages
  plus one Excel workbook and all CSV tables without altering results.
- **Save raw data (Prism-ready Excel files):** Generates a `Raw_data` folder
  with the numbers behind every figure, formatted for GraphPad Prism or Excel.
- **Select specific groups:** Focuses analysis only on the groups you select
  while ignoring others.
- **Only compare groups vs. a single reference:** Matches each group to one
  chosen group (usually the control) rather than comparing every pair. Choose
  this before looking at results.
- **Make assumptions for parametric statistics?:** Includes a folder containing
  parametric versions (Welch tests, Barnard's exact test, a Weibull survival
  model) and a report on whether their assumptions hold. If this is unchecked,
  comparison pages display a brief Welch check below the rank result. Rank-based
  results are the main results.

The landmark size (default 3 x 3 mm) and regrowth-rate size window (default 5 x
5 to 9 x 9 mm) appear together in the same Options box.

## If a run stops

By default, Recurve halts the process before creating figures if it finds issues
that might conflate animal, tumor, or date data. The error message shows the
problem and its spot (the sheet row, animal, tumor, or date). These details also
appear in `log_qc_report.txt`. Correct the spreadsheet and rerun. **Check my
file** reports issues that stop a run before it starts. Warnings do not halt a
run; they are listed in `log_qc_report.txt`, and the program uses the data as
provided.

If issues persist, report them as described in the
[README](../README.md#contact) and attach the `log_qc_report.txt` file.
