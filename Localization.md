**In this tutorial, I will show you how to use `bactMAP` to get a quick,
global view of the localization of intercellular proteins.**

-----

## Install BactMAP

If you didn’t already, install BactMAP from my github page using the R
package
[`devtools`](https://www.rdocumentation.org/packages/devtools/versions/1.13.6/topics/install_github)
as shown below. Note that, if you’re new to `devtools`, R might ask you
to install some other packages as well before you can install it.

    #if you don't have devtools yet, run the following line:
    #install.packages("devtools")

As soon as `devtools` is working, install my R package using the
following line of code:

    devtools::install_github("vrrenske/bactmap")
    library(bactMAP)

BactMAP requires a few packages, it will ask to install these as well.
For specific functions, some other packages are necessary. This will be
prompted when you use these specific functions.

## Data Import

In this tutorial, we will recreate figure 3 from our preprint on bactMAP
(link will follow). For this, we use data generated with
[`Morphometrics`](https://simtk.org/projects/morphometrics),
[`ObjectJ`](https://sils.fnwi.uva.nl/bcb/objectj/) and
[`SuperSegger`](https://github.com/wiggins-lab/SuperSegger/wiki).

All data you need is available on our [web
page](veeninglab.com/bactmap). Download the datasets you need for this
tutorial [here](veeninglab.com/bactmap/download-localization).

[If you want to do this tutorial using your own data, check bactMAP’s
import functions
here.](https://github.com/vrrenske/BactMAP/wiki/Importing-data-using-BactMAP)

### *Bacillus subtilis*: objectJ

![Phase](cutout_tiff_phase2.jpg) ![Mitotracker Far
Red](cutout_tiff_mito.jpg)![OriC-RFP](cutout_tiff_orange.jpg)

Above you see a cutout of the original `tiff` stack that was used to
segment the *Bacillus subtilis* cells. These cells carry *tetR-mCherry,
oriC::tetO*, which localizes at the origin of replication when induced
with xylose, and are stained with Mitotracker Far Red, which (poorly)
stains the cell membrane.

I used [ObjectJ](https://sils.fnwi.uva.nl/bcb/objectj/) with the
[ChainTracer
Macro](https://sils.fnwi.uva.nl/bcb/objectj/examples/ChainTracer/MD/chaintracer.html)
to segment the cells based on the membrane stain. As output, I used the
settings saved in the *.ojj*-file in the dataset you downloaded.

Now, let’s import the output *bsubtilis\_box.txt*-file containing the
objectJ cell bounding boxes. First, unzip the dataset you downloaded,
save it where you want and put the R directory to that folder:

``` r
setwd("C:/path/to/your/folder")
```

Now we can start importing the
*.txt*-output:

``` r
mesh_Bacillus <- extr_ObjectJ("bacillus_subtilis/bsubtilis_box.txt", mag="100x_FRAP")
```

### *Streptococcus pneumoniae*: morphometrics

![Phase](pneumo_tiff_phase.jpg) ![*oriC*-GFP](pneumo_tiff_gfp.jpg)

*S. pneumoniae* carries *parB(p)-GFP, oriC::parS(p)*, which also
localizes at the origin of replication (when induced with Zinc). The
cells are segmented using
[morphometrics](https://simtk.org/projects/morphometrics).

To import the morphometric cell countours
*MK387\_phase\_18-Apr-2019\_CONTOURS.mat*, run the command below. Rstudio will probably ask you to install the package `R.matlab`, which is necessary for opening Matlab files.

``` r
mesh_Pneumo <- extr_Morphometrics("s_pneumo/MK387_phase_18-Apr-2019_CONTOURS.mat", mag="100x_FRAP")
```

### *Staphylococcus aureus*: SuperSegger

![Phase](aureus_phase.jpg) ![ParB-GFP](aureus_gfp.jpg)

*S. aureus* with *parB-GFP*. ParB binds the origin of replication. The
cells are segmented using
[SuperSegger](https://github.com/wiggins-lab/SuperSegger/wiki), so we’ll
use
[`extr_SuperSeggerCells()`](https://github.com/vrrenske/BactMAP/wiki/extr_SuperSeggerCells-and-extr_SuperSeggerClist#extr_superseggercells)
to import the cell
meshes:

``` r
mesh_Staph <- extr_SuperSeggerCells("s_aureus", frames=7, mag="100x_FRAP")
```

    ## Loading required namespace: rgeos

### Detected spots

Next to the cell meshes, we also need the coordinates of the fluorescent
spots. I used the PeakFitter of
[`ISBatch`](http://singlemolecule.github.io/iSBatch/) to detect the
spots in all three image sets. Let’s import the
output:

``` r
spots_Bacillus <- extr_ISBatch("bacillus_subtilis/RRB01_peakfitter_RFP.csv")

spots_Pneumo <- extr_ISBatch("s_pneumo/peakfitter_GFP.csv")

spots_Staph <- extr_ISBatch("s_aureus/peakfitter_GFP.txt")
```

### TIFF image stack

In the next section, we’ll use the *tiff* image stack of the channel
with the *origin* bound to a *fluorescent protein* (mCherry in the case
of *B. subtilis*, GFP for *S. aureus* and *S. pneumoniae*) to see
whether the detection of spots & cell segmentation worked out well. For
this, we’ll import the *.tiff*
stacks:

> For `extr_OriginalStack()` to work, you will be asked to install the packages
`tiff` and `raster`.

``` r
stack_Bacillus <- extr_OriginalStack("bacillus_subtilis/bacillus_RFP.tif")

stack_Pneumo <- extr_OriginalStack("s_pneumo/MK387_GFP.tif")

stack_Staph <- extr_OriginalStack("s_aureus/Stack_parB_GFP.tif")
```

**Now, we imported three datasets in the R environment for each bug: a [`mesh`](mesh), [`spots`](spots) and [`stack`](raw-images) - dataset. **

## A quick look at the segmentation

We can quickly view the cells & spots by plotting them using
[`plotRaw()`](https://github.com/vrrenske/BactMAP/wiki/Plots-using-TIFFs#plotraw).
Let’s do this for our three different bugs:

### TIFF projection of *Bacillus subtilis*

``` r
plotRaw(tiffdata=stack_Bacillus, 
        meshdata=mesh_Bacillus$mesh, 
        spotdata=spots_Bacillus$spotframe, 
        frameN=1)
```

![](Localization_files/figure-gfm/plot_raws-1.png)<!-- -->

### TIFF projection of *Streptococcus pneumoniae*

``` r
plotRaw(tiffdata=stack_Pneumo,
        meshdata=mesh_Pneumo$mesh,
        spotdata=spots_Pneumo$spotframe,
        frameN=1)
```

![](Localization_files/figure-gfm/plot_raws_2-1.png)<!-- -->

### TIFF projection of *Staphylococcus aureus*

``` r
plotRaw(tiffdata=stack_Staph,
        meshdata=mesh_Staph$mesh,
        spotdata=spots_Staph$spotframe,
        frameN=1)
```

![](Localization_files/figure-gfm/plot_raws_3-1.png)<!-- -->

### Editing the TIFF projection

You can zoom in by changing the `x` and `y`-limits of the plot. Do this
by setting `xrange` and `yrange` to a set of pixels, for instance:
`xrange = c(200, 600)` to show only the pixels on the x axis between 200
and 600.

You can also change the contrast by setting the range of values shown.
As you saw above, this is necessary for both the *S.aureus* image as the
*B. subtilis* image. Do this by setting `valuerange` to a different
number. For this, it is useful to first get an idea of the distribution
of your intensity values. You can do that by for instance plotting a
histogram of the intensity values. Below I’ll show how to do this for
the *S. aureus* image:

``` r
#I need ggplot2 to plot the histogram
library(ggplot2)

#I take the first frame of the staph image stack by subsetting with double brackets:
firstFrameStaph <- stack_Staph[[1]]

#And then I plot the intensity values
ggplot(firstFrameStaph, aes(x=values)) + geom_histogram()
```

    ## `stat_bin()` using `bins = 30`. Pick better value with `binwidth`.

![](Localization_files/figure-gfm/plot_raws_4-1.png)<!-- -->

As you see, most values are under 0.025, but a few are much higher.
Another way to see the intensity values is by plotting a **legend** next
to the `plotRaw()` image. You can do this by using the `ggplot`-command
[`theme(legend.position="right")`](https://ggplot2.tidyverse.org/reference/theme.html)
(note the `+` between `plotRaw()` and `theme()`):

``` r
plotRaw(tiffdata=stack_Staph,
        meshdata=mesh_Staph$mesh,
        spotdata=spots_Staph$spotframe,
        frameN=1) +
  theme(legend.position="right")
```

![](Localization_files/figure-gfm/plot_raws_5-1.png)<!-- -->

Here as well, you see that the image is black, which is in the range of
0-\~0.025. So let’s change that and zoom in a bit to see the cells a bit
better:

``` r
plotRaw(tiffdata=stack_Staph, 
        meshdata=mesh_Staph$mesh, 
        spotdata=spots_Staph$spotframe,
        xrange=c(1000,1200),
        yrange=c(500,800),
        valuerange=c(0, 0.025))
```

![](Localization_files/figure-gfm/staphraw-1.png)<!-- -->

To see the fluorescent spots better, you might need to play around with
the ‘valuerange’ a bit more. Try this for the *S. aureus* image as well
as for the other two image stacks\!

## Plotting the localization

Now it’s time to project the global spot localization. We can do this
relatively quickly using the function
[`createPlotList()`](Subcellular-localization#createplotlist). This
function can:

1)  combine spot and mesh data - if that is no already done before - and
    creates a `spots_relative` dataset with the relative spot
    localization

2)  plot the relative localization over cell width, length and both

3)  group the cells into *n* groups and plot cell projections and
    localization histograms of each group.

There are a lot of extra options in this function, of which I will show
a few below. Check the full documentation
[here](Subcellular-localization#createplotlist).

### Localization plots of the origin of replication in *B. subtilis*

In my figure, I plotted projections of the localization in 5 groups
based on cell length. This is one of the outputs of `createPlotlist()`;
the `qplots`.

When you run
[`createPlotlist()`](Subcellular-localization#createplotlist), you will
get back a list of plots and datasets. Therefore, it is the easiest and
least time-consuming to assign the output of `createPlotlist()` to a
variable so you can access all plots easily after running the function:

``` r
plots_Bacillus <- createPlotList(spotdata=spots_Bacillus$spotframe,
                                 meshdata=mesh_Bacillus$mesh,
                                 groups=5
)
```

    ## ===========================================================================

When running, you probably saw in the console that the function asks you
if you want to see the plots - so you can quickly browse through your
output. When you’re done, you can still access and view your plots:

You can access any member of a list by using the `$`-operator:

``` r
plots_Bacillus$lengthplot
```

![](Localization_files/figure-gfm/plotlist2-1.png)<!-- -->

The `qplots` and `histograms` are a bit special: they are [plots grouped
together](https://cran.r-project.org/web/packages/gridExtra/vignettes/arrangeGrob.html).
To see them in your Rstudio, just use the command `plot()`:

``` r
plot(plots_Bacillus$qplots)
```

![](Localization_files/figure-gfm/plotgrob-1.png)<!-- -->

Except for `qplots`, `createPlotList()` also returns `qplots_separate`:
these are the same plots, but then saved separately in a *list of
plots*. This is useful if you would like to modify your plots
afterwards, as you will see below. Have a look at the
[`createPlotList()`
documentation](Subcellular-localization#createPlotlist) to see al the
different outputs of the PlotList.

## Modify your plots

For the figures in the paper describing bactMAP, I decided to use the
[viridis color
palettes](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html)
for all heatmap plots. Luckily, it’s quite easy to modify the colors of
plots\!

I use the ggplot-function
[`scale_fill_viridis_c()`](https://ggplot2.tidyverse.org/reference/scale_viridis.html)
for this. To modify a single plot as the `lengthplot` is quite easy:

``` r
plots_Bacillus$lengthplot + scale_fill_viridis_c(option="magma")
```

![](Localization_files/figure-gfm/plotlenghtviridis-1.png)<!-- -->

However, changing the color of the *grouped plots* is a bit more tricky.
When you would try the same trick on the `qplots`, you’ll get an error
message:

``` r
plot(plots_Bacillus$qplots + scale_fill_viridis_c(option="magma"))
```

The error message I get is `Error in plot.window(...) : need finite
'xlim' values`. This means so much as that it doesn’t find the original
plots, only the projection.

For this reason, I included the list of original plots `qplots_separate`
in the output, so it is at least possible to modify anything you want\!
To do this, we’ll need a bit more advanced coding. First, I’ll add the
color palette to each plot in the list, then I’ll arrange them together
so we can see them all in one go:

``` r
##add color palette to the list of plots using lapply()
plots_Bacillus_adapted <- lapply(plots_Bacillus$qplots_separate, function(x) x + scale_fill_viridis_c(option="magma"))

##show the plots
library(gridExtra)
plots_Bacillus_adapted <- arrangeGrob(grobs=plots_Bacillus_adapted, ncol=1)

plot(plots_Bacillus_adapted)
```

![](Localization_files/figure-gfm/qplotsviridisgoeswell-1.png)<!-- -->

### Another way to change the colors

Now, if this is too much manual coding for you, it is also possible to
change the colors of the plots *before* you plot them using the
`colorpallete` option in `createPlotList()`. This is less work but
slightly more limited\! Check out the
[`colorpalette`](https://github.com/vrrenske/BactMAP/wiki/Color-Palettes#modify-and-view-createplotlist-palettes)
documentation to see how to change the colors, add your own palettes and
more.

## Remove the axis text

In the figure, I also removed the axis labels, tick marks and numbers of
the `qplots`, because I wanted to show the plots purely as cell
projections. This is possible with the [`theme` function of
ggplot](https://ggplot2.tidyverse.org/reference/theme.html). In general,
to remove axis text & tick marks of an imaginary plot ‘myPlot’, the
`theme` function looks as
follows:

``` r
myPlot + theme(axis.text = element_blank(), axis.title=element_blank(), axis.ticks=element_blank())
```

So, if we want to do this for our list of plots, it’s a matter of
inserting it in the code above; so now it 1) changes the color scheme
and 2) removes the axis
labels/text/ticks:

``` r
##add color palette & remove text/ticks to the list of plots using lapply()
plots_Bacillus_adapted_2 <- lapply(plots_Bacillus$qplots_separate, function(x)  x + 
                                                                                scale_fill_viridis_c(option="magma") +
                                                                                theme(axis.text=element_blank(), axis.title = element_blank(), axis.ticks = element_blank()) )
##show the plot
plots_Bacillus_adapted_2 <- arrangeGrob(grobs=plots_Bacillus_adapted_2, ncol=1)

plot(plots_Bacillus_adapted_2)
```

![](Localization_files/figure-gfm/color_text-1.png)<!-- -->

## Do it yourself\!

Now you’ve seen how you can create and adapt the plots from the
*Bacillus* dataset, do the same for the Pneumococcus and *S. aureus*
set. If you feel like you’re ready for some variation, check out the
documentation on the [wiki](Home) and beyond:

1.  [createPlotList](Subcellular-localization#createplotlist)

2.  [Color Palettes](Color-Palettes)

3.  [Saving your plots](Saving-Data)

4.  [Modify your plots using ggplot2](Modify-your-plots-using-ggplot2)

5.  [Introduction to data visualization using
    ggplot2](https://r4ds.had.co.nz/data-visualisation.html#aesthetic-mappings)
