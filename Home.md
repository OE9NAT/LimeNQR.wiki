# Welcome to the "LimeNQR" wiki!


[comment]: # (https://asciiflow.com/#/ )
Get startet to run the nuclear quadrupole resonance [(NQR)](https://www.tugraz.at/institute/ibi/research/nuclear-quadrupole-resonance/) spectroscopy with an software defined radio (SDR).

Get startet to run a Software Defined Radio (SDR), which is used for the Nuclear Quadrupole Resonance (NQR) spectroscopy with an intuitive gaphical user interface (GUI) and a automatic data handling system. It is essential for a efficient testing and measuring. A automated structured overview minimises the risk of experiment errors an the loss of important acquired data. Additionally a Sequence generator was implemented with the ability to dynamic select, from one pulse up to ten pulses. The GUI is able to be used to set the represented Phases from φmin = 0 up till φmax = 2π for every pulse and all the hardware specific parameters.


***

Overview of how the program is Struktured.
![Flow Diagram](https://github.com/OE9NAT/bacharbeit/blob/main/images/flow.png)
***
## Start guide
To start the GUI, run start.py file.

The Program will first check for thr right version of Python. It will also check if all necessary imports and modulse are present on the system.

After loading the experiemnt specific setting.cfg file the program will check all parameters for plausilbility and if all hardware limitations are met.

Launching main.py will show the GUI of the main Window. All important functions can be started and controlled from this GUI. It will allow the user to load preset files from previus measuremnts, but he can also set some new variables.

After selecting all parameters and setting its limits for the range of intrest, the information will first be send to the microcontroler to set the resonat circuit and than to the SDR for sweeping the frequency band. When all measured infromation is collected it will be stored in the file struckture as defined. It will derive all visualisation and present it in de main GUI for analyses.

For ease of use in the main window there is a window plot available. It will allow a detailed analysis of the last measured data and all previus ones.

Have a good measurment.