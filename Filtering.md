![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/filtering/filtering.png)

The Filtering Module fixes temporal gaps in the eye position traces due to blinks or bad strips, applies a series of filters, and then removes interpolated regions. This module produces a .mat file with the same name as the previous strip analysis file but with `_filtered` appended to it, containing the filtered version of the strip analyzed traces.
		
## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked
- Enable Verbosity: If this box is checked, graphs will be displayed on the Graph Window of the Execute Screen during execution to monitor progress. Default value = Checked

### Filtering Options
- Maximum Gap Duration: The maximum gap duration allowed in the eye position traces. Any gaps shorter than this value will be interpolated in the final traces. Default value = 10 ms

### Filter \# 1
- Median Filtering: Select this option for Filter \#1 if you want to use median-based filtering on the eye position traces. Default Value = Selected
    - Kernel Size: Size of the kernel, used to determine the number of samples used to calculate the median. Default Value = 11 samples
- SGO Lay Filtering: Select this option for Filter \#1 if you want to use Savitzky-Golay smoothing filter (digital smoothing polynomial filter, or least-squares smoothing filter) on the eye position traces. Default Value = Not Selected
    - Polynomial Order: Order of the polynomial you want to use to fit over the data. Least squares error calculation is taken with respect to this fitted polynomial. Default Value = 3
    - Kernel Size: Size of the kernel, used to determine the number of samples used to fit the polynomial. Default Value = 15 samples

### Filter \# 2
- Median Filtering: Select this option for Filter \#2 if you want to use median-based filtering on the eye position traces. Default Value = Not Selected
    - Kernel Size: Size of the kernel, used to determine the number of samples used to calculate the median. Default Value = 11 samples
- SGO Lay Filtering: Select this option for Filter \#2 if you want to use Savitzky-Golay smoothing filter (digital smoothing polynomial filter, or least-squares smoothing filter) on the eye position traces. Default Value = Selected
    - Polynomial Order: Order of the polynomial you want to use to fit over the data. Least squares error calculation is taken with respect to this fitted polynomial. Default Value = 3
    - Kernel Size: Size of the kernel, used to determine the number of samples used to fit the polynomial. Default Value = 15 samples
- No Filter: Select this option if you do not want to use Filter \#2. Default Value = Not Selected