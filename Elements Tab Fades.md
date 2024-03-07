The Fades tab provides a way to fade in and out audio in Canvas, as well as adjust levels over time. 

[[/images/Elements/Tabs/FadesTabOverview.png]]

---

# Element Overview

## Default Fades

Be default, every element that is able to fade has three types of fades available, `Fade In`, `Fade Out`, and `Restore Levels`. Fade In, when fired, will start audio with the Main volume at -INF db and then raise the volume to the volume set in the [Mixer Tab](Elements-Tab-Mixer) of that element. Fade Out will take the Main volume from its current volume to -INF db, stopping the element its fading when the fade out is complete. Restore levels will restore all levels to the values stored in the Mixer Tab of that element. The duration of these fades is controlled by the `Full Duration` value in the Details sub-tab, explained below. 

## Fade Details

Every fade has several general options available. Selecting a fade (indicated by the light blue highlight) reveals all the options for that particular fade. `Name` allows you to rename fades as needed. These names will be reflected in the [Actions](Elements-Tab-Actions) tab. `Full Duration` applies to the default fades (Fade In, Fade Out, and Restore Levels) and any additional fades that have those options selected; adjusting this value will change the time, in seconds, it takes for those fades to complete. `Stops When Complete` will stop the element after the fade has completed. `Restore Levels` will adjust all values in the mixer back to the value they’re set at when the element is originally triggered. `Is Fade In` is the option that allows a fade to exhibit the special behavior of the Fade In cue described above; specifically, it will enable the fade to start the cue with the Main volume at -INF db and fade it up to the desired level. `Is Fade Out` likewise will allow a cue to fade out from its current position to -INF db. Note that this will not stop the cue; you will still need to enable `Stops When Complete` for the audio to stop. `Relative Fade` allows you to fade the volume based on a certain amount, rather than to a specific value. `Live Fade` will let you adjust the value on a fade and have it be effected immediately, rather than having to fire the cue and wait for the duration to pass. 

## Fade Mixer

[[/images/Elements/Tabs/FadesTabMixer.png]]

The `Mixer` sub-tab in the Fades tab allows you to fade individual channels on both the inputs to and outputs from the element, as well as the Main fader. In the example pictured here, a Multitrack element has two stereo tracks connected to a stereo Main System, each with 2 channels available to fade (by contrast, a mono track or system output would only have one). Clicking on one of the `➕` buttons will enable that particular channel to be included as part of the fade. Each channel can be faded to its own value, selected by typing the value into the fader, and over its own duration, changed by typing a value into the `Duration` field (with the value being equal to time in seconds). A channel can be removed from this fade by clicking the `×` in the top left corner of the channel. Double clicking the name of the fade will allow you to rename it. 

After a fade has been run, you can navigate to the Mixer tab (not the sub-tab) and you will notice a smaller blue horizontal line on the values you have faded. This shows you the current position of the fader for that channel after the fade has been completed. Stopping (or using the `Reset Levels` fade on) the element will remove the blue horizontal lines and return its default value. 

Note that any values you make in the Mixer sub-tab will be ignored if `Is Fade In` or `Is Fade Out` are selected.

## Triggering Fades

There are several ways to trigger fades in Canvas. The most straightforward way is by clicking the small play button associated with that fade. 

Another useful way for doing this is by using an action associated with the fade. This allows you to connect a trigger (either from a Cue List or another external element, such as MIDI or OSC) to an action that has the fade selected. By default, audio elements will include `Fire: Fade In` and `Fire: Fade Out` as available input actions/connections. Firing the Fade In will also trigger the elements, which is especially useful for elements such as the Multi-Track.