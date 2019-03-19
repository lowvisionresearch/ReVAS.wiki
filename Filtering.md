![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/filtering/filtering.png)

Fixes temporal gaps in the eye position traces due to blinks or bad strips, applies a series of filters, and then removes interpolated regions.

The filtered version of the strip analyzed traces are saved into the same location as the input strip analysis file, but with `_filtered` appended to the input file name. 

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

#### Verbosity `= Checked`
If this box is checked, graphs will be displayed in the Graph Window of the Execute Screen during execution to monitor progress. The disadvantage is that execution may take longer.

### Filtering Options
#### Maximum Gap (ms) `= 10 ms`
The maximum gap duration allowed in the eye position traces. Any gaps shorter than this value will be interpolated in the final traces.

### Pre-filtering Options
#### 30 Hz Notch Filter `= Not Checked`
If this box is checked, a 30 Hz Notch Filter will be applied before Filter #1 and #2 are applied.

#### 60 Hz Notch Filter `= Not Checked`
If this box is checked, a 60 Hz Notch Filter will be applied before Filter #1 and #2 are applied.

### Filter #1
#### Median Filtering `= Selected`
Select this option to use median-based filtering on the eye position traces for Filter #1. Additional parameters for this option include:

- **Kernel Size `= 11 samples`**  
Size of the kernel, used to determine the number of samples used to calculate the median.

#### SGO Lay Filtering `= Not Selected`
Select this option for Filter #1 if you want to use Savitzky-Golay smoothing filter (digital smoothing polynomial filter, or least-squares smoothing filter) on the eye position traces. Additional parameters for this option include:

- **Polynomial Order `= 3`**  
Order of the polynomial used to fit over the data. Least squares error calculation is taken with respect to this fitted polynomial.

- **Kernel Size `= 15 samples`**  
Size of the kernel, used to determine the number of samples used to fit the polynomial.

### Filter \# 2
#### Median Filtering `= Not Selected`
Select this option to use median-based filtering on the eye position traces for Filter #2. Additional parameters for this option include:

- **Kernel Size `= 11 samples`**  
Size of the kernel, used to determine the number of samples used to calculate the median.

#### SGO Lay Filtering `= Selected`
Select this option for Filter #2 if you want to use Savitzky-Golay smoothing filter (digital smoothing polynomial filter, or least-squares smoothing filter) on the eye position traces. Additional parameters for this option include:

- **Polynomial Order `= 3`**  
Order of the polynomial used to fit over the data. Least squares error calculation is taken with respect to this fitted polynomial.

- **Kernel Size `= 15 samples`**  
Size of the kernel, used to determine the number of samples used to fit the polynomial.

#### No Filter `= Not Selected`
Select this option if you do not want to use Filter #2.