![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/fineRef/fineRef.png)

Creates a more precise retinal montage using horizontal strips of the [coarse reference frame](https://github.com/lowvisionresearch/ReVAS/wiki/Make-Coarse-Reference-Frame), and uses those improved eye movement estimates to generate a fine reference frame. If this module is enabled, then this fine reference frame, rather than the coarse reference frae, will be the one used in the analysis of eye position traces downstream.

The "useful" eye position traces generated through the analysis of the coarse reference frame are saved into the same location as the input video, but with `_###_hz_final` appended to the input file name where ### are numbers corresponding to the frequency used, and it is saved as a `.mat` file type instead. (**NOTE**: If the Strip Analysis Module is also enabled, this `..._###_hz_final.mat` file will be overwritten by it when that module is executed.)

The fine reference frame is saved into the same location as the input video, but with `_refframe` appended to the input file name, and it is saved as a `.mat` file type instead.


## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

#### Verbosity `= Checked`
If this box is checked, graphs will be displayed in the Graph Window of the Execute Screen during execution to monitor progress. The disadvantage is that execution may take longer.

### Fine Ref Options
####Number of Iterations `= 1This is how many times this module is executed; the more times it is executed, the more refined the reference frame can get, but the longer the process will take. Default value = 1
			
### Strip Options
- Strip Height: The height of each strip when performing the strip analysis using the coarse reference frame. Default value = 15 px
- Strip Width: The width of each strip when performing the strip analysis using the coarse reference frame. Default value = 488 px
- Sampling Rate: The frequency at which strips are taken during the strip analysis using the coarse reference frame. The number of strips equals the Sampling Rate divided by the Strip Height; therefore, increasing this quantity increases the number of strips used. Default value = 540 Hz
### Peak Options
- Maximum Peak Ratio: When strip analysis using the coarse reference frame is performed, usually the highest peak of the correlation map determines the location of best fit for a particular strip on the reference frame. However, there may be instances where multiple "highest" peaks have similar values, which may have an adverse effect when trying to match the strip to the reference frame. To remedy this problem, the correlation value at the highest peak is compared to the correlation value of the second highest peak, and the ratio between the two is known as the Peak Ratio. The Maximum Peak Ratio determines the maximum allowed peak ratio for each strip. If the Peak Ratio is lower than the Maximum Peak Ratio, that strip is considered a "useful" eye position trace. Default value = 0.8
- Minimum Peak Threshold: During strip analysis with the coarse reference frame, if a particular correlation map for a strip has overall low correlation values, it means that the strip does not fit well with the reference frame. The Minimum Peak Threshold determines the minimum allowed peak correlation value for each correlation map. If the peak value for a particular strip is higher than this quantity, that strip is considered a "useful" eye position trace. Default value = 0.2
			
### Adaptive Search Options
- Enable Adaptive Search: If this box is checked, the module will perform Adaptive Search when performing strip analysis of the coarse reference frame. Adaptive Search decreases the search window for finding peaks on correlation maps, which can reduce the overall running time of the analysis, but at the risk of slightly lower accuracy during correlation. Default value = Unchecked
    - Scaling Factor: This is the number of times to temporarily scale down the coarse reference frame to perform preliminary eye position estimates, if Adaptive Search is enabled. The higher this number, the more the reference frame will be scaled down. Default value = 8
    - Search Window Height: The size of the search window, if Adaptive Search is enabled. This search window will be centered around the preliminary eye position estimates obtained from the analysis of the scaled down reference frame. Default value = 79 px

### Subpixel Interpolation Options
- Enable Subpixel Interpolation: If this box is checked, the module will apply Subpixel Interpolation to the correlation maps during strip analysis of the coarse reference frame. It will fit a continuous interpolation function over the discrete values obtained during correlation, resulting in a smoother correlation map. Default value = Checked
    - Neighborhood Size: The window size centered around the peak value of the correlation map. It determines the size of the meshgrid applied at the center of the peak during interpolation. Default value = 7 px
    - Subpixel Depth: The grid spacing of the meshgrid applied to the correlation map (divided by 100). The smaller this value is, the finer the correlation map will be after interpolation. Default value = 2