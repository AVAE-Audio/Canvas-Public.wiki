Element Type: Control

The Trigger element provides a way of creating a convenient interface for starting several different cues all in one place. It is also very helpful in providing a simple action to test cues that rely on external factors (OSC, MIDI, etc.) while building sequences of elements. 

<!-- ##Picture -->

---

# Overview

Selecting the `Trigger` tab will let you select how many buttons you want available on the workspace, and how you want them to be arranged (done by adjusting the number of columns). For each trigger, you can rename it, assign it different colors for its normal and alternate (toggled) states, select whether you want it to be a momentary button or toggle, and whether it will fire on beat or immediately when you press the button. 

Every button created will have its own output connection, but the element will also contain a `Fire Any` output connection that will fire any time any trigger is pressed (including releasing a toggle). 
