# Filehandler

The Experiment Filehandler Window is used to set the Strukture of the Experiment. Mainly a new Filestrukture can initialiced for storage, which represents the Experiment. Furthermore it can be used to load pre-exising settings from the past which can be expanded on.  It can also be used to add Comments to the Experiment in two areas. In the first field, comments on the Experiment itself, for example what was special about it and why it was done that way. In the second field, comments to the Data measured can be saved in the file strukture.

![Window Filehandler](https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Filehandler.JPG)

## Selected Parameters
In the first Frame an Info of the set Experiment Filestruktur is presented. It will automatically update when a new Experiment cycle is initialized.

As a base setting all files will be generated in the relative Programfolder strukture in the foldername _Storage_vault_. If this is intendet to be changed, the Path is set in the module _varibales.py_ as a classvariable in the class _File_Settings_. It can be changed to a relative path as intendet. For example _/home/MR_Program_GUI/Storage_vault/TuGraz/..._ to bring it out of the source file Strukture.

> 1. Sample Foldername \
>    Example: TuGraz, Projekt MR, ... \
>    In this level of file it is intended to name the projekt to what the Samples will be referenced.\
>> 1.1\. List item\
>> Example: Bismut, Gadolinium , Manganese  ... \
>> In this level of file it is intended to name the material what is got tested.\
>>> 1.1.1\. List item\
>>> Example: FID, SPin-Echo, Composit, ... \
>>> In this level of file it is intended to name the Sequenz what was delvelopd for the test.\


## Comment for Experiment

## load Experiment-Parameters

## new Experiment-Parameters

## save&close window

## close window