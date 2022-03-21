The Main window is separated in different Frames which divides it into specific topics. All Frames are dynamically resized dependent to size of the window.
![main window](https://github.com/OE9NAT/bacharbeit/blob/main/images/main_window_0.png)
***
# Measurment Settings
In this Frame all Parameters are about setting the frequency for the measurement. 
With the Setup described the maximum frequency is defined as ______ MHz and the minimum frequency is defined as ____ MHz.
For single frequency sequences only the start frequency and the number of averages will be taken. Additionally the frequency step can be set to 1.

## START frequency
The start frequency defines the point where the measurement begins. It will be entered in the units Mega-Hertz (MHz).
## END frequency
The end frequency defines the point where the measurement stops. It will be entered in the units Mega-Hertz (MHz).
## frequency steps
The frequency steps defines the number of points for the measurement, which will be linearly spaced between the start and end frequency. It will be entered in whole steps.
## average
The average step defines how many repetition will be taken for averaging the signal. It will be entered in whole step count.
## SAVE all
This SAVE all Butten will save the parameter entered in the main window to the _setting_last_run.cfg_ for preparation of running the experiment.
## load saved settings
This load saved settings Butten will prompted you with a file handler window. It will allow you to select a _setting.cfg_ file form a previous experiment and load its set parameters. 


***
# Tune&Match Settings
In this Frame all main boundary parameters are presented for tuning and matching of the resonant circuit of the test chamber. It is to be notated that the hardware is still in development and placeholder are sill in the software in present.
## Tune U_max
Maximum tune voltage that will be sweep up to. Sweeping will always be started from 0V.
## Match U_max
Maximum match voltage that will be sweep up to. Sweeping will always be started from 0V.
## Number of freq
The step size of the frequency sweped in volts. 
## LUT Size
Is the look up table size of the resolution for the tune and match matrix. It generates the matrix for the voltage set for tune and match.
## Read TN_file
This load saved settings Butten will prompted you with a file handler window. It will allow you to select a _tune_match.csv_ file and load its set parameters. 

## Send to MC
It will initialize the sending the data to the Microcontroller over serial to writing the tune and match parameters to its storage. While the ongoing Measurement the represented values will be set on the matching network.

## MC COMport
Used to set the communication port for the microcontroller. This needs to be adopted, if the system is not able to connect or an alternative controller wants to be used.


***
# info box
In this Frame all vital information's is presented. It updates its Information in an update routine from the last set parameters in the system files.
## Experiment File structure
This register presents the set experiment Structure where all acquire information will be stored. It is divided into subfolders for **Sample** following **Experiment** and last folder the **Data**. For more information go to [set Filehandler](https://github.com/OE9NAT/bacharbeit/wiki/set-Filehandler)
## Pulse info
This register presents in a short summery the set Pulse information. 
## set FID sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. The FID Sequence consist of one pulse and all of its trailing parameters.
## set Spin-Echo sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. The Spin-Echo Sequence consist of two pulses and all of its trailing parameters.
## set Comp_Echo phase sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. The composite Echo Sequence consist of two pulses and all of its trailing parameters.
## own sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. With this Sequence a arbitrary number of now limited to ten pulses and all of its trailing parameters can be generated.


***
# Buttens
## Load last run
Load all last set parameters from _settings_last_run.cfg_. This can be helpful if the settings want to be reloaded from the last run experiment. 
## RUN
This will call the funktion _def: send_sdr()_ in the module _run_external_. With the set Parameters from it will select what sequence it will run. After the sequence all gather information will be plotted in the main window.
## Filestrukture
This calls the [set Filehanlder](https://github.com/OE9NAT/bacharbeit/wiki/set-Filehandler) for updating the experiment file structure.
## Re-Evaluate and Visualization
This calls a new window for data evaluation and plotting of the acquisitions data. 
!!  under construction !!
## Save & Close
It will save all entered parameters and close all windows. This can be helpful if you close the Program and later reload all saved parameters with [load last run](https://github.com/OE9NAT/bacharbeit/wiki/Main-window#load-last-run).
## Test
A blank Butten for expansion of the Program.


***
# Results plot
Plot the data what is acquirer in the experiment. With the toolbar a quick data analysis should be possible. with the 
## Time
This will take the _.../prgram/scan_data_time.csv_ file and plot its value.
## Frequency
This will take the _.../prgram/scan_data_freq.csv_ file and plot its value.
## auto-update plot
This updates the plotted information from the file in a timed iteration. 


***
# Logger
In this scrollbar, information of the running Program will be published. Additionally also a logfile will be written in the background for later debugging. This File can also be used to check if all parameters are set wright.