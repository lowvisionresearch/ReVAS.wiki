![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/saccadeDetection/saccadeDetection.png)

The Saccade Detection Module searches through the video to detect saccades and drifts in eye movement. It does this through a detection of frames with exceptional differences in velocity. This module produces a .mat file with the same name as the original video but with `_sacsdrift` appended to it, containing information about the saccades and drifts.

## Parameters
### Usage Options:
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked
- Enable Verbosity: If this box is checked, graphs will be displayed on the Graph Window of the Execute Screen during execution to monitor progress. Default value = Checked

### Saccade Detection Options
- Stitch Criteria: Determines whether or not to lump together two different saccades that were detected. If the difference between any two marked saccades is less than this number (in milliseconds), then the two saccades are lumped together as microsaccades. Default value = 15 ms
- Minimum Amplitude: The cutoff to determine which saccades have a great enough amplitude to be counted by the module. Default value = 0.1
- Maximum Duration: The cutoff to determine which saccades are too long in duration to be counted by the module. Default value = 100 ms

### Velocity Method
- Derivative over 1 time unit: If this option is selected, the formula used to calculate velocity will be: 

<a href="https://www.codecogs.com/eqnedit.php?latex=v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t)]&space;/&space;[\Delta&space;t]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t)]&space;/&space;[\Delta&space;t]" title="v_x(t) = [x(t + \Delta t) - x(t)] / [\Delta t]" /></a>.

Default value = Selected
- Derivative over 2 time units: If this option is selected, the formula used to calculate velocity will be:

<a href="https://www.codecogs.com/eqnedit.php?latex=$&space;v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t&space;-&space;\Delta&space;t)]&space;/&space;[2&space;\Delta&space;t].$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$&space;v_x(t)&space;=&space;[x(t&space;&plus;&space;\Delta&space;t)&space;-&space;x(t&space;-&space;\Delta&space;t)]&space;/&space;[2&space;\Delta&space;t]$" title="$ v_x(t) = [x(t + \Delta t) - x(t - \Delta t)] / [2 \Delta t]$" /></a>.

Default value = Not Selected

### Detection Method
- Hard Velocity Threshold: Select this option if you want saccades to be detected when the velocity of some eye movement exceeds a fixed value. Default Value = Not Selected
    - Hard Velocity Threshold: The fixed threshold for detecting saccades. If a velocity exceeds this threshold, it is counted as a saccade. Default value = 35 degrees/second
    - Hard Secondary Velocity Threshold: The fixed secondary threshold used to capture the entire peak of a saccades detected by the first velocity threshold. Default value = 35 degrees / second
- Median-Based: Select this option if you want saccades to be detected through an analysis of the median of velocity differences. Default Value = Selected
    - Threshold Value: The tolerance threshold that dictates the cutoff for what velocity differences are considered saccades, according to the following formula: threshold = median <a href="https://www.codecogs.com/eqnedit.php?latex=\pm" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\pm" title="\pm" /></a> thresholdValue \* standardDeviation. Default value = 6 degrees/sec.
    - Secondary Threshold Value: The secondary threshold used to capture the entire peak of a saccade detected by the first threshold value. Default Value = 2 degrees / second