# NodeDSF Requirements

### Duet Mode 
 - Duet compatible control board running v3+ firmware*
 - Node-Red

### DSF Mode   
 - Duet Software Framework (v3+)- installed on an SBC (eg a R-Pi4), plus Duet compatible control board running v3+ firmware.
 - Node-Red.
  
***Note**: NodeDSF will not work for Duet implementations which do not support more than one http connection (typically 3rd party boards with a custom esp wifi module are limited in the number of connections they can simultaneously support).  

### It is not recommended to run Node-Red + NodeDSF on the same computer also running DWC at the same time, as this can cause conflicts for the Duet control board.
 
## Optional  Requirements  
The example Node-Red flows will each have their own additional dependencies, which will be detailed in their instructions.
