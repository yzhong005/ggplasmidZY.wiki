# Installation

## GitHub installation

Install the development version from GitHub:

```r
install.packages("remotes")
remotes::install_github("yzhong005/ggplasmidZY")

library(ggplasmidZY)
```

The package imports `ggplot2` and `ggsci`, so they are installed as package
dependencies. `ragg` is suggested for high-quality raster output.

## Local RStudio installation

Open the package project in RStudio, then run:

```r
install.packages(c("ggplot2", "ggsci"))
install.packages(".", repos = NULL, type = "source")
library(ggplasmidZY)
```

For development checks, use:

```r
install.packages("devtools")
devtools::check(args = "--as-cran")
```

## Input formats

The main function accepts parsed GenBank and FASTA data, file paths, or an
annotation table with at least `start` and `end` coordinates. A `category`
column is recommended because it controls feature colors and can also control
label colors.

```r
features <- data.frame(
  start = c(100, 1700, 3300),
  end = c(900, 2700, 4200),
  strand = c("+", "-", "+"),
  product = c("replication protein", "mobilization protein", "beta-lactamase"),
  category = c("Replication", "Mobile element", "Antimicrobial resistance")
)

ggplasmid(features, genome_length = 5000, name = "pExample")
```
