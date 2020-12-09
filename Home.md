Welcome to the VATCANSitu wiki!

## RPS/PPS: Radar position symbol, Present position symbol
The legend for the PPS symbology is given below:


## Data tags
The CAATS display shows tags in four different formats for correlated and uncorrelated radar targets.
A connecting line is only shown for alpha tags. 

### Alpha Tags
Line 1: `(MEDEVAC Indicator)(ACID)(Weight Category)(Voice Capabilities)(SFI)`

Weight Category: as defined by the aircrafts flight plan. Displays "-" for light and "+" for heavy. 
SFI: The special field indicator is an alpha numeric field that is used by some FIRs to pass information for coordination. In the plugin it is implemented as follows: display the second character of the scratchpad if the scratchpad is formatted as "(space)N" or "(space)N(space)REMARKS".

Line 2: 
Current mode C altitude readout. 
Cleared altitude (shown in orange) prefixed by "C"
* If current altitude is within 200 feet of the cleared altitude this is automatically suppressed unless _extended altitude_ is toggled on for the data tag
* If no cleared altitude is set, clr will be displayed and only shown if _extended altitude_ is toggled on


### Bravo Tags

### Charlie Tags
Expanded alpha tags that can be displayed 

### Uncorrelated

## Quick Access Bar (QAB)
Pan, zoom and relocate are static buttons that are not functional (ES allows you to pan and zoom with the mouse wheel and by right click dragging). 

The range display shows the horizontal coverage of your radar. 