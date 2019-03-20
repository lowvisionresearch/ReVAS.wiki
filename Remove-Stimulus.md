![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/removeStim/removeStim.png)

Finds the location of the chosen stimulus at each video frame, and removes an area around the stimulus from each video frame.

The locations of the stimulus in each video frame is saved into the same location as the input video, but with `_stimlocs` appended to the input file name, and it is saved as a `.mat` file type instead.

The produced version of the video with the stimulus removed is saved into the same location as the original video, but with `_nostim` appended to the input file name.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

#### Verbosity `= Checked`
If this box is checked, graphs will be displayed in the Graph Window of the Execute Screen during execution to monitor progress. The disadvantage is that execution may take longer.

### Stimulus Options
#### Upload Stimulus Image `= Not Selected`
If this option is chosen, you can choose an image from your files to represent your stimulus. The module will use this image when it searches for the stimulus in each video frame. Choose this option and press the `Select` button to browse and select your stimulus image. As a sample, we provide a [standard white E](https://github.com/lowvisionresearch/ReVAS/blob/master/corepipeline/stimulus_e.gif) and a [standard white fixation cross](https://github.com/lowvisionresearch/ReVAS/blob/master/corepipeline/stimulus_cross.gif).

#### Use Cross as Stimulus `= Selected`
If this option is chosen, the module will assume that you are using a standard white fixation cross as the stimulus. Additional parameters for this option include:
- **Stimulus Size** `= 11 px`  
The pixel size of the stimulus cross (the height and width, which must be the same).
- **Cross Thickness** `= 1 px`  
The thickness of the stimulus cross lines in pixels.

#### Custom Removal Area Size `= Not Selected`
If this box is checked, remove an area around the stimulus different from the size of the stimulus.
- **Length (horizontal)** `= 11 px`  
The width of the area to be removed in pixels.
- **Height (vertical)** `= 11 px`  
The height of the area to be removed in pixels.

## Example
Running the [demo video](https://github.com/lowvisionresearch/ReVAS/blob/master/demo/sample10deg.avi) through the pipeline up to and including this module, using all default parameters.

#### Before
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/trim/sample10deg_dwt.gif)

#### After
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/removeStim/sample10deg_dwt_nostim.gif)
