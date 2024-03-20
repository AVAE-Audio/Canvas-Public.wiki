[[/images/Views/Cues/ViewsCuesOverview.png]]

# Overview

The `Cues` view stores a selection of cues that can be triggered in a sequential order. Cues can be everything from a simple audio cue, to complex sequences triggering several actions at predetermined times. 

[[/images/Views/Cues/ViewsCuesColumns.png]]

Starting on the left, the column with the `|` is used to `queue` a cue. This will move the [playhead](#playheads) to this cue such that the next time you hit `Go` this cue will play. `#` refers to the cue number; this can be any value of letters, numbers, or characters. `Name` refers to the name of the cue (which is *not* the same as the name of the element it is pointing to). `Wait` describes how long after being fired the cue will begin its action. `Fired` shows a running count for how long that cue has been active. The `Action` column shows you which action of the element the cue will fire. Clicking on the dropdown will reveal all of the actions avaialbe in the [Actions Tab](Elements-Tab-Actions) for that element. 

Clicking on a cue will highlight it blue, and if you have it open in your layout, attention that cue in the Details view. Note that this is different from `queuing` a cue, which is done by clicking on the far left of the cue. When a cue is queued, it will be surrounded by a green box, and its cue number and name will populate the `Queued Cue` portion of the playhead overview. Alternatively, if you enabled `Lock Queue To Selected` (either in [General Settings](Home#general) or by clicking the lock icon at the bottom right of the view) if you click a cue to select it, it will automatically queue it as well. 

<!-- Need to link the details view -->

>[!Important]
>Creating a new cue is actually creating that element on the default canvas for that workspace, and then creating a cue that points to one of the actions of that element. This lets you reuse cues later, or set you up if you need to move from a cue list to a canvas for more complicated queuing later on in the design process. 

<!-- # Adding Cues -->

# Control Buttons

[[/images/Views/Cues/ViewsCuesControlButtons.png]]

The control buttons are what are used to affect playback of cues running the cue list. The `<<` and `>>` buttons are used to navigate between cues, moving the queued cue up (`<<`) or down (`>>`). `Stop` will stop all elements running in that particular list, resetting any waits or durations back to their default state. `Panic` will do this as well, except it will do it for any cue or element running anywhere in the workspace. `Go` will fire the currently queued cue and advance the playhead to the next cue. `Pause` will pause any actively running cues or elements in that list, with `Resume` beginning playback from where it was paused. 

# Playheads

The playhead indicates what cue is currently queued up to be fired at the next `Go` or `Fire` command. By default, there is only one playhead available, though by going to the [Playhead Preferences](Preferences-Playheads) you can create additional ones. This can be used by two people could work on a single cue list, or have different machines controlling playback for example. 