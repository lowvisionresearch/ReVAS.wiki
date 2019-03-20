![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/trim/trim.png)

Trims away pixels from the edges of the video.

The produced trimmed version of the video is saved into the same location as the original video, but with `_dwt` appended to the input file name.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

### Trim Options
#### Left Border `= 0 px`
The number of columns (in pixels) that will be removed from the left edge of the video. 

#### Right Border `= 24 px`
The number of columns (in pixels) that will be removed from the right edge of the video. 

#### Top Border `= 24 px`
The number of rows (in pixels) that will be removed from the top edge of the video. 

#### Bottom Border `= 0 px`
The number of rows (in pixels) that will be removed from the bottom edge of the video. 

## Example
Running the [demo video](https://github.com/lowvisionresearch/ReVAS/blob/master/demo/sample10deg.avi) through the pipeline up to and including this module, using all default parameters.

#### Before
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/sample10deg.gif)

#### After
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/trim/sample10deg_dwt.gif)
