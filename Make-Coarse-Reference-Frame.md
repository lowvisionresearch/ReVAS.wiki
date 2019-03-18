![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/coarseRef/coarseRef.png)

The Make Coarse Reference Frame Module creates a retinal montage using whole video frames and makes a "rough" reference frame, to be used as the starting reference frame in our analysis of eye position traces. This frame will later be refined in the Make Fine Reference Frame Module (if enabled). This module creates two .mat files: one that stores the rough frame movements in the video necessary to make the reference frame (titled `framePositions.mat`) and another that stores the actual coarse reference frame (using the same title as the original video, but with `_coarseref.mat` appended).

## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked.
- Enable Verbosity: If this box is checked, graphs will be displayed on the Graph Window of the Execute Screen during execution to monitor progress. Default value = Checked.
### Make Coarse Reference Frame Options
- Reference Frame Number: Determines the frame number of the video that will be used as the initial reference frame for the analysis. Because this module only generates a coarse reference frame, the initial reference frame should not affect computation too much, provided that the initial frame is fairly representative of the video as a whole. Default value = 15
- Scaling Factor: To speed up computation, this module scales down each frame by some factor before performing cross-correlation with the initial reference frame. Changing this number will change the magnitude of how much each frame is scaled (the closer the fraction is to 0, the more each frame shrinks). Default value = 0.5