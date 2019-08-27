![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/saccadeDetection/saccadeDetection.png)

Searches through the video to detect saccades and drifts in eye movement by detecting frames with exceptional differences in velocity.

This module produces a .mat file with the same name as the original video but with `_sacsdrift` appended to it, containing information about the saccades and drifts.

Information about the saccades and drifts are saved into the same location as the input strip analysis file, but with `_sacsdrifts` appended to the input file name.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

#### Verbosity `= Checked`
If this box is checked, graphs will be displayed in the Graph Window of the Execute Screen during execution to monitor progress. The disadvantage is that execution may take longer.

### Saccade Detection Options
#### Pixel Size (arcmin) `= 1.17188 arcmin`
The pixel size.

#### Stitch Criteria (ms) `= 15 ms`
Determines whether or not to lump together two different saccades that were detected. If the difference between any two marked saccades is less than this number (in milliseconds), then the two saccades are lumped together as microsaccades.

#### Min. Amplitude (deg) `= 0.1 deg`
The cutoff to determine which saccades have a great enough amplitude to be counted by the module.

#### Max Duration (ms) `= 100 ms`
The cutoff to determine which saccades are too long in duration to be counted by the module.

#### Min Duration (ms) `= 8 ms`
The cutoff to determine which saccades are too short in duration to be counted by the module.

### Velocity Method
#### 2-sample `= Not Selected`
If this option is selected, the derivative over 1 time unit will be taken (two-point differentiation). The formula used to calculate velocity will be: 

<a href="https://www.codecogs.com/eqnedit.php?latex=v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t)]&space;/&space;[\Delta&space;t]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t)]&space;/&space;[\Delta&space;t]" title="v_x(t) = [x(t + \Delta t) - x(t)] / [\Delta t]" /></a>.

#### 3-sample `= Selected`
If this option is selected, the derivate over 2 time units will be taken (three-point differentiation). The formula used to calculate velocity will be:

<a href="https://www.codecogs.com/eqnedit.php?latex=$&space;v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t&space;-&space;\Delta&space;t)]&space;/&space;[2&space;\Delta&space;t].$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$&space;v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t&space;-&space;\Delta&space;t)]&space;/&space;[2&space;\Delta&space;t]$" title="$ v_x(t) = [x(t + \Delta t) - x(t - \Delta t)] / [2 \Delta t]$" /></a>.

### Detection Method
#### Classical I-VT `= Not Selected`
Select this option if you want saccades to be detected when the velocity of some eye movement exceeds a fixed threshold. Additional parameters for this option include:

- **Primary Threshold (deg/s) `= 35 deg/s`**  
The hard threshold for detecting saccades. If a velocity exceeds this threshold, it is counted as a saccade. 

- **Secondary Threshold `= 35 deg/s`**  
The fixed secondary velocity threshold used to capture the entire peak of a saccades detected by the first velocity threshold.

#### Engbert & Kliegl `= Selected`
Select this option if you want saccades to be detected through an analysis of the median of velocity differences. Default Value. Additional parameters for this option include:

- **(Lambda) Threshold `= 6 deg/s`**  
The tolerance threshold that dictates the cutoff for what velocity differences are considered saccades, according to the following formula: threshold = median <a href="https://www.codecogs.com/eqnedit.php?latex=\pm" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\pm" title="\pm" /></a> thresholdValue \* standardDeviation.

- **Secondary (Lambda) `= 2 deg/s`**  
The secondary lambda threshold used to capture the entire peak of a saccade detected by the first threshold value.

#### Adaptive `= Checked`
If this box is checked, instead of a single threshold, we use a running (adaptive) velocity threshold that changes with the variability of velocity.

#### Median-based `= Not Checked`
The default form of Engbert & Kliegl algorithm uses median based standard deviation, but here we have the ability to use regular standard deviation if this box is not checked.