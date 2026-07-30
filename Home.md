# ggplasmidZY

`ggplasmidZY` creates circular and multi-line linear maps of plasmids and
bacteriophage genomes with `ggplot2`. It combines gene arrows, GC content, GC
skew, category-based colors, legends, and automatic label placement in regular
`ggplot` objects.

The documentation uses the public pSGNDM-5 plasmid so every example can be
reproduced without private genome data.

## Start here

Install the development version and load the public demo data:

```r
install.packages("remotes")
remotes::install_github("yzhong005/ggplasmidZY")

library(ggplasmidZY)

annotation <- read_plasmid_annotation(
  gbk = system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
)
fasta <- read_plasmid_fasta(
  system.file("extdata", "pSGNDM_5.fasta", package = "ggplasmidZY")
)
```

The public pSGNDM-5 reference plasmid is 84,257 bp long. It is described by
Zhong Y, Guo S, Schlundt J, Kwa AL in *JAC-Antimicrobial Resistance*.
2022;4(4):dlac071. See the [publication](https://doi.org/10.1093/jacamr/dlac071).

## Demo figures

### Circular map

```r
p_circular <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "circular",
  palette = "npg",
  label_exclude_categories = "Other functions",
  label_text_colour = "category",
  label_line_colour = "category",
  legend_position = "right"
)

p_circular
```

![pSGNDM-5 circular map](images/pSGNDM-5-circular.png)

The [Circular maps](Circular-map) page explains the ring anatomy, GC tracks,
legend placement, palettes, and circular label controls.

### Linear map with default connectors

```r
p_linear <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "linear",
  palette = "default",
  plot_line_num = 4,
  max_labels = 36,
  linear_label_wrap_width = 18,
  linear_label_max_lines = 2,
  linear_row_spacing = 4.0,
  linear_label_allow_gene_line_crossing = FALSE,
  gc_skew_height = 0.28,
  gc_content_height = 0.14,
  gc_content_linewidth = 0.8,
  gc_legend_columns = 1,
  label_text_colour = "category",
  label_line_colour = "category",
  legend_position = "right"
)

p_linear
```

![pSGNDM-5 four-line linear map](images/pSGNDM-5-linear-default.png)

This is the recommended first linear layout: four genome lines, horizontal
text, and the default vertical connector direction.

### Linear map with 45-degree connectors

```r
p_linear_45 <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "linear",
  palette = "default",
  plot_line_num = 4,
  max_labels = 36,
  linear_label_wrap_width = 18,
  linear_label_max_lines = 2,
  linear_row_spacing = 4.0,
  linear_label_allow_gene_line_crossing = FALSE,
  label_line_angle = 45,
  gc_skew_height = 0.28,
  gc_content_height = 0.14,
  gc_content_linewidth = 0.8,
  gc_legend_columns = 1,
  label_text_colour = "category",
  label_line_colour = "category",
  legend_position = "right"
)

p_linear_45
```

![pSGNDM-5 four-line linear map with 45-degree connectors](images/pSGNDM-5-linear-45.png)

This uses the same data and label settings but adds
`label_line_angle = 45`. The [Linear maps](Linear-map) page compares the two
figures and shows how line count, label wrapping, row spacing, lane spacing,
GC-track height, and text angle change the result.

## Documentation map

- [Installation and input formats](Installation): install the package and
  prepare GenBank, FASTA, or annotation-table input.
- [Circular maps](Circular-map): reproduce the circular figure and tune ring,
  GC, legend, and label settings.
- [Linear maps](Linear-map): reproduce both linear figures and compare
  connector directions and layout settings.
- [Label control](Label-control): select labels, avoid overlap, wrap text,
  inspect omitted labels, and make manual adjustments.
- [Styling, colors, and GC tracks](Styling): tune palettes, arrows, labels,
  GC tracks, legends, fonts, and output.

## Source repository

The package source, public demo data, issue tracker, and example script are at
[github.com/yzhong005/ggplasmidZY](https://github.com/yzhong005/ggplasmidZY).
