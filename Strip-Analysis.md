![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/strip/strip.png)

The Strip Analysis Module uses horizontal strips from a pre-defined reference frame to extract eye position traces from the video. This is the main module that does most of the analytical work on the video. A single output with the same name as the video but with `_hz_final.mat` appended to it is generated, containing the "useful" eye position traces, time array, parameters structure, and reference frame path used in the analysis.

## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked
- Enable Verbosity: If this box is checked, graphs will be displayed on the Graph Window of the Execute Screen during execution to monitor progress. Default value = Checked

### Strip Options
- Strip Height: The height of each strip when performing the strip analysis. Default value = 15 px
- Strip Width: The width of each strip when performing the strip analysis. Default value = 488 px
- Sampling Rate: The frequency at which strips are taken. The number of strips equals the Sampling Rate divided by the Strip Height; therefore, increasing this quantity increases the number of strips used. Default value = 540 Hz

### Peak Options
- Enable Gaussian Filtering: If enabled, the module will use a Gaussian Filtering method to determine "useful" peaks on the correlation map (which corresponds to ``useful'' eye position traces). Default value = Selected
    - Gaussian Standard Deviation: The standard deviation for the Gaussian filter. Default value = 10
- Disable Gaussian Filtering: This option disables Gaussian Filtering as the method to determine "useful" eye position traces, and instead uses an alternate method using Peak Ratios and Peak Thresholds.
    - Maximum Peak Ratio: Usually the highest peak of the correlation map determines the location of best fit for a particular strip on the reference frame. However, there may be instances where multiple "highest" peaks have similar values, which may have an adverse effect when trying to match the strip to the reference frame. To remedy this problem, the correlation value at the highest peak is compared to the correlation value of the second highest peak, and the ratio between the two is known as the Peak Ratio. The Maximum Peak Ratio determines the maximum allowed peak ratio for each strip. If the Peak Ratio is lower than the Maximum Peak Ratio, that strip is considered a ``useful'' eye position trace. Default value = 0.8
    - Minimum Peak Threshold: If a particular correlation map for a strip has overall low correlation values, it means that the strip does not fit well with the reference frame. The Minimum Peak Threshold determines the minimum allowed peak correlation value for each correlation map. If the peak value for a particular strip is higher than this quantity, that strip is considered a ``useful'' eye position trace. Default value = 0

### Adaptive Search Options
- Enable Adaptive Search: If this box is checked, the module will perform Adaptive Search when performing the strip analysis. Adaptive Search decreases the search window for finding peaks on correlation maps, which can reduce the overall running time of the analysis, but at the risk of slightly lower accuracy during correlation. Default value = Unchecked
    - Scaling Factor: This is the number of times to temporarily scale down the pre-defined reference frame to perform preliminary eye position estimates, if Adaptive Search is enabled. The higher this number, the more the reference frame will be scaled down. Default value = 8
    - Search Window Height: The size of the search window, if Adaptive Search is enabled. This search window will be centered around the preliminary eye position estimates obtained from the analysis of the scaled down reference frame. Default value = 79 px

### Subpixel Interpolation Options
- Enable Subpixel Interpolation: If this box is checked, the module will apply Subpixel Interpolation to the correlation maps. It will fit a continuous interpolation function over the discrete values obtained during correlation, resulting in a smoother correlation map. Default value = Checked
    - Neighborhood Size: The window size centered around the peak value of the correlation map. It determines the size of the meshgrid applied at the center of the peak during interpolation. Default value = 7 px
    - Subpixel Depth: The grid spacing of the meshgrid applied to the correlation map (divided by 100). The smaller this value is, the finer the correlation map will be after interpolation. Default value = 2