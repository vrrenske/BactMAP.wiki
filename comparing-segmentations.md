
**In this tutorial, I will show you how you can use BactMAP to help you
decide which segmentation program you should use for your bug. I ran
this analysis for figure S1 and S2 of our preprint (coming soon), where
I compared the segmentation outputs of different programs (and people\!)
for both *S. aureus* and *S. pneumoniae* images. Here I’ll show you how to
recreate these
figures.**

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
install three packages: *tidyr*, *ggplot2* and *reshape2*. These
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

Then, finally, load the package into your environment so you can use
it’s functions:

``` r
library(bactMAP)
```

## 2\. Get the tutorial files on your computer.

Download the tutorial datasets
[here](https://veeninglab.com/f/comparing-segmentation.zip). Unzip and
save the files.

> Check the documentation of the *Staphylococcus aureus* subset
> [here](Comparing-Segmentations-of-Staphylococcus-aureus) and the *Streptococcus pneumoniae*
> subset [here](Comparing-Segmentations-of-Streptococcus-pneumoniae).

Now set your working directory to the folder where you saved the
tutorial files (or where your own files are).

> There are multiple ways to set your working directory: using the
> terminal, by prompting a GUI, or within Rstudio:

> 

``` r
setwd("type_the_correct_path_here") 
#or
setwd(choose.dir()) #directory picker GUI, doesn't work in MAC!
#or
```

> ![Setting the working directory in Rstudio](wdcapture.PNG)

## 3\. The analysis: importing your data

From here, I’ll go through the analysis of the *S. pneumoniae* image
analys (folder FigS2). You can do the whole analysis with the *S.
aureus* image (or your own data) analys instead.

For the *S. pneumononiae* analysis, I asked my colleagues if they could
segment this image. In this image, the cells are induced with
ZnCl<sub>2</sub> to induce the expression of a fluorescent protein. The
addition of ZnCl<sub>2</sub> leads to a chainy phenotype which is
particularly difficult to segment. Therefore I was curious if there was
a specific program performing better at this task than others. I was
also curious to see whether our personal preferences and beliefs (when
should 2 cells be split?) are influencing the outcome of the
segmentation.

![*S. pneumoniae* D39](phase_pneumo_comparing2.jpg)

Three of my colleagues and myself segmented the image. One of my
colleagues even did it twice using two different programs. You can find
the settings they used in the *.zip* folder you downloaded. Note: this
is just a quick, exploratory experiment we did - I hope this can be the
start of a proper and more thorough benchmarking\!

### 3.1 Loading the original *.TIFF* image

First, let’s put the original *.TIFF* image into our environment using
[`extr_OriginalStack()`](extr_Original). I’ll call the imported *.TIFF*
“pneumoTIFF”.

> All BactMAP functions which convert data from other programs to a
> standard dataframe (or list of dataframes) start with
> [`extr_`](Importing-data-using-BactMAP). If you want to know more
> about a specific function, you can check it out in the BactMAP
> documentation. For instance, when you want to know more
> [`extr_OriginalStack()`](extr_Original), type `?extr_OriginalStack` in
> your terminal for more information. You can also find it on the
> [wiki](Home).

``` r
pneumoTIFF <- extr_OriginalStack('FigS2/PHASE.tif')
```

Using `extr_OriginalStack()` the *TIFF* image is converted to a
dataframe with the variables *x*, *y* and *values*, where *x*/*y* are
the coordinates of each pixel and *values* is the grayscale value of
that *TIFF*. Instead of a single image, you can also upload TIFF stacks
using `extr_OriginalStack()`, but no multi-channel hyperstacks. To see
if the *TIFF* made it into R the right way, we can use BactMAP’s
[`plotRaw()`](https://github.com/vrrenske/BactMAP/wiki/Plots-using-TIFFs#plotraw)
to display the *TIFF* file.

``` r
plotRaw(tiffdata=pneumoTIFF)
```

![](comparing-segmentations_files/figure-gfm/tiff1-1.png)<!-- -->

That looks good. I’ll get back to the
[`plotRaw`](https://github.com/vrrenske/BactMAP/wiki/Plots-using-TIFFs#plotraw)
[later](#43-checking-the-cell-outlines-using-plotraw), let’s first get
all the segmentation datasets in R.

### 3.2 Load all segmentation datasets

We can use the specific [`extr_functions`](Importing-data-using-BactMAP)
to get the segmentation data into R. I’ll go through each of the progams
used by our lab members below.

> If you use the *S. aureus* dataset instead in this tutorial, check the
> sources of each dataset in the
> [documentation](Comparing-Segmentations-1) so you know which function
> to use for which subset. If you are using your own datasets, make sure
> to go through the [`extr_functions`](Importing-data-using-BactMAP) to
> see how you can import your data.

#### 3.2.1 SuperSegger

Jun used SuperSegger and Oufti to segment the image. Let’s first import
his SuperSegger mesh results using the function
[`extr_SuperSeggerCells()`](extr_SuperSeggerCells-and-extr_SuperSeggerClist).

> `extr_SuperSeggerCells()` requires the following variables:
> 
>   - the path where the SuperSegger data is saved
>   - the amount of frames you analyzed (in our case, just 1)
>   - (optional) the magnification converter you want to use. I saved
>     our magnification converters into BactMAP. Use the function
>     `getPixels2um()` to see which ones I saved, and
>     [\`?Pixels2um](pixels2um) for more information on how to add a new
>     conversion factor.
>   - the start number of your frames - this depends on the numbering of
>     the frames you analyzed. in our case, our frame has number 1 (the
>     folder with the information is called
“xy1”).

``` r
junSeg <- extr_SuperSeggerCells("FigS2/SgmentationTest.Jun/SuperSegger", 1, mag="100x_FRAP", startframe=1)
```

#### 3.2.2 Oufti

Jun also used [`Oufti`](www.oufti.org) to segment the image, just as
Clement did. We can get both of their analyses into the environment
using the function [`extr_Oufti`](extr_Oufti).

> `extr_Oufti` needs the following variables:
> 
>   - The MATLAB or CSV file output from Oufti
>   - (Optional) the magnification
converter.

``` r
junOuf <- extr_Oufti("FigS2/SgmentationTest.Jun/Oufti/PHASE.tif.mat", mag = "100x_FRAP")

clemOuf <- extr_Oufti("FigS2/Seg_Clement/PHASE_Clement.mat", mag="100x_FRAP")
```

#### 3.2.3 MicrobeJ

Lance used [`MicrobeJ`](www.microbej.com) for segmentation and saved the
contours of the cells as a *.csv*-file. Make sure you have an updated
version of MicrobeJ if you want to do this yourself. We use
[`extr_MicrobeJ()`](extr_MicrobeJ) to get Lance’s data into R.

> `extr_MicrobeJ` requires:
> 
>   - dataloc: the *countour* .CSV dataset output from MicrobeJ
>   - the magnification converter (Obligatory\! If you forget, the
>     function will ask you)
>   - (optional) spotloc: the output of detected Maxima from
MicrobeJ

``` r
lanceMic <- extr_MicrobeJ(dataloc="FigS2/Segmentation.Lance/Contour.csv", mag="100x_FRAP")
```

#### 3.2.4 Morphometrics

Finally, I used
[`Morphometrics`](https://simtk.org/projects/morphometrics) to get the
cell outlines. The function for importing Morphometrics output is
[`extr_Morphometrics()`](extr_Morphometrics).

> `extr_Morphometrics` requires:
> 
>   - The MATLAB *CONTOURS* output from Morphometrics
>   - (optional) the magnification
converter

``` r
renMorph <- extr_Morphometrics("FigS2/Morphometrics_Renske/PHASE_17-Jan-2019_CONTOURS.mat", mag="100x_FRAP")
```

## 4\. A closer look

Now we have six datasets in our environment, which are all large lists:
one [`raw image`](Raw-Images) output and five lists outputs of a phase
segmentation. Let’s have a closer look at these five
outputs.

### 4.1 The output of `extr_`-functions after importing segmentation data

Each output of our five segmentation imports is a
[list](http://www.r-tutor.com/r-introduction/list) including (at least)
the following items:

1.  [`cellList`](cellList): a dataframe which is the most direct
    translation of the original input file/files. different per
    segmentation program.
2.  [`mesh`](mesh): a dataframe with x/y coordinates of each cell & cell
    dimensions *(optional: rotated cell coordinates & dimensions in
    micron)*
3.  [pixel2um](pixels2um) : conversion factor pixel to micron used, for
    reference

> When extracting spot, object, genealogy or other data using an
> `extr`-function, you get other output\! Check out the [wiki](Home) for
> more information.

We can see the items in our lists quickly by using the command
**summary()**. For instance, for Clement’s output *clemOuf*:

``` r
summary(clemOuf)
```

    ##          Length Class      Mode   
    ## cellList 14     data.frame list   
    ## pixel2um  1     -none-     numeric
    ## mesh     20     data.frame list

In our case, we are mostly interested in the `mesh`.

### 4.2 The mesh

Let’s have a closer look at the `mesh` dataframe. You can access the
dataframes in each output using the **$**-operator. Below, I keep
working with Clement’s data to show what the mesh looks like, but you
can pick any of the datasets instead if you want.

The following commands can be very useful for exploring dataframes. Try
them\!

``` r
View(clemOuf$mesh)

head(clemOuf$mesh)

summary(clemOuf$mesh)
```

> In addition, the R package
> [`summarytools`](https://cran.r-project.org/web/packages/summarytools/vignettes/Introduction.html)
> offers ways to quickly visualize and summarize each variable in a
> dataframe. The function `dfSummary()` is a nice way to explore the
> members of our dataframe\!

You see that the `mesh` dataframe contains a lot of variables. They are
explained in more detail in the [`mesh` documentation](mesh).

>   - `X`, `Y`, `X_rot`, `Y_rot`, `Xrotum` & `Yrotum` are all
>     coordinates of cell outlines. `X` &`Y` are the original
>     coordinates, `X_rot` & `Y_rot` are those in pixels, where mid-cell
>     is at \[0,0\] and the length axis is parallel to the x axis, and
>     `Xrotum` & `Yrotum` are the same points in micron.
>   - `Xmid` and `Ymid` are the coordinates of each mid-cell.
>   - `cell` and `frame` correnspond to the cell ID and which image
>     frame it is (in our case, all is 1)
>   - `area`, `max.length` & `max.width` are cell area, maximum length
>     and maximum width. `max_um` is the maximum length in micron, wher
>     `maxwum` is the maximum width in micron.
>   - `angle` is the angle of the length axis of the cell to the x axis.
>     this is used to determine `X_rot` and `Y_rot`.
>   - `length`, `num`, `xy` and `steplength` are all Oufti-specific.
>     These variables are used to create the cell mesh. For more
>     information, check [`extr_Oufti()`](extr_Oufti)’s documentation
>     and [Oufti’s web page](www.oufti.org).

You see that the function `summary()` already gives you some insight in
the distribution of cell sizes within the dataset. [Later]() I’ll plot
the cell size distributions to compare the different segmentations to
each other, but let’s first compare the segmentations visually.

### 4.3 Checking the cell outlines using `plotRaw()`

I used [`plotRaw()`](Plots-using-TIFFs#plotraw) before to see whether
our TIFF loaded well, but just plotting a TIFF in R is not very
revolutionary when you have ImageJ on your computer as well\! However, I
found that it is pretty handy to plot your segmentation and/or spot
detection data over the TIFF to see whether everything checks out as you
expect. And of course, we can also use it to compare the different
segmentations made in the lab.

> The function `plotRaw()` uses the following input:
> 
>   - tiffdata (optional): a TIFF uploaded using
>     [`extr_OriginalStack()`](extr_Original)
>   - meshdata (optional): a *mesh* dataframe
>   - frameN: the frame number of your TIFF stack you want to show.
>     default = 1
>   - xrange and yrange (optional): if you want to zoom in, give a
>     vector with the minimum and maximum pixel number (example shown
>     below)
>   - viridisoption: specify color scheme (from viridis). default is
>     “inferno”
>   - meshcolor: the color of the cell outline. default = “white”
> 
> There are 3 input variables I won’t show in this tutorial, but which
> are useful to know about:
> 
>   - spotdata (optional): a spot dataframe or object dataframe
>   - spotcolor: the color of the detected spots. default = “yellow”
>   - valuerange: when showing TIFFs with low fluorescence signals
>     instead of phase-contrast TIFFs, you might want to remove high
>     signals to enhance contrast. Works similar to xrange/yrange. See
>     [the tutorial on localization plotting](Localization) for
>     examples.

Now, to plot the segmentation over the raw TIFF, you can use the
following command line. Note that *all* BactMAPs plots are made using
[`ggplot2`](https://ggplot2.tidyverse.org), which means that you can add
ggplot2 layers on top of each plot. I make use of this below and put a
custom title above my plot.

> There are two ways to call for an R package when you need it; you can
> 1) load the full package using the command `library()` or 2) use a
> single function from a package using the `::`-operator. In the
> beginning of this tutorial we used `library(bactMAP)` to load my R
> package. Below, I use the `::`-operator to call for
> `ggplot2`-functions.

``` r
plotRaw(pneumoTIFF, clemOuf$mesh) + ggplot2::ggtitle("Clement_Oufti")
```

![](comparing-segmentations_files/figure-gfm/segAll-1.png)<!-- -->

Now, if you want too zoom in, you can use the *xrange* and *yrange*
options of the function. To show another way to use ggplot2-layers, I
also change the color scheme to a non-viridis option: greyscale. Since
there was already a color scale specified inside the function (namely
“inferno”), it will give a warning, but that’s
fine\!

``` r
plotRaw(pneumoTIFF, clemOuf$mesh, xrange=c(800,1000), yrange=c(1400,1600)) + ggplot2::ggtitle("Clement_Oufti") + ggplot2::scale_fill_gradient(low="black", high="white")
```

![](comparing-segmentations_files/figure-gfm/segAll2-1.png)<!-- -->

Now we have had a look at the composition of Clement’s dataset, it’s
time to combine all datasets together to compare them.

## 5\. Combine all mesh frames using combineDataframes

### 5.1 The combineDataframes function

BactMAP’s `combineDataframes()` is a function which makes it easy to add
information from different experiments and/or microscopy channels
together. This works for `mesh`-dataframes, but it works equally for any
other group of datasets where you want to compare specific common
variables.

> The input of `combineDataframes()` is as follows:
> 
>   - listofdataframes: a list of the dataframes you wish to combine
>   - listofconditions: (optional) here you can name each experimental
>     condition (in the same order as the dataframes)
>   - listofchannels: (optional) here you can name each microscopy
>     channel (in the same order as the dataframe)

In our case, we don’t have different microscopy channels, so I give a
different name to each dataset in the variable *listofconditions*:

``` r
allFrames <- combineDataframes(listofdataframes = list(clemOuf$mesh, 
                                                       lanceMic$mesh, 
                                                       renMorph$mesh, 
                                                       junSeg$mesh, 
                                                       junOuf$mesh), 
                               listofconditions = list("Clement_Oufti",
                                                       "Lance_MicrobeJ",
                                                       "Renske_Morphometrics",
                                                       "Jun_SuperSegger", 
                                                       "Jun_Oufti"))
```

## 5.2 The output of combineDataframes

Now we have a dataset `allFrames`, with which we can continue working.

> The output contains: \* finalframe: this is the combined dataframe. it
> contains all *common variables* of the input dataframes, plus an
> additional column identifying the “condition” we put in. \*
> originaldata: because some variables are not common between all
> dataframes *and* because in some cases it is easier to work with,
> *originaldata* is a list containing the original dataframes, but also
> these have the extra identifier variable “condition”

I encourage you to use **View()**, **summarytools::dfSummary()** and the
other functions mentioned in [section 4.2](#42-The-mesh) to have a good
look at the data\!

## 6 Comparing meshes. Is there a difference?

Finally, we are there: the analysis\! Is there a difference in
segmentation between programs? And between people? Below, I’ll show how
to use *ggplot2* and basic R tools to get answers\! After that, we’ll
use BactMAP to go back to the segmentations and visualize them next to
each other.

### 6.1 Distribution of cell length

To plot the distribution of cell length, I can quickly make a box plot
or a violin plot of the cell distribution. For this, I use *ggplot2*, a
plotting system where you first give the basics (dataset, variables) to
`ggplot()`, after which you add layer upon layer to make it look nicer.

> Note that now I first load ggplot2, because I’m going to use a lot of
> ggplot2 functions below.

``` r
library(ggplot2)

ggplot(allFrames$finalframe, aes(x=condition, y=max_um)) + geom_violin()
```

![](comparing-segmentations_files/figure-gfm/plotd_1-1.png)<!-- -->

You can see that there is quite a difference in the distributions\! It’s
even so large, that I would like to get a bit more information on the
*single data points*. You can plot those using `geom_dotplot()` or
`geom_jitter()` instead of `geom_violin()`. However, there’s one issue.
Because the *mesh* dataset contains many points of x/y coordinates for
the outline of each cell, each cell is represented many times in the
dataset. Therefore, it is better to make the dataset smaller by only
taking the variables which are uniform per cell before doing any other
plotting - I do this by using the command `unique()`. A bonus point is
that a small dataset is always a bit faster to work
with\!

``` r
onePerCell <- unique(allFrames$finalframe[,c("cell", "frame", "condition", "max_um", "maxwum", "area")])
```

Now I have a dataset with only 1 row per cell, I can plot the single
data points. I also add a boxplot on top to show the distribution, use
`theme_minimal()` to get a white background and change the y axis label
using `ylab`. Check the documentation on
[`geom_dotplot`](https://ggplot2.tidyverse.org/reference/geom_dotplot.html)
and
[`geom_boxplot`](https://ggplot2.tidyverse.org/reference/geom_boxplot.html)
for more information on their layout options.

``` r
ggplot(onePerCell, aes(x=condition, y=max_um)) + #base plot
  geom_dotplot(binaxis="y", stackdir="center", binwidth=0.05, color=NA, fill="grey") + #dotplot over y axis, centered, grey fill
  geom_boxplot(fill="white", size=1, width=0.1, outlier.color=NA) + # small (width=0.1) boxplot, removed outliers 
  theme_minimal() + #black/white simple layout
  ylab("cell length (micron)") #y axis label
```

![](comparing-segmentations_files/figure-gfm/plotdistr-1.png)<!-- -->

I like to see the single data points because you get a better view of
the outliers. In the [last paragraph of this tutorial](#71-On-Plotting)
I’ll list a few extra options for plotting nice graphs.

### 6.2 Number of cells/segmentation

When looking at the previous graph, it looks like the amount of cells
found per segmentation is pretty similar. Let’s check just to be sure.
We can do that by having a look at the frequency table, or by plotting a
bar graph:

``` r
table(onePerCell$condition)
```

    ## 
    ##        Clement_Oufti            Jun_Oufti      Jun_SuperSegger 
    ##                  844                  952                  867 
    ##       Lance_MicrobeJ Renske_Morphometrics 
    ##                  806                  802

``` r
ggplot(onePerCell, aes(x=condition)) + geom_bar()
```

![](comparing-segmentations_files/figure-gfm/amounts-1.png)<!-- -->

Apart from cell length and number, we can also look at other cell
dimensions, as width or area. I will show these in [section
7](#7-extras).

### 6.3 Comparing segmentations using `plotRaw()`

To get answers to what is so different about the segmentations, I’ll go
back to viewing the segmentations using `plotRaw()`. I think it really
helps to see these outputs in the same way, as opposed to in the
different segmentation viewers. Viewing them in one go makes it much
easier to compare by eye.

You can plot all plots the way as we have done before for Clement’s
segmentation, but I’m a lazy person and I know that I now have one file
with a list of all dataframes (`allFrames$originaldata`), so I’m going
to use that. `lapply()` is a handy function which lets you do a command
on each member of a list. My function will be the same as I used for
Clement before, but I put it inside the `lapply` function:

``` r
listOfPlots <- lapply(allFrames$originaldata, 
                      #list with all dataframes with condition specified
                      function(x) 
                      #the 'x' stands for the member of the list 
                      #(so one of the datasets in allFrames$originaldata)
                          
                      plotRaw(tiffdata =pneumoTIFF, meshdata= x, xrange=c(800,1000),yrange=c(1400,1600)) + 
                      #this is now the plotRaw function, where you see the meshdata is specified as "x"
                      ggtitle(unique(x$condition))) 
                      #finally, I take the condition in dataframe "x" as the title, 
                      #so I know which plot belongs to who
```

Now I have a list of plots\! If you call for it in the terminal you will
get each plot plotted after each other. But I want to see them all in
one go\! For this, I use another handy function called `arrangeGrob()`
from the package `gridExtra`.

``` r
plot(
  gridExtra::arrangeGrob(grobs=listOfPlots,
                         ncol=3)
) #ncol specifies the number of plots you want next to each other. 
```

![](comparing-segmentations_files/figure-gfm/gridextra-1.png)<!-- -->

I think we cannot escape the fact that there is a big difference in the
segmentations of the different programs (and people\!). Before
speculating on why, I’ll do some simple statistical tests.

### 6.4. Significant difference?

To check whether the different conditions are similarly distributed, I
chose to do a Kruskal Wallis test followed by a Pairwise Wilcoxon Rank
Sum Test, which is, when adjusted, suitable for multiple testing. Here,
I only test the diffence in cell length, but you can do this for cell
width and area too.

``` r
onePerCell$condition <- as.factor(onePerCell$condition)

kruskal.test(max_um ~ condition, data = onePerCell)
```

    ## 
    ##  Kruskal-Wallis rank sum test
    ## 
    ## data:  max_um by condition
    ## Kruskal-Wallis chi-squared = 888.3, df = 4, p-value < 2.2e-16

``` r
pairwise.wilcox.test(onePerCell$max_um, onePerCell$condition, p.adjust.method="BH")
```

    ## 
    ##  Pairwise comparisons using Wilcoxon rank sum test 
    ## 
    ## data:  onePerCell$max_um and onePerCell$condition 
    ## 
    ##                      Clement_Oufti Jun_Oufti Jun_SuperSegger
    ## Jun_Oufti            <2e-16        -         -              
    ## Jun_SuperSegger      <2e-16        0.3370    -              
    ## Lance_MicrobeJ       <2e-16        <2e-16    <2e-16         
    ## Renske_Morphometrics <2e-16        <2e-16    <2e-16         
    ##                      Lance_MicrobeJ
    ## Jun_Oufti            -             
    ## Jun_SuperSegger      -             
    ## Lance_MicrobeJ       -             
    ## Renske_Morphometrics 0.0039        
    ## 
    ## P value adjustment method: BH

There can be many reasons why the segmentation is so different per cell.
The program might have a default cell width setting (as Oufti has, for
instance), making the cells extra fat or extra small. One program might
split the cells earlier than others. But people can also influence the
outcome (In the case of cell length, the two more similar results are
both from Jun\!). You might correct segmentations differently or put the
threshold a bit higher than someone else. I think the take home message
is to make sure that if you do cell size analysis, don’t assume you can
compare your output one on one with someone else, even if you use the
same program\!

## 7\. Extra’s

### 7.1 On plotting

There is **a lot** you can do to make a plot look nice. I just show a
few options below, but check [the ggplot2
vignette](https://ggplot2.tidyverse.org/) for the ggplot2 cheatsheet to
get a good overview of what is possible\!

Within BactMAP, I saved a few palettes for the use in heatmaps or for
categorical values. [`colorsCUD()`](Color-Palettes) gives you back a
list of the [CUD colorblind-friendly
palette](http://jfly.iam.u-tokyo.ac.jp/color/). Furthermore, BactMAP
uses the
[viridis](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html)
color scales a lot as standard heatmaps.

When it comes to plotting distributions, the following geoms (especially
combined) are good to check
    out:

  - [`geom_violin()`](https://ggplot2.tidyverse.org/reference/geom_violin.html)
  - [`geom_dotplot()`](https://ggplot2.tidyverse.org/reference/geom_dotplot.html)
  - [`geom_jitter()`](htps://ggplot2.tidyverse.org/reference/geom_jitter.html)
  - [`geom_boxplot()`](https://ggplot2.tidyverse.org/reference/geom_boxplot.html)
  - [`ggforce::geom_sina()`](https://www.rdocumentation.org/packages/ggforce/versions/0.2.2/topics/geom_sina)

Finally, there is a whole range of themes you can choose from. I mostly
use `theme_minimal()` and `theme_classic()`. Noteworthy is also
`theme_void()`, which removes *all* lines and text for you. This can be
handy for overview figures, I use it also in my function to plot single
cell towers ([`plotCellsTime()`](Time-Lapse-Analysis#plotcellstime))\!

Some examples:

``` r
width <- ggplot(onePerCell, aes(x=condition, y=maxwum)) + 
  geom_jitter(alpha=0.3, size=0.2) +
  stat_summary(fun.y = median, fun.ymin = median, fun.ymax = median, geom="crossbar") +
  theme_classic() +
  ylab("cell width (micron)") +
  ggtitle("Cell width distribution per segmentation")

area <- ggplot(onePerCell, aes(x=condition, y=area)) +
  geom_violin(draw_quantiles=(c(.25, .5, .75)), size=1, aes(fill=condition)) +
  scale_fill_manual(values=bactMAP::colorsCUD()) + 
  theme_light() +
  ylab("Cell area (pixel*pixel)") +
  ggtitle("Cell area distribution per segmentation") +
  theme(legend.position="none")

gridExtra::grid.arrange(width, area, ncol=1)
```

![](comparing-segmentations_files/figure-gfm/width_area-1.png)<!-- -->

### 7.2 More descriptive statistics

If you want to summarize your data, it can also be handy to use
`aggregate()` or `descr()`.

`aggregate()` takes data you put in front of the function, and
calculates your given `FUN` (in this case the median) by whatever you
put in
“`by`”:

``` r
medianPerCondition <- aggregate(onePerCell[,c("max_um", "maxwum", "area")], by=list("condition"=onePerCell$condition), FUN=median)

medianPerCondition
```

    ##              condition   max_um    maxwum     area
    ## 1        Clement_Oufti 2.122123 0.8750139 560.6055
    ## 2            Jun_Oufti 1.889762 0.8361367 475.5984
    ## 3      Jun_SuperSegger 1.879283 0.6799276 383.6188
    ## 4       Lance_MicrobeJ 1.458337 0.7064676 305.3750
    ## 5 Renske_Morphometrics 1.446555 0.7859416 393.4439

If you use `descr()` (a function from `summarytools`) together with
`with`, you can do something very similar: describe a given variable
(here: `max_um`) by another given variable (here: `condition`):

``` r
descriptionMax_um <- with(onePerCell, 
                          by(max_um, condition, summarytools::descr))
```

``` r
summarytools::view(descriptionMax_um)
```

![](descr.PNG)

### 7.3 Feedback

If you have any questions, requests or comments, please leave a message
at the [issues page of the BactMAP development
page](https::/github.com/vrrenske/BactMAP/issues) or send me a
[message](mailto:renske.vanraaphorst@unil.ch).
