# CRAN preparation

The package has been prepared for a final local CRAN check. Before submission,
finish the package description and change the development version in
`DESCRIPTION` from `0.0.0.9000` to the first release version, for example
`0.1.0`.

Run these commands from the package root:

```r
install.packages(c("devtools", "rcmdcheck"))
devtools::document()
devtools::build()
rcmdcheck::rcmdcheck(
  "ggplasmidZY_0.1.0.tar.gz",
  args = "--as-cran"
)
```

The check should finish without errors or warnings. Review every NOTE. Local
NOTEs about missing Pandoc or HTML Tidy can be removed by installing those
tools, or documented in `cran-comments.md` when they are only local-environment
limitations.

Create a short `cran-comments.md` containing:

```text
## Test environments
* local Windows installation, R 4.6.1

## R CMD check results
0 errors | 0 warnings | 0 notes
```

Submit only after the final version, examples, README, and public demo data are
confirmed. The package can be submitted from R with:

```r
devtools::submit_cran()
```

CRAN submission may require confirmation through the maintainer email address.
