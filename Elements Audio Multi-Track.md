# Multi-Track

Element Type: Audio

The Multi-Track element is an element that can contain several tracks of multi-channel audio, with several features that are typically relegate to Digital Audio Workstations, such as channel volume automation and non-destructive clip editing. 

[[/images/Elements/Audio/Multi-Track/MultitrackOverview.png]]

---

# Creating a Multi-Track Element

Creating a blank multi-track element can be done by accessing the `Add Element` dialogue through the Elements menu or by right clicking on the canvas (or by using the `cmd+3` hotkey). 

Alternatively, you can drag audio files directly onto the Canvas and it will generate an element for you. If you drag just one audio file on, it will create the element with just that one track. If you drag two or more files on, you will be given a prompt if you want to add all the files to a single element, or one element per file. If you select `Single`, it will create one multi-track element with each audio file as it’s own track. This is really helpful for important layers for complex sound effects or stems for a piece of music. If you select  `Multiple`, it will create one multi-track element for each audio file that you are dragging in. This would be beneficial if you have already built your sound effects in a DAW and just need to drag the effects in, for example. 

>[!NOTE]
When you add audio files onto the workspace, it is important to note that Canvas will automatically make a copy of them in the `Audio Files` folder, and convert the files to 24-bit/48kHz .wav files if they aren’t already.

---

# Element Overview

## Element Controls

[[/images/Elements/Audio/Multi-Track/MultitrackElementControls.png]]

When an element is created, the element on the canvas will contain simple playback controls for the element in the header of the element. From here, you can `Play` the track, `Pause` it (and then use the play button to resume), or `Stop` the track which will reset the playhead to the beginning. Below the playhead controls is the location of the playhead, showing how far into the track you are. 

>[!Tip]
`cmd+f` (`ctrl+f` on windows) will fire any selected element. In the case of the multi-track element, it will start playing from wherever the playhead happens to be on the timeline.

## Playback Controls

[[/images/Elements/Audio/Multi-Track/MultitrackPlaybackControls.png]]

Much like the element controls in the Canvas view, the first thing in the Details view are the options to control playback of the track. Provided are the options to `Stop` the track, `Pause` the track (using the play button to resume), and the `Play` button. 

## Time and Length Controls

[[/images/Elements/Audio/Multi-Track/MultitrackTimeandLengthControls.png]]

The first section pictured above shows the current position of the playhead in both hh:mm:ss:ms and bars & beats formats. The `Tempo` and `Meter` section allows you set what the tempo and time signature of the track is to better line up the musical grid with the clips that will be loaded into the element.

The `Length` shows the length of the track. If you drag an audio file onto the canvas, it will default to the length of that file (or if you drag several files in and make one multitrack out of it, it will choose the length of the longest track). This can be adjusted by either typing in a new length, by dragging the handle at the end of the track  (the greyed out part outside the length of the track), or the bottom half of the timeline that turns blue when you mouse over it. The length can be represented in either Bars & Beats, Seconds, or SMPTE timecode (the controls for which are explained in the Grid Options below). `Loops` will dictate how many times the element will repeat after reaching the end of the length specified. Pressing the box immediately to the right will make the element loop infinitely until it is otherwise told to stop. 

## Re-trigger/Debounce Options

[[/images/Elements/Audio/Multi-Track/MultitrackRetrigger.png]]

The dropdown menu defines the behavior the element should exhibit when it receives additional `Fire` or `Play` commands after it has already started playback. `Re-Trigger` will cause the element to return to the beginning of the element and start over again. The `Debounce` option below it shows the time (in seconds) that the element will ignore any additional commands to start playback. The other option in the dropdown menu is `Normal` in which it will ignore any start commands after the element has already started playback. 

## Clip Controls

[[/images/Elements/Audio/Multi-Track/MultitrackClipControls.png]]

The clip controls provide several options for working with audio files in the element, much like editing in a DAW. The clip controls work on any selected clips, which are indicated by turning a darker blue after being clicked on. You can click and drag to select multiple clips across tracks and edit them all simultaneously. 

The first option, `Trim Selected Clips` (`]-[`) will do one of three things. If you have clicked and set an edit point on the first half of a clip (the thin pink like that shows up in the timeline), it will trim the beginning of the clip to that point. If the edit point is on the last half of the clip, it will remove from the edit point to the end of the clip. If you click and drag on the clip, highlight a region, it will remove that section of the clip. 

The next option, `Split Selected Clips` (`[/]`) will split the clip into two parts at the edit point. If you have clicked and drag, highlighting an area, it will split the clip apart at each point, generating two additional clips. 

The final option, `Crop Selected Clips` (`[…]`) will only work after highlighting a region in the clip. It will remove everything before the first edit point, and everything after the second edit point. 

## Grid Options

[[/images/Elements/Audio/Multi-Track/MultitrackGridOptions.png]]

The options on the left and right of will `Narrow` and `Widen` the grid shown in the track view. When the `On` button is enabled, it will make clips snap to the grid. The narrow and widen buttons adjust the resolution of the grid that things will clips will snap to. The grid button will open a menu that allows you to selected the format of the grid. Options include `Beats`, which will show a musical grid (following the meter and tempo described above), `Secodns` which will show the time in mm:ss:ms format, or `SMPTE` which will display the grid formatted to the SMPTE Timecode format. 

Enabling `Global` will cause all multi-track elements with Global enabled to follow the same format for the grid. Note that adjusting the grid (or swapping between formats) doesn’t affect playback speed at all, merely what time is shown in the timeline and grid. 

---

# Tracks

Tracks are lanes for containing clips of audio information that can be played back. Tracks have channels that will be presented to the mixer of the element in a variety of channel formats, ranging from mono (or one channel) to 6 (as would be the case for a 5.1 .wav file), and everything in between and beyond. 

## Generating Tracks

There exist several ways of generating tracks inside of an element. If you drag a sound file onto the canvas to create a multi-track element, the track will be automatically created and will have as many output channels as there are channels in the audio file. If the element already exists on the canvas, you can drag sound files straight onto the timeline and it will create new tracks with those files. Likewise, you can also drag from the Palette onto the timeline to generate new tracks. 

To create blank tracks, you can click the `➕` button or right click on a blank section of the timeline. This will reveal a menu with several options, which are described in the next two sections.

To remove a track, right click on the track and select `Delete Tracks`. 

To reorder tracks, simply click and drag the bar where the track name is and move it to its desired spot. A circle and grey line will appear to show you where the track will be moved to. 

### Audio Tracks

`Add Mono Track` and `Add Stereo Track` will create blank tracks that have one or two output channels (respectively). `Add Multiple Tracks` will present you with a dialogue with two options. The first chooses how many tracks will be created. The second lets you choose the number of output channels those tracks will have. 

### Group and Control Tracks

`Add Group Track` will create a track that can be like a ‘folder’ for more tracks. It doesn’t process any audio, but it can be collapsed by pressing the arrow next to the name to hide several tracks and provide more organization to an element. It can also be renamed and recolored to further organize a complicated element. You can add a track to a group track by dragging it onto the tracker header (where the name is) and releasing. The circle showing where the track will be placed will indent when over a group to indicate which group it will be added to. 

`Add Control Track` will create a track that doesn’t process any audio, but will output control values throughout the duration of the track. After creating the track, an additional output port is created that will output the value of the control track wherever the the timeline is. Renaming the track will rename the port to clarify which tracks are associated with which port. Clicking on the track in the timeline will create a point which can be dragged to a desired value. You can create as many points as needed to generate the proper changes over time, since the value will fade between points as the timeline moves forward. Right clicking on a point will let you remove either that single point, or provide you with an option to clear all the points on that track. 

## Track Controls

[[/images/Elements/Audio/Multi-Track/MultitrackTrackControls.png]]

Double clicking the name that auto-populates (when you create a track or drag in a file) will allow you to rename the track. However you name the track is also hortf5w the track will be named in the mixer. Clicking the circle will let you change the color of the track and any clips on that track. Note that clips will take whatever color the track is. 

Immediately below the name is a fader that will control the volume for that specific track. Typing in a value (as opposed to moving the fader) will default to a negative value; if you need to type in a value (up to +12 dB) you need to explicitly type in the `+` sign. 

Below the fader are `Mute` and `Solo` buttons that work like most DAWs and consoles. The solo feature is additive, meaning that soloing more tracks will listen to everything else that has been soloed. Muting or soloing a track will also add a red or yellow square around the timeline of that track for at-a-glance identification of what tracks are soloed/muted. 

Pressing `Automation` will enable volume automation for that track. Pressing the icon immediately to the right of the Automation button will reveal the automation lane for that track. The automation controls the volume of the track. Clicking on the timeline will add automation points that will adjust the volume of that track. Note that the level it displays when clicking points is *relative* to the volume set by the fader. This way, you can create any fades or moves you need to, but if you have need to adjust the overall volume of that track it will retain the same relative relationship between all the points after adjusting the track’s volume. It should also be noted that the volume will still be adjusted whether or not you can see the automation control points; it only matters if the Automation button is engaged or not. 

## Timeline Track

[[/images/Elements/Audio/Multi-Track/MultitrackTimelineTrack.png]]

The timeline track serves several purposes. First, and most straightforwardly, it provides you with a timeline to work on. The lighter grey section underneath shows the duration of the track. When the playhead reaches this point, it will either stop (or restart depending on your loop settings). Dragging the lighter colored bar (which highlights to blue when you mouse over it) will also change the length of the track (which is a more visual method than trying to type in a time into the length box). 

The timeline track also provides information that is useful when navigating and working with clips. The pink pentagon (shown on the far left of the image above) is the playhead. Clicking on the timeline track or dragging the playhead will adjust where playback starts in the track. While this can’t be used for more production related tasks like cueing a track to a certain spot, this can be helpful for listening to specific moments in the track or loading to a specific point to test loops or markers while building a show. The thinner pink line shows you where clip editing will take place (which is explained above). 

## Relationship between tracks and the mixer

The mixer is explained in depth below, but it is worth referencing here that tracks ‘output’ to the mixer, and not to any systems or other elements. Each track will be an ‘input’ on the mixer, with each channel of track being a row on the mixer (all grouped together by track). A stereo track, for example, would have two channels or rows on the mixer, whereas a 5.1 file would create six channels or rows on the mixer. When you rename tracks, that name will also carry over to the mixer for easier identification of what track you are working with. 

---

# Clips

Clips are what hold the actual audio that is stored on a track. Much like DAWs, tracks can contain several clips across the duration of the track, but only one clip can exist on a track at a specific point on the timeline. 

## Creating and Editing Clips

Clips are automatically generated when you drag an audio file into Canvas and create a Multitrack Element in this way. Similarly, if you already have a Multitrack Element created, you can drag an audio file from the Palette into the element and it will create a new track with that audio file as the clip. You can that edit clips and drag them between tracks to rearrange and adjust as necessary. To edit the clips, see the section above called [Clip Controls](#clip-controls) for ways to edit the clips. 

## Clip Options

[[/images/Elements/Audio/Multi-Track/MultitrackClipOptions.png]]

Selecting a clip will reveal several options and controls at the bottom of the Details View. The first two are fairly self evident; `Selected Clip` lets you know which clip you are working with, and `File Name:` shows you the name of the audio file it is referencing. You can rename the clip by double clicking the field associated with `Selected Clip` and typing in a new name. This can be useful so you have something more readable and logical than whatever the sound file is named (which could be following a different naming convention), or when you split a clip in two and want to keep it straight which is a tag and which the main body of the song, for example. 

Before explaining the rest of the options, we also need to now differentiate between a `Clip` and a `Sample` Much like a track can contain a clip, a clip is also a container for a `Sample` of audio. The sample is the actual waveform (and audio file) that will play inside of a clip. 

Adjusting the `Range Start` of a clip will adjust the start time for the entire clip, moving the sample inside the clip with it. Adjusting the `Range End` will move where the clip ends. If this extends to further than the length of the sample inside the clip, the clip will automatically loop to fill the entire time. These values can also be adjusted by clicking and dragging the transparent vertical rectangles at the beginning and end of the clip. Note that adjusting the Range Start in this way will also affect the Offset (which is explained below). 

The next three options refer to the sample itself inside of the clip. `Offset` will adjust where inside the clip the sample starts without adjusting the overall length of the sample.  `Sample Start` will adjust where in the sample Canvas will start referencing. `Sample End` will then adjust where Canvas stops referencing the sample and starts over again.

A good way to differentiate the two is to consider how it affects the length of the clip. Offset will keep the entire length of the sample, only moving it within the bounds of the clip. Adjusting the Sample Start/Sample End will adjust the overall length of the sample. So for example, if you make an offset of 2 seconds on a 10 second sample, it will push the entire sample backwards 2 seconds, with the last 2 seconds of the sample filling in the first 2 seconds of the clip, still making a complete 10 second sample. If you adjust the Sample Start for the same clip by 2 seconds, Canvas will now start the clip at the 2 second mark, and will only play 8 seconds of the clip before repeating back to the 2 second point in the sample. 

`Clip Level` will adjust the volume of the individual clip. `Fade In` and `Fade Out` will adjust how long the sound will take to reach full volume at the start of the clip (Fade In) or to complete silence at the end of the clip (Fade Out). These values can also be adjusted by grabbing the squares at the beginning and end of the clip and dragging them. The `In Curve` and `Out Curve` values will adjust how sharp that fade is. These accept values between `0.0` and `1.0`. 

---

# Markers

Markers can be a way of both navigating the timeline of a Multitrack Element, as well as providing a means of sending control information out of the element.

## Creating and Adjusting Markers

[[/images/Elements/Audio/Multi-Track/MultitrackMarkers.png]]

Pressing this button will create a marker wherever the playhead is located. After the marker has been created, it will appear visually on the timeline, and will create a new output connection for the element. Clicking and dragging the marker with adjust its position on the timeline. 

Creating a marker will also introduce another output connection marker, `Any Marker`. This will send out a simple action command anytime *any* marker is passed on the timeline. This can be useful if you want to trigger something on the beat of the track, but don’t want to wire up all 60 markers to an OSC command for example. Wiring up the Any Marker output connection will fire each time one of those markers is triggered, simplifying the connection and build process. 

## Marker Options

[[/images/Elements/Audio/Multi-Track/MultitrackMarkerOptions.png]]

`Name` will update the name of the marker shown in the timeline and as the output connection. `Position` reflects the position of the marker on the timeline, but you can also type in a value that will move the marker to that time. `Lock` will prevent the marker from being moved (and will change the marker color to yellow to indicate it is locked). `Enabled`, when checked, means the marker is active and will output a value when passed and follow any go-to commands. When un-checked, it will ignore the marker. 

Selecting an option from the `Go To:` dropdown will define the behavior of the action. `None - Trigger Only` (the default option) won’t affect playback at all, but will send a simple action out of the associated marker’s output connection. It is worth noting that even if a marker is assigned to have a different Go To behavior, its associated output connection will still send a trigger. `Start` will move the playhead back to the beginning of the timeline. `End` will move the playhead to the end of the track, effectively stopping the element (note that this will also trigger the `Stopped` connection of the element). `Random` will jump to another random marker in the element. `Random Once` will only go to each other marker once before it repeats, ensuring that all markers are triggered before any individual marker is triggered a second time.. 

After these options appears a list of all the other markers in the element that is updated as you add/remove markers. This allows you to jump to a specific marker by selecting it from the dropdown menu. 

---

# Mixer

While each audio element includes the Mixer tab as part of its options, the specific inputs for that element differ based on the specific type of element it is. In the case of the Multi-track element, the inputs are the tracks in the multitrack itself. As you update the names of the tracks, the names will be updated in the Mixer tab as well, and will include as many channels as that track has (a stereo track will have 2 channels, a mono track will only have 1, a 5.1 file would generate 6 tracks, etc.)

[Mixer Tab](Multi-Track%20c4cf34aab99443f8a58ba817dfcc04db/Mixer%20Tab%20bd4442990f654813ba715177e4c13677.md)

---

# Fades

[Fades Tab](Multi-Track%20c4cf34aab99443f8a58ba817dfcc04db/Fades%20Tab%20d11b6d65780f490eb1684144b75e5085.md)
