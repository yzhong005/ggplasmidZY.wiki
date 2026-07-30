# ggplasmidZY

`ggplasmidZY` makes circular and multi-line linear maps of plasmids and
bacteriophage genomes using `ggplot2`.

The examples below use the public pSGNDM-5 plasmid included with the package.
They can be copied directly into RStudio.

## Install and load data

```r
install.packages("remotes")
remotes::install_github("yzhong005/ggplasmidZY")

library(ggplasmidZY)

gbk_file <- system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
fasta_file <- system.file("extdata", "pSGNDM_5.fasta", package = "ggplasmidZY")

annotation <- read_plasmid_annotation(gbk = gbk_file)
fasta <- read_plasmid_fasta(fasta_file)
```

## Circular map

```r
p_circular <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "circular",
  label_exclude_categories = "Other functions",
  max_labels = 24,
  label_text_colour = "category",
  label_line_colour = "category",
  legend_position = "right"
)

p_circular
```

## Linear map: default connector direction

This is the recommended starting layout. It uses four genome lines and
horizontal text. Leaving `label_line_angle` out uses the default vertical
connector direction.

```r
p_linear <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "linear",
  plot_line_num = 4,
  max_labels = 36,
  linear_label_wrap_width = 18,
  linear_label_max_lines = 2,
  linear_row_spacing = 4.0,
  linear_label_allow_gene_line_crossing = FALSE,
  label_text_angle = 0,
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

## Linear map: diagonal connectors

Use `label_line_angle` to change the connector direction while keeping the
label text horizontal.

```r
p_linear_45 <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "linear",
  plot_line_num = 4,
  max_labels = 36,
  linear_label_wrap_width = 18,
  linear_label_max_lines = 2,
  linear_row_spacing = 4.0,
  linear_label_allow_gene_line_crossing = FALSE,
  label_line_angle = 45,
  label_text_angle = 0,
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

![pSGNDM-5 four-line linear map](images/pSGNDM-5-linear-default.png)

See [Linear maps](Linear-map) for the 45-degree comparison figure and examples
showing how line count, label wrapping, row spacing, lane spacing, and GC-track
height change the result.

## Most-used controls

- `plot_line_num` controls the number of lines in a linear map.
- `linear_label_wrap_width` and `linear_label_max_lines` control label length.
- `linear_row_spacing` controls the space between genome lines.
- `linear_label_lane_step` controls the gap between pushed label layers.
- `linear_label_allow_gene_line_crossing = FALSE` keeps labels below the line
  above.
- `label_line_angle` controls linear connector direction when text is
  horizontal.
- `label_text_angle` rotates linear label text and recalculates its connector.
- `label_text_colour = "category"` colors labels by feature category.
- `legend_position = "right"` puts the feature and GC legends beside the map.

Inspect omitted linear labels with:

```r
plasmid_data(p_linear)$linear_label_summary
```

## More documentation

- [Installation and input formats](Installation)
- [Circular maps](Circular-map)
- [Linear maps and label placement](Linear-map)
- [CRAN preparation](CRAN-submission)
- [Package source and demo script](https://github.com/yzhong005/ggplasmidZY)

The package returns regular `ggplot` objects, so plots can be extended with
additional themes, titles, and scales.
