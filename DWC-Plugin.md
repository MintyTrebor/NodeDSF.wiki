The NodeDSF plugin is a simple solution for embedding Node-Red web interfaces within the Duet Web Control. Node-Red has two available solutions for creating web interfaces; the dashboard nodes, and the uibuilder nodes. The dashboard node(s) allows the creation of simple widget based web dashboards, whilst the uibuider node provides a framework for creating your own HTML based interface(s). 

## Installation

Download the latest NodeDSF_Plugin.zip from the [releases section](https://github.com/MintyTrebor/NodeDSF/releases), and upload it to DWC through the _**Upload System Files**_ function. Confirm you wish to install the plugin and then navigate to `Machine Settings -> Plugins` to activate the NodeDSF Plugin.  

NodeDSF should now appear in the settings section of the DWC side menu.  

When you click NodeDSF a small settings button will be shown in the top right of the page section. Clicking this button will open a small input to capture the URL to your node-red dashboard or custom user interface. Example dashboard flows to get you started are [here](https://github.com/MintyTrebor/NodeDSF/tree/main/Node-Red/Flows/DWC_Plugin)

Note: Typically the URL to access the node-red dashboard system will be `http://[SBC_IP]:1880/ui`.  

## Important Reminder  
The NodeDSF plugin should only be used if node-red is installed on the same SBC as DSF, and you have created a dashboard using the dashboard nodes or uibuilder node.