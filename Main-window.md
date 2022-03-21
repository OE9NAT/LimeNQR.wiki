The Main window is subdivided in different frames according to the different functional categories. All Frames are dynamically resized depending on the size of the window.
![main window](https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/win_main.JPG)
***
# Measurement Settings
In this frame the desired frequency band to be scanned and the step size are defined. 
With the Setup described the maximum frequency is defined as ______ MHz and the minimum frequency is defined as ____ MHz. ##?? what is meant here (HS) ??##
For single frequency NQR/NMR measurements the frequency is specified in the field 'start frequency'. Additionally the frequency step can ##?? can or must (HS)??## be set to 1.

## START frequency
The start frequency defines the first frequency of the spectrum. ##?? please specify the unit (MHz) as a label in the frame ??##
## END frequency
The end frequency defines the last frequency of the spectrum. ##?? please specify the unit (MHz) as a label in the frame ??##
## frequency steps
'frequency steps' defines the number of points of the spectrum. The span will be linearly spaced between the start and end frequency. It will be entered in whole steps ##?? what does that mean (HS) Must be an integer number ? ??##.
## averages
'averages' is the number of repetitions for averaging the signal. It will be entered in whole step count ##?? what does that mean (HS) Must be an integer number ? ??##.
## SAVE all
'SAVE all' saves the sequence parameters entered in the main window to the file _setting_last_run.cfg_ .
## load saved settings
'load saved settings' will prompt a file handler window for selecting a saved _setting.cfg_ file from a previous experiment. After selection and confirmation the file is loaded and the respective parameters are set. 


***
# Settings for Tuning & Matching
In this Frame the parameters for automatic tuning and matching of electronically tuneable probeheads are defined. As the hardware is still partially under development, the software still contains some placeholders for future adaptations. The voltages refer to the reverse bias of varactor diodes in the probeheads for controlling tuning and matching when varying the frequency. 
## Tuning U_max
Maximum tuning voltage at the end of the sweep. Sweeping will always be started from 0V.
## Matching U_max
Maximum matching voltage at the end of the sweep. Sweeping will always be started from 0V.
## Number of freq
The step size of the voltage. 
## LUT Size
Is the look up table size of the resolution for the tune and match matrix. It generates the matrix for the voltage set for tune and match.
##?? what does that mean ? From that description I have no idea ! ??##
## Read T/M_file
This butten will prompt a file handler window for selecting a _tune_match.csv_ file and load the respective parameters. 

## Send to MC
This button initializes the transmission of the tuning and matching parameters to the Microcontroller over a serial port. While the ongoing Measurement the represented values will be set on the matching network. ##?? what is meant ? the MC will control the respective voltages during a wideband scan ? (HS) ??##

## MC COMport
Used to set the communication port for the microcontroller. The respective port name must be set according to the availablity from the system. A change of the controller may also require a change of the port.


***
# info box
In this frame all vital informations are summarized. These informationa are updated ## in a routine from the last set parameters in the system files ##?? what exactly is meant ? (HS) ??##.
## Experiment File structure
All data, settings and logs concerning a particular experiment are stored according to a defined file structure within individual folders, one for for each experiment. Each experiment folder is organized in subfolders called **Sample**, **Experiment** and **Data**. For more information go to [set Filehandler](https://github.com/OE9NAT/bacharbeit/wiki/set-Filehandler)
## Pulse info
This register presents a short summary of the pulse settings ##?? is that correct? (HS) ??##. 
## set FID sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. The FID Sequence consist of one pulse and all of its trailing parameters. ##?? what are 'trailing parameters' ? (HS) ??##
## set Spin-Echo sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. The Spin-Echo Sequence consist of two pulses and all of its trailing parameters. ##?? what are 'trailing parameters' ? (HS) ??##
## set Comp_Echo phase sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. The composite Echo Sequence consist of two pulses and all of its trailing parameters. ##?? what are 'trailing parameters' ? (HS) ??##
## own sequence
This will launch the [set Sequence](https://github.com/OE9NAT/bacharbeit/wiki/set-Sequence) Window. With this Sequence a arbitrary number of now limited to ten pulses and all of its trailing parameters can be generated. ##?? what are 'trailing parameters' ? (HS) ??##


***
# Buttons
## Load last run
Load all parameters from _settings_last_run.cfg_. This can be helpful if the settings of the last experiment should be restored. 
## RUN
This button will call the function _def: send_sdr()_ in the module _run_external_. With the set Parameters from it will select what sequence it will run. ##?? sentence reads horrible - what does it mean ? (HS) ??## After completion of the measurement the data will be plotted in the main window.
## File structure
This button calls the [set Filehanlder](https://github.com/OE9NAT/bacharbeit/wiki/set-Filehandler) for updating the experiment file structure.
## PLOT
This calls a new window for plotting the acquired data. 
!! room for expansion!! ##?? ?(HS) ??##
## Save & Close
This button will save all entered parameters and close all windows. This can be helpful if you close the Program and later reload all saved parameters with [load last run](https://github.com/OE9NAT/bacharbeit/wiki/Main-window#load-last-run).
## Test
A blank button for extension of the program. ##?? what kind of extension ? (HS) ??##


***
# Results plot  ## where do I find that item in the figure ?
Plot the data what is acquirer in the experiment. With the toolbar a quick data analysis should be possible. with the 
## Time     ## ?? see comment in the figure, rename !, e.g. temporal signal' (HS) ??##
This will take the _.../prgram/scan_data_time.csv_ file and plot the time course of the NMR/NQRsignal.
## Frequency ## ?? see comment in the figure, rename !, e.g. spectrum' (HS) ??##
This will take the _.../prgram/scan_data_freq.csv_ file and plot the spectrum of the NMR/NQR signal.
## auto-update plot
This button updates the plotted information from the file in a timed iteration. ##?? what is 'timed iteration ? (HS) ??##


***
# Logger ##?? is that what in the figure is called 'DEBUG' ??##
In this scrollbar ??## not in the scrollbar, in the respective window ! ??## information of tasks during runtime of a sequence is presented. Additionally also a logfile will be written in the background for later debugging. This File can also be used to check if all parameters have been set correctly.