
*Convert original TIFF image stack used to gather spot and cell outline
data.*

## Description

*extr\_OriginalStack()* converts the original TIFF stack used to gather
spot and cell outline data to a data frame containing the pixel x,y
coordinates and the pixel value.

*extr\_OriginalCells()* is connecting the TIFF data to mesh outlines and 
returning a data frame containing pixel values inside each cell. This 
data frame can be used to produce kymographs (using [`bactKymo()`](Plots-using-TIFFs))
or to make cell towers & movies (using [`plotCellsTime()`](https://github.com/vrrenske/BactMAP/wiki/Vizualizing-Time-Lapses)).

## Usage

``` r
extr_OriginalStack(picloc)

extr_OriginalCells(imdatframe, mesh)
```

## Arguments

### extr\_OriginalStack

  - **picloc**: file path of the .TIFF image stack.

### extr\_OriginalCells:

  - **imdatframe** output dataframe of extr\_OriginalStack()

  - **mesh** dataframe containing (at least) mesh coordinates, cell
    numbers and frame numbers.

## Details

  - extr\_OriginalStack needs the package “raster” to function.

  - extr\_OriginalCells needs “SMDTools” and “raster” to function

## Note

1.  extr\_OriginalCells is a heavy function since it’s turning all
    pixels of each cell\!

2.  extr\_OriginalStack works for single TIFFs and stacks. It only works
    with greyscale stacks.

## Examples

``` r
#get tif
TIFFfilepath <- system.file("extdata", "DnaX-GFP.TIF", package = "bactMAP"))

TIFFstack <- extr_OriginalStack(TIFFfilepath)

#plot stack
bactMAP::plotRaw(TIFFstack, frameN=1)

#get cell meshes
Meshpath <- system.file("extdata", "DnaX-mesh.mat", package="bactMAP")
meshes <- extr_Oufti(Meshpath)

#combine cells & tiff
extr_OriginalCells(TIFFstack, meshes$mesh)
```

\[Package bactMAP version 0.0.1.1 \]
