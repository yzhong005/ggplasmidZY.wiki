# Styling, colors, and GC tracks

`ggplasmidZY` returns a normal `ggplot` object. Plot geometry, feature colors,
label colors, GC-track height, and legend placement can all be changed through
arguments to `ggplasmid()`.

## Setup

```r
library(ggplasmidZY)

annotation <- read_plasmid_annotation(
  gbk = system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
)
fasta <- read_plasmid_fasta(
  system.file("extdata", "pSGNDM_5.fasta", package = "ggplasmidZY")
)
```

## Choose a palette

`palette` controls the colors assigned across all feature categories. The
available choices are:

```r
"default"  # ggplasmid's scheme-specific defaults
"npg"      # ggsci Nature Publishing Group palette
"aaas"     # ggsci AAAS palette
"lancet"   # ggsci Lancet palette
"jco"      # ggsci Journal of Clinical Oncology palette
"ucscgb"   # ggsci UCSC Genome Browser palette
"d3"       # ggsci D3 palette
"igv"      # ggsci IGV palette
```

For example, choose a named `ggsci` palette:

```r
ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  palette = "npg"
)
```

The `ggsci` package must be installed for the named `ggsci` palettes. GC
content and GC-skew colors remain fixed so those tracks keep their meaning.

## Category palettes

Use a built-in palette or provide selected category overrides:

```r
p <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  palette = "npg"
)

p + gene_highlight(
  "Antimicrobial resistance" = "#B2182B",
  "Replication" = "#2166AC"
)
```

`ggplasmid_colors()` returns the package's default category-to-color mapping.
It is useful for inspecting valid category names; users do not need to call it
to choose a palette.

```r
ggplasmid_colors("plasmid")
ggplasmid_colors("phage")
```

You can also supply a data frame:

```r
my_colors <- data.frame(
  category = c("Antimicrobial resistance", "Replication"),
  color = c("#B2182B", "#2166AC")
)

ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  gene_highlight = gene_highlight(my_colors)
)
```

## Label and arrow appearance

```r
ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  gene_border_linewidth = 0.35,     # gene arrow outline
  gene_arrow_head_fraction = 0.45,  # arrow-head size
  label_text_size = 3.4,            # label font size
  label_text_colour = "category",   # category or a fixed color
  label_line_colour = "grey70",     # leader line color
  label_line_linetype = "dashed",   # leader line style
  font_family = "sans"
)
```

## GC content and GC skew

GC tracks use the supplied FASTA sequence. For circular maps, radius controls
position around the center. For linear maps, height controls the vertical
amplitude of the tracks.

```r
p_linear_gc <- ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "linear",
  plot_line_num = 4,
  gc_skew_height = 0.28,       # taller positive/negative skew bars
  gc_content_height = 0.14,    # taller GC-content line
  gc_content_linewidth = 0.8,  # thicker content line
  gc_legend_columns = 1,
  legend_position = "right"
)

p_linear_gc
```

The compact defaults are useful when the map is crowded. Increase these values
when the GC tracks are difficult to see, as in the README linear figure.

For circular maps, the corresponding controls are:

```r
ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "circular",
  gc_skew_radius = 0.78,
  gc_skew_height = 0.10,
  gc_content_radius = 0.67,
  gc_content_height = 0.045,
  gc_content_linewidth = 0.28
)
```

## Legends and output space

Use a right-side legend for a wide linear map and a bottom legend for a compact
circular map:

```r
ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "linear",
  legend_position = "right",
  legend_columns = 1,
  gc_legend_columns = 1
)

ggplasmid(
  annotation = annotation,
  fasta = fasta,
  name = "pSGNDM-5",
  layout = "circular",
  legend_position = "bottom",
  legend_columns = 3,
  gc_legend_columns = 3
)
```

The output dimensions are chosen automatically by layout. For custom files,
use `output =` or save the returned plot with `ggsave()`:

```r
ggsave(
  "pSGNDM-5_linear.png",
  p_linear_gc,
  width = 20,
  height = 11,
  dpi = 180
)
```
