# DSF-Command
DSF-Command submits a user defined g or m-code to DSF for execution. It is stateless and has no ability to discover execution status.


## Configuration
Command: Enter the g or m-code command to execute
DSF SBC IP: Enter/Choose the IP address of the DSF SBC

## Input
The node can optionally accept `msg.payload.command` within the incoming msg object. If this value is set in the incoming msg object, it will override the *Command* value set in the configuration interface.

## Output
The node will pass through the original incoming msg object to the "CMD Output" output when triggered.
