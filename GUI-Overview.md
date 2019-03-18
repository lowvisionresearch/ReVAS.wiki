## Configuration Overview

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/config.jpg)

1. Input Videos: Options for the type of input video.
    - Raw
    - Trimmed
    - Stimulus Removed
    - Gamma Scaled
    - Bandpass Filtered
		
2. Select Files: Opens a menu to select the input video. Overwrites previously selected videos (if another video has already been selected).
		
3. Display Window: Displays the name of the selected input video.

4. Parallelization: Opens menu for parallelization options.

5. Enable / Disable Modules: Options to enable or disable modules (click button to enable or disable).

6. Configure Modules: Press to configure values for particular feature.

7. Execute: Press to execute video analysis.

## Execute Overview

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/execute.jpg)

1. Message Window: Messages are displayed here. During execution, this screen should output “Execution in Progress…” Other messages should be displayed as well when appropriate, such as end of execution or any errors.

2. Re-Configure: Press RE-CONFIGURE to go back to configuration screen and change configurations. This cannot be pressed during execution.

3. Save Log: Press SAVE LOG to save log file. This cannot be pressed during execution. Option is disabled during parallelization.

4. Abort: Press ABORT to abort execution. Option is disabled during parallelization.

5. Graph Window: Graph construction should be displayed in these two locations, if verbosity is enabled for a particular module.

## Module Overview
1. Loading and saving configurations: The following steps will demonstrate how to load and save configurations. (The trim configuration will be used as an example. These steps can be applied to the other configurations as well.)

To save a configuration, first make sure it is enabled. To do this, simply press the button to the right of the module’s name to toggle between “ENABLED” and “DISABLED”.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module1.png)

Once the module is set to ENABLED, select the CONFIGURE button immediately to the right of the ENABLED button.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module2.png)

The screen below should pop up in a new window. Change the parameters of the selected module to your preferences (for information on what each configuration does, see each Module's page, accessible via the sidebar). To save these parameters, press the green SAVE button. Otherwise, press CANCEL.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module3.png)

After making all the necessary changes to each configuration, go to the Toolbar at the top of the Configuration Screen and select `File > Save Configurations`.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module4.png)

Select a location to save your configurations. The default name will be set to `configurations.mat`; you may change the name if you wish. Press `Save` to save your configurations.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module5.png)

To load configurations, go to the Toolbar at the top of the Configuration Screen and select `File > Load Configurations`.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module6.png)

Select the `.mat` file that corresponds to the configuration file that was saved before, and press `Open`. The configurations should be loaded.

2. Parallelization option: Before execution, you may choose to use the parallelization option to help speed up computation, if applicable to your device. To use the parallelization option, after selecting the input file, click on the yellow PARALLELIZATION button.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module7.jpg)

The Parallelization Options screen should pop up in a new window. There are two options: Multi-core Processing and GPU Computing. (**NOTE**: These options should only be selected if the computer has the capacity for them.)

- Multi-core Processing: Utilizes multiple cores in your CPU to speed up computation. Only certain modules have the capacity for parallel computing.
- Allow GPU Computing: For certain modules, if a Graphical Processing Unit is available, enabling this option transfers data to and performs computation on the GPU, which can result in faster computation.

To select either option, simply check the box next to it. Press SAVE to confirm these changes, or press CANCEL to go back.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module8.png)

After selecting these options, press EXECUTE to begin the analysis with Parallelization.
