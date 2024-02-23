Actions are ways of generating information that can be shared between elements. They can be as simple as a trigger saying ‘this element was fired’ to starting several paths and fades all simultaneously. 

[[/images/Elements/Screen_Shot_2023-08-12_at_4.25.46_PM.png]]

# Overview

`Actions` can either be generated from an element, or be received as an input to be used in an element. `Output actions` (seen on the right side of an element in the Canvas view) are generated automatically by the element, depending on the type of element. See the list at the bottom of the page for all of the different actions that different elements have. 

`Input Actions` are created in the `Actions` tab of an element. The exist on the left half of the tab (the right half is related to `States`, which are explained [here]()<!-- ADD LINK TO STATES -->). While elements do generate a default set of actions automatically, they can all be modified or added to. `Action Groups` are the larger containers that will appear on the element in Canvas View. They are created and removed with the `➖➕` buttons on the bottom right. After creating an Action Group, you can then add individual actions with the same buttons on the row of that action group. Action Groups can be toggled to show or hide all of the individual actions with the arrow on the left of the name. They can be renamed by double clicking the default value given them; this will also update the name on the Canvas View for the associated action. Clicking on the copy icon on the far right of the group will copy the OSC Address for the action to be able to send OSC  commands to that action directly. 

Clicking on the dropdown menu will reveal all of the possible actions (and categories of actions) that are possible. Some of these address the element themselves, while some address specific parts of the element (like paths or fades that are generated). All of the different actions are listed in the table below for reference. 

The `Debounce` time listed on the bottom right is the time that is required to pass (in ms) after an action is fired before it can be fired again. 

# Simple Actions

The simplest types of actions are instantaneous events, passing a single instance of ‘an event happened.’ No information about the event passes, just a value that can be used to trigger something else. Examples of simple actions might include a Multi-Track element being fired, or a record command in an XY element.

# Ranged Actions

`Ranged Actions` are actions that will receive or transmit a floating point value between 0.0 and 1.0. These are useful for connecting Slider elements to a volume fader, or connecting an XYZ(s) output from an XY object to a MIDI or OSC connection. 

# Multi Actions

The true power in actions comes in being able to link several smaller items together into one larger action. This is done by clicking the  `➕`  button on the row of the Group Action and then selecting the actions in the additional rows of actions that will appear (pressing the `➖` button will remove any selected actions). This is useful when wanting to start several paths in a Panner or fire several fades in a Multi-Track, for example. 

# Connecting Actions

Action information is passed through `control connections`. Information on this can be found in the page on [Connections](Elements-Connections). 

<!-- Do we need the next sections? Looking at the Notion it seems like they were either going to become enormous and unwieldy or just not useful. I am so happy to be wrong and need to read through the section above to see what might be missing, but just a question before we go through the work of moving those sections over to here. -->

<!-- # Available Actions

[Table of Available Actions](Actions%2045a86a9b1b08460182511723a90bf091/Table%20of%20Available%20Actions%2004149f482ea54f69abb09f8e241ef1c4.md)

# Default Actions

[Table of Default Actions](Actions%2045a86a9b1b08460182511723a90bf091/Table%20of%20Default%20Actions%20f4e111508e534f79a676f11a9636a1fd.md) -->
