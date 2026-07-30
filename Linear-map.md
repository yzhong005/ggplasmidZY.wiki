# Linear maps

Use `layout = "linear"` to draw the genome across a user-defined number of
lines. `plot_line_num` is the most direct way to set the number of lines. The
package includes two four-line pSGNDM-5 demos: one with the default vertical
connector direction and one with diagonal connectors.

```r
library(ggplasmidZY)

gbk_file <- system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
fasta_file <- system.file("extdata", "pSGNDM_5.fasta", package = "ggplasmidZY")
gbk_data <- read_plasmid_annotation(gbk = gbk_file)
fasta_data <- read_plasmid_fasta(fasta_file)

# Demo 1: default vertical connector direction (90 degrees).
p_linear <- ggplasmid(
  annotation = gbk_data,
  fasta = fasta_data,
  name = "pSGNDM-5",
  layout = "linear",
  plot_line_num = 4,
  max_labels = 36,
  linear_label_wrap_width = 18,
  linear_label_max_lines = 2,
  linear_row_spacing = 4.0,
  linear_label_allow_gene_line_crossing = FALSE,
  label_text_angle = 0,
  label_text_colour = "category",
  label_line_colour = "category",
  legend_position = "right"
)

p_linear
```

```r
# Demo 2: diagonal connector lines at 45 degrees.
p_linear_45 <- ggplasmid(
  annotation = gbk_data,
  fasta = fasta_data,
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
  label_text_colour = "category",
  label_line_colour = "category",
  legend_position = "right"
)

p_linear_45
```

## Label placement

Linear labels are tested row by row from left to right. Every label first tries
the closest available position beside its gene. If that position overlaps an
earlier label, the algorithm tries compact outer lanes. Labels are kept below
the genome line above when `linear_label_allow_gene_line_crossing = FALSE`.
Labels that cannot fit are omitted rather than being placed over another gene
line.

The placement summary is stored on the returned plot:

```r
plasmid_data(p)$linear_label_summary
```

Useful controls:

- `plot_line_num` or `rows` sets the number of genome lines.
- `linear_row_spacing` changes the distance between genome lines.
- `linear_label_wrap_width` controls the approximate width before a label is
  split.
- `linear_label_max_lines = 2` limits labels to two text rows.
- `linear_label_lane_step` changes the gap between successive label lanes.
- `linear_label_offset` changes the initial gap above the gene line.
- `linear_label_allow_gene_line_crossing` allows labels to cross the line above
  when set to `TRUE`.

## Connector and text angles

With `label_text_angle = 0`, text stays horizontal and
`label_line_angle` controls the connector line. For example:

```r
ggplasmid(
  annotation = gbk_data,
  fasta = fasta_data,
  name = "pSGNDM-5",
  layout = "linear",
  plot_line_num = 4,
  label_line_angle = 45,
  label_text_angle = 0
)
```

`label_text_angle` accepts a numeric angle in degrees. A nonzero text angle
overrides the connector direction so the connector meets the rotated text
correctly. If the requested angle cannot place enough labels, the layout tests
horizontal and vertical fallback angles and retains the option that places the
most labels.

For a first stable layout, use `label_text_angle = 0` and four genome lines.

## Manual linear adjustments

Use `label_adjust()` or a data frame to move a selected label and its connector
together:

```r
adjustments <- data.frame(
  gene_id = "tetR",
  hjust = 0.20,
  vjust = 0.10
)

ggplasmid(
  annotation = gbk_data,
  fasta = fasta_data,
  name = "pSGNDM-5",
  layout = "linear",
  plot_line_num = 4,
  label_adjust = adjustments
)
```
