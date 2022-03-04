This type of sequence is used to make band Freq Measurement. This setting is necessary when the frequency step size is set to  greater than one. 

# implemented Sequence
The implementation is set similar as the [single frequency measurement](https://github.com/OE9NAT/bacharbeit/wiki/single-Freq-Measurement). It uses the same representative sequence sweeping from the [start frequency](https://github.com/OE9NAT/bacharbeit/wiki/Main-window#start-frequency) to the [end frequency](https://github.com/OE9NAT/bacharbeit/wiki/Main-window#end-frequency) in the increment specified in the [frequency steps](https://github.com/OE9NAT/bacharbeit/wiki/Main-window#frequency-steps).
After acquiring the requirement the information will be saved ready for measuring. After pressing [RUN Butten](https://github.com/OE9NAT/bacharbeit/wiki/Main-window#run) the [run external module] it (https://github.com/OE9NAT/bacharbeit/blob/main/program/run_external.py) will be executed and lunches the communicative software specific for the LimeSDR [limR](https://github.com/OE9NAT/bacharbeit/blob/main/program/limr.py) with the specific sequence function. 

Tuning and matching is only implemented for a basic technical feasibility check. For automatic and stable measurement further development are in development.

!! under consruction!!