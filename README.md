
<!-- README.md is generated from README.Rmd. Please edit that file -->

# forplotR <img src="inst/figures/forplotR_hex_sticker.png" align="right" alt="" width="120" />


`forplotR` streamlines field and post-field work with permanent forest
plot data. It reads [ForestPlots.net](https://forestplots.net/) field
sheets and Query Library exports, and spreadsheets of the Brazilian
[MONITORA](https://www.gov.br/icmbio/pt-br/assuntos/monitoramento/programa-monitora)
program, and turns them into interactive plot maps, collection-balance
reports, organized voucher image folders and herbarium label
spreadsheets.

## Installation

Download this anonymized repository as a ZIP archive (button at the top of the page), unzip it and install it from the unzipped folder:

``` r
# install.packages("remotes")
remotes::install_local("path/to/forplotR")
```

Saving HTML maps with `forplot_map()` uses [pandoc](https://pandoc.org/)
when available (bundled with RStudio). The `forplot_balance()` report is
a single HTML file that needs neither pandoc nor LaTeX; its PDF version
is printed with Chrome, Chromium or Edge when one of them is installed.

## Main functions

| Function | What it does |
|----|----|
| `forplot_map()` | Interactive HTML map of tagged trees, with voucher photos and filters for taxonomy and collection status |
| `forplot_balance()` | Plot- and subplot-level collection-balance maps, field report (HTML, printable to PDF), species checklist and Excel summary |
| `forplot_vouchers()` | Creates and updates voucher image folders organized by family and species |
| `forplot_sheets()` | Fills a herbarium label spreadsheet (JABOT, BRAHMS or custom) from field data |
| `forplot_crossdet()` | Cross-checks field determinations against a JABOT herbarium Darwin Core Archive |

All functions accept `input_type = "field_sheet"`, `"field_sheet_ti"`,
`"fp_query_sheet"` or `"monitora"` (`forplot_sheets()` uses
`"forestplots"` or `"monitora"`). Output is written to `dir`; when `dir`
is not supplied, files go to a temporary directory that is removed when
the R session ends.

## Quick start

The package ships two example datasets: `RUS01`, a ForestPlots.net field
sheet of a 1-ha Atlantic Forest plot, and `TUM`, MONITORA data from the
Parque Nacional Montanhas do Tumucumaque.

``` r
library(forplotR)

fp <- file.path(tempdir(), "RUS01.xlsx")
openxlsx::write.xlsx(RUS01, fp)
out <- "forplotR_output"   # your output folder

# 1. Voucher image folders, organized by family and species
forplot_vouchers(fp, output_dir = file.path(out, "voucher_imgs"))

# 2. Interactive map. Corners in order: (0,0), (0,length), (width,0), (width,length)
corners <- data.frame(
  Latitude  = c(-19.9000, -19.9009, -19.9000, -19.9009),
  Longitude = c(-40.5500, -40.5500, -40.5490, -40.5490)
)
forplot_map(fp, vertex_coords = corners,
            voucher_imgs = file.path(out, "voucher_imgs"), dir = out)

# 3. Collection-balance report and Excel summary
forplot_balance(fp, plot_size = 1, subplot_size = 10, render_pdf = FALSE, dir = out)

# 4. Herbarium label spreadsheet from an empty JABOT template
forplot_sheets(fp, herb_file_path = "jabot_template.xlsx",
               majorarea = "ES", minorarea = "Santa Teresa",
               collector = "A. Collector", lat = -19.9, long = -40.55,
               dir = out)
```

`forplot_sheets()` translates RAINFOR field codes (tree condition, light
exposure) into standardized, multilingual (`language = "en"`, `"pt"` or
`"es"`) herbarium notes and merges them with free-text field notes:

```
Tree, 24.83cm DBH, with peeling bark, small buttress roots, bark with tiny
reddish plates, crown completely exposed to vertical and lateral light in a
45 degree curve. Individual #3 in the subplot 1, x = 1.5m, y = 2.5m.
```

A complete worked example is in the vignette:

``` r
vignette("forplotR")
```

## Authors

The authors are omitted in this copy for double-anonymous peer review.

## Citation

``` r
citation("forplotR")
```
