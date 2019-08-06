Phylogeny
================

When the cell ancestry is tracked by Oufti or SuperSegger, BactMAP
creates a set of data types describing this. Since the method of describing
ancestry (through “nodes”, “clades” and “edges”) comes from phylogenetic
trees, this set is called the *phylogeny*-set. It includes:

## Phylo

`Phylo` is a phylo object (see the [`ape`](http://ape-package.ird.fr/)
package for more information) containing the information on how cells
relates to each other and how long the lifetime of each cell is. An example
package you can download [here](https://veeninglab.com/f/example_datasets.zip) is `ssbB_phylos`:

``` r
load("ssbB_phylos.Rda")
summary(ssbB_phylos)
```

    ##             Length Class  Mode     
    ## edge        394    -none- numeric  
    ## tip.label   103    -none- character
    ## Nnode         1    -none- numeric  
    ## root.label    1    -none- character
    ## node.label   95    -none- character
    ## edge.length 197    -none- numeric  
    ## root.edge     1    -none- numeric

## Network

`Network` contains the same information as `phylo`, but it is organized
as an [`igraph`](https://igraph.org/redirect.html), making it compatible
with network plotting packages as
[`ggraph`](https://www.data-imaginist.com/2017/ggraph-introduction-layouts/).
An example of a network dataset in the example datasets folder of bactMAP (download [here](https://veeninglab.com/f/example_datasets.zip) and is named
`ssbB_network.Rda`:

``` r
load("ssbB_network.Rda")

library(igraph)
```

    ## 
    ## Attaching package: 'igraph'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     decompose, spectrum

    ## The following object is masked from 'package:base':
    ## 
    ##     union

``` r
plot(bactMAP::ssbB_network)
```

![](phylogeny_files/figure-gfm/pressure-1.png)<!-- -->

## Data\_attributes

`Phylo` and `Network` are accompanied by `data_attributes`, a dataframe
containing the data included in the analysis (this can be cell
fluorescence, size or spot localization) combined with the cell’s
genealogy identifiers (`node`, `parent`, `nodelabel`, `edgelength`).
This makes it possible to plot the data attributes on top of genealogy
trees using
[`ggtree`](https://bioconductor.org/packages/devel/bioc/vignettes/ggtree/inst/doc/ggtree.html).
An example dataset retrieved using SuperSegger is saved  in the [example folder](https://veeninglab.com/f/example_datasets.zip) of BactMAP:

``` r
load("ssbB_meanfluo.rda")
summary(bactMAP::ssbB_meanfluo)
```

    ##       node             cell           birth           death     
    ##  Min.   :  1.00   Min.   :  1.0   Min.   : 1.00   Min.   : 1.0  
    ##  1st Qu.: 50.00   1st Qu.: 50.0   1st Qu.:17.00   1st Qu.:26.0  
    ##  Median : 99.00   Median : 99.0   Median :25.00   Median :39.0  
    ##  Mean   : 99.48   Mean   :100.5   Mean   :24.57   Mean   :32.5  
    ##  3rd Qu.:149.00   3rd Qu.:150.0   3rd Qu.:36.00   3rd Qu.:40.0  
    ##  Max.   :198.00   Max.   :207.0   Max.   :40.00   Max.   :40.0  
    ##                                                                 
    ##    edgelength        fluorsum        fluormean        fluorsum_D     
    ##  Min.   : 0.000   Min.   : 47218   Min.   : 457.5   Min.   :  95546  
    ##  1st Qu.: 3.000   1st Qu.: 65794   1st Qu.: 466.2   1st Qu.: 152536  
    ##  Median : 8.000   Median : 81324   Median : 470.8   Median : 340060  
    ##  Mean   : 7.924   Mean   :151942   Mean   : 764.9   Mean   : 354852  
    ##  3rd Qu.:12.000   3rd Qu.:254545   3rd Qu.:1133.5   3rd Qu.: 460037  
    ##  Max.   :31.000   Max.   :492453   Max.   :1886.3   Max.   :1465046  
    ##                                                                      
    ##   fluormean_D         parent          child1          child2     
    ##  Min.   : 459.3   Min.   :104.0   Min.   : 10.0   Min.   : 11.0  
    ##  1st Qu.: 471.3   1st Qu.:125.0   1st Qu.: 56.5   1st Qu.: 57.5  
    ##  Median :1114.5   Median :149.0   Median :103.0   Median :104.0  
    ##  Mean   :1045.4   Mean   :149.3   Mean   :104.6   Mean   :105.6  
    ##  3rd Qu.:1379.1   3rd Qu.:174.0   3rd Qu.:151.5   3rd Qu.:152.5  
    ##  Max.   :2075.6   Max.   :198.0   Max.   :206.0   Max.   :207.0  
    ##                                   NA's   :103     NA's   :103    
    ##       root     nodelabel     
    ##  Min.   :0   Min.   :  0.00  
    ##  1st Qu.:0   1st Qu.: 21.00  
    ##  Median :0   Median : 48.00  
    ##  Mean   :0   Mean   : 50.74  
    ##  3rd Qu.:0   3rd Qu.: 78.00  
    ##  Max.   :0   Max.   :127.00  
    ##
