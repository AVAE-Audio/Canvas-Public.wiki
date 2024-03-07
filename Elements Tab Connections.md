Connections are a way of passing information between elements, whether that be audio or control information. 

[[/images/Elements/ElementsConnectionOverview.png]]

# Audio vs. Control Connections

Before explaining how to create connections, it is important to distinguish between the two types of connections that exist in Canvas. 

## Audio Connections

The first type of connections are audio connections, which are used to route audio between elements. The connection itself doesn’t contain any routing or level information; it simply serves as a way to let the elements know they need to pass audio between each other (routing, level, and crosspoint information is set in the ##backlink needed## `Mixer` tab of the corresponding elements). 

<!-- TODO: Gotta back link this to the mixer section eventually -->

Audio connections are denoted by the blue squares in the header of the element in the Canvas view, as shown here.

[[/images/Elements/ElementsConnectionAudio.png]]

Audio connections can only be connected with other audio connections; you can’t pass audio information into a ‘fire’ port on a trigger, for example (the reverse is also true; you can’t pass an XYZ(s) value into an audio mixer because control connections only connect with other control ports). 

## Control Connections

Control connections are the second type of connection, which are used to pass non-audio information between the `Actions` of elements (for more information on that, see [Actions](Elements-Tab-Actions)). Control connections pass information like ‘fired’ triggers, or XYZ(s) values from an XY element, or a slider value. 

Control connections are denoted by the grey circles below the header of the element in Canvas view, as shown here. 

[[/images/Elements/ElementsConnectionControl.png]]

# Creating connections

Connections can be created in a variety of ways. The most straightforward way is by clicking on an output port (on the right side of the element) and then click on the input port you want it to connect to. When you hover over a port, it will turn purple with a pulsating red circle to let you know what you will select if you click. After clicking, when you hover over the second port you want to connect to, it too will turn purple, but will only start to pulsate blue when it is over a port that can recieve the connection you are trying to make (clicking first on an audio port then trying to wire it to a control port, for example, would not show a pulsating blue circle because you can’t route audio information to a control port). Clicking will close the connection, and a line will appear between the two ports you just selected (in the case of audio connections, the line will default to blue to help differentiate between the two). 

>[!NOTE]
>By default, connection lines are curved. If you prefer, you can change them to be straight lines in the `General` tab of preferences


Note that the order in which you create the connection doesn’t matter; starting with an output port and moving to an input port or vice versa will yield the same result, but you cannot connect an output port to another output port, or an input port to another input port. 

The second way to create a connection is by `option+clicking` on a port. This will reveal a list of all the available canvases in the workspace, as well as an option to create a new element. In the case of audio connections, it will also reveal any audio systems available as part of your Canvas workspace. Mousing over the list of canvases will reveal all the elements you can connect with. For control connections, it will then show you the available ports and their name to select which one you’d like to connect to. 

Selecting an element and navigating to the connections tab (or clicking on a flag) will reveal another screen that lists all the available connections, from which you can create and remove connections with the `➖➕` buttons. 

## Altering Connections

After a connection has been made, it can be dragged to a different port if you made a mistake or need to alter the interaction between the elements (or just because you can if you want, no judgement here). Next to the port, there is a diamond shaped handle that you can click and drag to a different port, noting that the same rules apply - outputs must be connected to inputs, and control ports must be connected to control ports. After mousing over the new port you want to connect with, release the mouse and the connection will move. 

## Removing Connections

Removing connections can be accomplished in a few ways. The quickest way is to select a connection line (it will turn dark blue when selected) and then press `Delete` (`Backspace` on a Windows computer). You can also simply click on one of the diamond handles used to alter connections. Clicking on a flag or opening up the Connections tab will also reveal the list of all current connections, which has a `➖` that can be used as well. 

# Flagged Connections

An important feature of connections is the use of `Flags`. Flagged connections remove the visual of the lines and instead replace them with a circle at both the input and output ports. While this can be used to clean up a canvas visually, this also allows elements to be able to connect to other elements across different canvases. 

Flags are created automatically when an element connects to an element on a different canvas. The most basic example of this is an audio element connected to the sound system; by default, when created the audio element connects to the sound system and is represented by a flag on the Audio Out port. To convert an existing connection to a flag, click the dot in the middle of the line or select it in the Connections tab, then press the `Is Flag` button. 

# Connection Options

[[/images/Elements/ElementsConnectionOptions.png]]

The options for connections are located by pressing the connection dot for the appropriate connection or selecting the connection in the Connections tab. The top row contains the name and index of the input and output ports that are connected. In this case, `Slider(0) -> XY(1)` is showing that the first output of a Slider element is connected to the second input of an XY element (the index is 0-based). The names will update automatically as you rename elements to more logically labeled names. 

`Wait Time (sec):` allows you to type in a time (in seconds) which will cause the connection to delay sending the information through by that amount of time. This can be useful for accounting for a system delay to and from other devices, or for delaying cues that should be triggered by the same event (a lightning strike triggers a thunder clap, but then plays rain 5 seconds later, for example). 

`Is Flag` will turn connections into flagged connections. The only exception is for connections to an Audio System which have to be flags. The colors below offer a variety of colors that change the color of the control connection. 

The `Crosspoint Matrix` below allows you to change what value a connection is listening to when presented with multiple options. This is particularly useful with the XY element, which has an XYZ(s) value that contains four different values. In the example shown at the top of this section, a slider is connecting to an XY element, and the crosspoint matrix shows that the slider would be affecting the first destination value (in this case, the X value). Note that this doesn’t include anything about level or individual channel information for audio connections, that is handled in the Mixer tab. 

# Connections Tab

The `Connections Tab` contains the information about all the connections an element has. They are organized on the left side of the view by their type (`Control In`, `Control Out`, `Audio In`, and `Audio Out`). Only types applicable to that element will appear in the list, so a slider won’t show Audio In and Audio Out for example, since it doesn’t pass any audio information. 

>[!TIP]
>You can navigate through the different sub-tabs using `control+[number]` on the top of you keyboard. Control In would be `control+1`, for example.

In each sub tab, all the available actions or audio inputs/outputs will be listed with the arrow on the left to show/hide all the connections for each port. When a connection is made, it will be listed under the appropriate action. Selecting that connection will show the options for that connection described above. The `➕`  next to a port will pop up the menu to create additional connections to/from that port, while the `➖` next to a specific connection will remove it. 

A similar screen can be seen by clicking on connection flags, except that it will only show you the list of connections available for the type of connection it is (Control In, for example).