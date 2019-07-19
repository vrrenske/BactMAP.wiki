
**In this tutorial, we’ll recreate the plots from figure 5 from our
preprint (link coming soon). In this figure, we’re investigating the
movement of the replication fork during cell division and compare it’s
localization to the localization of septum-protein FtsZ. First, we’ll
visualize the movement of FtsZ and DnaX in a single cell in three
different ways ([fig
5A-C](#3-Figure-5A-C-movement-of-DnaX-and-FtsZ-in-a-single-cell)). Then
we’ll investigate the general movement of DnaX over time in a larger
time-lapse analysis ([fig
5D-H](#4-Custom-Analysis)).**

-----

## 1\. Getting started: download & install BacTMAP

### 1.1 Install devtools to get the newest version of BacTMAP from GitHub:

To install packages using R, you generally use the command
`install.packages()`. However, some packages, like BactMAP, are still in
development and don’t exist in the R package database CRAN. For these
packages, you can use *devtools* to install a package directly from a
GitHub repository.

``` r
install.packages("devtools")
```

### 1.2 Install & load BactMAP

BactMAP depends on about 10 other R packages (which in turn depend on
other packages as well). I made it obligatory for each BactMAP user to
install four packages: *dplyr*, *tidyr*, *ggplot2* and *reshape2*. These
packages are used throughout the whole scope of BactMAP (and are
generally useful for R users anyway\!). For the others you can choose:

1.  If you want to download all dependencies at once, use the following
    command when installing BactMAP:

<!-- end list -->

``` r
devtools::install_github("vrrenske/bactmap", dependencies=TRUE)
```

2.  Alternatively, if you want to download only the obligatory
    dependencies, use the following command. Don’t worry about packages
    you might need: when a function needs a package you don’t have
    installed, it will request permission to download the package for
    you at that moment.

<!-- end list -->

``` r
devtools::install_github("vrrenske/bactmap")
```

Then, finally, load BactMAP into your environment so you can use it’s
functions:

``` r
library(bactMAP)
```

## 2\. Get the tutorial files on your computer.

Download the tutorial datasets
[here](https://veeninglab.com/f/time-lapse-analysis.zip). Unzip and save
the files. Now set you directory to the directory of these files:

``` r
setwd("Path/to/your/folder/with/tutorialfiles")
```

## 3\. Figure 5A-C: movement of DnaX and FtsZ in a single cell

**In figure 5A-C we look at the localization and movement of DnaX-GFP &
FtsZ-RFP in a single cell. We look at this using kymographs, cell towers
and plotting the fluorescence trajectories over one or two spatial
dimensions. To do this, I used a movie with DnaX-GFP & FtsZ-GFP in
pneumococcus, imaged every 20 seconds.**

### 3.1 Import the data

To make the kymographs, cell towers and trajectory plots, we need the
following data:

  - *TIF* files of the original time-lapse movie of the fluorescence
    channels with DnaX-GFP (*X.tif*) & FtsZ-RFP (*FTSZ.tif*).
  - the results of cell segmentation/tracking. I used
    [Oufti](www.oufti.org) to segment the cells, the results are in
    *20stl.MAT*.
  - the results of fluorescence tracking (both channels). I tracked the
    fluorescence with
    [ISBatch](http://singlemolecule.github.io/iSBatch/manual/2015/05/28/peak-fitting.html)’s
    Single Molecule Biophysics plugin. The results are saved in
    *results\_ftsztraj.csv* and *Resultstraj\_dnax.csv*.

Find more information on the gathering of the data and the image
analysis [here](Time-Lapes-of-DnaX-and-FtsZ-in-the-pneumococcus).

#### The TIF files

To import the two *TIF* files, use BactMAP’s function
[`extr_OriginalStack()`](extr_Original). This function takes the x and y
coordinates of each pixel, together with the intensity value and turns
them into *dataframes*, one per image.

``` r
FTSZ <- extr_OriginalStack("Fig5A-C/FTSZ.TIF")
DNAX <- extr_OriginalStack("Fig5A-C/X.TIF")
```

#### The cell outlines

To import the cell outlines I tracked using [`Oufti`](www.oufti.org),
use [`extr_Oufti()`](extr_Oufti). This function takes the matlab or csv
output of `Oufti` and returns a list of dataframes, including the
[`cellList`](cellList) (a clone of the csv oufti output) and the
[`mesh`](mesh) (a dataframe describing the cell outlines & dimensions).
For plotting the cell shape and internal localization over time, I need
the [`mesh`](mesh) dataframe, so I will call for that one directly by
puttin `$mesh` behind my call.

> `extr_Oufti()` takes a .mat or .csv file from Oufti and the argument
> `mag`. `mag` is the magnification converter, or the pixel size of the
> microscopy image. I saved a few of my most used converters in BactMAP,
> you can access them with the function `getPixels2um()`. Use the
> function [`addPixels2um()`](Pixels2um) to add a new conversion factor
> to the list.

``` r
myMesh <- extr_Oufti("Fig5A-C/20stl.mat", mag="100x_DVMolgen")$mesh
```

#### The tracked fluorescence

I tracked the fluorescent spots & filaments using the Peak Fitter &
Particle Tracker of the [Single Molecule Biophysics ImageJ
Plugin](https://github.com/SingleMolecule/iSBatch/releases/download/0.3.5-beta/single_molecule_biophysicis.jar)
from [`ISBatch`](http://singlemolecule.github.io/iSBatch/).

To import the tracks, use the function [`extr_ISBatch()`](extr_ISBatch).
This function returns a list of dataframes, including the
[`cellList`](cellList) (a clone of the csv output of the Peak Fitter)
and the [`spotframe`](spots) (a list containing spot identifyers &
coordinates). Since I only need the spotframe, I subset for this one by
putting `$spotframe` behind my call.

``` r
tracks_FtsZ <- extr_ISBatch("Fig5A-C/results_ftsztraj.csv")$spotframe

tracks_DnaX <- extr_ISBatch("Fig5A-C/Resultstraj_dnax.csv")$spotframe
```

-----

**Now I have five datasets loaded into my environment: `DNAX`, `FTSZ`,
`myMesh`, `tracks_DnaX` and `tracks_FtsZ`. Explore them using the
commands `summary()` and `View()`, and check the desciption of the
[`mesh dataframe`](mesh), [`spot dataframe`](spots) and [`imported image
lists`](Raw-Images).**

### 3.2 Making kymographs to explore single cells

Before making the figure, I need to pick out a single cell. For this, I
start my making kymographs of *all* cells in my dataset. Since this is
quite a short time-lapse of 60 minutes, I don’t expect many full
divisions. The pneumococcus divides every 40 minutes in the experimental
conditions, and since I’m imaging every 20 seconds, I’ll have to be
careful, because the division time may slow down a bit towards the end
of the movie due to phototoxicity. On top of all of this, cell tracking
is quite tricky when the cells are close to each other, so even of the
fully dividing cells available I might only catch a few.

Since I’m most interested in the DnaX localization, I’ll make Kymographs
of DnaX. First, I’ll connect the image pixel values from my dataset
`DNAX` to the cell outlines in `myMesh` using
[`extr_OriginalCells()`](extr_Original):

``` r
myCells_DnaX <- extr_OriginalCells(DNAX, myMesh)
```

Now I have a dataset where the pixel values, cell shape and orientation
of the cells are combined, I can make my Kymographs.

> [`bactKymo()`](Plots-using-TIFFS#bactkymo) is a versatile function for
> kymographs and demographs. Check the
> [documentation](Plots-using-TIFFs#bactkymo) for all options. In this
> case, I set `timeD` (time dimension) to `TRUE` and `sizeAV` to `TRUE`
> to make time-based, single cell kymographs reflecting the increase in
> cell size as well as their internal fluorescence. I set `mag` to the
> right value again, so the results are displayed in
micron.

``` r
allKymosDnaX <- bactKymo(myCells_DnaX$rawdata_turned, timeD=TRUE, sizeAV =TRUE, mag="100x_DVMolgen")
```

To view my kymographs, I like to save them as a PDF. The function
[`cairo_pdf()`](https://stat.ethz.ch/R-manual/R-devel/library/grDevices/html/cairo.html)
is useful when you want to save multiple plots in one file:

``` r
cairo_pdf(filename="myKymosDnaX.PDF", onefile=TRUE, width=5, height=4)

allKymosDnaX

dev.off()
```

Browsing through the kymographs, there’s a few things which come to
mind:

1)  Most kymographs don’t show a full division: most cells are caught
    halfway, just because the movie is not long enough.
2)  Some cells don’t grow throughout the whole movie - especially the
    cells which appear “later” in the movie (higher cell number) have
    trouble growing. This is probably due to phototoxicity.
3)  Even with 1) and 2) in mind, a few cells are followed nicely and
    could serve as a cool example to plot localization in single cells.

To be sure of their health, I pick only “young” cells and continue with
cells *3, 4, 5, 6, 7, 8 & 9*.

To save some memory I’ll start with only keeping these kymographs. I can
select these ones by
[**subsetting**](https://bookdown.org/rdpeng/rprogdatascience/subsetting-r-objects.html)
my kymograph list
`allKymosDnaX`:

``` r
allKymosDnaX <- allKymosDnaX[c("cell3" ,"cell4", "cell5", "cell6", "cell7", "cell8", "cell9")]
```

Now, I also want to have the kymographs for the FtsZ channel. First,
I’ll connect the image data to the mesh data again using
`extr_OriginalCells()`, then I use `bactKymo()` to make my kymographs.

> Since the `extr_OriginalCells()` and `bactKymo()` functions are a bit
> slow, I subset the data already now by subsetting my`myMesh` dataframe
> - that will save some computing time. Here I use `%in%` to select only
> that part of `myMesh` where `cell` is equal to one of the members of
> the vector
`c(3,4,5,6,7,8,9)`.

``` r
myCells_FtsZ <- extr_OriginalCells(FTSZ, myMesh[myMesh$cell%in%c(3,4,5,6,7,8,9),])

allKymosFtsZ <- bactKymo(myCells_FtsZ$rawdata_turned, timeD=TRUE, sizeAV=TRUE, mag="100x_DVMolgen")
```

Have a look at these kymographs, either by saving them again as a PDF,
or by just viewing them in the Rstudio plot window (type the name of the
kymo list, `allKymosFtsZ` in the console to do this).

Looking at these kymographs, I decided to delete cell 3 because it seems
like there has been a shift in segmentation somewhere between frame 50
and 75. Cell 9 shows a strange FtsZ phenotype - no new septa are formed.
All the others look good to me. For the figure, I decided to move on
with cell 4, but it could have been either of the others\!

### 3.3 Making figure A: kymographs + cell towers

#### Finishing touches on the kymographs

In figure A, I displayed the kymographs from top-bottom instead of from
left-right. That is easy to do with the command `coord_flip()` from
[`ggplot2`](https://ggplot2.tidyverse.org/) and
`scale_x_reverse()`:

``` r
allKymosDnaX$cell4 + ggplot2::scale_x_reverse() + ggplot2::coord_flip()
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/updownkymo-1.png)<!-- -->

Then, I’d like the FtsZ kymograph to have a different color, so I’ll
change the [`color
scale`](https://ggplot2.tidyverse.org/reference/scale_gradient.html) to
“magma” from
[`viridis`](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html):

``` r
allKymosFtsZ$cell4 + ggplot2::scale_x_reverse() + ggplot2::coord_flip() + ggplot2::scale_fill_viridis_c(option="magma")
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/ftszflipcolor-1.png)<!-- -->

#### Cell towers

To make cell towers, I use the connected pixel values and cell outlines
(`myCells_DnaX` and `myCells_FtsZ`) as input for the function
[`plotCellsTime()`](Time-Lapse-Analysis#plotcellstime). I can give my
preferred `viridis` color palette and the cell number `cellN` to the
function:

``` r
plotCellsTime(myCells_DnaX$rawdata_turned, viridisoption="viridis", cellN=4)
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plotcellstime-1.png)<!-- -->

As you see, this cell tower has too many intervals to make a good
figure. Let’s subset the data again so we only take every 4th frame. For
this, I use `%%`, the operator for the
modulus.

``` r
plotCellsTime( myCells_DnaX$rawdata_turned[myCells_DnaX$rawdata_turned$frame%%4==0,],
               viridisoption="viridis",
               cellN=4)
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plotcellstime2-1.png)<!-- -->

Now the only thing that is left is to do the same for the `myCells_FtsZ`
dataframe, here I give the cell tower the same color as the FtsZ
kymograph,
`magma`:

``` r
plotCellsTime( myCells_FtsZ$rawdata_turned[myCells_FtsZ$rawdata_turned$frame%%4==0,],
               viridisoption="magma",
               cellN=4)
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plotcellstime3-1.png)<!-- -->

### 3.4 Making figure B & C: trajectories

Another way to display the localization of proteins over time is by
plotting the trajectories of fluorescent objects over time. I used
`iSBatch` to track fluorescent spots/filaments and we already imported
them as `tracks_DnaX` and `tracks_FtsZ`. To prepare this data for
plotting, we need to connect the tracks to the cell outlines. We can do
this using the function
[`spotsInBox()`](Connecting-Spots-and-Objects-to-Cells).

> [`spotsInBox()`](Connecting-Spots-and-Objects-to-Cells) is a function
> which is useful if your cell outline data comes from a different
> program than your fluorescence detection data. It’s sister function is
> `objectsInBox()`. It returns a list of dataframes, of which we will
> use
    `spots_relative`:

``` r
box_DnaX <- spotsInBox(tracks_DnaX, myMesh)$spots_relative
```

    ## ===========================================================================

``` r
box_FtsZ <- spotsInBox(tracks_FtsZ, myMesh)$spots_relative
```

    ## ===========================================================================

Now, we can use the function
[`plotTracks()`](Subcellular-localization#plottracks) to plot the
fluorescence objects over time.

#### Figure B: plotting tracks over 2 dimensions (time and cell length)

`plotTracks()` is a versatile function: you can plot trajectories inside
a cell over cell length, width or both. In figure B, I overlayed the
DnaX and FtsZ trajectories in cell 4 over time and cell length.

To plot both DnaX and FtsZ in the same plot, I combine both dataframes
using the function [`combineDataframes()`](Combining-Dataframes) and
take the output `finalframe` of this function. This `finalframe` is a
combined dataframe containing a column `channel`, which can be
recognized by the plotting function `plotTracks()`. Check the output of
the code below using `View(combo)` and/or `summary(combo)`.

``` r
combo <- combineDataframes(listofdataframes=list(box_DnaX, box_FtsZ),
                           listofchannels = list("DnaX", "FtsZ"))$finalframe
```

Now I can enter my new trajectory dataframe containing both DnaX and
FtsZ data into `plotTracks()`.

> The input I use here for
> [`plotTracks()`](Subcellular-localization#plottracks) is the `mesh`
> data *myMesh*, the `trajectory` data *combo*,

``` r
myTrackPlot <- 
  plotTracks(myMesh, combo, 
           tracks=TRUE, 
           cell=4, 
           mag="100x_DVMolgen",
           dimension="length")

myTrackPlot
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plottracks1-1.png)<!-- -->

The only thing which I still want to change is the colors. The standard
colors which `plotTracks()` uses for mult-color tracks is the [`CUD
colorblind-friendly
palette`](Color-Palettes#choosing-discrete-color-scales). However, for
this picture, I want the colors to match the viridis palettes of the
Kymographs, so I selected two color values from the heatmaps using a
color picker.

``` r
reddish <- "#B63679FF"
greenish <- "#21908CFF"
```

Now I’ll use the `ggplot2`-function `scale_color_manual()` to change the
color map. Note that I also flip the plot upside down to match it to the
kymograph:

``` r
myTrackPlot + ggplot2::scale_color_manual(values=c("DnaX"=greenish, "FtsZ"=reddish)) +
  ggplot2::scale_y_reverse()
```

    ## Scale for 'colour' is already present. Adding another scale for
    ## 'colour', which will replace the existing scale.

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/addscale-1.png)<!-- -->

#### Figure C: plotting trajectories over cell length & width

I can also use `plotTracks()` to plot the localization of DnaX and FtsZ
over both cell length & width. For this, I just have to change the
variable `dimension` to `c("length", "width")`:

``` r
myTrackPlot_2 <- 
  plotTracks(myMesh, combo, 
           tracks=TRUE, 
           cell=4, 
           mag="100x_DVMolgen",
           dimension=c("length","width"))

myTrackPlot_2
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/threedims-1.png)<!-- -->

You see that in this case, the same cell is plotted twice, once with the
FtsZ tracks, once with the DnaX tracks. Time is displayed in the color
scale. While it is a bit more difficult to follow tracks over time in
this plot, it is a really intuitive way to get a feeling of the total
displacement.

For my figure, I like both tracks to match the kymograph colors,
therefore I’ll replot the FtsZ figure with a different color map using
the argument `timepalette_lines`:

``` r
myTrackPlot_FtsZ <-
  plotTracks(myMesh, box_FtsZ,
             tracks=TRUE,
             cell=4,
             mag="100x_DVMolgen",
             dimension=c("length", "width"),
             timepalette_lines="magma")

myTrackPlot_FtsZ
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/threedims_FtsZ-1.png)<!-- -->

-----

*Until here, I used `BactMAP` to explore and visualize the localization
of DnaX and FtsZ in the pneumococcus. For the last part of the figure, I
use `BactMAP` as a starting point to do custom analysis and answer the
question: what is the global localization pattern of DnaX in the
pneumococcus?*

-----

### 3.5 Saving and clearing up

Before starting with the rest of the analysis, let’s save the relevant
data and clear the environment.

To save datasets in a format to be opened by R, use the argument
`save()`. The file extension to save your data in is `.Rda`. For
instance, to save `myMesh`:

``` r
save(myMesh, filename="myMesh.Rda")
```

Alternatively, you can save your R dataframes as a `csv`. Note that this
only works for dataframes, not for list\!

``` r
write.csv(myMesh, filename="myMesh.csv")
```

Then, finally, you can save your plots as `.Rda` as well using `save()`.
This saves the data in the plot and it can be opened in R. To save a
plot in `PDF` or `jpeg`, you can use `cairo_pdf()` as I showed above, or
the command `ggplot2::ggsave()`. You can also click the `Export` button
above your plot viewer in Rstudio.

``` r
ggplot2::ggsave(myTrackPlot, file="myTrackPlot.PDF", width=9,height=4)
```

Before moving to the next chapter, I clear out my environment, to speed
up the calculations which are still coming.

*Make sure you saved everything you want to save before running the
following command:*

``` r
rm(list=ls())
```

-----

## 4\. Custom analysis

In the 20s-interval movies above you can see that DnaX and FtsZ
colocalize during much of the cell cyle, but FtsZ is appearing at the
new septa at the quarter-positions of the cell earlier than DnaX. After
the start of Z-ring formation, DnaX dissociates from mid-cell and
replication is initiated at the new septa.

However, this observation is primarily based on the 7 cells out of the
20s movie I thought were suitable enough for analysis - to make a
*global* comment like this, we need to look at *more single cells
undergoing a full division*. For this reason, I re-analyzed a movie with
longer time intervals. This would make the resolution lower, but the
chance of catching more full divisions higher, since there is less
phototoxicity.

### 4.1 Custom analysis - open the files

In the folder “Fig5D-H” you can find the analysis of a 2 minute interval
time-lapse movie. I used
[`SuperSegger`](https://github.com/wiggins-lab/SuperSegger/wiki) to
track the cells and get the cell outlines, while I used
[`iSBatch`](http://singlemolecule.github.io/iSBatch/)\`s
[single-molecule biophysics imageJ
plugin](https://github.com/SingleMolecule/iSBatch/download/0.3.5-beta/single_molecule_biophysics.jar)
to track DnaX foci.

#### Import the .TIF image stack

To import the image stack `DnaX-GFP.TIF`, use
[`extr_OriginalStack()`](extr_Original). Note that these files are all a
bit bigger than what we worked with before, this, for instance, is a
time-lapse of 115 images.

``` r
image_custom <- extr_OriginalStack("Fig5D-H/DnaX-GFP.tif")
```

#### Import the cell tracks and outlines

Use
[`extr_SuperSeggerCells()$mesh`](extr_SuperSeggerCells-and-extr_SuperSeggerClist)
to get the cell tracks and outlines.

> `extr_SuperSeggerCells()` takes the cell masks of each individual cell
> from the `cellxxxx.mat`-files in the `xy1//cell` folder, and the cell
> properties (length, width, etc) from the corresponding `clist`. Note
> that below, I put “frames=1”. This is because this timelapse is taken
> on only one position, namely “xy1”. I set
“timelapse=TRUE”.

``` r
cells_custom <- extr_SuperSeggerCells("Fig5D-H/supseg", frames=1, mag="100x_DVMolgen", startframe=1, timelapse=TRUE)$mesh
```

    ## Loading required namespace: rgeos

Check the content of the mesh file using `summary(cells_custom)` and
`View(cells_custom)`.

### 4.2 Filter the full divisions

To quantify the movement of DnaX in the cells, I need to filter out the
cells which undergo a full division, or in other words: remove the cells
which don’t grow, only cover a part of a division, or which are
segmented wrongly. I start with the function `percDivision()` which
filters the cells by growth speed and classifies whether a cell probably
underwent a full division.

> SuperSegger is a really good program for detecting division cycles,
> tracking genealogy and more, check their [web
> page](https://github.com/wiggins-lab/SuperSegger/wiki) for more
> information\! For the sake of testing BactMAP’s capabilities, I’ll use
> the function [`percDivision()`](Time-Lapse-Analysis#percdivision) to
> filter out full divisions and classify them.

``` r
perc_custom <- perc_Division(cells_custom)
```

> `perc_Division()` returns a list of four elements of which the most
> important is a dataframe called `$timelapse`, which is the same as the
> input dataframe `cells_custom`, but gained a few variables which are
> explained [here](Time-Lapse-Analysis#perc_division). The other three
> variables `mean_by_percentage`, `plot_growth` and `plot_avgrowth` are
> summarizing the results.

Since `perc_custom$timelapse` is a copy of `cells_custom` with extra
variables, I’ll overwrite `cells_custom`:

``` r
cells_custom <- perc_custom$timelapse
```

Have a look at this dataframe using `View()` and `summary()`.

To filter out non-growing cells and cells which didn’t undergo a full
division, I need to look at the variables `fulldivision` and `growth`.
Cells where `fulldivision==0` did not undergo a full division, cells
where `growth=="none"` had a linear growth coefficient (`coeff`)
negative or close to zero. Let’s delete these cells by
subsetting:

``` r
cells_custom <- cells_custom[cells_custom$fulldivision!=0 & cells_custom$growth!="none",]
```

Now I have a dataset which is a nice starting-point for analysis.

### 4.3 Plot the average localization per division

For snap-shot data, I am used to make demographs: localization plots
based on cell length. For time-lapses, it can also be very useful to
combine the data of all cells together, but instead of cell length, I’d
rather use cell division. To be able to do this,`perc_Division()` takes
the cell division time of each cell as a `percentage of division` where
`0`== cell birth, and `100` equals cell death (or division). In this
way, it is possible to combine and plot all cells, no matter their size
or growth speed, based on their division.

To make a kymograph based on division percentage, first combine the
`cells_custom` with the `image_custom` so the pixel values are connected
to the cell information.

``` r
cells_image <- extr_OriginalCells(image_custom, cells_custom)
```

Now, I can use `bactKymo()` to plot the fluorescence over division.
[`bactKymo()`](Plots-using-TIFFs#bactkymo) has the option `percDiv`.
When put to `TRUE`, the cell fluorescence will be binned per division
percentage.

``` r
bactKymo(cells_image$rawdata_turned, timeD=TRUE, percDiv=TRUE, sizeAV=TRUE, mag="100x_DVMolgen")
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/bactkymo_perc-1.png)<!-- -->

### 4.4 Cluster Analysis

In the kymograph above, there is not a very clear moment in time where
DnaX dissociates and associates. This is rather unsurprising, since this
is an average of xx cells. I wanted to know if I could find some groups
of general behavior *within these cells* using cluster analysis methods.
I didn’t find it easy to find suitable cluster analysis methods for
time-based data. Finally, I decided to reduce the dimensions of my data
(keeping the time dimension) and use the R package
[`TSClust`](https://cran.r-project.org/web/packages/TSclust/TSclust.pdf),
which is dedicated to time-series clustering.

> Please not that from now on I will use basic R code and common
> packages without going into much detail on these functions. I will add
> links to their documentation so it should be possible to find out more
> about them. If you have any questions on specific code, don’t hesitate
> to ask me.

Even though I already discarded non-growing cells & cells with a
too-short division time, I decided to go through the kymographs and see
if the quality of the kymographs is high enough. I only selected on
growth using `perc_Division()`, but there also might be cells without
detectable fluorescence, or wrongly segmented cells, and I see no other
way to check for these than by eye, unfortunately. To do this as well,
save the PDF of seperate kymographs again:

``` r
cairo_pdf(filename="Kymos_cluster.pdf", onefile=TRUE)

bactKymo(cells_image$rawdata_turned, timeD=TRUE, sizeAV=TRUE, mag="100x_DVMolgen")

dev.off()
```

Based on this, I selected a group of cells to discard. Some cells did
not grow, some have a very low fluorescence, and some only have
fluorescence on the edge of the cell. I saved their cell numbers in
`classification_eye.csv`. For the tutorial, I suggest you do your own
selection (or if you wish, skip this step below).

#### Discard cells

I remove the cells from `cells_custom` and `cells_image`:

``` r
class_eye <- read.csv("Fig4D-H/classification_eye.csv", header=TRUE)

cells_custom <- cells_custom[!cells_custom$cell%in%class_eye$cell,]
cells_image$rawdata_turned <- cells_image$rawdata_turned[!cells_image$rawdata_turned$cell%in%class_eye$cell,]
```

#### Reduce the dimensions of the data

To detect different groups of dnaX localization, I group the cells by
*mean cell fluorescence* over time. I think this is possible because I’m
mostly interested in when *DnaX associates and dissociates*: there I
would expect a *drop in fluorescence*. Of course, it might be possible
that the median cell fluorescence or the variance in fluorescence in the
cell are better indicators.

``` r
#add percentage of division to cells_image
cells_m <- perc_Division(cells_image$rawdata_turned)$timelapse

#remove background fluorescence: background here is taken as the mean
cells_m$values <- cells_m$values - mean(cells_m$values)

#get mean fluorescence
cells_m <- unique(cells_m[,c("cell", "frame", "values", "percentage", "percentage_binned", "division")])
cells_mean <- aggregate(cells_m$values, 
                        by=list("cell"=cells_m$cell, 
                                "frame"=cells_m$frame, 
                                "percentage"=cells_m$percentage, 
                                "percentage_binned"=cells_m$percentage_binned,
                                "division" = cells_m$division), 
                        FUN=mean)

#unique identifier for each cell per division cycle
cells_mean$celldiv <- paste(cells_mean$cell, cells_mean$division, sep="_")
```

#### Amplification

Now I have a small dataframe `cells_mean` with a mean fluorescence
intensity `x` for each cell per image frame. The next step is to
*equalize the division time to percentages with the same interval*. I do
this using the percentage of division, but I don’t want to loose too
much resolution by binning it to only 10 bins. Therefore I amplify my
datapoints and bin it in 100 groups afterwards. Then I pre-shape the
dataframe in long format, which is the necessary format for clustering
by TSClust.

``` r
#order cells by cell number and frame
cells_mean <- cells_mean[order(cells_mean$cell, cells_mean$frame),]

#get values per cell/division identifier in correct order
list_values <- lapply(unique(cells_mean$celldiv), function(y) cells_mean$x[cells_mean$celldiv==y])

#amplify these lists
list_values <- lapply(list_values, function(y) rep(y, each=10))
#identify each list of values
names(list_values) <- unique(cells_mean$celldiv)

##binning
list_bins <- lapply(c(1:length(list_values)),
                    function(y) data.frame( "percentage"=cut(c(1:length(list_values[[y]])), breaks=100, labels=c(1:100)),
                                            "values"=list_values[[y]],
                                            "celldiv"=names(list_values)[[y]])
                    )

#combine bins to single points (by mean())
list_bins <- lapply(list_bins, function(y) aggregate(y$values,
                                                     by=list("percentage"=y$percentage,
                                                             "celldiv"=y$celldiv),
                                                     FUN=mean)
                    )

#turn list into dataframe
dataframe_bins <- do.call('rbind', list_bins)
colnames(dataframe_bins)[3] <- "values"

#make into long format (needed by TSclust)
dataframe_bins <- tidyr::spread(dataframe_bins, key=percentage, value=values)
#rownames into celldiv (needed by TSclust)
rownames(dataframe_bins) <- dataframe_bins$celldiv
#remove celldiv column
dataframe_bins$celldiv <- NULL
```

#### Hierarchical clustering with TSclust

Now I will start the hierarchical clustering. I wrote a small function
(below) to run this automatically:

``` r
cluster_summary <- function(timedataframe, clustertype="COR"){
  #create dissimilarity matrix using TSclust. 
  dif_COR <- TSclust::diss(as.matrix(timedataframe), clustertype)
  #a bit of shuffeling (from dataframe to matrix and back to be able to plot a rasterplot)
  forplot <- as.data.frame(as.matrix(dif_COR))
  forplot$x <- rownames(forplot)
  forplot <- tidyr::gather(forplot, y, value, -x)
  forplot <- forplot[order(forplot$value),]
  #a rasterplot comparing the different cell profiles
  matrixplot <- ggplot2::ggplot(forplot, ggplot2::aes(x=x,y=y,fill=value)) + ggplot2::geom_raster() + ggplot2::scale_fill_viridis_c() + ggplot2::theme_minimal()
  #and hierarchical clustering of the dissimilarity matrices
  hierclust <- hclust(dif_COR)
  return(list("dissMatrix" = dif_COR, "rasterPlot" = matrixplot, "hclust_result" = hierclust))
}
```

This function uses TSclust for creating a dissimilarity matrix. This can
be then used to create a hierarchical clustering. There are different
methods for creating the matrix, check [`TSclust's extensive
documentation`](https://cran.r-project.org/web/packages/TSclust/TSclust.pdf)
for more information. I start by using the correlation method.

``` r
valueclust <- cluster_summary(dataframe_bins, "COR")

plot(valueclust$hclust_result)
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/hierclust_cor-1.png)<!-- -->

You can see that there are 2 very outstanding groups, after that a few
groups split very rapidly. Because there is quite a “high-up” first
split in the groups on the right side, I decide to start with clustering
in 3 groups. For this I made another small function:

``` r
addGroups <- function(oriData, clusterData, breaks, DN){
  C1 <- cutree(clusterData, breaks) #cut the clustered data
  C1 <- as.data.frame(C1)
  C1$celldiv <- rownames(C1)
  colnames(C1) <- c(DN, "celldiv") #in my case the name of my variables is always "celldiv" but surely needs to be changed when exporting this function to other functionalities
  oriData <- merge(oriData, C1) #add cluster group name to original data
  return(oriData)
}
```

Now I can add group names to my datasets `cells_mean` and `cells_image`:

``` r
cells_mean <- addGroups(cells_mean, valueclust$hclust_result, 3, "COR")
cells_image_grouped <- merge(cells_image$rawdata_turned, cells_mean[,c("cell", "frame", "division", "COR")])
```

### 4.5 Visualizing the clustered data

And finally, I can have a look at my cells. Does it make sense?

First, I’ll visualize the data we used for the clustering: the mean
fluorescence over time. I use, as always, `ggplot2` for this.

``` r
library(ggplot2)

ggplot(cells_mean) + 
  geom_path(aes(x=percentage,
                y=x,
                group=celldiv)) +
  facet_grid(~COR)
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plot_clusters-1.png)<!-- -->

As you see, it’s a bit messy, but it seems like in the first group,
fluorescence goes up, in the second it goes down, and in the last it
stays more or less the same. I’ll make the plot a bit easier to look at
(note that I use the same color as I used in the track plots above):

``` r
reddish <- "#B63679FF"

ggplot(cells_mean) +
  geom_path(aes(x=percentage,
                y=x,
                group=celldiv),
            alpha=0.4) +
  facet_grid(~COR) +
  theme_minimal() +
  geom_smooth(aes(x=percentage,
                  y=x),
              color=reddish,
              fill=reddish) +
  ylab("Mean fluorescence intensity (AU)")
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plot_clusters2-1.png)<!-- -->

Now, let’s have a look at the kymographs of the three groups by division
percentage.

``` r
#make a list of  three kymo plots based on COR
threeKymos <- lapply(c(1:3), function(y)
  bactKymo(cells_image_grouped[cells_image_grouped$COR==y,], percDiv=TRUE, sizeAV=TRUE, timeD=TRUE)
)

#use arrangeGrob to plot them all on one page
plot(gridExtra::arrangeGrob(grobs=threeKymos, nrow=1))
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plot_kymos-1.png)<!-- -->

Now, finally, let’s have a look at the single kymographs of each group.
For this, I put them all in one big PDF.

``` r
listofgroupedkymos <- lapply(c(1:3), function(y) 
  gridExtra::arrangeGrob(
    grobs=bactKymo(cells_image_grouped[cells_image_grouped$COR==y,], sizeAV=TRUE, timeD=TRUE, legend=FALSE)
  )
)

cairo_pdf(filename="kymo-per-group.pdf", onefile=TRUE, width=20, height=20, pointsize=4)

lapply(listofgroupedkymos, function(x) plot(x))

dev.off()
```

When looking at the groups, it seems like in group one, the replisome
dissociates towards the end of the cell cycle and re-appears on one or
two sides of the cell. In some instances, however, there is no clear
association. In group 2, there is no or low fluorescence at the
beginning of the cell, but after that two replisomes associate and stay
until the end of the cycle. I think that in this group, association and
dissociation happens to quickly after each other to see within the 2
minute interval. In the last group, no clear dissociation, splitting, or
association takes place. These cells could be sick, but another
possibility is that the moment of “real” cell division is determined
wrongly by the segmentation program. This could be tested by imaging the
replisome together with a membrane marker.

I finally pick three group members for the plots of my figure. Group 1:
cell 294, group 2: cell 162, group 3: cell 103.

``` r
plot(gridExtra::arrangeGrob(
  grobs = bactKymo(cells_image_grouped[cells_image_grouped$cell%in%c(294, 162, 103),], 
           sizeAV=TRUE, 
           timeD=TRUE, 
           bins=16,
           legend=FALSE), 
  nrow=1)
)
```

![](Time-Lapse-of-DnaX-and-FtsZ_files/figure-gfm/plotkymo_examples-1.png)<!-- -->

-----

## Closing & references

This is the end of the tutorial on how to use BactMAP for visualizing
time-lapses, and to get started with your own custom data analysis. For
more tutorials and function information, check out the rest of our
[wiki](Home).

### References

[Montero, P., & Vilar, J. (2014). TSclust: An R Package for Time Series
Clustering. Journal of Statistical Software, 62(1), 1-43](https://www.jstatsoft.org/article/view/v062i01)

[Paintdakhi, A., Parry, B., Campos, M., Irnov, I., Elf, J., Surovtsev,
I., & Jacobs‐Wagner, C. (2016). Oufti: an integrated software package
for high‐accuracy, high‐throughput quantitative microscopy analysis.
Molecular microbiology, 99(4), 767-777.](www.oufti.org)

[Stylianidou, S., Brennan, C., Nissen, S. B., Kuwada, N. J., & Wiggins,
P. A. (2016). SuperSegger: robust image segmentation, analysis and
lineage tracking of bacterial cells. Molecular
microbiology, 102(4), 690-700.](https://github.com/wiggins-lab/SuperSegger/wiki)

[Caldas, V. E., Punter, C. M., Ghodke, H., Robinson, A., & van Oijen, A.
M. (2015). iSBatch: a batch-processing platform for data analysis and
exploration of live-cell single-molecule microscopy images and other
hierarchical datasets. Molecular
BioSystems, 11(10), 2699-2708.](http://singlemolecule.github.io/iSBatch/)
