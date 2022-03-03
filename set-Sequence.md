Generate and save Parameter for a new sequence 


# Start parameter definition
* Call inteded MR-Sequenc intendet tu unse frog main window. 
* In the sequence window the parameters of the puls an the boundarys need to be filled in as the intendes sequence wanted
* With the butten [ Save ] the parameters will be saved to clipboard .cfg file for preperations to [ RUN ] the sequence.


## call sequenc window
In the folder Program the module "sequen.py" contains all nessesery classes and function needet to generate the sequenc file. The desine is initializing the class sequenc and all defalt parameters are set. By calling the window funktion  from the main window by selecting the squenz, the number of pulses can be selected.
![Sequenc window for an FID sequenc](https://raw.githubusercontent.com/OE9NAT/bacharbeit/seq2class/images/win_seq_fid.JPG)

## sequenc window
On calling the sequenc window all parametes for the intended sequenc will be shown in the diagram of the sequenc with all its key paranetes specified.
By filling in the entery field and pressing the _save_ butten the all parameters are loaded and stored. Additionally the parameters will be updated in the experiment filestructure and for the "last run" option in the \program fillestrukture as well.  \ 

## Info Box & Plot
For Information in the upper area of the Window on calling the Window the set Information will be displayed. The Plot should be a guidance on what sequenc and its number of pulses was selected. It should give a representation of what Parameters will set. The timing of the pulse duration is an example and needs to be altered dependent on the sample material.

---
## Parameter description
All parameters should be entered in the mentioned unit. Spacing counts when there should be a array entered. 


### SDR Settings
* RX gain (l.rgn) 
* TX gain (l.tgn)  
* RX low_pass (l.rlp)  
* TX low_pass (l.tlp)  
* correction_tx_i_dc (l.tdi)  
* correction_tx_q_dc (l.tdp)  
* correction_tx_i_gain (l.tgi)  
* correction_tx_q_gain (l.tgp)  
* correcion_tx_phase (l.tpc)  
  Phase correction (I/Q)
* correction_rx_i_dc (l.rgi)  
* correction_rx_q_dc (l.rgp)  
* correction_rx_i_gain (l.rdi)  
* correction_rx_q_gain (l.rdq)  
* correcion_rx_phase (l.rpc)
  Phase correction (I/Q)


### Timing of pulse
Number of offsets and pulses is automatikaly set.
The first offset is preset to 300 seconds as there are some hardware issues when started imidiatly.

* Offsets
  Set the time of the offset intended in µsec. 
* Pulse
  Set the time of the pulse intended in µsec. 


### Readout
* Repetition time in ms
* Acquire time in ms
* gate output signal (l.t3d) is an array of numbers and consits of 4 parameters
  1. "enable" = 1 ; "disable" = 0
  2. Start enfold signale of the rising edge of the pulse. Must be negative if the output is used for example a gate signal to aktivate an amplifier before the pulse arrives.
  3. The shifts between the signal and the pulse
  4. End enfold signal on the falling edge of the pulse. Can be negative but is positive for a extended trailing signal.
* Blanking time in ms
* Window time in ms
* number of averages
* number of Repetition


### Phase & Pulse-parameters
* phase_number array
* phase_level array
* phase_puls array
* number_phase_level array
* puls_amplitude


```python
print("hallo world")
```
