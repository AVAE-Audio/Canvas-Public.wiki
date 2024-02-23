[[/images/Preferences/NetworkPreferences.png]]

`Network` allows the user to set up destinations to send non-OSC network messages. You can create different output destinations by using the `+/-` buttons on the bottom right of the page. 

You can give the connection a logical `Name` to make the list easier to read. The `IP Address` and `Port` let you put in where the computer will attempt to send the message. `Type` lets you switch between `UDP` and `TCP` connections. You will note that after selecting TCP, the `Status` indicator will change from Green to empty if the connection was not successful (as well as a message stating as much in the output monitor below). `Element Patch` determines which patches available to the element will send a network message through; so for example, if an output has selected Patch 2, then the network element would need to have patch enabled to be able to send a message to that output. `Test` will send a brief message to the selected location. 

The `Output Monitor` contains a window that will provide updates to connections, as well as a history of all the messages sent out by Network elements.