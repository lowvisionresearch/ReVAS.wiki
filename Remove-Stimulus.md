![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/removeStim/removeStim.png)

The Remove Stimulus Module first finds the location of the chosen stimulus at each video frame and stores them in a .mat file. Then, it removes an area around the stimulus from each video frame, producing a new version of the video with a `_nostim` extension. The new video is stored in the same location as the original video.

## Parameters
### Usage Options
- Allow Overwriting: If this box is checked, any file with the same name as the output will be overwritten. If this box is not checked and a file with the same name as the output exists in the same folder, the module will not execute. Default value = Checked.
- Enable Verbosity: If this box is checked, graphs will be displayed on the Graph Window of the Execute Screen during execution to monitor progress. Default value = Checked.
### Stimulus Options
- Upload Stimulus Image: If this option is chosen, you can choose an image from your files to represent as your stimulus. The module will use this image when it searches for the stimulus in each video frame. Press the SELECT button to browse and select the stimulus image. Default value = Not Selected.
- Use Cross as Stimulus: If this option is chosen, the module will assume that you are using a standard white fixation cross as the stimulus. Default value = Selected.
    - Stimulus Size: The pixel size of the stimulus cross. Default value = 11 px.
    - Cross Thickness: How thick the stimulus cross will be. Default value = 1 px.
- Remove Rectangle: Check this option if you want to remove an area around the stimulus different from the size of the stimulus. Default value = Checked.
    - Length: The pixel size of the removal rectangle \textquotesingle s length (in the x-direction). Default value = 11 px.
    - Height: The pixel size of the removal rectangle \textquotesingle s width (in the y-direction). Default value = 11 px.