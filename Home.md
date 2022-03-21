# Welcome to the bacharbeit wiki!

Get startet to run the nuclear quadrupole resonance [(NQR)](https://www.tugraz.at/institute/ibi/research/nuclear-quadrupole-resonance/) spectroscopy with an software defined radio (SDR).

[comment]:# NQR [NQR](https://www.tugraz.at/institutes/imt/research/nuclear-quadrupole-resonance/)
Overview of the Strukture of the Program.
![Flow Diagram](https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Untitled%20Diagram.drawio.png)

## Start guide
To start gui run start.py file.

This Program will first chek the right version of python. It will also chek if all necessary imports and modulse are available.

After loading the setting.cfg file the program will check all parameters for plausilbility and if all hardware limitations are met.

Launching main.py will show the GUI of the main Window. All important functions can be started and controlled from this GUI. It will allow the user to load preset files from previus measuremnts but he can also set some new variables.

After selectingt all parameters and setting its limits for the range of intrest the information can first be send to the Arduino to set the resonat circuit and than to the SDR for sweeping the frequency band. When all measured infromation is collected it will be stored in the file struckture as devined in de main GUI for later analyses.

For ease of use in the main window there is a window plot available. It will allow a detailed analysis of the last measured data and all previus ones.

Have a good measurment.

<a href='https://de.wikipedia.org/wiki/Wikipedia:Hauptseite'>Test</a>