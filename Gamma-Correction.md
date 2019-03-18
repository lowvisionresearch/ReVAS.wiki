![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/gammaCorrect/gammaCorrect.png)

The Gamma Correction Module applies gamma correction to the video to adjust the intensity of each frame. It produces a gamma-corrected version of the input video stored in the same location, but with `_gamscaled` appended to the original file name.

## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked
### Gamma Correction Options
- Gamma Exponent: Scales the intensity mapping applied to the video. Values less than 1 will brighten the video, while values greater than 1 will darken the video. Default value = 0.6.