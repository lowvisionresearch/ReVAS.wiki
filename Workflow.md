This section will go through the entire process of using ReVAS GUI, after starting it up, to analyze retinal videos. A typical ReVAS GUI workflow is illustrated in the figure below. 

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/workflow.pdf)

The process starts with selecting a set of videos (or `.mat` files) and adding them to the File Selection panel. The next step is to open an existing pipeline or creating one from scratch using `Pipeline` -> `New` menu. During this process, available modules can be added to the pipeline and their parameters can be adjusted to desired values. The `New Pipeline Tool` automatically checks the connectivity rules for modules in the pipeline and throws an error dialog if there is any violations. 

*Note*: When a new module is created, its connectivity rules, file extension keyword, default values and validation functions for its parameters **must** be added to the `GetDefaults.m` function under `utils/` folder.

## 1. File selection
The first step is to select what type of input file that will be used. Selection depends on which step of the analysis that you will begin with:

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/file-menu.png)
		
- Raw videos have a `.avi` extension. Use this option for videos that have not been analyzed at all.
- Trimmed videos have a `_trim.avi` extension. Use this option for videos that have already been trimmed by the Trim Module.
- Stimulus Removed videos have a `_nostim.avi` extension. Use this option for videos that have already had their stimulus removed by the Remove Stimulus Module.
- Gamma Corrected videos have a `_gamscaled.avi` extension. Use this option for videos that have already been processed by the Gamma Correction Module.
- Bandpass Filtered videos have a `_bandfilt.avi` extension. Use this option for videos that have already been through bandpass filtering by the Bandpass Filtering Module.
- Eye Position files have a `_position.mat` extension. Use this option for loading already extracted eye motion traces for further processing (such as filtering, event detection, etc.)
- In Memory files have a `_inmemory.*` extension. Use this option to do further processing on previously analyzed videos with `inMemory` flag on. For instance, if modules A, B, and C were used on a video named `demo.avi` with this flag set to true, intermediate outputs are not written into separate files. Instead, all processes take place in memory and only the final output is written to a file. That final file will be called `demo_a_b_c_inmemory.*`. As can be seen, the full file name can be used to reconstruct which modules were used to produce that `_inmemory.*` file. 

Once one of these options is clicked via `File` menu, the following `uipickfiles` GUI (by [Douglas Schwarz](https://www.mathworks.com/matlabcentral/fileexchange/10867-uipickfiles-uigetfile-on-steroids)) pops up with proper filters.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/select-files.png)

Then, select the videos that will be added to the list. To do this, navigate to the folders of interest, select relevant files, and then click `Add`. You should see the added videos appear on the right window. Click `Done` to complete the process.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/select-files-done.png)

To remove selected videos, highlight the videos you want removed, then click the `Remove` button. When you are finished with your selection(s), click `Done`. Your selected videos should appear in the File Selection panel of the main GUI.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/revas-main-gui-selection.png)

## 2. Pipeline configuration

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/pipeline-menu.png)


For a full list of what each module does, refer to the Module documentations via the sidebar of this Wiki.


## 3. Global flags



## 4. Execution

Once everything has been configured to your preferences, press the `Execute` button. The GUI's main screen should transition to the Execute Screen and the analysis process should automatically begin.

Once execution has finished, a message should appear both as a pop-up and in the message window. Press `OK` to confirm and to close the pop-up.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/finish1.png)


If you want to stop the analysis process during its execution, press the `Abort` button (will not be available if using the Parallelization option). Execution will stop as soon as it is able to, and a message should appear both as a pop-up and in the message window.

Press `OK` to confirm and to close the pop-up. From there, you are free to either save the log or re-configure.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/workflow/finish4.png)
