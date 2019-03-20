![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/bandpassFilt/bandpassFilt.png)

Smoothes, filters, and normalizes the video to remove high-frequency and low-frequency noise that could otherwise interfere with the analysis.

The produced bandpass-filtered version of the video is saved into the same location as the original video, but with `_bandfilt` appended to the input file name.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

### Bandpass Filtering Options
#### Smoothing (pixels) `= 1 px`
Used for filtering out high-frequency noise in the frames. The input value represents the standard deviation of the Gaussian smoothing kernel (in pixels); higher values increase the smoothing effect.

#### Low Spatial Frequency Cutoff (cyc/im)`= 3 cycles/image`
Used for removing low-frequency fluctuations in the video that may result due to brightness gradients. Increasing the cutoff value increases the range of low-spatial frequencies to be removed.

## Example
Running the [demo video](https://github.com/lowvisionresearch/ReVAS/blob/master/demo/sample10deg.avi) through the pipeline up to and including this module, using all default parameters.

#### Before
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/gammaCorrect/sample10deg_dwt_nostim_gamscaled.gif)

#### After
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/bandpassFilt/sample10deg_dwt_nostim_gamscaled_bandfilt.gif)