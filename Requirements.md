# NodeDSF Requirements

### Duet Mode (Note: The NodeDSF DWC plugin is not available in this configuration)
 - Duet compatible control board running v3+ firmware*
 - Node-Red

### DSF Mode   
 - Duet Software Framework (v3+)- installed on an SBC (eg a R-Pi4), plus Duet compatible control board running v3+ firmware.
 - Node-Red.
 - Duet Web Control (if using the optional NodeDSF DWC plugin)**.
  
***Note**: NodeDSF will not work for Duet implementations which do not support more than one http connection (typically 3rd party boards with a custom esp wifi module are limited in the number of connections they can simultaneously support).  

**The NodeDSF DWC plugin should only be installed if you are installing node-red on the same SBC as DSF.
  
## Optional  Requirements  
The example Node-Red flows will each have their own additional dependencies, which will be detailed in their instructions.
