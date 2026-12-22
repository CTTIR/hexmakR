# Programmatic Usage

![hexmakR logo](figures/logo.svg)![hexmakR logo](figures/logo-dark.svg)

The Zenodo DOI `10.5281/zenodo.21889938` is reserved for `hexmakR` and
will resolve after publication.

[![R-CMD-check](https://github.com/CTTIR/hexmakR/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/CTTIR/hexmakR/actions/workflows/R-CMD-check.yaml)
[![pkgdown](https://github.com/CTTIR/hexmakR/actions/workflows/pkgdown.yaml/badge.svg)](https://cttir.github.io/hexmakR/)
[![Codecov test
coverage](https://codecov.io/gh/CTTIR/hexmakR/branch/main/graph/badge.svg)](https://app.codecov.io/gh/CTTIR/hexmakR?branch=main)
[![License:
MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Lifecycle:
experimental](https://img.shields.io/badge/lifecycle-experimental-orange.svg)](https://lifecycle.r-lib.org/articles/stages.html#experimental)

## Editable logo projects

In the current project API, a new project is initialised with a name and
a frame:

``` r

library(hexmakR)
design <- logo_design("My project", shape = "square")
design <- hex_add_part(design, "rectangle", x = .5, y = .6,
                       width = .3, height = .2)
design <- hex_edit_layer(design, "part_0001", fill = "#45B59A")
design <- hex_reuse_part(design, "phenoscapR")
hex_export(design, "my-project.svg")
hex_save_design(design, "my-project.json")
```

Use
[`hex_layers()`](https://cttir.github.io/hexmakR/reference/hex_layers.md)
to inspect IDs, roles and geometry.
[`hex_duplicate_part()`](https://cttir.github.io/hexmakR/reference/hex_duplicate_part.md)
retains an edited part’s current appearance;
[`hex_remove_part()`](https://cttir.github.io/hexmakR/reference/hex_duplicate_part.md)
deletes an added part or hides native geometry. JSON projects and
generated R recipes retain these edits. See
[`vignette("cttir-library")`](https://cttir.github.io/hexmakR/articles/cttir-library.md)
for complete examples.

`hex_import_art(design, "figure.png")` embeds a PNG/JPEG figure as one
part; `hex_import_art(design, "drawing.svg")` imports supported shapes
as separate vector parts. SVG curves become vector polylines. Source
files are no longer needed after import. Use `angle` in
[`hex_edit_layer()`](https://cttir.github.io/hexmakR/reference/hex_edit_layer.md)
for rotation,
[`hex_label_layer()`](https://cttir.github.io/hexmakR/reference/hex_label_layer.md)
for short labels, and
[`hex_groups()`](https://cttir.github.io/hexmakR/reference/hex_groups.md)/[`hex_group_layers()`](https://cttir.github.io/hexmakR/reference/hex_groups.md)
to organise items. Projects preserve these settings and have a 20 MiB
limit; uploads have a 10 MiB limit. See
[`?hex_import_art`](https://cttir.github.io/hexmakR/reference/hex_import_art.md)
for SVG feature limits.

The functions below remain the classic ggplot-based API, including
custom PNG/JPEG images, theme presets and font selection.

## Classic sticker parameters

``` r

library(hexmakR)

hex_sticker(
  name         = "mypackage",   # Package name (required)
  subtitle     = "subtitle",    # Shown below name
  url          = "r-pkg.org",   # Shown at bottom
  icon         = "atom",        # Built-in icon name
  icon_image   = NULL,          # Path to custom PNG/JPG (overrides icon)
  icon_size    = 1.0,           # Size multiplier (0.3 – 2.5)
  theme        = "stats",       # Theme name
  mode         = "dark",        # "dark" or "light"
  bg           = NULL,          # Override background (#RRGGBB)
  accent       = NULL,          # Override accent colour
  text_color   = NULL,          # Override text colour
  border_color = NULL,          # Override border colour
  sub_color    = NULL,          # Override subtitle/URL colour
  font_family  = "mono",        # Font shorthand or system font name
  font_bold    = TRUE,
  font_italic  = FALSE,
  font_size    = 12,            # Base font size in pt
  border_width = 2,             # Border width in mm
  inner_border = TRUE,          # Draw inner accent ring
  filename     = NULL,          # Auto-save if provided
  width        = 600,           # Export width in pixels
  dpi          = 300
)
```

![Dark hexagon sticker with a teal border, an atom icon, the name
mypackage, a subtitle and a
URL.](programmatic-usage_files/figure-html/all-params-1.png)

The function returns a **ggplot object**, so you can chain additional
ggplot2 layers:

``` r

library(ggplot2)

hex_sticker("mypackage") +
  annotate("text", x = 0.5, y = 0.3,
           label = "v0.1.0", color = "#CBD5E1", size = 3)
```

![Dark hexagon sticker named mypackage with the added light grey version
label v0.1.0 below the
name.](programmatic-usage_files/figure-html/ggplot-chain-1.png)

## Batch generation

Generate stickers for an entire list of packages:

``` r

packages <- list(
  list(name = "pkgA", icon = "atom",     theme = "stats"),
  list(name = "pkgB", icon = "dna",      theme = "genomics"),
  list(name = "pkgC", icon = "bar_chart", theme = "viz")
)

output_dir <- tempdir()

for (pkg in packages) {
  hex_sticker(
    name     = pkg$name,
    icon     = pkg$icon,
    theme    = pkg$theme,
    filename = file.path(output_dir, paste0(pkg$name, ".png"))
  )
}
```

## Integration with usethis / pkgdown

The conventional location for a package logo is `man/figures/logo.png`.
Both usethis and pkgdown automatically recognise the file at this
location.

``` r

# Inside your package directory:
hex_sticker(
  name     = "mypackage",
  subtitle = "Does something great",
  url      = "github.com/you/mypackage",
  icon     = "gear",
  theme    = "tech",
  filename = "man/figures/logo.png"
)
```

Then add to your README.md:

``` markdown
<img src="man/figures/logo.png" align="right" height="139" />
```

And to your `_pkgdown.yml`:

``` yaml
template:
  bootstrap: 5
navbar:
  title:
    image: man/figures/logo.png
    href: index.html
```

## Saving to PNG and SVG

``` r

s <- hex_sticker("mypackage", theme = "tidy")

# PNG (transparent background)
save_hex(s, "logo.png", width = 600, dpi = 300)
```

``` r

# SVG (requires svglite)
save_hex_svg(s, "logo.svg", width = 2)
```

## All available themes

The first nine themes are the CTTIR v5 families, the house standard.
Their colours come from the v5 design tokens through the same engine as
[`hex_design()`](https://cttir.github.io/hexmakR/reference/hex_design.md):
the tile face as background, the family rim as border, and the v5 ink
and muted text colours. The 19 generic themes follow. For complete v5
artwork with motifs and outlined names, use
[`hex_design()`](https://cttir.github.io/hexmakR/reference/hex_design.md).

``` r

hex_sticker("mypackage", icon = "microscope", theme = "spatial",
            font_family = "jetbrains_mono")
```

![Dark green hexagon sticker in the CTTIR v5 spatial theme with a
microscope icon and the name mypackage in JetBrains
Mono.](programmatic-usage_files/figure-html/v5-theme-1.png)

``` r

themes <- hexmakr_themes()
for (nm in names(themes)) {
  cat(nm, "—", themes[[nm]]$label, "\n")
}
#> spectral — Spectral imaging 
#> spatial — Spatial biology 
#> omics — Molecular data 
#> clinical — Clinical science 
#> methods — Learning & inference 
#> simulation — Systems & simulation 
#> evidence — Evidence & discovery 
#> platform — Research infrastructure 
#> brand — Science, connected 
#> stats — Statistics 
#> viz — Visualization 
#> bio — Bioinformatics 
#> medical — Medical/Clinical 
#> tech — Tech/Computing 
#> earth — Earth/Nature 
#> cran — CRAN 
#> bioc — Bioconductor 
#> tidy — Tidyverse 
#> genomics — Genomics 
#> proteo — Proteomics 
#> pharma — Pharma 
#> ocean — Ocean 
#> midnight — Midnight 
#> cyber — Cyber 
#> neon — Neon 
#> sunset — Sunset 
#> viridis — Viridis 
#> plasma — Plasma
```

## All available icons

``` r

icons <- hexmakr_icons()
for (cat_name in names(icons)) {
  icon_names <- names(icons[[cat_name]])
  cat(cat_name, "(", length(icon_names), "):", paste(icon_names, collapse = ", "), "\n")
}
#> science ( 5 ): atom, flask, microscope, molecule, magnet 
#> biology ( 6 ): dna, cell, brain, leaf, bacteria, tree 
#> stats ( 8 ): bar_chart, scatter, line_chart, bell_curve, pie, sigma, boxplot, network 
#> medical ( 6 ): stethoscope, heart, pulse, pill, cross, syringe 
#> tech ( 6 ): terminal, brackets, gear, database, hash, rlogo 
#> shapes ( 7 ): star, shield, diamond, hexagon, infinity, arrow_up, circle 
#> fun ( 8 ): rocket, lightning, fire, sparkle, crown, coffee, music, gamepad
```
