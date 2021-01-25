# DSF-Monitor  

The DSF-Monitor node is the primary node for establishing the connection between Node-Red and DSF.

Typically only one DSF-Monitor node is required for each *Machine*, when used in conjunction with the standard Link-In & Link-Out nodes.
![DSF-Monitor](https://github.com/MintyTrebor/NodeDSF/blob/main/images/DSF%20Monitor_Recommended_Use1.png)

## Setup
Other than a name, Node-DSF has only one parameter:  
**DSF SBC IP**. Change this to the IP address of the SBC running DSF. If you have installed Node-Red on the same SBC as DSF you may use `localhost`.

It is recommended to connect the output of DSF-Monitor to a Link-Out node (to allow multiple flows to receive the output) , and a Debug Node to help you navigate the *Machine Model*.
![Recommended Deployment](https://github.com/MintyTrebor/NodeDSF/blob/main/images/DSF%20Monitor_Recommended_Use2.png)

## Output  
DSF-Monitor will output the following msg structure every time it receives an update to the *Machine Model* from DSF.

 - **msg.payload.fullModel**  
 - **msg.payload.patchModel**  
 - **msg.payload.prevModel**  

### msg.payload.fullModel

