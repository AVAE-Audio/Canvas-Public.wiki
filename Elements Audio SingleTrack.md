Element Type: Audio

The Single-Track element provides a convenient way for playing sound files one at a time. 

<!-- ##Picture -->

---

# Overview

The left portion of the Single-Track element shows you all the sound files that are loaded into the element (which can be done by dragging and dropping files onto the element). Across the top of the element is a dropdown with three options. `Playlist` plays through all the files in the order they are listed in the element. `Random` will play through it in a random order. `Random Once` will go through the playlist, ensuring that every file is played at once before repeating any of the selections. Next to this drop down are transport controls for the element, as well as the running time of the element. The run time of the element is showed in both minutes/seconds and bars/beats; the `Tempo` and `Meter` field will adjust the bars/beats counter. This will reset every time a new file plays (effectively, it counts the time of each song, not the total duration of the playlist.) `Loops` controls how many times the element will cycle through the playlist. Clicking the infinite button will type in a value of `0` which will loop the playlist indefinitely. `Automation` enables the individual files to have automation lanes written into them, which will adjust the volume of the track. The button right next to the automation enable button will reveal the line for automation which can be used to draw in the automation points. The `Crossfades` will apply a fade in and fade out to all the tracks.  The value is typed in the text field and then hitting ‘enter/return’ on the keyboard will apply that fade. It dictates how long the fade in/out are, but also how much overlap there is between the songs playing on top of each other. Typing in a Crossfade of 0 seconds effectively turns off the crossfade and removes the fades.  The `Debounce` box dictates for how long the element should ignore additional ‘Go’ commands. 

Selecting a track reveals two sub-tabs, `Editor` and `Options`. Editor is where you can adjust the start and end points of the track, make automation lane changes when the button is enabled to reveal the lane, and manually adjust where the crossfade will happen in the track. Clicking on Options provides a simple gain fader to adjust the individual volume of the tracks and apply any state logic if needed. 
