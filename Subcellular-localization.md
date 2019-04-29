Subcellular localization
================

## createPlotlist

*Function to create descriptive plots of spot localization per group of
cells*

### Description

createPlotlist() is a plotting function which combines detected
fluorescent spot localization with mesh outline information to plot
demographs, projections, histograms and a data summary in one go. These
functions are all combined because they need similar data preparation.
The idea is that after using this function, you have a good overview of
the localization of your protein inside the cells. Sometimes this
analysis can be enough to show where a protein localizes, but in other
cases (when proteins are very mobile or localize heterogeneously, for
instance), this may rather serve as a starting point for more detailed
analysis. Therefore, the data generated to make these plots is also
returned by the function.

### Usage

``` r
createplotlist <- function(spotdata,
                            meshdata
                            groups=4,
                            colorpalette="GreenYellow",
                            mag="No_PixelCorrection",
                            AllPlot=T,
                            Xm="X",
                            Ym="Y",
                            viridis=FALSE)
```

### Arguments

| Argument       | Description                                                                                                                                                                                                                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `spotdata`     | Data frame containing -at least- column with spot x-localizations (`x`), y-localizations (`y`) and frame number (`frame`). When the variable `meshdata` is not given, additional required columns are `cell ID`, relative x-localization (`l` or `Lmid`) and relative y-localization (`d` or `Dum`).    |
| `meshdata`     | Data frame containing -at least- the x and y coordinates of the cell meshes (`X` and `Y` unless indicated otherwise), the maximum cell width `max.width`, maximum cell length `max.length`, `cell ID` and `frame`. Optional.                                                                            |
| `groups`       | Number of groups the data will be divided in. Default = `4`.                                                                                                                                                                                                                                            |
| `colorpalette` | Color palette the heatmap plots will be plotted in. Default is `"GreenYellow"`. Check which palettes are loaded by [`showColorPalletes()`](Color-Palettes) and add your own palette using [addPallete()](Color-Palettes).                                                                               |
| `mag`          | The name of the conversion factor for pixel to micrometer. Default is `"No_PixelCorrection"` which is `1`. Check `getPixels2um()` for the loaded conversionfactors and use `addPixels2um("ConversionName", conversionfactor)` to add a conversion factor to the list.                                   |
| `AllPlot`      | When `TRUE`, the output x/y plots will have sideplots with histograms of the spot localization. When `FALSE`, only the x/y plots will be plotted.                                                                                                                                                       |
| `Xm` and `Ym`  | By default, the column names of the x/y coordinates in the MESH data frames are `"X"` and `"Y"`. When this is not the case, one can tell the function by using `Xm` and `Ym`. Enter a character string with the name of the x-coordinate column for Xm, and the name of the y-coordinate column for Ym. |
| `viridis`      | when `viridis==TRUE`, the colorpalette needs to be one of the [viridis color palettes](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html) (“A”, “B”, “C”, “D”, “E”, “magma”, “cividis”, “viridis”, “plasma” or “inferno”).                                                |

### Value

A list consisting of the following
items:

| Value           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$lengthplot`   | Heatmap histogram plot of the length-axis localizations of the spots ordered by the length of the cell.                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `$widthplot`    | Heatmap histogram plot of the width-axis localizations of the spots ordered by the length of the cell.                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `$qplots`       | If the outlines of the cell are not added to the function (dataframe MESH not indicated), the output will be a list of plots of length inp, with relative x/y coordinates of the spots plotted as a density function. The data is grouped by the variable bycol, which is length by default.If the outlines of the cells are added to the function (dataframe MESH indicated), the average cell outline of each group will be overlayed on top of each plot. If AllPlot==TRUE, histograms of the x and y coordinates of the spots will be added as sideplots. |
| `$plottotal`    | Relative x/y coordinates of all spots with average cell outline overlayed. If AllPlot==TRUE, the x/y coordinates will be plotted as histograms on the x and y axis of the plot.                                                                                                                                                                                                                                                                                                                                                                               |
| `$histograms`   | 1D density plots of the spot localization on the length axis of the cells, grouped by bycol in the amount of groups defined by groups.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `$spotdata`     | data frame containing the groups, relative x/y localizations of the spots and cell length/width                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `$meshdata`     | if MESH is included, the function returns a dataframe including the rotated meshes and groups.                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `$data_summary` | a character vector, or when groups\>1, a list of character vectors summarizing the most important data features of each size group and the full dataset.                                                                                                                                                                                                                                                                                                                                                                                                      |

### Note

This function is meant to give an overview of the data. It is possible
to modify each individual plot using ggplot commands or convert it to a
plotly object using
[ggplotly](https://www.rdocumentation.org/packages/plotly/versions/4.8.0/topics/ggplotly).
Check the [tutorial on localization
plotting](Plotting-spots-using-createPlotlist\(\)) for examples.

### References

These plotting functions were developed for:

  - [Renske van Raaphorst, Morten Kjos and Jan-Willem Veening.
    “Chromosome segregation drives division site selection in
    Streptococcus pneumoniae.” Proceedings of the National Academy of
    Sciences 114.29 (2017):
    E5959-E5968.](\(https://www.pnas.org/content/early/2017/06/30/1620608114\))

### Examples

``` r
##use data from example dataset
library(bactMAP)
##1. detected peaks:
SMC_peaks <- system.file("extdata", "SMC_peaks.txt", package = "bactMAP")
SMC_extrP <- extr_ISBatch(SMC_peaks)

##2. mesh outlines:
SMC_morph <- system.file("extdata", "SMC_mesh.MAT", package="bactMAP")
SMC_mesh <- extr_Morphometrics(SMC_morph)


##create list of plots, ordered by length, grouped in 6 groups.
GFPlist <- createPlotlist(SMC_extrP$spotframe, SMC_mesh$mesh, groups=6,  colorpalette="GreenYellow", AllPlot=T)
```

    ## Did not find cell data in spot dataset. Running spotsInBox to connect spots to meshes...

    ## Calculating mean cell outlines..

    ## Finished calculating mean cell outlines

    ## Coordinate system already present. Adding new coordinate system, which will replace the existing one.
    ## Coordinate system already present. Adding new coordinate system, which will replace the existing one.
    ## Coordinate system already present. Adding new coordinate system, which will replace the existing one.
    ## Coordinate system already present. Adding new coordinate system, which will replace the existing one.
    ## Coordinate system already present. Adding new coordinate system, which will replace the existing one.
    ## Coordinate system already present. Adding new coordinate system, which will replace the existing one.

    ## Warning: Removed 1472 rows containing non-finite values (stat_density2d).

    ## Warning: Removed 1472 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1472 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1472 rows containing non-finite values (stat_bin).

    ## Warning: Removed 1401 rows containing non-finite values (stat_density2d).

    ## Warning: Removed 1401 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1401 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1401 rows containing non-finite values (stat_bin).

    ## Warning: Removed 1365 rows containing non-finite values (stat_density2d).

    ## Warning: Removed 1365 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1365 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1365 rows containing non-finite values (stat_bin).

    ## Warning: Removed 1357 rows containing non-finite values (stat_density2d).

    ## Warning: Removed 1357 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1357 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1357 rows containing non-finite values (stat_bin).

    ## Warning: Removed 1225 rows containing non-finite values (stat_density2d).

    ## Warning: Removed 1225 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1225 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1225 rows containing non-finite values (stat_bin).

    ## Warning: Removed 1218 rows containing non-finite values (stat_density2d).

    ## Warning: Removed 1218 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1218 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 1218 rows containing non-finite values (stat_bin).

    ## Warning: Removed 8038 rows containing non-finite values (stat_density2d).

    ## Warning: Removed 8038 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 8038 rows containing non-finite values (stat_bin).
    
    ## Warning: Removed 8038 rows containing non-finite values (stat_bin).

    ## Done plotting.

``` r
#have a look at the "plottotal" plot
plot(GFPlist$plottotal)
```

![](Subcellular-localization_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

``` r
#see summary:
GFPlist$data_summary
```

    ## $Group_1
    ## $Group_1$Total_amount_of_cells
    ## [1] 1542
    ## 
    ## $Group_1$Spot_distance_from_midcell_length_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -9.4595 -2.1479  0.6088  0.3088  2.8929  9.4375    1472 
    ## 
    ## $Group_1$Spot_distance_from_midcell_width_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -6.9193 -2.7910 -0.7638 -0.5414  1.5569  7.2999    1472 
    ## 
    ## $Group_1$Cell_length
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   9.761  16.097  17.204  17.010  18.474  19.320    1472 
    ## 
    ## $Group_1$Cell_width
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   6.647  13.855  15.069  14.373  15.705  17.857    1472 
    ## 
    ## $Group_1$Distribution_spots_per_cell
    ##    0    1    2    3    4 
    ## 1472   59    7    3    1 
    ## 
    ## 
    ## $Group_2
    ## $Group_2$Total_amount_of_cells
    ## [1] 1535
    ## 
    ## $Group_2$Spot_distance_from_midcell_length_axis
    ##     Min.  1st Qu.   Median     Mean  3rd Qu.     Max.     NA's 
    ## -10.3012  -3.8606   0.4054   0.5350   5.2848  10.7055     1401 
    ## 
    ## $Group_2$Spot_distance_from_midcell_width_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -7.6236 -3.4691 -1.0756 -0.7524  1.4620  7.9119    1401 
    ## 
    ## $Group_2$Cell_length
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   19.36   20.39   21.03   21.03   21.79   22.56    1401 
    ## 
    ## $Group_2$Cell_width
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   6.218  15.175  15.695  15.935  16.539  20.225    1401 
    ## 
    ## $Group_2$Distribution_spots_per_cell
    ##    0    1    2    3    4    5 
    ## 1401  118   13    1    1    1 
    ## 
    ## 
    ## $Group_3
    ## $Group_3$Total_amount_of_cells
    ## [1] 1518
    ## 
    ## $Group_3$Spot_distance_from_midcell_length_axis
    ##     Min.  1st Qu.   Median     Mean  3rd Qu.     Max.     NA's 
    ## -12.3748  -4.4813   0.4912   0.7362   6.0081  11.6765     1365 
    ## 
    ## $Group_3$Spot_distance_from_midcell_width_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -8.6476 -3.5014 -0.8304 -0.5449  2.4447  8.6533    1365 
    ## 
    ## $Group_3$Cell_length
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   22.56   23.28   24.00   23.97   24.70   25.28    1365 
    ## 
    ## $Group_3$Cell_width
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   14.16   15.35   15.94   16.13   16.64   21.38    1365 
    ## 
    ## $Group_3$Distribution_spots_per_cell
    ##    0    1    2    3    4    6 
    ## 1365  125   22    2    3    1 
    ## 
    ## 
    ## $Group_4
    ## $Group_4$Total_amount_of_cells
    ## [1] 1508
    ## 
    ## $Group_4$Spot_distance_from_midcell_length_axis
    ##     Min.  1st Qu.   Median     Mean  3rd Qu.     Max.     NA's 
    ## -13.9484  -4.4043   0.5324   0.9191   7.3478  12.0084     1357 
    ## 
    ## $Group_4$Spot_distance_from_midcell_width_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -7.6110 -3.1408 -0.2247 -0.2577  2.2670  7.4536    1357 
    ## 
    ## $Group_4$Cell_length
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   25.31   26.12   26.75   26.87   27.78   28.52    1357 
    ## 
    ## $Group_4$Cell_width
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   14.07   15.46   15.99   16.20   16.73   20.18    1357 
    ## 
    ## $Group_4$Distribution_spots_per_cell
    ##    0    1    2    3    4 
    ## 1357  113   30    5    3 
    ## 
    ## 
    ## $Group_5
    ## $Group_5$Total_amount_of_cells
    ## [1] 1456
    ## 
    ## $Group_5$Spot_distance_from_midcell_length_axis
    ##     Min.  1st Qu.   Median     Mean  3rd Qu.     Max.     NA's 
    ## -14.0512  -6.1080  -0.0574   0.8370   8.4747  15.4122     1225 
    ## 
    ## $Group_5$Spot_distance_from_midcell_width_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -8.3041 -3.2241 -0.6227 -0.4899  1.9244  8.0767    1225 
    ## 
    ## $Group_5$Cell_length
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   28.56   29.27   30.29   30.47   31.67   32.94    1225 
    ## 
    ## $Group_5$Cell_width
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   13.10   15.25   15.79   16.01   16.41   23.87    1225 
    ## 
    ## $Group_5$Distribution_spots_per_cell
    ##    0    1    2    3    4    5 
    ## 1225  162   46   16    5    2 
    ## 
    ## 
    ## $Group_6
    ## $Group_6$Total_amount_of_cells
    ## [1] 1451
    ## 
    ## $Group_6$Spot_distance_from_midcell_length_axis
    ##     Min.  1st Qu.   Median     Mean  3rd Qu.     Max.     NA's 
    ## -20.2835  -8.5181  -2.3209  -0.4812   8.8586  18.8576     1218 
    ## 
    ## $Group_6$Spot_distance_from_midcell_width_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -9.3215 -3.9276 -1.1387 -0.8861  2.0780  7.2465    1218 
    ## 
    ## $Group_6$Cell_length
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   32.97   34.42   36.27   37.32   39.03   61.47    1218 
    ## 
    ## $Group_6$Cell_width
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   13.84   15.57   16.10   16.49   16.90   22.80    1218 
    ## 
    ## $Group_6$Distribution_spots_per_cell
    ##    0    1    2    3    4    5 
    ## 1218  163   42   22    3    3 
    ## 
    ## 
    ## $Full_dataset
    ## $Full_dataset$Total_amount_of_cells
    ## [1] 9010
    ## 
    ## $Full_dataset$Spot_distance_from_midcell_length_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ## -20.283  -5.714  -0.119   0.421   6.916  18.858    8038 
    ## 
    ## $Full_dataset$Spot_distance_from_midcell_width_axis
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##  -9.322  -3.409  -0.787  -0.600   2.080   8.653    8038 
    ## 
    ## $Full_dataset$Cell_length
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   9.761  23.280  28.064  28.260  32.719  61.471    8038 
    ## 
    ## $Full_dataset$Cell_width
    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
    ##   6.218  15.291  15.851  16.047  16.578  23.873    8038 
    ## 
    ## $Full_dataset$Distribution_spots_per_cell
    ##    0    1    2    3    4    5    6 
    ## 8038  740  160   49   16    6    1
