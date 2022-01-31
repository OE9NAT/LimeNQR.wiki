# Filehandler

The Experiment Filehandler Window is used to set the Strukture of the Experiment. Mainly a new Filestrukture can initialiced for storage, which represents the Experiment. Furthermore it can be used to load pre-exising settings from the past which can be expanded on.  It can also be used to add Comments to the Experiment in two areas. In the first field, comments on the Experiment itself, for example what was special about it and why it was done that way. In the second field, comments to the Data measured can be saved in the file strukture.

![Window Filehandler](https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Filehandler.JPG)

## Selected Parameters
In the first Frame an Info of the set Experiment Filestruktur is presented. It will automatically update when a new Experiment cycle is initialized.

As a base setting all files will be generated in the relative Programfolder strukture in the foldername _Storage_vault_. If this is intendet to be changed, the Path is set in the module _varibales.py_ as a classvariable in the class _File_Settings_. It can be changed to a relative path as intendet. For example _/home/MR_Program_GUI/Storage_vault/TuGraz/..._ to bring it out of the source file Strukture.

> 1. Sample Foldername \
>    Example: TuGraz, Projekt MR, ... \
>    In this level of file it is intended to name the projekt to what the Samples will be referenced.\
>> 1.1\. Experiment foldername\
>> Example: Bismut, Gadolinium , Manganese  ... \
>> In this level of file it is intended to name the material what is got tested.\
>>> 1.1.1\. Data foldername\
>>> Example: FID, SPin-Echo, Composit, ... \
>>> In this level of file it is intended to name the Sequenz what was delvelopd for the test.\


## Comment for Experiment
Both enterys should be used to add Infromation or make notes to what happend in the Experiment. 
* The first area is arranged to be used for comments on the experiment. For example how the setup was altered or if alternative precautionn where taken. 
* The second are is arranged to be used for comments on the Data which where gathered. For example if some intresting was seen in the Data. 
On the butten press _save & close window_ the entery will be taken and if the corresponting .txt file exist the comment text will appendet. Otherwise if the file dose not exist a new file will be created inside the saved experiment file strukture.

## load Experiment-Parameters
On the buttenpress _load pre_existing setting_ a file selecter will be opend. With this handler the _setting.cfg_ of the intended experiment can the loaded. For referenz the loaded experiment settings will be presented in the first frame.


## new Experiment-Parameters
This last frame of this window is used to set up a new Experiment. It is able to recognise if a file leavel olready exists. On _set Parameters_ the new settings will be loaded from the entery and saved to later. 

## save&close window
On the butten press the comments will be saved to the Folder. For reading and editing a standart _.txt_ reader can be used on the PC. It is not inteded to be able to that in this software. Additional before saving the comments it is checked for a minimum number of character and prompted with a popup.


## close window
On the butten press _close window_ nothing will be saved or set. The Experiment Filehandler window will be closed.