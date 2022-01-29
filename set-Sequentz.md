generate with GUI and save Parameter to file

# Start parameter definition
* Call inteded MR-Sequenz intendet tu unse frog main window. 
*In the sequenz window the parameters of the puls an the boundarys need to be filled in as the intendes Sequenz wanted
* With the butten [ Save ] the parameters will be saved to clipboard .cfg file for preperations to [ RUN ] the sequenz.


## call sequenz window
In the folder Program the module "sequen.py" contains all nessesery classes and function needet to generate the sequenz file. The desine is by initializing the class sequenz all defalt parameters are set. By calling the windowfunktion  from the main window by selecting the squenz, the number of pulses can be selected.
![Sequenz window for an FID sequenz](https://raw.githubusercontent.com/OE9NAT/bacharbeit/seq2class/images/win_seq_fid.JPG)

## sequenz window
On calling the sequenz window all parametes for the intended sequenz will be shown in the diagram of the sequenz with all its key paranetes specified.
By filling in the entery field 

---
## Parameter description



### SDR Settings
* RX gain
* TX gain

### Timing of pulse


* gpio output is an array and consits of 4 parameters
1. "enable" = 1 ; "disable" = 0
2. padding0 parameter means





