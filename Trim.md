![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/trim/trim.png)

The Trim Module trims the video's upper and right edges. It then produces a trimmed version of the video, stored in the same location as the original video, but with `_dwt` appended to the original file name.

## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked.	
### Trim Options
- Border Trim Amount: This is the number of rows/columns (in pixels) that will be removed from the upper/right edges of the video. Default value = 24 px.