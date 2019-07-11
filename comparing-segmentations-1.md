
# Comparing Segmentations of Staphylococcus aureus microscopy images.

## Download dataset

Download a *.zip* of this collection
[here](https://veeninglab.com/f/comparing-segmentations.zip). The
dataset described here can be found in the folder **FigS1**.

## Do the tutorial

You can use this dataset to recreate figure S1 of our preprint (coming
soon). Find the tutorial [here](comparing-segmentations).

## General organization

This dataset is made up of *two microscopy images* and *three
segmentation analysis outputs*. The microscopy images are saved as
*8-bit TIFF stacks* to save disk space.

## Growth conditions & microscopy

The images were taken by Morten Kjos on a DeltaVision Wide Field
microscope. Specific growth conditions & microscopy settings are
described in our [preprint]() (coming soon).

## Cell Segmentation

Using [MicrobeJ](www.microbeJ.com), the cells were segmented using the
following settings:

  - Method: *MaxEntropy*
  - Threshold: -726
  - Area (p<sup>2</sup>): 1-3
  - Circularity: 0.6-max

In *Options*, *contour* was selected in *Shape Descriptors* and *Clump*
detection was turned on. For the full settings, the MicrobeJ settings
file is included in the dataset. After segmentation, cell outlines were
adjusted manually.

Using [Morphometrics](https://simtk.org/projects/morphometrics) the
cells were detected using the following settings:

  - Method: *Laplacian*
  - Histogram limit: 0.001
  - Area (min-max): 100-800
  - Primary threshold: 0.05

The segmentation was not altered after running. For the full settings,
they are included in the `CONTOURS`-matlab file in the dataset.

Using [SuperSegger](https://github.com/wiggins-lab/SuperSegger/wiki) the
cells were detected using the pre-set settings *60xBay*. After this, the
septa were adjusted manually when
necessary.

## Overview of files

### Files in folder FigS1

| File               | Type      | Description                                                              |
| ------------------ | --------- | ------------------------------------------------------------------------ |
| Stack\_parB\_GFP   | 8-bit TIF | Image stack of GFP Channel of *S. aureus* expressing ParB-GFP            |
| stack\_parB\_phase | 8-bit TIF | Image stack of phase-contrast Channel of *S. aureus* expressing ParB-GFP |

### Files in subfolder MicrobeJ

| File                  | Type | Description                                                          |
| --------------------- | ---- | -------------------------------------------------------------------- |
| MicrobeJ              | XML  | Settings file of segmentation of *S. aureus* cells                   |
| staph\_parB\_contours | CSV  | Output of MicrobeJ segmentation of *S. aureus* cells - cell contours |

### Files in subfolder Morphometrics

| File                                    | Type | Description                                                                     |
| --------------------------------------- | ---- | ------------------------------------------------------------------------------- |
| stack\_parB-phase\_19-Oct-2018-CONTOURS | .MAT | Matlab output of cell contours of *S. aureus* cells analyzed with Morphometrics |

### Files and folders in subfolder SuperSegger

| File/Folder | Type                                             | Description                                                                                                 |
| ----------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| original    | Folder containing TIF images                     | separate images of both GFP and phase contrast stack                                                        |
| xy0-xy6     | Folder containing folder “cell” and .MAT “clist” | Each folder represents one image of the image stack                                                         |
| cell        | Subfolder with .MAT-files “cellxxx”              | Each .MAT-file contains the cell mask & other detected information (cell length, etc) of the specific cell. |
| clist       | .MAT                                             | Contains detected information (cell length, etc) of the cells in one image of the image stack               |
| CONST       | .MAT                                             | Parameters used for cell segmentation                                                                       |
