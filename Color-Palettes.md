Allmost all of BactMAP's plotting functions use the [viridis color scale](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html) for heatmaps. In addition, the createPlotlist() function also recognizes a set of palettes inspired by the [CUD colorblind-friendly palettes](http://jfly.iam.u-tokyo.ac.jp/color/). How to view these palettes or add one palette manually is shown below. For discrete color scales, it is often possible to define your own colors in BactMAP's plotting functions. 

# Discrete color scales


# Modify and view createPlotlist() palettes 

*Manually add a heatmap palette and view the currently loaded palettes.*

## Description

`addPalette()`: function to manually add a colorpalette for heatmaps to
the six heatmap palettes existing inside bactMAP. Use
`showCurrentPalettes()` to print mockup-heatmap plots with the six
default palettes and - if appliccable - the added
palettes.

## Usage

``` r
addPalette(palList = list("colorhex1", "colorhex2", "colorhex3")), palName = "YourPalette")

showCurrentPalettes()
```

## Arguments

  - **palList** a list consisting of 3 hex color codes (character
    strings, for instance “\#FFFFFF” or “\#DD0088”) or color names known
    by R (for instance “red” or “violet”). Optional; if argument is not
    used, the function will ask for the colors seperately while running.

  - **palName**  
    a character string defining the name of the added colorpalette.
    Optional, if argument not used, the function will ask for the
    palette name.

## Value

`addPalette()` and `showCurrentPalettes()` will print heatmap plots
using the color palettes loaded into shinyspots. `addPalette()` also
adds the manually entered color palette to the list of color palettes
loaded into the bactMAP environment during the R session.

## Author(s)

Renske van Raaphorst

## References

The default color palettes are chosen based on the Color Universal
Design (CUD, Masataka Okabe & Kei Ito):
<http://jfly.iam.u-tokyo.ac.jp/color/>

## See Also

For more information and vast choice of good color palettes for plots,
check <http://colorbrewer2.org>

For a comprehensive list of R color names, check
<http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf>

## Examples

``` r
##Check the color palettes 
showCurrentPalettes()

##Pick three colors you like and put them in a list - in the order of lowest value - midpoint - highest value
listofcolors <- list("orangered", "darkseagreen", "burlywood1")

##Add to the color palettes for createPlotlist()
addPalette(listofcolors, "MyBeautifulPalette")
```
