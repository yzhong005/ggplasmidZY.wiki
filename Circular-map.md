# Circular maps

The package includes a public pSGNDM-5 example plasmid:

```r
library(ggplasmidZY)

gbk_file <- system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
fasta_file <- system.file("extdata", "pSGNDM_5.fasta", package = "ggplasmidZY")

gbk_data <- read_gbk(gbk_file)
fasta_data <- read_fasta(fasta_file)

p <- ggplasmid(
  annotation = gbk_data,
  fasta = fasta_data,
  name = "pSGNDM-5",
  layout = "circular",
  label_exclude_categories = "Other functions",
  max_labels = Inf,
  label_wrap_width = 16,
  label_text_colour = "category",
  label_line_colour = "grey70",
  inner_radius = 0.30,
  legend_position = "right"
)

p
```

Important circular-map controls:

- `inner_radius` controls the size of the center hole.
- `gc_content_radius` and `gc_skew_radius` control the positions of the GC
  tracks.
- `label_text_colour = "category"` colors labels by feature category.
- `label_unknown = TRUE` includes labels for unknown or hypothetical genes.
- `max_labels` limits labels without removing gene arrows.
- `label_adjust()` provides a manual adjustment for a particularly crowded
  label.
- `legend_position = "right"` places legends beside the map; use
  `gc_legend_columns = 1` for a compact vertical GC legend.

The returned object is a normal `ggplot` object, so it can be extended with
additional themes, titles, and scales.
