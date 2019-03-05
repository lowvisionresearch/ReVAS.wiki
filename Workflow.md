This section will go through the entire process of using the ReVAS toolbox, after starting it up, to analyze retinal videos.

![](https://drive.google.com/uc?export=view&id=1SqbdtQqH9tS-iLqiN8UQfVw6VJDHWzYS)

## 1. Selecting videos to process
The first step is to select what type of input video that will be used. Selection depends on which step of the analysis that you will begin on:
		
- Raw videos have a “.avi” extension. Use this option for videos that have not been analyzed at all.
- Trimmed videos have a ``\textunderscore dwt.avi'' extension. Selecting this option automatically disables the Trim Module. Use this option for videos that have already been trimmed by the Trim Module.
- Stimulus Removed videos have a ``\textunderscore nostim.avi'' extension. Selecting this option automatically disables the Remove Stimulus Module as well as any preceding modules. Use this option for videos that have already had their stimulus removed by the Remove Stimulus Module.
- Gamma Scaled videos have a ``\textunderscore gamscaled.avi'' extension. Selecting this option automatically disables the Gamma Correction Module as well as any preceding modules. Use this option for videos that have already been gamma-corrected by the Gamma Correction Module.
- Bandpass Filtered videos have a ``\textunderscore bandfilt.avi'' extension. Selecting this option automatically disables the Bandpass Filtering Module as well as any preceding modules. Use this option for videos that have already been through bandpass filtering by the Bandpass Filtering Module.

![](https://drive.google.com/uc?export=view&id=1J4d1rnquSy8TrKcu50T5B_pqillplunN)

Then, select the videos that will be analyzed. To do this, click on the SELECT FILES button on the Configuration screen.

![](https://drive.google.com/uc?export=view&id=1MTk87oOjfzhK_1T9NFMUSIHIvqeiyUi1)

A new window should pop up prompting the user to select files. By default, the file filter should be set to `*.avi', which means that only .avi files should display in the left-hand window.

To select videos to be analyzed, navigate to the current folder where the videos are stored using the left window. Select the videos, then click `Add`. You should see the added videos appear on the right window.

![](https://drive.google.com/uc?export=view&id=1Aotq2zaWTnbm-CAXwa54XVKMVoq0plXR)

To remove selected videos, highlight the videos you want removed, then click the `Remove` button. When you are finished with your selection(s), click `Done`. Your selected videos should appear in the display window of the Configuration Screen.

![](https://drive.google.com/uc?export=view&id=1mDBBh_c4ryq7-zCnojgYSMJ16NCgwseH)
![](https://drive.google.com/uc?export=view&id=1qPDhWYWm0QCis9CKkEhRkCLpAw6yMRgC)

## 2. Enabling/Disabling Modules
The next step is to choose which modules you want to apply to the selected videos. Choose the modules by clicking on their respective toggle buttons to enable or disable them. If you want to adjust the parameters of each module, click on the CONFIGURE button next to that module. For a full list of what each module does, refer to the Module descriptions via the sidebar.

![](https://drive.google.com/uc?export=view&id=1ZImOfykwpKdQW6hGW9RQaEXNjcjm18In)

## 3. Execution
Once everything has been configured to your preferences, press the EXECUTE button. The GUI's main screen should transition to the Execute Screen and the analysis process should automatically begin.

![](https://drive.google.com/uc?export=view&id=13qy8NASuHPfTgzobCeHdeFcyY5lUIx4F)
![](https://drive.google.com/uc?export=view&id=1VoHwqeDchb6INwprxeGrca9EJfNm_Qdv)

## 4. Finishing Execution/Aborting Early
Once execution has finished, a message should appear both as a pop-up and in the message window. Press OK to confirm and to close the pop-up.

![](https://drive.google.com/uc?export=view&id=1vRtXd4_P7uVkEr47diwAa2rjxxXH9l7i)

At this point, you have a couple of options:
    - Pressing the SAVE LOG button will save the outputs recorded in the message display box during execution. This option will not appear if you are using the `Parallelization` option.
    - Pressing the RE-CONFIGURE button will send you back to the Configure Screen, where you are able to change the configurations for your analysis.

![](https://drive.google.com/uc?export=view&id=1Neq6FlIegZMv9Hgcs0lch_r37mC2XFkP)

If you want to stop the analysis process during its execution, press the ABORT button (will not appear if using the Parallelization option). Execution will stop as soon as it is able to, and a message should appear both as a pop-up and in the message window.

![](https://drive.google.com/uc?export=view&id=1sDZ2VJ4Tz_meWEe-l7JEbdrPE5TGgqUH)

Press OK to confirm and to close the pop-up. From there, you are free to either save the log or re-configure.

![](https://drive.google.com/uc?export=view&id=19cw0oKAlB6MtIairubpOjOTP2RkzhCEi)