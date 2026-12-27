# How the results were checked

This page lists how Recurve 1.1.0's numbers were tested, what the tests found, and what
they do not cover.

## What was done

| Approach | What was compared | Result |
|---|---|---|
| **Published examples** | Worked examples printed by R, SAS, Stata, NIST and statistics textbooks (list below) | Every printed digit reproduced, except the last digits of two NIST values and where the methods differ (below) |
| **Second calculation** | Each statistic, written again separately from its formula or taken from another library, on hundreds of random datasets with ties, censoring and very small groups | Same results, to rounding error |
| **Counting every possibility** | Exact p-values against a full listing of every way to split the animals into groups; survival medians against exact fractions in 6,000 random groups | No differences |
| **Whole studies recalculated** | 67 random studies run through the whole program, with the main numbers recalculated by separate code from the raw lengths, widths and calls | The differences found were corrected |
| **One tumor per animal** | Each study run again with only the chosen tumors in the file | Same statistics |
| **Studies with no real difference** | How often simulated studies gave p < 0.05 by chance | Led to one rule for every animal on a page; mixing rules gave up to 38% (4 tumors per animal) |
| **R, side by side** | Six invented studies, each with one tumor per animal and with every tumor: R 4.6.2 chose the tumors, calculated the readouts below and ran the tests from the raw files | About 17,000 numbers agreed when both started from the same rounded per-tumor values; the exceptions are listed below |
| **Prism, side by side** | Eight analyses of invented data in Prism 11.2: rank tests, Welch tests, survival and Fisher's test | 45 of 49 numbers agreed; the other four differ slightly and are explained below |
| **Prism and R, documentation** | The rules in their documentation, and R's source code | Matched where possible; the manual lists the settings and differences |
| **Automated tests** | 91 test files, plus complete example studies compared number by number with stored results | Run before a release |

## Published examples

- **Survival curves, medians and log-rank tests:** Freireich 6-MP (Stata, R),
  leukemia and ovarian cancer (R), 40 rats (SAS), 40 rats (Stata).
- **Restricted mean survival time:** ovarian cancer (R), 40 rats (Stata).
- **Rank tests and shifts:** membrane permeability (R), Kruskal-Wallis (SAS, R).
- **Proportions:** Fisher's and Freeman-Halton tests (Handbook of Biological
  Statistics), Wilson and Newcombe intervals (CAMIS).
- **Parametric:** Welch ANOVA (R), Weibull (NIST, R), Levene and analysis of variance
  (NIST).
- **Similarity of tumors within an animal:** Shrout and Fleiss (R).

## What the checks found

They found errors in 1.0.0, all corrected in 1.1.0. The main ones were survival medians
when a curve reaches exactly 50%, and approximate Mann-Whitney p-values for tied data that
could be too small. The [changelog](../CHANGELOG.md) lists them.

## Known differences in method

- Pairs of groups are compared by Mann-Whitney tests with Holm adjustment. Prism follows
  Kruskal-Wallis with Dunn's test.
- The interval of a median difference uses the rule for data without ties. SAS's exact
  interval differs when values are tied; the output says so.
- SAS adds a small correction to the standard error of the restricted mean. Recurve, R
  and Stata do not.
- The optional Welch tests use log values when every value is above zero.
- Growth rates and burden are rounded before testing, so the tests can be repeated from
  the printed values. In R, unrounded values changed a few p-values slightly (at most from
  0.671 to 0.699).
- When groups are too small for a 95% interval of the median difference, R gives infinite
  limits. Recurve gives the widest interval possible and states its level.
- With tied values and unequal group sizes, Prism's exact Mann-Whitney p-value counts the
  two tails differently (0.8192 against 0.8193 in the comparison). Recurve follows R.
- Limits of hazard ratios can differ from Prism's in the fifth digit, because Prism rounds
  1.95996 to 1.96.
- For three groups of eight, Prism gave the approximate Kruskal-Wallis p-value. Recurve
  gives the exact one, with the approximate one in the table.
- Barnard's test is the standard form. Some packages print an adjusted form.

## What this does not cover

- The developer ran these checks. No outside group has validated Recurve, and it is not
  validated for regulated work (such as GLP).
- The comparison with Prism covers those eight analyses. Its other rules were read in its
  documentation.
- In the comparison with R, some per-tumor values were taken from Recurve: times to 50%
  and to clearance, and the rates of regression and regrowth. Barnard's test was not
  included.
- The checks cover the calculations. They cannot tell whether a measurement, a
  recurrence call or the study design is right.

To check a result yourself, turn on **Save raw data** and follow "Repeating a result in
Prism or R" in the manual.
