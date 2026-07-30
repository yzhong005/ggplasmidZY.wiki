# Circular maps

Circular maps are the default layout for plasmids and circular phage genomes.
The public pSGNDM-5 reference figure shows gene arrows, GC content, GC skew, a
bp ruler, category colors, and an external label layer.

## Reproduce the demo

```r
library(ggplasmidZY)

annotation <- read_plasmid_annotation(
  gbk = system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
)
fasta <- read_plasmid_fasta(
  system.file("extdata", "pSGNDM_5.fasta", package = "ggplasmidZY")
)

p_circular <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "circular",
  palette = "npg",
  label_exclude_categories = "Other functions",
  max_labels = 24,
  label_wrap_width = 16,
  label_text_size = 4.0,
  label_linewidth = 0.55,
  label_line_linetype = "solid",
  label_text_colour = "category",
  label_line_colour = "category",
  inner_radius = 0.30,
  legend_position = "right"
)

p_circular
```

![pSGNDM-5 circular map](images/pSGNDM-5-circular-ring-safe.png)

## Main circular controls

- `inner_radius` controls the size of the center hole. A smaller value leaves
  more room for the inner tracks and a larger value creates a more open center.
- `gc_skew_radius` and `gc_content_radius` set the ring positions.
- `gc_skew_height` and `gc_content_height` set track amplitude.
- `gc_content_linewidth` changes the visible GC-content line thickness.
- `label_anchor_radius` sets the starting distance of outside labels.
- `label_line_length` sets the radial connector length.
- `label_text_colour = "category"` colors label text by feature category.
- `label_line_colour = "category"` colors connector lines by category.
- `legend_position = "right"` gives the map more vertical room; use
  `legend_position = "bottom"` for a compact wide layout.

For more label-specific controls, see [Label control](Label-control).
For palettes, GC-track tuning, and output dimensions, see
[Styling](Styling).

## Changing the visual balance

This version puts stronger GC tracks farther from the center and gives the
content line more weight:

```r
p_circular_gc <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "circular",
  palette = "d3",
  max_labels = 20,
  label_wrap_width = 15,
  label_text_size = 3.5,
  gc_skew_radius = 0.82,
  gc_skew_height = 0.14,
  gc_content_radius = 0.70,
  gc_content_height = 0.06,
  gc_content_linewidth = 0.45,
  legend_position = "right"
)

p_circular_gc
```

![pSGNDM-5 circular map with adjusted GC tracks](images/pSGNDM-5-circular-d3-gc.png)

The same controls can also create a compact bottom-legend version. This
example changes the palette, label count, label size, inner radius, connector
style, and legend position together:

```r
p_circular_bottom <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "circular",
  palette = "lancet",
  label_exclude_categories = "Other functions",
  max_labels = 16,
  label_wrap_width = 14,
  label_text_size = 3.3,
  label_linewidth = 0.45,
  label_line_linetype = "dashed",
  label_text_colour = "category",
  label_line_colour = "grey70",
  inner_radius = 0.24,
  gc_skew_radius = 0.82,
  gc_content_radius = 0.70,
  gc_content_linewidth = 0.45,
  legend_position = "bottom",
  legend_columns = 3,
  gc_legend_columns = 3
)

p_circular_bottom
```

![pSGNDM-5 compact circular map with a bottom legend](images/pSGNDM-5-circular-lancet-bottom.png)

Keep the ring values inside the available plot area. When a plot feels
compressed, first reduce `inner_radius`, move the legend to the right, or save
the plot at a wider output size.

## Phage maps

Use the phage wrapper when the annotation categories follow a phage
classification scheme:

```r
plot_phage_map(
  gbk = "phage.gbk",
  layout = "circular",
  phage_topology = "linear"
)
```

`phage_topology = "linear"` adds a terminal boundary marker to a circular map;
it does not switch the map to the multi-line linear layout. Use
`layout = "linear"` for that layout.
