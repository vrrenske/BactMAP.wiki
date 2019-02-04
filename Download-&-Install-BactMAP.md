To download BactMAP from gitHub, you need the R package **devtools**. To install devtools, run:

`install.packages('devtools')`

Then, install BactMAP:

`devtools::install_github('vrrenske/bactMAP')`

BactMAP uses a few other R packages to plot and arrange data. **ggplot2**, **tidyr** and **reshape2** will automatically be installed upon installation of BactMAP. The other packages will be prompted for installation when you need them. If you prefer having all packages BactMAP uses in one go, install bactMAP with the option *dependencies=TRUE*:

`devtools::install_github('vrrenske/bactMAP', dependencies=TRUE)`

Now you have installed BactMAP! To use it, load the package:

`library(bactMAP)`
