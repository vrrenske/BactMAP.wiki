## Data from segmentation programs

Depending on the input program and the type of analysis done, the output of the extr_-functions is a list of datasets. The programs, what detection features are imported into bactMAP and the functions to import the data are listed below:

program                       | detects:                                                                        | function:                                                      |                     
----------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------ 
[Oufti](www.oufti.org)        | <ul><li>cell meshes</li><li>spots</li><li>objects</li><li>genealogy</li></ul>| [extr_Oufti()](https://github.com/vrrenske/BactMAP/wiki/extr_Oufti) |
[SuperSegger](https://github.com/wiggins-lab/SuperSegger/wiki) | <ul><li>cell meshes</li><li>spots</li><li>genealogy</li></ul> | [extr_SuperSeggerClist and extr_SuperSeggerCells](https://github.com/vrrenske/BactMAP/wiki/extr_SuperSeggerCells-and-extr_SuperSeggerClist) |
[ObjectJ](https://sils.fnwi.uva.nl/bcb/objectj/)         | <ul><li>cell bounding box</li></ul>  | [extr_ObjectJ](https://github.com/vrrenske/BactMAP/wiki/extr_ObjectJ)() |
[Morphometrics](https://simtk.org/projects/morphometrics)  | <ul><li>cell meshes</li><li>objects</li></ul> | [extr_Morphometrics()](https://github.com/vrrenske/BactMAP/wiki/extr_Morphometrics) |
[MicrobeJ](www.microbej.org)  | <ul><li>cell meshes</li><li>spots</li><li>objects</li></ul> | [extr_MicrobeJ()](https://github.com/vrrenske/BactMAP/wiki/extr_MicrobeJ) |
Custom import from other program | <ul><li>cell meshes</li><li>spots</li><li>objects</li></ul> | [extr_Meshes()](extr_Meshes), [extr_Spots()](extr_Spots) and [extr_Objects()](extr_Objects) |


## Data from spot detection

Now, only the peak fitter and tracker output data from ISBatch are standardly importable in BactMAP. Other spot tracking output can be imported from .CSV or .TXT using *extr_Spots**.

program                                             | function:
--------------------------------------------------- | -----------------------------------------------------------------------
[ISBatch](http://singlemolecule.github.io/iSBatch/) | [extr_ISBatch()](https://github.com/vrrenske/BactMAP/wiki/extr_ISBatch)
custom import from other program                    | [extr_Spots()](https://github.com/vrrenske/BactMAP/wiki/extr_Spots)


## TIFF data

Uploading the raw tiff stacks can be useful for making kymographs or projections without doing spot or object detection first, or to check your segmentation/detection visually.

data type | function:
--------- | --------------
greyscale, single channel TIFF/TIF image or image stack | [extr_OriginalStack](extr_Original)