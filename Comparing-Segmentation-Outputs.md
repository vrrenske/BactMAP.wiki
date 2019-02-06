

# Comparing segmentation outputs: same cells, same sizes?

In our lab, we use all kinds of different segmentation programs to
determine cell shape, size and internal fluorescence. I was wondering
whether those programs give similar results, or whether we should be
careful when comparing our results. Therefore I asked you to segment the
TIFF above using your favorite segmentation program. Finally, this
resulted in 5 datasets:

  - Jun: SuperSegger
  - Jun: Oufti
  - Lance: MicrobeJ
  - Clement: Oufti
  - Renske: Morphometrics

In this tutorial, you will use BacTMAP to:

  - Load & view TIFF image
  - Overlay different segmentation outputs
  - Compare cell number, sizes & shapes

I hope you have fun\! Please let me know if you get stuck anywhere by
sending me a private message on Slack
:)

## 1\. Getting started: download & install BacTMAP

### 1.1 Install devtools to get the newest version of BacTMAP from GitHub:

To install packages using R, you generally use the command
**install.packages**. However, some packages, like BactMAP, are still in
development and don’t exist in the R package database (yet). For these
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

### 2.1. Set your working directory to the folder with original files.

In my case, this is
“Y://GROUPS//gr\_Veening//Users//Renske//test\_labmembers”. There are
multiple ways to set your working directory: using the terminal, by
prompting a GUI, or within Rstudio. See what’s the easiest for you:

``` r
setwd("type_the_correct_path_here") 
#or
setwd(choose.dir()) #directory picker GUI, doesn't work in MAC!
#or
```

![Setting the working directory in Rstudio](wdcapture.PNG)

### 2.2 Load TIFF image

All BactMAP functions which convert data from other programs to a
standard dataframe (or list of dataframes) start with **extr\_**.

*Note:*

If you want to know more about a specific function, you can check it out
in the BactMAP documentation. For instance, when you want to know more
about **extr\_OriginalStack()**, type **?extr\_OriginalStack** in your
terminal for more information. I am currently working on the
documentation, so if you miss information or find an empty page where
you expected something, let me know\!

``` r
pneumoTIFF <- extr_OriginalStack('PHASE.tif')
```

Using **extr\_OriginalStack**, the TIFF image is converted to a
dataframe with the variables *x*, *y* and *values*, where *x*/*y* are
the coordinates of each pixel and *values* is the grayscale value of
that TIFF. Instead of a single image, you can also upload TIFF stacks
using **extr\_OriginalStack()**, but no multi-channel hyperstacks. To
see if the TIFF made it into R the right way, we can use bactMAP’s
**plotRaw()** to display the TIFF file.

``` r
plotRaw(tiffdata=pneumoTIFF)
```

![](pneumomeeting_Github_files/figure-gfm/tiff1-1.png)<!-- -->

Good to see the TIFF is there. I’ll come back in section
[3](#a-closer-look) on the options available in **plotRaw()** later,
let’s first get all segmentation datasets in R.

### 2.3 Load all segmentation datasets

We can use the specific **extr\_** functions to get the segmentation
data into R.

**SuperSegger**: the function below requires:

  - the path where the SuperSegger data is saved
  - the amount of frames you analyzed (in our case, just 1)
  - (optional) the magnification converter you want to use. I saved our
    magnification converters into BactMAP. Type **getPixels2um** to see
    which ones I saved, and **?Pixels2um** for more information on how
    to add a new conversion
factor.

<!-- end list -->

``` r
junSeg <- extr_SuperSeggerCells("SgmentationTest.Jun\\SuperSegger", 1, mag="100x_FRAP")
```

**Oufti**: the function below requires:

  - The MATLAB or CSV file output from Oufti
  - (Optional) the magnification
converter.

<!-- end list -->

``` r
junOuf <- extr_Oufti("SgmentationTest.Jun\\Oufti\\PHASE.tif.mat", mag = "100x_FRAP")

clemOuf <- extr_Oufti("Seg_Clement\\PHASE_Clement.mat", mag="100x_FRAP")
```

**MicrobeJ**: the function below requires:

  - dataloc: the *countour* .CSV dataset output from MicrobeJ (let me
    know if you need instructions on how to get this\!)
  - the magnification converter (Obligatory\! If you forget, the
    function will ask you)
  - (optional) spotloc: the output of detected Maxima from
MicrobeJ

<!-- end list -->

``` r
lanceMic <- extr_MicrobeJ(dataloc="Segmentation.Lance\\Contour.csv", mag="100x_FRAP")
```

**Morphometrics**

  - The MATLAB *CONTOURS* output from Morphometrics
  - (optional) the magnification
converter

<!-- end list -->

``` r
renMorph <- extr_Morphometrics("Morphometrics_Renske\\PHASE_17-Jan-2019_CONTOURS.mat", mag="100x_FRAP")
```

All these **extr\_** functions have a similar output format, so they can
easily be compared. Let’s explore this format in the next section.

## 3\. A closer look

### 3.1 The extr\_ output

Each output of the **extr\_** function above contains:

  - cellList: a dataframe which is the most direct translation of the
    original input file/files. different per segmentation program.
  - mesh: a dataframe with x/y coordinates of each cell & cell
    dimensions *(optional: rotated cell coordinates & dimensions in
    micron)*
  - pixel2um: conversion factor pixel to micron used, for reference

*Note:*

when extracting spot, object, genealogy or other data using an
extr-function, you get additional output

We can see what is part of the output quickly by using the command
**summary()**. For instance, for Clement’s output:

``` r
summary(clemOuf)
```

    ##          Length Class      Mode   
    ## cellList 14     data.frame list   
    ## pixel2um  1     -none-     numeric
    ## mesh     20     data.frame list

### 3.2 The mesh

The output we are looking at in this tutorial is called *mesh*. Let’s
have a closer look at the *mesh* dataframe. You can access the
dataframes in each output using the **$**-operator.

The following commands can be very useful for exploring dataframes. Try
them\!

``` r
View(clemOuf$mesh)

Head(clemOuf$mesh)

Summary(clemOuf$mesh)

install.packages('summarytools')

view(summarytools::descr(clemOuf$mesh))

view(summarytools::dfSummary(clemOuf$mesh))
```

For instance, *summarytools* offers a way to quickly visualize and
summarize each variable in a dataframe. This is a nice way to explore
the members of our dataframe\!  

Check the [explanation on the data structure](https://github.com/vrrenske/BactMAP/wiki/mesh) of the mesh for more information on the variables in the mesh dataframe.

### 3.3 Checking the outlines using plotRaw()

We used **plotRaw()** before to see whether our TIFF loaded well, but
just plotting a TIFF in R is a bit useless when you have ImageJ on your
computer as well\! However, I found that it is pretty handy to plot your
segmentation and/or spot detection data over the TIFF to see whether
everything checks out as you expect. And of course, we can also use it
to compare the different segmentations made in the lab\! Note that you
can also use **plotRaw** to plot *only* the segmentation without a tiff
below.

**plotRaw()** uses the following input:

  - tiffdata (optional): a TIFF uploaded using **extr\_OriginalStack()**
  - meshdata (optional): a *mesh* dataframe
  - frameN: the frame number of your TIFF stack you want to show.
    default = 1
  - xrange and yrange (optional): if you want to zoom in, give a vector
    with the minimum and maximum pixel number (example shown below)
  - viridisoption: specify color scheme (from viridis). default is
    “inferno”
  - meshcolor: the color of the cell outline. default = “white”

Then there are 3 input variables I won’t discuss in this tutorial, but
which are useful to know about:

  - spotdata (optional): a spot dataframe or object dataframe, we don’t
    go into detail about this now
  - spotcolor: the color of the detected spots. default = “yellow”
  - valuerange: when showing TIFFs with low fluorescence signals instead
    of phase-contrast TIFFs, you might want to remove high signals to
    enhance contrast. Works similar to xrange/yrange.

Now, to plot the segmentation over the raw TIFF, you can use the
following command line. Note that *all* BactMAPs plots are made using
*ggplot2*, which means that you can add ggplot2 layers on top of each
plot. In this case, I add a title:

``` r
plotRaw(pneumoTIFF, clemOuf$mesh) + ggplot2::ggtitle("Clement_Oufti")
```

![](pneumomeeting_Github_files/figure-gfm/segAll-1.png)<!-- -->

Now, if you want too zoom in, you can use the xrange and yrange options
of the function. To show another way to use ggplot2-layers, I also
change the color scheme to a non-viridis option: greyscale. Since there
was already a color scale specified inside the function (namely
“inferno”), it will give a warning, but that’s
fine\!

``` r
plotRaw(pneumoTIFF, clemOuf$mesh, xrange=c(800,1000), yrange=c(1400,1600)) + ggplot2::ggtitle("Clement_Oufti") + ggplot2::scale_fill_gradient(low="black", high="white")
```

    ## Scale for 'fill' is already present. Adding another scale for 'fill',
    ## which will replace the existing scale.

![](pneumomeeting_Github_files/figure-gfm/segAll2-1.png)<!-- -->

Now we have had a look at the composition of Clement’s dataset, it’s
time to combine all datasets together to compare them.

## 4\. Combine all mesh frames using combineDataframes

### 4.1 The combineDataframes function

BactMAP’s **combineDataframes()** is a function which makes it easy to
add information from different experiments and/or microscopy channels
together. This works for *mesh*-dataframes, but it works equally for any
other group of datasets where you want to compare specific common
variables.

The input of **combineDataframes()** is as follows:

  - listofdataframes: a list of the dataframes you wish to combine
  - listofconditions: (optional) here you can name each experimental
    condition (in the same order as the dataframes)
  - listofchannels: (optional) here you can name each microscopy channel
    (in the same order as the dataframe)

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

## 4.2 The output of combineDataframes

The output contains: \* finalframe: this is the combined dataframe. it
contains all *common variables* of the input dataframes, plus an
additional column identifying the “condition” we put in. \*
originaldata: because some variables are not common between all
dataframes *and* because in some cases it is easier to work with,
*originaldata* is a list containing the original dataframes, but also
these have the extra identifier variable “condition”

I encourage you to use **View()**, **summarytools::dfSummary()** and the
other functions mentioned in [section 3.2](#the-mesh) to have a good
look at the data\!

## 5 Comparing meshes. Is there a difference?

Finally, we are there: the analysis\! Is there a difference in
segmentation between programs? And between people? Below, I’ll show how
to use *ggplot2* and basic R tools to get answers\! After that, we’ll
use BactMAP to go back to the segmentations and visualize them next to
each other.

### 5.1 Distribution of cell length

To plot the distribution of cell length, I can quickly make a box plot
or a violin plot of the cell distribution. For this, I use *ggplot2*, a
plotting system where you first give the basics (dataset, variables) to
“ggplot”, after which you add layer upon layer to make it look nicer.

``` r
library(ggplot2)

ggplot(allFrames$finalframe, aes(x=condition, y=max_um)) + geom_violin()
```

![](pneumomeeting_Github_files/figure-gfm/plotd_1-1.png)<!-- -->

You can see that there is quite a difference in the distributions\! It’s
even so large, that I would like to get a bit more information on the
*single data points*. You can plot those using **geom\_dotplot()** or
**geom\_jitter()** instead of **geom\_violin()**. However, there’s one
issue. Because the *mesh* dataset contains many points of x/y
coordinates for the outline of each cell, each cell is represented many
times in the dataset\! Therefore, it is better to make the dataset
smaller by only taking the variables which are uniform per cell before
doing any other plotting - I do this by using the command **unique**. A
bonus point is that a small dataset is always a bit faster to work
with\!

``` r
onePerCell <- unique(allFrames$finalframe[,c("cell", "frame", "condition", "max_um", "maxwum", "area")])
```

Now I have a dataset with only 1 row per cell, I can plot the single
data points. I also add a boxplot on top to show the distribution, use
*theme\_minimal()* to get a white background and change the y axis label
using *ylab*. Check the documentation on *geom\_dotplot* and
*geom\_boxplot* for more information on their layout options.

``` r
ggplot(onePerCell, aes(x=condition, y=max_um)) +
  geom_dotplot(binaxis="y", stackdir="center", binwidth=0.05, color=NA, fill="grey") +
  geom_boxplot(fill="white", size=1, width=0.1, outlier.color=NA) +
  theme_minimal() +
  ylab("cell length (micron)")
```

![](pneumomeeting_Github_files/figure-gfm/plotdistr-1.png)<!-- -->

I like to see the single data points because you get a better view of
the outliers. In the [last paragraph of this
tutorial](6.1%20On%20Plotting) I’ll list a few extra options for
plotting nice graphs.

### 5.2 Number of cells/segmentation

When looking at the previous graph, it looks like the amount of cells
found per segmentation is pretty similar. However, it is nice to check\!
We can do that by getting the frequence table directly, or by plotting a
bar plot:

``` r
table(onePerCell$condition)
```

    ## 
    ##        Clement_Oufti            Jun_Oufti      Jun_SuperSegger 
    ##                  842                  952                  867 
    ##       Lance_MicrobeJ Renske_Morphometrics 
    ##                  806                  802

``` r
ggplot(onePerCell, aes(x=condition)) + geom_bar()
```

![](pneumomeeting_Github_files/figure-gfm/amounts-1.png)<!-- -->

Finally, we can also look at other cell dimensions, as width or area. I
will show these in [section 6.](#extras)

### 5.3 Comparing segmentations using plotRaw()

To get answers to what is so different about the segmentations, it is
probably the best to go back to plotting them on top of the TIFF. I
think it really helps to see these outputs in the same way, as opposed
to in the different segmentation viewers. Viewing them in one go makes
it much easier to compare by eye.

You can plot all plots the way as we have done before for Clement’s
segmentation, but I’m a lazy person and I know that I now have one file
with a list of all dataframes (*originaldata*), so I’m going to use
that. **lapply** is a handy function which lets you do a command on each
member of a list. So in this case, my list is *originaldata*. My
function will be the same as I used for Clement before, but I put it
inside the **lapply** function:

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
one go\! For this, I use another handy function called **grid.arrange**
from the package **gridExtra**.

![](pneumomeeting_Github_files/figure-gfm/gridextra-1.png)<!-- -->

I think we cannot escape the fact that the difference in segmentation is
pretty large. Having numbers is always nicer though, so in this last
subsection I’ll do a simple statistic test.

### 5.4. Significant difference?

To check whether the different conditions are similarly distributed, I
chose to do a Kruskal Wallis test followed by a Pairwise Wilcoxon Rank
Sum Test, which is, when adjusted, suitable for multiple testing. Here,
I only test the diffence in cell length, but you can do this for cell
width and area too.

    ## 
    ##  Kruskal-Wallis rank sum test
    ## 
    ## data:  max_um by condition
    ## Kruskal-Wallis chi-squared = 887.22, df = 4, p-value < 2.2e-16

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

## 6\. Extra’s

### 6.1 On plotting

There is **a lot** you can do to make a plot look nice. I just show a
few options below, but check [the ggplot2
vignette](https://ggplot2.tidyverse.org/) for the ggplot2 cheatsheet to
get a good overview of what is possible\!

Within BactMAP, I saved a few palettes for the use in heatmaps or for
categorical values. *colorsCUD()* gives you back a list of the [CUD
colorblind-friendly palette](http://jfly.iam.u-tokyo.ac.jp/color/),
while *showCurrentPalletes()* shows you the standard heatmaps based on
this palette which are available. Furthermore, BactMAP uses the
[viridis](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html)
color scales a lot as standard heatmaps.

When it comes to plotting distribution, the following geoms (especially
combined) are good to check out:

  - geom\_violin()
  - geom\_dotplot()
  - geom\_jitter()
  - geom\_boxplot()
  - ggforce::geom\_sina()

Finally, there is a whole range of themes you can choose from (the
package “ggthemes” even has one to mimic your excel from windows 95\!).
I mostly use *theme\_minimal()* and *theme\_classic()*. Noteworthy is
also *theme\_void()*, which removes *all* lines and text for you. This
can be handy for overview figures, I use it also in my function to plot
single cell towers\!

Some examples:

![](pneumomeeting_Github_files/figure-gfm/width_area-1.png)<!-- -->

### 6.2 More descriptive statistics

If you want to summarize your data, it can also be handy to use
**aggregate()** or **descr()**. Both are not very intuitive functions to
read, but I wanted to show you that they exist.

**aggregate** takes data you put in front of the function, and
calculates your given FUN (in this case the median) by whatever you put
in
“by”:

``` r
medianPerCondition <- aggregate(onePerCell[,c("max_um", "maxwum", "area")], by=list("condition"=onePerCell$condition), FUN=median)

View(medianPerCondition)
```

If you use **descr** together with **with**, you can do something very
similar: describe a given variable (here: max\_um) by another given
variable (here: condition):

``` r
descriptionMax_um <- with(onePerCell, 
                          by(max_um, condition, summarytools::descr))
```

``` r
summarytools::view(descriptionMax_um)
```

