![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/reref/reref.png)

The Re-Referencing Module adds offsets to the eye position traces, so that all positions are based on a global reference frame. This module produces a .mat file with the same name as the previous strip analysis file but with `_reref` appended to it, containing the re-referenced version of the strip analyzed traces.
		
## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked
- Enable Verbosity: If this box is checked, graphs will be displayed on the Graph Window of the Execute Screen during execution to monitor progress. Default value = Checked

### Re-Referencing Options
- Global Reference Frame: Select a global reference frame that you want to use. All other positions will be offset relative to the global reference frame that was chosen. Default Value = (none)
- Search Zone: Size of the search zone for the peak, as a fraction of the entire cross-correlation map. Default Value = 0.5

### Find Peak Method
- Use raw correlation map: Search for peaks using the raw correlation map, to localize the local reference frame on the global reference frame. Default value = Not Selected
- Use gaussian-filtered map: Search for peaks using a correlation map, after it has been subtracted from a Gaussian-filtered version of the map. Default value = Selected
    - Kernel Size: Size of the Gaussian kernel used for median filtering. Default value = 21
- Torsion Options
    - Torsion Correction: Set this option if you want to improve cross-correlations by rotating the local reference frame with a range of tilts. Default value = Checked
        - Tilt Lower Bound: The lowest tilt value that will be checked. Default value = -5
        - Tilt Upper Bound: The highest tilt value that will be checked. Default value = 5
        - Tilt Step Size: The size of each step when moving to the next tilt value to check. Default value = 1