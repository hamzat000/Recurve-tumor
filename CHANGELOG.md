# Changelog

## 1.0.0 - first public release

The first public release of Recurve, a tool that turns mouse tumor measurement
spreadsheets into growth curves, statistics and tables.

- **Input:** caliper length and width, or one value per tumor per session
  (imaging volume, bioluminescence or any signal), up to twelve tumors per
  animal. Layouts detected automatically: a tidy template, a tidy CSV, a wide
  paper form, a date-by-tumor matrix and the RDB_Export database export; any
  other one-row-per-measurement sheet through a saved column mapping.
- **Checks before analysis:** one date parser for every layout, quality checks
  for mixed-up animals, tumors and dates, and "Check my file", which reports
  how a file will be read without writing anything.
- **Day 0:** deinduction-based designs, with a per-animal day 0, a day-0 value
  rule and animals that were never deinduced; studies without a day 0 count
  days from the first measurement.
- **Readouts:** per-animal and group growth curves, growth, regression and
  regrowth rates (doubling times and linear rates on tumor size), landmark
  times, response waterfall, spider and heatmap pages.
- **Recurrence:** user-made recurrence calls, read from a calls sheet or made in
  the built-in recurrence caller (one tumor at a time, blind by default, nothing
  suggested); Kaplan-Meier recurrence-free and regrowth-free survival with
  log-rank tests, per tumor and per animal.
- **Statistics:** rank-based group comparisons with Holm adjustment and effect
  sizes, proportion endpoints with Wilson and Newcombe intervals and exact
  tests, a measured left/right independence check, and optional parametric
  analyses (Welch, Barnard's exact test, Weibull) with assumption checks.
- **Groups and comparisons:** "Select specific groups" analyzes only the groups
  chosen in its "Choose groups" pop-up (the others are used for nothing, and
  each group keeps its whole-study color); "Only compare groups vs. a single
  reference" compares each group with one reference group, with Holm over the
  k-1 comparisons, in place of every pair. Both are off by default, and the
  choice is remembered per file in a small `<name>.recurve-selection.json`
  beside it.
- **Output:** PDFs, CSV tables, one Excel workbook, a digest of significant
  results, a run log stamped with the version and settings, and plain-language
  definitions of every term. With "Save raw data (Prism-ready Excel files)"
  (off by default), a Raw_data folder holds the numbers behind every figure,
  one Excel workbook per kind of figure, ready to paste into Prism or Excel.
- **Interface:** a Windows program (tested on Windows 11, no install), with
  in-app help, a user manual whose final part is the methods (a separate
  download), a quick start guide and a page on how it works.
- **License:** MIT License, for the program and its documentation.
