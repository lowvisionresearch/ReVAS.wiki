![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/trim/trim.png)

The Trim Module trims away pixels from the edges of the video. The produced trimmed version of the video is then stored in the same location as the original video, but with `_dwt` appended to the original file name.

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