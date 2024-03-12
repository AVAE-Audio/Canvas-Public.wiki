Element Type: External

The Timecode Trigger element listens for timecode coming into Canvas and will send out simple action events when it sees the timecode indicated. 

<!-- ##Picture -->

---

# Overview

The element is split into two portions; the left half sets the timecode value itself, the right half is a monitor for timecode. `Frame` is for entering the timecode value that you want the element is watch for. `Offset` will adjust the overall time to account for any latency that you find in your system or to make adjustments as needed. `Device` selects where the element will look for timecode, which is set up in [Timecode Preferences](Preferences-Timecode). 

The monitor works the same as other timecode monitors throughout Canvas. 