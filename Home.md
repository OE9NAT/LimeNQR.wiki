# Welcome to the wiki!

Projekt overview on the running the Magnetic Resonance Imaging - Contrast Agent Analyse Controller.
The Projekt iniated on the system for using an SDR for [NQR](https://www.tugraz.at/institutes/imt/research/nuclear-quadrupole-resonance/) analysis. 



![Flow Diagram](https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Untitled%20Diagram.drawio.png)
***
## Start guide
To start gui run in command prompt the start.py file.

This Program will first check the right version of python. It will also check if all necessary imports and modulse are available.

After loading the setting.cfg file it will check for plausilbility and hardware limits of all variables set.

Launching the main.py will show the GUI of the main Window. It is desined that everythink can be started and Controlled from there. It will allow the user to load preset files from previus measuremnts but he can also set some new variables.

After selectingt all parameters and setting its limits for the range of intrest the information can first be send to the Tune and Match system to set the resonat circuit and than to the SDR for sweeping the frequency band. When all measured infromation is collected it will be stored in the file struckture as devined in de main GUI for later analyses.

For ease of use in the main window there is a window with a plot available. It will allow a detailed analysis of the last measured data and for all previus ones a selected window for re-evaluation is avalebel to the left side of the main window.

Have a good measurment.

<a href='https://de.wikipedia.org/wiki/Wikipedia:Hauptseite'>Test</a>