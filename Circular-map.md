# Circular maps

Circular maps are the default layout for plasmids and circular phage genomes.
The examples below use the public pSGNDM-5 GenBank file, whose `ORIGIN`
sequence is read together with its feature annotation.

## Setup

```r
library(ggplasmidZY)

annotation <- read_plasmid_annotation(
  gbk = system.file("extdata", "pSGNDM_5.gbk", package = "ggplasmidZY")
)
```

## Demo 1: category-colored labels and solid connectors

This is a label-rich circular layout. It uses the `jco` palette, keeps labels
outside the ring, colors label text by category, and uses solid light-gray
leader lines. The legend is placed above the map in a compact five-column
layout with larger color keys. The sample ID is larger, dark gray, and set in
a serif font; the arrows remain visible even when a category is excluded from
the label layer.

```r
p_circular_main <- ggplasmid(
  annotation = annotation,                    # features and sequence
  name = "pSGNDM-5",                          # plot name
  layout = "circular",                        # circular map
  palette = "jco",                            # ggsci palette for feature categories
  label_exclude_categories = "Other functions", # hide these labels only
  max_labels = 48,                             # show about 50 selected labels
  label_wrap_width = 18,                       # wrap long labels before overlap testing
  label_text_size = 3.5,                       # readable label size
  label_linewidth = 0.30,                      # thinner leader lines
  label_line_linetype = "solid",               # solid leaders for contrast
  label_text_colour = "category",              # category-colored label text
  label_line_colour = "grey75",                # lighter-gray leader lines
  inner_radius = 0.30,                          # center-hole size
  label_anchor_radius = 1.04,                  # keep text close to the gene ring
  label_lane_step = 0.012,                      # compact radial label layers
  label_line_length = 0.04,                    # short initial connector
  center_text_size = 5.6,                       # larger sample ID
  center_text_colour = "grey30",                # dark-gray sample ID
  font_family = "serif",                        # serif text throughout
  legend_position = "top",                     # place legends above the map
  legend_columns = 5,                           # compact feature legend
  gc_legend_columns = 3                         # compact GC legend
)

p_circular_main <- p_circular_main +
  ggplot2::guides(
    fill = ggplot2::guide_legend(
      order = 2, ncol = 5, byrow = TRUE,
      keyheight = grid::unit(0.46, "cm"),
      keywidth = grid::unit(0.62, "cm")
    ),
    colour = ggplot2::guide_legend(
      order = 1, ncol = 3, byrow = TRUE,
      keyheight = grid::unit(0.46, "cm"),
      keywidth = grid::unit(0.82, "cm")
    )
  )

p_circular_main
```

![pSGNDM-5 circular map with JCO colors](images/pSGNDM-5-circular-jco-labels.png)

The selected palette changes feature-arrow colors. `label_text_colour =
"category"` applies the same category colors to label text, while
`label_line_colour` controls the leader lines independently.

## Demo 2: category-colored dashed labels

This version uses the `observable` palette, category-colored label text, and
category-colored dashed leader lines. It moves the GC-skew track outward and
the GC-content track inward, then increases both track amplitudes so the
difference is easy to see while showing a fuller, controlled set of labels.

```r
p_circular_gc <- ggplasmid(
  annotation = annotation,                    # features and sequence
  name = "pSGNDM-5",                          # plot name
  layout = "circular",                        # circular map
  palette = "observable",                     # a different ggsci palette
  max_labels = 55,                             # show a fuller set of labels
  label_wrap_width = 18,                       # shorter label lines
  label_text_size = 3.5,                       # slightly smaller labels
  label_line_linetype = "dashed",              # dashed connectors
  label_text_colour = "category",              # category-colored label text
  label_line_colour = "category",              # category-colored leader lines
  label_anchor_radius = 1.04,                  # keep text close to the gene ring
  label_lane_step = 0.012,                      # compact radial label layers
  gc_skew_radius = 0.88,                        # move GC skew outward
  gc_skew_height = 0.18,                        # emphasize skew amplitude
  gc_content_radius = 0.60,                     # move GC content inward
  gc_content_height = 0.08,                     # moderate content amplitude
  gc_content_linewidth = 0.60,                  # strengthen content line
  legend_position = "right"                    # keep the map vertically open
)

p_circular_gc
```

![pSGNDM-5 circular map with observable colors and colored dashed labels](images/pSGNDM-5-circular-observable-gc.png)

`gc_skew_radius`, `gc_content_radius`, and the corresponding height settings
change the ring position and track amplitude without changing the sequence or
feature coordinates.

## Demo 3: map with an upper-left legend

This version uses `npg`, a smaller center hole, black label text, and a
one-column legend anchored at the upper-left above the map so it cannot cover
the ring. It shows about 50 labels while keeping the legend close to the map.

```r
p_circular_bottom <- ggplasmid(
  annotation = annotation,                    # features and sequence
  name = "pSGNDM-5",                          # plot name
  layout = "circular",                        # circular map
  palette = "npg",                            # a third palette
  max_labels = 48,                             # show about 50 selected labels
  label_wrap_width = 18,                       # short wrapped labels
  label_text_size = 3.3,                       # compact text
  label_linewidth = 0.45,                      # compact leader lines
  label_line_linetype = "dashed",              # dashed leader lines
  label_text_colour = "black",                 # fixed black label text
  label_line_colour = "grey70",                # light-gray leaders
  label_anchor_radius = 1.04,                  # keep text close to the gene ring
  label_lane_step = 0.012,                      # compact radial label layers
  inner_radius = 0.24,                          # smaller center hole
  gc_skew_radius = 0.82,                        # move skew outward
  gc_content_radius = 0.70,                     # move content outward
  gc_content_height = 0.07,                     # balanced GC-content track
  gc_content_linewidth = 0.55,                  # balanced content line
  legend_position = "left_top",                # top-left legend above the map
  legend_columns = 1,                           # one-column feature legend
  gc_legend_columns = 1                         # one-column GC legend
)

align_legend_right <- function(plot) {
  plot <- plot + ggplot2::theme(legend.box.just = "right")
  grob <- ggplot2::ggplotGrob(plot)
  guide_index <- which(grob$layout$name == "guide-box-top")
  guide_box <- grob$grobs[[guide_index[[1L]]]]
  guide_ids <- which(vapply(guide_box$grobs, inherits, logical(1), "gtable"))
  widths_cm <- vapply(
    guide_ids,
    function(i) grid::convertWidth(
      sum(guide_box$grobs[[i]]$widths), "cm", valueOnly = TRUE
    ),
    numeric(1)
  )
  max_width <- max(widths_cm)
  for (i in guide_ids) {
    padding <- max_width - widths_cm[[which(guide_ids == i)]]
    if (padding > 0) {
      guide_box$grobs[[i]] <- gtable::gtable_add_cols(
        guide_box$grobs[[i]], grid::unit(padding, "cm"), pos = 0
      )
    }
  }
  grob$grobs[[guide_index[[1L]]]] <- guide_box
  grob
}

p_circular_bottom <- align_legend_right(p_circular_bottom)

p_circular_bottom
```

![pSGNDM-5 compact circular map with an upper-left legend](images/pSGNDM-5-circular-npg-top-left.png)

The circular controls that most affect space are `inner_radius`,
`label_anchor_radius`, `label_line_length`, and `legend_position`. Move the
legend to the right when a bottom legend makes the map too tall.
For a stacked upper-left legend, `align_legend_right()` right-justifies the
guide boxes and pads the narrower GC guide so its right edge matches the
category legend; it does not change the map or label placement.

## Main circular controls

- `inner_radius` controls the size of the center hole.
- `gc_skew_radius` and `gc_content_radius` set the GC-track positions.
- `gc_skew_height` and `gc_content_height` set track amplitude.
- `gc_content_linewidth` changes the visible GC-content line thickness.
- `label_anchor_radius` sets the starting distance of outside labels.
- `label_line_length` sets the radial connector length.
- `label_lane_step` controls the spacing between successive outside label
  layers; smaller values keep dense labels closer together.
- `label_text_colour` accepts a fixed R color, `"category"`, or a column
  containing valid R colors.
- `label_line_colour` accepts a fixed R color or a column containing valid R
  colors.
- Side and corner legends default to one column. Top and bottom legends
  default to three feature columns, while the GC legend uses three columns so
  its three entries stay on one row. Set `legend_columns` or
  `gc_legend_columns` explicitly to change this layout.
- `legend_position = "right"` gives the map more vertical room;
  `legend_position = "bottom"` gives a compact wide layout;
  `legend_position = "top"` places the legends above the map; and
  `legend_position = "left_top"` anchors the legend at the upper-left above
  the map. The other corner positions are `"right_top"`, `"left_bottom"`,
  and `"right_bottom"`; they also keep the legend outside the map.

For detailed label selection and manual movement, see [Label control](Label-control).
For all supported palettes, GC-track styling, and output dimensions, see
[Styling](Styling).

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
