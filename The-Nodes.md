# Nodes  
NodeDSF has 4 main dsfnodes:

 - **[DSF-Monitor](https://github.com/MintyTrebor/NodeDSF/wiki/Node:-DSF-Monitor)**   -  Connects to and processes the data from DSF.
 - **[DSF-Event](https://github.com/MintyTrebor/NodeDSF/wiki/DSF-Event)**  -  Watches for changes to user defined objects in the data from DSF and triggers events.
 - **[DSF-Intercept](https://github.com/MintyTrebor/NodeDSF/wiki/DSF-Intercept)**  -  Watches DSF for special commands embedded within g-code.
 - **[DSF-Command](https://github.com/MintyTrebor/NodeDSF/wiki/DSF-Command)**  -  Sends a g or m code command to DSF.

The dsfnodes also have a config node which is used to store the IP address of the DSF server.