# Linear maps

Use `layout = "linear"` to draw the genome across a user-defined number of
lines. `plot_line_num` is the most direct way to set the number of lines. The
package includes two four-line pSGNDM-5 demos: one with the default vertical
connector direction and one with diagonal connectors.

```r
library(ggplasmidZY)

gbk_file <- system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
gbk_data <- read_plasmid_annotation(gbk = gbk_file)

# Demo 1: default vertical connector direction (90 degrees).
p_linear <- ggplasmid(
  annotation = gbk_data,
  name = "pSGNDM-5",
  layout = "linear",
  palette = "npg",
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
  label_text_colour = "black",
  label_line_colour = "grey70",
  legend_position = "right"
)

p_linear
```

![pSGNDM-5 four-line linear map with default connector direction](images/pSGNDM-5-linear-default-safe.png)

```r
# Demo 2: diagonal connector lines at 45 degrees.
p_linear_45 <- ggplasmid(
  annotation = gbk_data,
  name = "pSGNDM-5",
  layout = "linear",
  palette = "aaas",
  plot_line_num = 4,
  max_labels = 36,
  linear_label_wrap_width = 18,
  linear_label_max_lines = 2,
  linear_row_spacing = 4.0,
  linear_label_allow_gene_line_crossing = FALSE,
  label_line_angle = 45,
  label_text_angle = 0,
  label_text_size = 3.4,
  gc_skew_height = 0.28,
  gc_content_height = 0.14,
  gc_content_linewidth = 0.8,
  gc_legend_columns = 1,
  label_text_colour = "black",
  label_line_colour = "grey70",
  legend_position = "right"
)

p_linear_45
```

![pSGNDM-5 four-line linear map with 45-degree connectors](images/pSGNDM-5-linear-aaas-45.png)

## Compare and tune

The two figures use the same genome, four-line layout, and GC-track settings.
The second example also changes the palette and label size so the visual effect
of those controls is visible:

- The first demo omits `label_line_angle`, so the default vertical direction is
  used.
- The second demo uses `palette = "aaas"`, `label_text_size = 3.4`, and
  `label_line_angle = 45`, producing diagonal connectors while
  `label_text_angle = 0` keeps the text horizontal.
- `gc_skew_height = 0.28` and `gc_content_height = 0.14` make the GC tracks
  easier to see than the compact defaults. `gc_content_linewidth = 0.8` makes
  the content line thicker.

The most useful layout changes are:

```r
p_linear_tuned <- ggplasmid(
  annotation = gbk_data,
  name = "pSGNDM-5",
  layout = "linear",
  palette = "jco",
  plot_line_num = 5,                    # more genome lines
  max_labels = 48,                      # allow more labels
  linear_label_wrap_width = 14,         # shorter label lines
  linear_label_max_lines = 2,           # keep labels to two rows
  linear_row_spacing = 3.4,             # smaller gap between genome lines
  linear_label_lane_step = 0.35,        # smaller gap between pushed labels
  linear_label_offset = 0.04,           # start labels closer to genes
  linear_label_allow_gene_line_crossing = FALSE,
  label_line_angle = 45,
  label_text_angle = 0,
  label_text_size = 3.2,
  gc_skew_height = 0.22,
  gc_content_height = 0.10,
  gc_content_linewidth = 0.7,
  label_text_colour = "black",
  label_line_colour = "grey70",
  legend_position = "bottom",
  legend_columns = 4,
  gc_legend_columns = 4
)

p_linear_tuned
```

![pSGNDM-5 five-line linear map with a bottom legend](images/pSGNDM-5-linear-jco-five-line.png)

Use `plasmid_data(p_linear_tuned)$linear_label_summary` to see how many labels
were placed and which labels were omitted. `label_adjust()` can then move one
selected label manually without changing the rest of the layout.

## Labels on both sides

Set `linear_label_side = "both"` to let each genome line receive labels above
and below its gene arrows. The label search remains local to each genome line,
so labels from different genome lines are not treated as one shared vertical
lane. The following example also shows a 1-based sequence window; features and
the GenBank `ORIGIN` sequence are clipped and rebased to that window before
the GC tracks are calculated.

```r
p_linear_both <- ggplasmid(
  gbk = gbk_file,
  name = "pSGNDM-5",
  layout = "linear",
  region_start = 1300,
  region_end = 16890,
  palette = "lancet",
  plot_line_num = 2,
  linear_label_side = "both",
  linear_label_wrap_width = 18,
  linear_label_max_lines = 2,
  linear_row_spacing = 4,
  label_text_size = 4.2,
  gc_skew_height = 0.24,
  gc_content_height = 0.12,
  gc_content_linewidth = 0.8,
  gc_legend_columns = 1,
  legend_position = "right"
)

p_linear_both
```

![pSGNDM-5 two-sided regional linear map](images/pSGNDM-5-linear-both-lancet-region.png)

Use `plasmid_data(p_linear_both)$linear_label_summary` to inspect the number
of labels placed on the top and bottom sides, along with any omitted labels.

## Label placement

Linear labels are tested row by row from left to right. Every label first tries
the closest available position beside its gene. If that position overlaps an
earlier label, the algorithm tries compact outer lanes. Labels are kept below
the genome line and GC tracks above when
`linear_label_allow_gene_line_crossing = FALSE`.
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
  name = "pSGNDM-5",
  layout = "linear",
  plot_line_num = 4,
  label_adjust = adjustments
)
```

For label filtering, wrapping, manual movement, and omitted-label diagnostics,
see [Label control](Label-control). For GC-track thickness, colors, legends,
fonts, and output dimensions, see [Styling](Styling).
