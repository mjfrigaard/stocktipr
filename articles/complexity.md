# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value                | Flag when        |
|:-------------------------|:---------------------|:-----------------|
| Source files             | 20                   |                  |
| Source lines of code     | 1476                 |                  |
| Comment %                | 34                   | \< 15            |
| Test:Code                | 0.18                 | \< 0.5           |
| Untested functions       | 6/21                 | \> 30%           |
| Complexity per 100 SLOC  | 2.9                  |                  |
| Top 20% complexity share | 79%                  |                  |
| Most complex file        | `mod_outputs.R` (12) | complexity \> 60 |
| Files over 300 SLOC      | 2                    | \> 0             |
| DRYness                  | 0.69                 | \< 0.6           |

Flags: thin tests; split large files.

## Most complex files

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File                    | Code | Comments | Complexity | DRYness |
|:------------------------|-----:|---------:|-----------:|--------:|
| mod_outputs.R           |  441 |       53 |         12 |    0.54 |
| mod_hoverinfo.R         |   49 |       40 |          9 |    0.87 |
| mod_download.R          |  118 |       29 |          7 |    0.75 |
| mod_tooltip.R           |   94 |       99 |          6 |    0.79 |
| app_ui.R                |   96 |       14 |          4 |    0.81 |
| mod_inputs.R            |  108 |       38 |          3 |    0.73 |
| utils_operators.R       |    1 |       14 |          2 |    0.73 |
| custom_head.R           |  354 |        9 |          0 |    0.55 |
| utils_reactable_theme.R |   57 |        9 |          0 |    0.77 |
| app_server.R            |   40 |       20 |          0 |    0.73 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `get_ff3_factors`
- `app_server`
- `utils_reactable_theme`
- `launch`
- `stocktipr_head`
- `get_stock_prices`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with `testServer()` under a different name. Use
`covr::package_coverage()` to measure line coverage.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
