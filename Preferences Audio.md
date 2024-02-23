The Audio Systems that you create are what are visible to the elements inside of Canvas. When connecting elements to an audio system, you are only presented with what is visible on this screen. Routing to a physical output happens in the [User System](#user-systems) tab. 

A quick word on vocabulary: Canvas supports both audio input from live sources (i.e. a microphone) as well as audio output. You’ll notice across the top of the screen a radio button for selecting between `Input` and `Output`, but then `Inputs` and `Outputs` text fields below that as well. The radio buttons can be thought of as the input and output ‘systems’ , so the `Inputs` and `Outputs` text fields apply equally to the input ‘system’ as it does the output ‘system.’ While the words are the same, they refer to different things in this context. When talking about the systems, an explicit distinction will be made; otherwise they refer to the I/O of the system. 

[[images/Preferences/Audio/PreferencesAudioSystem.png]]

# Inputs And Outputs

The inputs into the audio system determine how many channels are presented to elements inside of Canvas, while the outputs of the audio system determine how many channels are presented to the users. Both inputs and outputs can be renamed by double clicking the numbers on the left of the rows or tops of the columns. 

While a standard 1:1 routing might work for most use cases, this flexibility can become helpful if you wanted to make a submix for a smaller output system, for example, or a quick way to record all the content to an additional channel on a user system. The possibilities are endless. 

Because this is a virtual system, not tied to any physical outputs, it is worth noting this can be *extremely* useful when it comes to pre-programming. Because the elements in your workspace only see the virtual system you set up here, they know nothing about the physical outputs. A large, multi-channel system can be set up and programmed before ever stepping into a venue, and then when you arrive on site, the only changes you will have to make are on the User System tab.

>[!TIP]
>Right clicking on a crosspoint or on a fader will toggle that value between +0.00 dB and -inf dB. Cmd (windows) + right click will toggle 1:1 diagonally, opt (alt) + right click will toggle an entire row, and ctrl + right click will toggle an entire column. This is true of all matrix mixers you find throughout Canvas.

# Subsystems

Depending on on your system, it can become large and difficult to navigate quickly (Dante Virtual Soundcard, for example, allows for up to 64 outputs on one interface). This highlights the value of subsystems.

[[/images/Preferences/Screen_Shot_2023-07-27_at_11.46.45_PM.png]]

Subsystems are a way of logically grouping outputs together in whatever way you see fit. You control the number of channels of the subsystem in the text field at the top of the page, and then route the channels of the subsystem to the main system via the crosspoints below (note: there is no way to control level on this screen, it is simply a yes/no toggle).

After you have created the subsystems, they appear in the connection menu for the elements just as any other system, but in a clearer, more direct way. Below is an example of what an element would see if you created a ‘Mains’ and ‘Surrounds’ subsystem as part of the ‘Main System'. By using subsystems, you don’t have to keep track of which output of your system went to which speaker; using logical names means one less thing to keep track of, thereby speeding up the design process. 

[[/images/Preferences/Screen_Shot_2023-07-27_at_11.58.05_PM.png]]

Additional sub-systems are created by selecting the system you want to create a subsystem for, then clicking the `+` button on the bottom right of that pane. An element can connect to multiple subsystems at one time if needed. 

# User Systems

The User System is where you control how an Audio System connects to a User’s audio interface. 

The first dropdown you are presented with is where you select which Audio System you want to connect to (note that you can only select one at a time, so be sure to keep that in mind when setting up your Audio Systems). The Input/Output Device drop-downs will list all available audio interfaces on your computer. Note that Canvas operates at a sample rate of 48K, so it will force your interface to run at that sample rate as well, other wise you will get sound that is sped up/slowed down depending on what the interface's sample rate is at. 

Below is a crosspoint matrix with inputs from the Audio System across the left, and physical outputs across the top. There is no level control involved here, only patching. This can be used in a variety of ways, but a common scenario would be for pre-programming. If your system has a large number of outputs, but you are at your hotel room or otherwise not at the venue and want to hear what you are doing, you can set up your audio system as big as you need, and then ‘mix down’ all of the system outputs to two outputs and connect a pair of headphones, for example.

[[images/Preferences/Audio/PreferencesAudioUserSystem.png]]

# Multi-system systems

Creating additional systems is a great way to approach making a distributed audio system across several computers all running the same Canvas workspace. They behave in much the same way that has been described until now - you select the number of channels that should be presented to the elements (inputs), the number of channels that are presented to the interface (outputs), and then do any crosspoint routing. They appear to and are selected from elements the same way as the original system or any of its subsystems, and can even contain their own subsystems. They simply serve as an additional tool to create logical groupings of outputs that will make your design and workspace easier to follow. 

This is explained more in [User System](Preferences-User), but it is worth mentioning here that Users are only able to connect to one ‘system’ at a time. Thus, if you are only running a single instance of Canvas as part of your overall sound system, any ‘subsystem’ type of organization (ie grouping channels 1-4 and 5-10 of a system) needs to happen through the subsystems, not as a additional systems. While there may not be any differences in what the element sees, setting up outputs that all live on the same sound card (like the surrounds in the example above) through different systems would prohibit the user from actually being able to connect that system to their physical outputs. 

>[!NOTE]
>Using multi system workspaces is often used in conjunction with several computers all running Canvas together on the same network. For more information about this process, check out [Server/Client]()