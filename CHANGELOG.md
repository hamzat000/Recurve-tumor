# Changelog

## 1.0.0 - first public release

Recurve processes mouse tumor measurement spreadsheets to produce growth curves,
statistics, and tables.

- **Input:** Provide caliper length and width or a single measurement for each
  tumor per session (such as bioluminescence, imaging volume, or other metrics),
  for up to twelve tumors per animal. Recurve automatically identifies layouts
  including tidy templates, tidy CSVs, wide paper forms, date-by-tumor matrices,
  and RDB_Export database exports. Other one-row-per-measurement sheets are
  supported via saved column mapping.
- **Checks before analysis:** Includes a single date parser shared by every
  layout, quality checks for swapped animals, tumors, and dates, and "Check my
  file" to show how the file will be read without writing any files.
- **Day 0:** For deinduction-based designs, use a per-animal day 0, a day-0
  value rule, and subjects not deinduced. If a study has no day 0, begin the day
  count from the first measurement.
- **Readouts:** Shows individual and group growth curves, growth, regression,
  and regrowth rates (doubling times and linear rates on tumor size), landmark
  times, and pages for response waterfall, spider, and heatmap.
- **Recurrence:** Supports calls you make yourself, from a calls sheet or the
  built-in recurrence caller (one tumor at a time, blind by default, no
  suggestions). It provides Kaplan-Meier recurrence-free and regrowth-free
  survival, with log-rank tests, for each animal and tumor. An optional RMST
  comparison does not assume proportional hazards.
- **Statistics:** Offers rank-based group comparisons using Holm adjustment and
  effect sizes, exact tests with Wilson and Newcombe intervals for proportion
  endpoints, a measured left/right independence check, and optional parametric
  analyses (Welch, Barnard's exact test, Weibull) with assumption checks.
- **Groups and comparisons:** "Select specific groups" analyzes only the groups
  picked in its "Choose groups" window (others are ignored, and the study color
  remains for each group). "Only compare groups vs. a single reference" compares
  one reference group against every other group, using Holm over the k-1
  comparisons instead of every pair. These options are inactive by default and
  saved per file in a `<name>.recurve-selection.json` file.
- **Output:** Creates a version-stamped run log, plain-language definitions, a
  significant results digest, one Excel workbook, CSV tables, and PDFs. If "Save
  raw data (Prism-ready Excel files)" is enabled (it is disabled by default), a
  Raw_data folder holds the numbers behind every figure, one Excel workbook per
  figure type, for use in Prism or Excel.
- **Interface:** A Windows software tool (tested on Windows 11, no installation)
  featuring internal help, a user manual (a separate download) ending with the
  methods, a "how it works" page, and a quick start guide.
- **License:** The program and documentation use the MIT License.
