To download BactMAP from gitHub, you need the R package **devtools**. To install devtools, run:

```r
install.packages('devtools')
```

Then, install BactMAP:

```r
devtools::install_github('vrrenske/bactMAP')`
```
BactMAP uses a few other R packages to plot and arrange data. While **ggplot2**, **plyr**, **utils**, **methods**, **stats** and **ggtree** will automatically be installed upon installation of BactMAP, other packages will be prompted for installation when you need them. If you prefer having all packages BactMAP uses in one go, install bactMAP with the option *dependencies=TRUE*:

```r
devtools::install_github('vrrenske/bactMAP', dependencies=TRUE)`
```
Now you have installed BactMAP! To use it, load the package:

```r
library(bactMAP)
```
