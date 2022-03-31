# Welcome to the "LimeNQR" wiki!


[comment]: # (https://asciiflow.com/#/ )
Get startet to run the nuclear quadrupole resonance [(NQR)](https://www.tugraz.at/institute/ibi/research/nuclear-quadrupole-resonance/) spectroscopy with an software defined radio (SDR).

***

Overview of how the program is Struktured.
![Flow Diagram](https://github.com/OE9NAT/bacharbeit/blob/main/images/flow.png)
***
## Start guide
To start the GUI, run start.py file.

The Program will first check for thr right version of Python. It will also check if all necessary imports and modulse are present on the system.

After loading the setting.cfg file the program will check all parameters for plausilbility and if all hardware limitations are met.

Launching main.py will show the GUI of the main Window. All important functions can be started and controlled from this GUI. It will allow the user to load preset files from previus measuremnts, but he can also set some new variables.

After selectingt all parameters and setting its limits for the range of intrest, the information first will be send to the Arduino to set the resonat circuit and than to the SDR for sweeping the frequency band. When all measured infromation is collected it will be stored in the file struckture as defined. It will derive all visualisation and present it in de main GUI for analyses.

For ease of use in the main window there is a window plot available. It will allow a detailed analysis of the last measured data and all previus ones.

Have a good measurment.