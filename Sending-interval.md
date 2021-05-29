Sending interval is set via `R9` resistor, `100K` is approximately 37min, maximum interval can be set to 7200s = 2hours.

For resistor selection please consult datashet of TPL5111 section __"7.5.3 Selection of the External Resistance"__

During testing you might benefit from the feature to bypass the timer and send data straight away, this is where the 2P header comes handy - just short these to pins together and the board will wake up.