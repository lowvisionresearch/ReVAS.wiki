This section will go through the entire process of using the ReVAS toolbox, after starting it up, to analyze retinal videos.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/flowchart.png)

Modules shown in blue are pre-processing modules that accept a video as input.

Modules shown in green are used to create a reference frame and perform strip analysis.

Modules shown in orange are post-processing modules that accept the strip analyzed results as input.

## 1. Selecting videos to process
The first step is to select what type of input video that will be used. Selection depends on which step of the analysis that you will begin with:
		
- Raw videos have a “.avi” extension. Use this option for videos that have not been analyzed at all.
- Trimmed videos have a `_dwt.avi` extension. Selecting this option automatically disables the Trim Module. Use this option for videos that have already been trimmed by the Trim Module.
- Stimulus Removed videos have a `_nostim.avi` extension. Selecting this option automatically disables the Remove Stimulus Module as well as any preceding modules. Use this option for videos that have already had their stimulus removed by the Remove Stimulus Module.
- Gamma Scaled videos have a `_gamscaled.avi` extension. Selecting this option automatically disables the Gamma Correction Module as well as any preceding modules. Use this option for videos that have already been gamma-corrected by the Gamma Correction Module.
- Bandpass Filtered videos have a `_bandfilt.avi` extension. Selecting this option automatically disables the Bandpass Filtering Module as well as any preceding modules. Use this option for videos that have already been through bandpass filtering by the Bandpass Filtering Module.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/select1.png)

Then, select the videos that will be analyzed. To do this, click on the `Select Files` button on the Configuration screen.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/select2.png)

A new window should pop up prompting the user to select files. By default, the file filter should be set to `*.avi', which means that only .avi files should display in the left-hand window.

To select videos to be analyzed, navigate to the current folder where the videos are stored using the left window. Select the videos, then click `Add`. You should see the added videos appear on the right window.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/select3.png)

To remove selected videos, highlight the videos you want removed, then click the `Remove` button. When you are finished with your selection(s), click `Done`. Your selected videos should appear in the display window of the Configuration Screen.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/select4.png)
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/select5.png)

## 2. Enabling/Disabling Modules
The next step is to choose which modules you want to apply to the selected videos. Choose the modules by clicking on their respective toggle buttons to enable or disable them. When the button is blue, it is enabled. When it is white, it is disabled. To adjust the parameters of a module, click on the `Settings` button next to that module. For a full list of what each module does, refer to the Module documentations via the sidebar of this Wiki.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/enable.png)

## 3. Execution
Once everything has been configured to your preferences, press the `Execute` button. The GUI's main screen should transition to the Execute Screen and the analysis process should automatically begin.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/exec1.png)
![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/exec2.png)

## 4. Finishing Execution/Aborting Early
Once execution has finished, a message should appear both as a pop-up and in the message window. Press `OK` to confirm and to close the pop-up.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/finish1.png)

At this point, you have a couple of options:
    - Pressing the `Save Log` button will save the outputs recorded in the message display box during execution. This option will not be available if you are using the `Parallelization` option.
    - Pressing the `Re-configure button will send you back to the Configure Screen, where you are able to change the configurations for your analysis.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/finish2.png)

If you want to stop the analysis process during its execution, press the `Abort` button (will not be available if using the Parallelization option). Execution will stop as soon as it is able to, and a message should appear both as a pop-up and in the message window.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/finish3.png)

Press `OK` to confirm and to close the pop-up. From there, you are free to either save the log or re-configure.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/finish4.png)
