Element Type: External

The OSC element provides both a way to send OSC commands to external devices, but also to listen for incoming OSC messages that can be converted into actions inside of Canvas. 

<!-- ##Picture -->

---

# Overview

The element is split into two halves, the `Input` and `Output` sides. Both halves can be routed to different patches (set up in [OSC Preferences](Preferences-OSC)), have a `Fire` button for testing, and `Enabled` toggles. The argument table behaves the same for both as well; entries are listed across the left, with the message to be sent (or matched in the case of input messages) across the top, with additional arguments added underneath. Arguments can be `Floats`, `Ints`, or `Strings`. By creating additional actions, arguments can be passed into the element from other control elements to be sent with the OSC messages. As such, the Float and Int arguments have scaling provided through the `Range Low` and `Range High` options. Likewise, arguments can be passed into Canvas through the same way, with the same options available. 

The play button on the element on the Canvas simulates the element outputting/being fired or controlled from another element. To simulate a message being received, press the `Fire` button on the `OSC Input` half of the element. 