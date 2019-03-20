![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/coarseRef/coarseRef.png)

Creates a retinal montage using whole video frames to make a "rough" reference frame, to be used as the starting reference frame in our analysis of eye position traces. This frame will later be refined in the Make Fine Reference Frame Module (if enabled).

The rough frame movements of the video are saved into the same location as the input video, and is called `framePositions.mat`.

The coarse reference frame is saved into the same location as the input video, but with `_coarseref` appended to the input file name, and it is saved as a `.mat` file type instead.

## Parameters
The default values are shown as **`= val`** next to parameter names below.

### Usage Options
#### Overwrite `= Checked`  
If this box is checked, and if a file already has the same name as the output file, it will be overwritten with the new output. If this box is not checked and a file with the same name as the output file exists in the same directory, the module will be skipped. 

#### Verbosity `= Checked`
If this box is checked, graphs will be displayed in the Graph Window of the Execute Screen during execution to monitor progress. The disadvantage is that execution may take longer.

### Coarse Ref Options
#### Reference Frame Number `= 3`
Determines the frame number of the video that will be used as the initial reference frame for the analysis. Because this module only generates a coarse reference frame, the initial reference frame should not affect computation too much, provided that the initial frame is fairly representative of the video as a whole.

#### Scaling Factor `= 0.5`
To speed up computation, this module scales down each frame by some factor before performing cross-correlation with the initial reference frame. Changing this number will change the magnitude of how much each frame is scaled (the closer it is to `0`, the more each frame shrinks).

#### Frame Increment `= 1`
To speed up computation, you can increment through the frames of the video more coarsely if desired. `1` means use every frame, `2` means use the first of every two frames (every other frame), `3` means use the first of every three frames, and so on.

## Example
Running the [demo video](https://github.com/lowvisionresearch/ReVAS/blob/master/demo/sample10deg.avi) through the pipeline up to and including this module, using all default parameters.

#### Before
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/bandpassFilt/sample10deg_dwt_nostim_gamscaled_bandfilt.gif)

#### After
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/coarseRef/coarseRefFrame.jpg)