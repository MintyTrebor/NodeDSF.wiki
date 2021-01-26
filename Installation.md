# Installation

## Node-Red
If you do not already have Node-Red installed consider the following before deployment:

 - To use NodeDSF you only have to install node-red on the same SBC as DSF, if you wish to have direct access to the hardware in node-red (eg GPIO), or if you wish to use the NodeDSF DWC plugin.
 - NodeDSF should work on any Node-Red implementation providing it has network access to the SBC running DSF.
 

### Considerations for installing Node-Red on the SBC running DSF
The setup used for testing and development is an R-Pi4 (8gb). Before deploying Node-Red, the R-Pi was running the necessary software to run the Duet Software Framework & Web Control (+ 3D Printer connection), plus 2 USB webcams @15fps running with Motion/MotionEye. 
  
Running the `top` command showed that the R-Pi was using ~50% cpu with 7.2GB of free ram when the 3D Printer was idle. During a print this changed to (TBC).
  
After installing Node-Red CPU usage increased to around ~53% with 7.1GB of free ram when the printer was idle. During a print this changed to (TBC).

You should validate your available resources on the SBC before implementing, as you do not want to compromise the performance of DSF by implementing Node-Red. Also take into consideration that each "flow" you create will consume ram & cpu resources.

### Considerations for Node-Red when not installed on the same SBC as DSF
In this setup, NodeDSF will connect to DSF over your network, which will introduce a small amount of latency into the communication between NodeDSF & DSF.

The DSF communications protocol requires the receiver (NodeDSF) to acknowledge each information update it receives. DSF will not send further updates until the last update has been acknowledged. 

DSF can send tens of updates a second, so introducing any latency into the *send->acknowledge* cycle **may** result in an update being missed. (Although this behaviour has not been observed when testing NodeDSF over a network)


## NodeDSF DWC Plugin
The plugin provides a way of embedding the node-red dashboards/user interfaces you create within the DWC interface, and provides no additional functionality.

The plugin is entirely optional and is not required to run NodeDSF. However if you wish to use the plugin, then NodeDSF/Node-Red must be running on the same SBC as DSF & DWC.