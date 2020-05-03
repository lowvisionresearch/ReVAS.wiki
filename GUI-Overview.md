## ReVAS GUI Overview

Here is an example view of the main GUI after running the `demo/tsloPipeline.mat` with `demo/tslo.avi` video.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/revas-main-gui-example.png)

Below, you can find description of each graphical element. For reference, use the annotated blank GUI below. 

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/revas-main-gui-blank-annotated.png)

# 0. Menu Bar

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/menu-bar.png)

* `File` : Allows selection of various types of videos. This operation adds files to a processing queue. Selecting a file via this menu does not mean that file will be processed. You need to select a file in the File Selection panel after adding it to the queue or go to `Run -> All Files` menu to process it. File menu also allows loading last used list of files.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/file-menu.png)

* `Pipeline` : Allows creating a new processing pipeline, or loading/editing/saving an existing one. Also allows loading last used list of files.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/pipeline-menu.png)

* `Run` : Runs pipeline for the selected files, or for all queued files. 

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/run-menu.png)

* `Help` : Provides links for documentation, issue reporting, and copyright/author information. 

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/help-menu.png)


1. File Selection panel


2. Pipeline panel
		
3. Global Flags panel

4. Image panel

5. Eye motion panel

6. Peak value panel

7. Motion amount panel

8. Stimulus location panel

9. Blink/bad frames panel

10. Log

11. Run button

## Execute Overview

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/execute.png)

1. Message Window: Messages are displayed here. During execution, this screen should output “Execution in Progress…” Other messages should be displayed as well when appropriate, such as end of execution or any errors.

2. Re-Configure: Press `Re-configure` to go back to configuration screen and change configurations. This cannot be pressed during execution.

3. Save Log: Press `Save Log` to save log file. This cannot be pressed during execution. Option is disabled during parallelization.

4. Abort: Press `Abort` to abort execution. Option is disabled during parallelization.

5. Graph Window: Graph construction should be displayed in these two locations, if verbosity is enabled for a particular module.

## Module Overview
### Loading and Saving Configurations
The following steps will demonstrate how to load and save configurations. (The trim configuration will be used as an example. These steps can be applied to the other configurations as well.)

To save a configuration, first make sure it is enabled. To do this, simply press the button to the right of the module’s name to toggle it between its blue enabled state and white disabled state.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module1.png)

Once the module is enabled, select the `Settings` button immediately to the right of the module button.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module2.png)

The screen below should pop up in a new window. Change the parameters of the selected module to your preferences (for information on what each configuration does, see each Module's page, accessible via the sidebar). To save these parameters, press the `Save` button. Otherwise, press `Cancel`.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/modules/trim/trim.png)

After making all the necessary changes to each configuration, go to the Toolbar at the top of the Configuration Screen and select `File > Save Configurations`.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module3.png)

Select a location to save your configurations. The default name will be set to `configurations.mat`; you may change the name if you wish. Press `Save` to save your configurations.

To load configurations, go to the Toolbar at the top of the Configuration Screen and select `File > Load Configurations`.

Select the `.mat` file that corresponds to the configuration file that was saved before, and press `Open`. The configurations should be loaded.

### Parallelization Option
Before execution, you may choose to use the parallelization option to help speed up computation, if applicable to your device. To use the parallelization option, after selecting the input file, click on the `Parallelization` button.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module4.png)

The Parallelization Options screen should pop up in a new window. There are two options: Multi-core Processing and GPU Computing. (**NOTE**: These options should only be selected if the computer has the capacity for them.)

- Multi-core Processing: Utilizes multiple cores in your CPU to speed up computation. Only certain modules have the capacity for parallel computing.
- Allow GPU Computing: For certain modules, if a Graphical Processing Unit is available, enabling this option transfers data to and performs computation on the GPU, which can result in faster computation.

To select either option, simply check the box next to it. Press `Save` to confirm these changes, or press `Cancel` to go back.

![](https://github.com/lowvisionresearch/ReVASDocumentationAssets/blob/master/revas/gui/module5.png)

After selecting these options, press `Execute` to begin the analysis with Parallelization.
