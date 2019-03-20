![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/gammaCorrect/gammaCorrect.png)

Applies [gamma correction](https://en.wikipedia.org/wiki/Gamma_correction) to the video to adjust the intensity of each frame.

The produced gamma-corrected version of the video is saved into the same location as the original video, but with `_gamscaled` appended to the input file name.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

### Gamma Correction Options
#### Gamma Exponent `= 0.6`
Scales the intensity mapping applied to the video. Values `< 1` will brighten the video, while values `> 1` will darken the video.

## Example
Running the [demo video](https://github.com/lowvisionresearch/ReVAS/blob/master/demo/sample10deg.avi) through the pipeline up to and including this module, using all default parameters.

#### Before
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/removeStim/sample10deg_dwt_nostim.gif)

#### After
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/gammaCorrect/sample10deg_dwt_nostim_gamscaled.gif)
