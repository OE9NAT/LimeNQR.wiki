Every sequenz for an MR sequenz get set by a number of parameter but the most imported part is the set number of its pulses and its arangment and duration.

#  FID Sequenz
The Sequenz is defined and run from module _run_external.py_ in the defenition _def seq_fid(value_main, value_sequenz):_.
It takes two sets of standardised dictonarys, with parameterst from settings.cfg as the values_main and a set of dictonary with parameterst from _value_sequenz_ composed from _setting_sequenz.cfg_ .
 The sequenz looks looks like in [FID diagramm][fid_pic]

![FID sequenz diagramm][fid_pic]

# Spin-Echo Sequenz
![Spin sequenz diagramm][spin_pic]

# Composite Pulse Sequenz
![Spin sequenz diagramm][comp_pic]

# Spin_phase Sequenz
![Spin sequenz diagramm][spin_phase_pic]

# Own Sequenz
In this Sequenz the user can select the number of pulses wanted in the main window. For convenience of diplaying the maximum number of pulses was set to 10. All additional values can be set in the in the sequenz window. in th 
![Sequenz diagramm][own_pic]

[fid_pic]: https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Sequenz_1.JPG
[spin_pic]: https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Sequenz_2.JPG
[comp_pic]: https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Sequenz_2.JPG
[spin_phase_pic]: https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Sequenz_4.JPG
[own_pic]: https://github.com/OE9NAT/bacharbeit/blob/on_hardware2/images/Sequenz_4.JPG
