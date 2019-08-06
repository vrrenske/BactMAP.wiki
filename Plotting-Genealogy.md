Use BactMAP & ggtree to plot SuperSegger data
================

**In this short tutorial I’ll show how to use BactMAP to convert your**
**[SuperSegger](https://github.com/wiggins-lab/SuperSegger/wiki) or**
**[Oufti](www.oufti.org) genealogy data into tree plots. While all other**
**parts of BactMAP contain fully automated plots, the tree plotting is a**
**little different. While I plan to automate the plots further in the**
**future, now this requires a little more coding on the user side. This**
**tutorial aims to help you use the beautiful**
**[ggtree](https://yulab-smu.github.io/treedata-book/) package and the**
**[igraph](https://igraph.org/redirect.html) package for plotting the**
**networks of cells, and use the**
**[ggplot-functionalities](https://ggplot2.tidyverse.org/) to change the**
**appearance of the plot the way you want.**

## 1\. Install BactMAP

To install bactmap, use the package devtools to install the newest
version directly from my github page.

``` r
#if you don't have devtools yet, run the following line:
#install.packages("devtools")

#otherwise, immediately run:
devtools::install_github("vrrenske/bactmap")

library(bactMAP)
```

## 2.1 Get the tutorial data

If you want to run this tutorial using example data, you can load the
[“ssbB”-datasets](treedata) which are saved [here](https://veeninglab.com/f/example_datasets.zip). 
To get more information on the biological meaning of the dataset, check the
[documentation](Example-Datasets-in-BactMAP).

To load the datasets, download and unzip ["example_datasets.zip"](https://veeninglab.com/f/example_datasets.zip).
Set your path to the folder where you saved your downloaded files (for instance, using `setwd("Path/to/your/folder")`).

Now, open the following files:

``` r
load("ssbB_meanfluo.RDA")
load("ssbB_phylos.RDA")
load("ssbB_network.RDA")

myTreeDF <- ssbB_meanfluo
myTreeNetwork <- ssbB_network
myTreePhylo <- ssbB_phylos
```

## 2.2 Import your own data from SuperSegger

Of course you can also run this tutorial using your own data. If you
used SuperSegger to analyze your timelapse movie, make sure you save
your
[`Clist`](https://github.com/wiggins-lab/SuperSegger/wiki/The-clist-data-file).
BactMAP takes the `clist.data` out of the matlab file and converts it to
a set of dataframes and network data:

``` r
#load your matlab "clist" from your directory
mySupSegFile <- file.choose()

#extract your supersegger data. 
myTreeData <- extr_SuperSeggerClist(mySupSegFile)
```

Check the output of `myTreeData` here by running the following command:

``` r
summary(myTreeData)
```

The output of `extr_SuperSeggerClist()` is a list of dataframes and
networks:

  - **cellList**: this is a copy of the `clist`, unmodified by BactMAP

  - **network**: this is the cell genealogy information saved as a
    [`igraph`](https://igraph.org/redirect.html) network.

  - **generation\_lists**: this is the phylogenetic tree (or
    phylogenetic trees) saved as a [`phylo`](http://ape-package.ird.fr/)
    object. The [`ggtree`](https://yulab-smu.github.io/treedata-book/)
    package and other network packages recognize the data as a
    phylogenetic tree.

  - **generation\_dataframes**: this is the dataframe (or multiple, if
    there are multiple trees) containing the phylogenetic information
    plus some extra fields which are characteristics of each cell. If
    you -for instance - measured mean fluorescence while running your
    SuperSegger analysis, this will be saved here.

In this tutorial, we will use the `generation_lists`, `network` and
`generation_dataframes`. Now, let’s take the three datasets out of the
list and name them, so it’s a bit easier to work with. To access members
of a list, use the `$`-operator.

``` r
myTreeDF <- myTreeData$generation_dataframes
myTreePhylo <- myTreeData$generation_lists
myTreeNetwork <- myTreeData$network
```

If you like, you can save & close `myTreeData`:

``` r
#save
save(myTreeData, file="myTreeData.Rda")
#close
rm(myTreeData)
```

## 2.3 Import your own data from Oufti

You can also use data from Oufti to generate trees. After cell
segmentation in Oufti, make sure you save your output either as a `.mat`
or a `.csv` file. After that, import your data using
[`extr_Oufti`](extr_Oufti) as shown below. Specify that you want to get
genealogy information by setting the argument `phylo=TRUE`:

``` r
#load your matlab or csv oufti output from your directory
myOuftiFile <- file.choose()

#extract your oufti data
myTreeData <- extr_Oufti(myOuftifile, phylo=TRUE)
```

You can check the output of `myTreeData` by using the following command:

``` r
summary(myTreeData)
```

You see that a lot of different datasets are included in the
[`extr_Oufti`](extr_Oufti) output list. How many depends on the type of
analysis you did. Check all the optional outputs [here](extr_Oufti).

For this tutorial, we are interested in the dataset `timelapsedata`,
which in turn is a list of different datasets. Out of these datasets, we
will use `generation_lists`, `network` and `generation_dataframes`:

  - **network**: this is the cell genealogy information saved as a
    [`igraph`](https://igraph.org/redirect.html) network.

  - **generation\_lists**: this is the phylogenetic tree (or
    phylogenetic trees) saved as a [`phylo`](http://ape-package.ird.fr/)
    object. The [`ggtree`](https://yulab-smu.github.io/treedata-book/)
    package and other network packages recognize the data as a
    phylogenetic tree.

  - **generation\_dataframes**: this is the dataframe (or multiple, if
    there are multiple trees) containing the phylogenetic information
    plus some extra fields which are characteristics of each cell. If
    you -for instance - measured mean fluorescence (`Signal0-2` in the
    case of Oufti), it will be saved here.

Now, let’s take the three datasets out of the list and name them, so
it’s a bit easier to work with. To access members of a list, use the
`$`-operator:

``` r
myTreeDF <- myTreeData$timelapsedata$generation_dataframes
myTreePhylo <- myTreeData$timelapsedata$generation_lists
myTreeNetwork <- myTreeData$timelapsedata$network
```

If you like, you can save & close `myTreeData`:

``` r
#save
save(myTreeData, file="myTreeData.Rda")
#close
rm(myTreeData)
```

## 3\. Have a first look at your data

Allright\! We have our three connected datasets `myTreeDF`,
`myTreePhylo` and `myTreeNet`, either from the [example data](treedata),
or your own data imported from
[SuperSegger](extr_SuperSeggerCells-and-extr_SuperSeggerClist) or
[Oufti](extr_Oufti). Let’s have a better look at each of them\!

Here, `myTreeDF` is a data frame containing all the information needed
to build a tree, plus some extra fields which are characteristics of
each cell, for instance `meanfluo`. These characteristics where recodred
by SuperSegger, the program I used to generate this dataset. To see the
data frame; use `View()`:

``` r
head(myTreeDF)
```

    ##   node cell birth death edgelength fluorsum fluormean fluorsum_D
    ## 1  105    1     1     1          0   142476  473.3422     142476
    ## 2  106    2     1     1          0   117816  473.1566     117816
    ## 3  107    3     1     8          7    76344  474.1863     129799
    ## 4  108    4     1     1          0    95546  475.3532      95546
    ## 5  109    5     1     5          4    81153  474.5789     116804
    ## 6  110    6     1     8          7    78298  474.5333     152386
    ##   fluormean_D parent child1 child2 root nodelabel
    ## 1    473.3422    104     10     11    0         0
    ## 2    473.1566    104     12     13    0         0
    ## 3    466.9029    104     24     25    0         0
    ## 4    475.3532    104     14     15    0         0
    ## 5    469.0924    104     20     21    0         0
    ## 6    463.1793    104     28     29    0         0

What I saved as `myTreePhylo` is a [`phylo`](http://ape-package.ird.fr/)
object. This object principally contains the same data as `myTreeDF`,
but it is saved in such a way that the
[`ggtree`](https://yulab-smu.github.io/treedata-book/) package and other
network packages recognize the data as a phylogenetic tree. You can have
a look at the data structure by using `View()` again:

``` r
summary(myTreePhylo)
```

    ## 
    ## Phylogenetic tree: myTreePhylo 
    ## 
    ##   Number of tips: 103 
    ##   Number of nodes: 95 
    ##   Branch lengths:
    ##     mean: 7.923858 
    ##     variance: 34.69315 
    ##     distribution summary:
    ##    Min. 1st Qu.  Median 3rd Qu.    Max. 
    ##       0       3       8      12      31 
    ##   Root edge: 0 
    ##   First ten tip labels: 26 
    ##                         36
    ##                         37
    ##                         54
    ##                         55
    ##                         66
    ##                         67
    ##                         75
    ##                         81
    ##                         88
    ##   First ten node labels: 0 
    ##                          1
    ##                          2
    ##                          3
    ##                          4
    ##                          5
    ##                          6
    ##                          7
    ##                          8
    ##                          9

Finally, `myTreeNetwork` is an
[`iGRAPH`](https://igraph.org/redirect.html) network. This network again
contains the connections between the daughter and mother cells, but then
in a different format, more commonly used to plot network data (for
instance social networks, or protein cascades). We’ll look into how we
can use this [later in the tutorial](#5.1-Other-Network-Plots), but for
now you can already have a quick look by plotting the network. For this, first
install and load `igraph`:

```r
install.packages("igraph")
library("igraph")
```

Now, you can plot the network:

``` r
plot(myTreeNetwork)
```

![](Plotting-Genealogy_files/figure-gfm/plot_network-1.png)<!-- -->

## 4\. Plot your data using plotTreeBasic & ggtree

To get you started with a tree plot of your cells in a time-lapse,
`bactMAP` contains the
[`plotTreeBasic()`](https://github.com/vrrenske/BactMAP/wiki/Time-Lapse-Analysis#plottreebasic)
function. This function uses
[`ggtree`](https://yulab-smu.github.io/treedata-book/) &
[`ggplot2`](https://ggplot2.tidyverse.org) to build a basic ggplot of a
phylogenetic tree. I will guide you through how to use the function, and
how to customize your plot.

*Note that you can also choose to immediately start building a plot from
scratch. If you are already skilled with
[`ggplot2`](https://ggplot2.tidyverse.org) I’d recommend reading through
the [`ggtree cookbook`](https://yulab-smu.github.io/treedata-book/) to
see what options are available.*

For now, we’re moving on to building trees\! I’ll show you four examples
of how to build & pimp your plots:

### 4.1 Basic Tree

To build a basic tree, just use
[`plotTreeBasic()`](https://github.com/vrrenske/BactMAP/wiki/Time-Lapse-Analysis#plottreebasic)
as below. Note that when I make a plot, I assign a name to it (in the
example below that’s `tree1`). The plot won’t show in your Rstudio, it
will just assign it. Only when you call your plot, like in the second
below, it will show:

``` r
#make plot
tree1 <- plotTreeBasic(myTreePhylo)

#show plot
tree1
```

![](Plotting-Genealogy_files/figure-gfm/tree1-1.png)<!-- -->

As you see, this produces a tree without any additions. The length of
the tree branches corresponds to the time (in frames) of your timelapse
movie, but there is no x-axis visible because
[`ggtree`](https://yulab-smu.github.io/treedata-book/) standardly uses
an “empty” background theme. You can change this yourself. Check [the
ggplot theme
options](https://ggplot2.tidyverse.org/reference/theme.html) for more
information on how to change parts of a ggplot-theme.

If you have never used [`ggplot2`](https://ggplot2.tidyverse.org)
before, you will first need to install the package:

``` r
#install ggplot2
install.packages("ggplot2")
```

Now [`ggplot2`](https://ggplot2.tidyverse.org)is installed, you can load
the package. While you only need to install a package once, you will
have to re-load a package you want to use in every new R session. The
command for loading is `library()`.

``` r
library(ggplot2)
```

Now I have [`ggplot2`](https://ggplot2.tidyverse.org) loaded, I can
change the x axis. I do this by adding layers on top of my previous plot
`tree1` using the `+`-operator. The first layer `theme()` adds axis
text, ticks and gray, dotted gridlines. The second layer `xlab()` adds a
new x-axis title ("Time (frames)). After I built the new tree `tree2`, I
call it so I can have a
look:

``` r
#add axis numbers (axis.text.x), axis ticks (axis.ticks.x) & gridlines (panel.grid.major.x) in function "theme()"

#add x-axis label using xlab()

tree2 <- tree1 + 
  theme(axis.text.x = element_text(), 
        axis.ticks.x=element_line(), 
        panel.grid.major.x = element_line(color="light grey", linetype="dotted")) + 
  xlab("Time (frames)")

#show plot
tree2
```

![](Plotting-Genealogy_files/figure-gfm/tree1.1-1.png)<!-- -->

Now that looks better. However, I still have no clue which cell is
which\! To change this, I use
[’geom\_label()`or`geom\_text\`](https://ggplot2.tidyverse.org/reference/geom_text.html).

The cell number whill show at the point where the given cell will split.
If you like the cell numbers to be on the point where it is born
instead, change the x-location by subtracting the branch length:

``` r
#tree with cell labels at "split-point"
tree3 <- tree2 + geom_label(aes(label=label))

#tree with cell labels at birth
tree4 <- tree2 + geom_label(aes(label=label, x=x-branch.length))
```

![](Plotting-Genealogy_files/figure-gfm/figures-1.png)<!-- -->

Each extra layout feature can be added on top of the plot I made before
as a layer. This works quite nicely, because this way I can make my plot
and adjust it part by part.

As you see there are still many things you can change in the appearance
to make it look better: the cell labels are very crowded, so you can
change the size of the plot vs the size of the labels. Check the
[ggplot2 Vignette](http://ggplot2.tidyverse.org/) for the wide range of
options. More rigorously, you could choose to start again with another
[`ggtree`](https://yulab-smu.github.io/treedata-book/) layout in the
first place, for instance a circular layout.
[Here](https://bioconductor.org/packages/devel/bioc/vignettes/ggtree/inst/doc/treeVisualization.html)
you can find all layout options. I will show you how to use it in
`plotTreeBasic()` below, but let’s first add some data features to the
plot.

### 4.2 Tree with fluorescence data

It’s nice to know which cell originates from which, but finally that’s
only interesting if we know the cell attributes. In the example dataset,
we are curious whether the internal cell fluorescence is inherited from
the mother cell. To put this information into the trees, we have to add
the dataset `myTreeDF` which includes the fluorescence information to
our tree.

If I just plot the tree coming out of `plotTreeBasic()`, it’s just a
boring tree without any other things, so I’ll add the same x-axis lines
as I did before. After that, let’s color all tree nodes based on cell
fluorescence. I put the nodes at the place of cell birth. Because I
don’t like the standard colors of R that much, I add the [`viridis
color
palette`](https://cran.r-project.org/web/packages/viridis/vignettes/intro-to-viridis.html).
Finally, because the standard tree layout omits figure legends, I’ll put
the figure legend on the right side to make sense of the colors.

Let’s do this layer by layer:

``` r
treefluo <- plotTreeBasic(myTreePhylo, myTreeDF)
```

``` r
#add basics:
treefluo1 <- treefluo + theme(axis.text.x = element_text(), #make axis numbers visible
              axis.ticks.x=element_line()) + #add axis ticks
            xlab("Time (frames)")  #x axis label
```

``` r
#add point colors:            
treefluo2 <- treefluo1 + geom_point(aes(x=x-branch.length, color=fluormean)) + #add cell fluorescence at cell birth
            scale_color_viridis_c() + #add different color scale
            theme(legend.position="right") #add legend
```

Type the plot name (`treefluo1` for instance) in your console to see the
intermediate plots. Here is `treefluo2`:

![](Plotting-Genealogy_files/figure-gfm/showplots1-1.png)<!-- -->

What still looks a bit stupid to me, is that the last lines of each
branch don’t have a colored dot yet. Now that makes sense, because I
just plotted the mean fluorescence at **cell birth** (`fluormean`). I
can add the mean fluorescence at **cell death** (`fluormean_D`) at only
the ends of each branch using
[`geom_tippoint()`](https://www.rdocumentation.org/packages/ggtree/versions/1.4.11/topics/geom_tippoint).

``` r
treefluo3 <- treefluo2 + 
  geom_tippoint(aes(color=fluormean_D))  #added tip points
```

Also, I would like the dots to be a bit bigger. This I have to change in
`geom_point()`; which means that I have to go back a few steps in my
plot to make it work. I take `treefluo1` as my basis, then I add all
layers on top again, but I specify the size of the dots with `size=4`
inside the `geom_point()` and `geom_tippoint()`
functions:

``` r
treefluo4 <- treefluo1 + geom_point(aes(x=x-branch.length, color=fluormean), size=4) + #add cell fluorescence at cell birth, change dot size to 4
                        geom_tippoint(aes(color=fluormean_D), size=4) +  #added tip points, dot size 4
                        scale_color_viridis_c() + #add viridis color scale
                        theme(legend.position="right") #add legend
```

Now, my final plot looks like this:

![](Plotting-Genealogy_files/figure-gfm/showplots-1.png)<!-- -->

### 4.3 Tree with different layout

You might decide that another layout makes more sense for you. You can
flip the plot or reverse the scales (check out the [ggplot2
vignette](https://ggplot2.tidyverse.org/) for options\!), or pick one of
the [ggtree
layouts](https://www.bioconductor.org/packages/3.7/bioc/vignettes/ggtree/inst/doc/treeVisualization.html#layout).
I go for a circular layout this time. In this way the time scale is
still intuitive, and there is more space between the cells so I can
label them without making the plot too
big:

``` r
#make the tree but now with other layout! angle=0 means that the whole circle will be filled with our plot.
angletree <- plotTreeBasic(myTreePhylo, myTreeDF, layout="fan", open.angle=0)

#basic tree, I change the theme so gridlines appear. 
angletree1 <- angletree + 
  theme_bw() + 
  theme(axis.text.x=element_blank()) + 
  xlab("Time (frames)")

#now I add both the colored points & the cell labels again.
angletree2 <- angletree1 + 
  geom_point(aes(x=x-branch.length, color=fluormean), size=8) +
  geom_tippoint(aes(color=fluormean_D), size=5) + 
  geom_label(aes(x=x-branch.length, label=label), color=NA, fill="white", alpha=0.5, size=1) + 
  #I also make a seethrough background label so you can see the text over the colored dots
  geom_text(aes(x=x-branch.length, label=label), size=3) +
  scale_color_viridis_c(option="inferno")
```

Again, call for the plots if you want to see them in your console\! Here
are three plots I just made (if you’re interested: I arranged them using
[`gridExtra::grid.arrange()`](https://cran.r-project.org/web/packages/gridExtra/vignettes/arrangeGrob.html)):

![](Plotting-Genealogy_files/figure-gfm/figuresangles-1.png)<!-- -->
![](Plotting-Genealogy_files/figure-gfm/figuresangles2-1.png)<!-- -->

### 4.4 Change the y-axis of the plot

In tree and network plots, the y axis of the plot is normally just
arbitrary to generate enough space between the nodes and tips of the
tree. However, you can change the y-axis to something with more meaning,
like the fluorescence of the cells in our case.

It is possible but quite tricky to play with the y-axis data in ggtree
objects, therefore I added the feature into the `plotTreeBasic()`
function. To use it, set `yscalechange` to `TRUE`. Here’s two examples
of plots, one with the regular “rectangular” layout, and one where the
layout is set to “slanted”.

``` r
#add the basic plot again:

yplot_rectangular <- plotTreeBasic(myTreePhylo, myTreeDF, yscalechange=TRUE, ydata="fluormean_D")

yplot_slanted <- plotTreeBasic(myTreePhylo, myTreeDF, yscalechange=TRUE, ydata="fluormean_D", layout="slanted")
```

![](Plotting-Genealogy_files/figure-gfm/figs_yplots-1.png)<!-- -->

You can see that in our case, it becomes quite messy. Partly because we
have no information on fluorescence between birth & death, partly
because all lines are just walking through each other so it’s impossible
to follow any cell, and partly because the change in fluorescence is
pretty sudden. We can make it a bit easier on our eyes by picking a
group of cells to focus on. From the “angletree2” figure above, it seems
that cell 28 seems quite an interesting parent cell: one of it’s
children becomes very, very fluorescent, the other not. It’s a bit hard
to see who is the parent of cell 28 in the plot though\! Let’s find out
by looking in `myTreeDF`. I want to see the column of cell 28 to find
out which cell is the parent. This I can do by subsetting:

``` r
myTreeDF[myTreeDF$cell==28,]
```

    ##    node cell birth death edgelength fluorsum fluormean fluorsum_D
    ## 28  131   28     9    16          7    75096  466.4348     133917
    ##    fluormean_D parent child1 child2 root nodelabel
    ## 28    469.8842    110     52     53    0         6

Here you can see that the `node`=131, `cell`=28, `parent`=110 and
`nodelabel`=6. `node` and `parent` are the numbers which indicate their
location on the tree. `node` corresponds to `cell`, where `parent`
corresponds to `nodelabel`. So long story short, the parent of cell 28
is cell number 6.

Let’s highlight this “clade” by putting `showClade=TRUE` and
`cellNumber=6` into `plotTreeBasic()`:

``` r
yplot_clade <- plotTreeBasic(myTreePhylo, myTreeDF, 
                              yscalechange=TRUE, ydata="fluormean_D", 
                              showClade=TRUE, cellNumber=6, lines=TRUE, colors=TRUE,
                              layout="slanted")


yplot_clade + 
  scale_linetype_manual(values=c("dotted", "solid")) + 
  scale_color_manual(values=c("grey", "black")) +
  geom_point(aes(fill=fluormean_D, color=group),shape=21,
             linetype="solid", size=3) +
  scale_fill_viridis_c() 
```

![](Plotting-Genealogy_files/figure-gfm/add_clade-1.png)<!-- -->

## 5\. More tree & network manipulation

There are many more possibilities for tree & network manipulation within
the ggplot realm you can discover. Just for fun, I’ll show two cool
possibilities:

### 5.1 Other network plots

The reason I added the igraph network in the output of SuperSegger and
Oufti is that it makes it easier to use other network plotting options
than [`ggtree`](https://yulab-smu.github.io/treedata-book/).
Technically, the types of trees we are plotting are no phylogenetic
trees, they are networks with a time element. Therefore, you might
prefer other network plotting options. Here I’ll give a very brief
introduction to [`ggraph`](https://github.com/thomasp85/ggraph).

If you want to install [`ggraph`](https://github.com/thomasp85/ggraph),
run the following lines:

``` r
install.packages("ggraph")
```

Then, load the package. Check the vignette’s on the [`ggraph` github
page](https://github.com/thomasp85/ggraph) for more information.
Essentially, this package is a set of additions to the
[`ggplot2`](tidyverse.org/ggplot2) functions specified for networks,
with functions as `geom_edge()` and `geom_node_point()`.

Here I just make a simple network plot without x/y-labels and a minimal
theme:

``` r
library(ggraph)

ggraph(myTreeNetwork, 'dendrogram') + 
  geom_edge_diagonal() +
  geom_node_point() +
  xlab("") +
  ylab("") +
  theme_minimal() +
  theme(axis.text = element_blank()) 
```

![](Plotting-Genealogy_files/figure-gfm/ggraph-1.png)<!-- -->

As you see, this plot doesn’t show the `edgelength` (or division time),
in contrary to the plots we made above. In general I find the ggraph
networks a bit more difficult to manipulate when it comes to x/y-scales,
which is one of the reasons why I chose to base the tree plots in
`bactMAP` on [`ggtree`](https://yulab-smu.github.io/treedata-book/).
However, that doesn’t mean it is impossible\! If you figure out an
improved way for plotting time-based networks, let me know\!

## 5.2 Follow the node using plotly

To follow up on 4.4: it is quite hard to see the generation change in
fluorescence, but what if we can follow the mother-daughter cells over
time in the graph? Let’s do a quick animation.

First I make the clade plot again, then I group my cells in groups when
they split. After that, I add a variable `frame` into my `geom_point()`
to indicate what I want to change in my animation: these are the groups
in which I want my cells to appear. Finally, I use the package
[`plotly`](plot.ly) to animate the plot.

``` r
yplot_clade <- plotTreeBasic(myTreePhylo, myTreeDF, 
                              yscalechange=TRUE, ydata="fluormean_D", 
                              showClade=TRUE, cellNumber=6, lines=TRUE, colors=TRUE,
                              layout="slanted")

yplot_clade$data$birthgroup <- as.character(cut(yplot_clade$data$death, 8, labels=1:8))
yplot_clade$data$birthgroup[yplot_clade$data$group==0] <- "0"

yplot_clade_animate <- yplot_clade + 
  scale_linetype_manual(values=c("dotted", "solid")) + 
  scale_color_manual(values=c("grey", "black")) +
  geom_point(data=yplot_clade$data[yplot_clade$data$group!=0,],aes(fill=fluormean_D, frame=birthgroup),shape=21,
             linetype="solid", size=3) +
  scale_fill_viridis_c() +
  theme(legend.position="none")
```

Then run the following to turn it into an animation:

``` r
install.packages("plotly")
library(plotly)
ggplotly(yplot_clade_animate)
```

## 6\. Some remarks

What you probably are still waiting for (at least I would\!) is plots
where the intermediate states of the cell cycle are also put inside the
phylogenetic tree. This is still in the making. Another thing which I
would really like to add is single cell images.

If you have other ideas, suggestions, questions or remarks, please let
me know.

## 7\. References

Wickham, Hadley. 2009. Ggplot2: Elegant Graphics for Data Analysis. 1st
ed. Springer.

Yu, Guangchuang, David K. Smith, Huachen Zhu, Yi Guan, and Tommy
Tsan-Yuk Lam. 2017. “Ggtree: An R Package for Visualization and
Annotation of Phylogenetic Trees with Their Covariates and Other
Associated Data.” Methods in Ecology and Evolution 8 (1):28–36.
<https://doi.org/10.1111/2041-210X.12628>.

Cass, J. A., Stylianidou, S., Kuwada, N. J., Traxler, B. and Wiggins, P.
A. (2017), Probing bacterial cell biology using image cytometry.
Molecular Microbiology. <doi:10.1111/mmi.13591>

Stylianidou, S., Brennan, C., Nissen, S. B., Kuwada, N. J., & Wiggins,
P. A. (2016). SuperSegger: robust image segmentation, analysis and
lineage tracking of bacterial cells. Molecular Microbiology, 102(4),
690-700
