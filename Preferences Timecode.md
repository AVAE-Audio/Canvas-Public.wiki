Canvas supports transmitting and receiving both Linear Timecode (LTC) and MIDI Timecode (MTC). The options for both inputs and outputs are the same, so they will only be described once, but will apply to receiving (input) and transmitting (output). 

[[/images/Preferences/TimecodePreferences.png]]

# Timecode Options

`Name` allows you to name the input/output connection to something more logical. This is what you will see in the Timecode Trigger/Generator elements as the device connect to. `Type` lets you select between `LTC` and `MTC`. The next column, `Audio System/Midi Ports` provides a dropdown menu to select the desired audio system (for LTC), or will convert to radio buttons to select the MIDI port (for MTC) to listen/transmit to. For more information setting those up, see the pages for [Audio System](Preferences-Audio) or [MIDI Preferences](Preferences-MIDI). `Channel` lets you select the channel of your audio system that will transmit/receive LTC. 

`Format` lets you select the output format of your timecode (24, 25, 29.97, or 30 fps). `Add. Frame` lets you create an offset that will adjust all incoming/outgoing timecode by that amount. `Enable` lets you quickly toggle any timecode devices on or off. 

The monitor provides a convenient way to view any incoming or outgoing timecode. `Client` lets you choose which workspace you want to monitor, and device lets you select with timecode device to monitor.