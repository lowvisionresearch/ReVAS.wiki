![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/strip/strip.png)

Uses horizontal strips from a pre-defined reference frame to extract eye position traces from the video. This is the main module that does most of the analytical work on the video.

The "useful" eye position traces generated through the analysis, time array, parameters structure, and reference frame path used in the analysis are all saved into the same location as the input video, but with `_###_hz_final` appended to the input file name where ### are numbers corresponding to the frequency used, and it is saved as a `.mat` file type instead.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

#### Verbosity `= Checked`
If this box is checked, graphs will be displayed in the Graph Window of the Execute Screen during execution to monitor progress. The disadvantage is that execution may take longer.

### Strip Options
#### Strip Height `= 15 px`
The height of each strip when performing the strip analysis.

#### Strip Width (px) `= 488 px`
The width of each strip when performing the strip analysis.

#### Sampling Rate `= 540 Hz`
The frequency at which strips are taken. The number of strips equals the Sampling Rate divided by the Strip Height; therefore, increasing this quantity increases the number of strips used for any fixed Strip Height.

### Peak Options
#### Enable Gaussian Filtering `= Selected`
If enabled, the module will use a Gaussian Filtering method to determine "useful" peaks on the correlation map (which corresponds to "useful" eye position traces). Additional parameters for this option include:

- **Standard Deviation `= 10`**  
The standard deviation for the Gaussian filter.

- **Window Size (px) `= 25 px`**  
The size of the window to use when fitting the gaussian for the indicated Standard Deviation.

#### Disable Gaussian Filtering `= Not Selected`
This option disables Gaussian Filtering as the method to determine "useful" eye position traces, and instead uses an alternate method using Peak Ratios and Peak Thresholds. Additional parameters for this option include:

- **Maximum Peak Ratio `= 0.8`**  
Usually the highest peak of the correlation map determines the location of best fit for a particular strip on the reference frame. However, there may be instances where multiple "highest" peaks have similar values, which may have an adverse effect when trying to match the strip to the reference frame. To remedy this problem, the correlation value at the highest peak is compared to the correlation value of the second highest peak, and the ratio between the two is known as the Peak Ratio. The Maximum Peak Ratio determines the maximum allowed peak ratio for each strip. If the Peak Ratio is lower than the Maximum Peak Ratio, that strip is considered a "useful" eye position trace.

- **Minimum Peak Threshold `= 0`**  
If a particular correlation map for a strip has overall low correlation values, it means that the strip does not fit well with the reference frame. The Minimum Peak Threshold determines the minimum allowed peak correlation value for each correlation map. If the peak value for a particular strip is higher than this quantity, that strip is considered a "useful" eye position trace.

### Adaptive Search Options
#### Enable Adaptive Search `= Unchecked`
If this box is checked, the module will perform Adaptive Search when performing the strip analysis. Adaptive Search decreases the search window for finding peaks on correlation maps, which can reduce the overall running time of the analysis, but at the risk of slightly lower accuracy during correlation. Additional parameters for this option include:

- **Scaling Factor `= 8`**  
The number of times to temporarily scale down the pre-defined reference frame to perform preliminary eye position estimates. The higher this number, the more the reference frame will be scaled down.

- **Search Window Height (px)`= 79 px`**  
The size of the search window. This search window will be centered around the preliminary eye position estimates obtained from the analysis of the scaled down reference frame.

- **Look Back Time (ms)`= 10 ms`**
(Option not available in the GUI at this time). The amount of time to look back upon when predicting velocities during adaptive search. For `T = 10 ms` at `500 Hz` sampling rate, we would use the last `5` samples for instance. For the same `T` but `1000 Hz` sampling rate, we would use last `10` samples.

### Subpixel Options
#### Subpixel Interpolation `= Checked`
If this box is checked, the module will apply Subpixel Interpolation to the correlation maps. It will fit a continuous interpolation function over the discrete values obtained during correlation, resulting in a smoother correlation map. Additional parameters for this option include:

- **Neighborhood Size (px)`= 7 px`**  
The window size centered around the peak value of the correlation map. It determines the size of the meshgrid applied at the center of the peak during interpolation.

- **Subpixel Depth `= 2`**
The grid spacing of the meshgrid applied to the correlation map (divided by 100). The smaller this value is, the finer the correlation map will be after interpolation.

### Output Options
#### Create Stabilized Video `= Unchecked`
If this box is checked, a video with the frames stabilized according to the eye position traces will also be created and saved to a file in the same location as the input video, but with `_stabilized` appended to the input file name, and it is saved as a `.avi` file type instead. The size of the stabilized video is controlled by `parametersStructure.stabilizedVideoSizeMultiplier` (which can only be modified via scripting, not via the GUI at this time) (default value of 1.75x the size of the video).

### Additional Options
#### Correlation Method `='mex'`
(Option not available in the GUI at this time). Method to use for cross-correlation. You can choose from `'normxcorr'` for [Matlab's built-in normxcorr2](https://www.mathworks.com/help/images/ref/normxcorr2.html), `'mex'` for [opencv's correlation](https://docs.opencv.org/2.4/modules/imgproc/doc/object_detection.html?highlight=matchtemplate#matchtemplate), or `'fft'` for our [custom-implemented fast correlation method](https://en.wikipedia.org/wiki/Fast_Fourier_transform). 

#### Downsample Factor = `1`
(Option not available in the GUI at this time). If > 1, the reference frame and strips are shrunk by that factor prior to correlation. If < 1, every other pixel of the reference frame is kept (in a checkerboard-like pattern).

## Example
Running the [demo video](https://github.com/lowvisionresearch/ReVAS/blob/master/demo/sample10deg.avi) through the pipeline up to and including this module, using all default parameters.

#### Fine Reference Frame
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/fineRef/fineRefFrame.jpg)

#### Stabilized Video
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/strip/sample10deg_dwt_nostim_gamscaled_bandfilt_stabilized.gif)