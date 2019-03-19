![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/reref/reref.png)

Adds offsets to the eye position traces, so that all positions are based on a global reference frame.

The re-referenced version of the strip analyzed traces are saved into the same location as the input strip analysis file, but with `_reref` appended to the input file name.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

#### Verbosity `= Checked`
If this box is checked, graphs will be displayed in the Graph Window of the Execute Screen during execution to monitor progress. The disadvantage is that execution may take longer.

### Re-Referencing Options
#### Global Reference Frame `= (none)`
Select the global reference frame to be used. All other positions will be offset relative to the global reference frame that was chosen.

#### Search Zone `= 0.5`
Size of the search zone for the peak, as a fraction of the entire cross-correlation map.

### Find Peak Method
#### Use raw correlation map `= Not Selected`
Search for peaks using the raw correlation map to localize the local reference frame on the global reference frame.

#### Use gaussian-filtered map `= Selected`
Search for peaks using a correlation map, after it has been subtracted from a Gaussian-filtered version of the map. Additional parameters for this option include:

- **Kernel Size `= 21`**  
Size of the Gaussian kernel used for median filtering.

### Torsion Options
#### Torsion Correction `= Checked`
If this box is checked, will attempt to improve cross-correlations by rotating the local reference frame with a range of tilts. Additional parameters for this option include:

- **Tilt Lower Bound `= - 5`**  
The lowest tilt value that will be checked.

- **Tilt Upper Bound `= 5`**  
The highest tilt value that will be checked.

- **Tilt Step Size `= 1`**  
The size of each step when moving to the next tilt value to check.