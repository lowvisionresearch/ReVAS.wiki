![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/bandpassFilt/bandpassFilt.png)

The Bandpass Filtering Module smoothes, filters, and normalizes the video to remove high-frequency or low-frequency noise that could otherwise interfere with the analysis. It produces a bandpass-filtered version of the input video in the same location as the original, with `_bandfilt` appended to the original file name.

## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked
### Bandpass Filtering Options
- Smoothing: Used for filtering out high-frequency noise in the frames. The input value represents the standard deviation of the Gaussian smoothing kernel (in pixels); higher values increase the smoothing effect. Default value = 1 px.
- Low Spatial Frequency Cutoff: Used for removing low-frequency fluctuations in the video that may result due to brightness gradients. Increasing the cutoff value increases the range of low-spatial frequencies to be removed. Default value = 3 cycles/image.