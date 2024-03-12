Element Type: External

The MIDI element provides a convenient way of generating MIDI messages from Canvas, or for setting up a way to receive external MIDI commands for controlling elements inside of Canvas. 

<!-- ##Picture -->

---

# Overview

The MIDI element is split into two halves, the `Input` and `Output` sides. Both halves can be routed to different patches (set up in [MIDI Preferences](Preferences-MIDI)), a dropdown for determining the type of message being sent/received (basic MIDI, SYSEX, or MSC),  controls for editing the message that is dependent on the type of MIDI being used, a `Fire` button for testing, and an `Enable` toggle. 

The play button on the element on the canvas simulates the element outputting/being fired or controlled from another element. To simulate a message being received, press the `Fire` button on the `MIDI Input` half of the element. 