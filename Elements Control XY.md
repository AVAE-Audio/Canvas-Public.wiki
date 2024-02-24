Element Type: Control

The XY Element provides a simple grid that allows you to move an object and generate a set of values corresponding to that object’s XYZ position along with its spread. 

<!-- Picture here; the current Overview image is outdated -->

All the sub-tabs (minus the final one, `XY`) feature an overview of the XY pad on the right half of the details view that lets you manipulate objects. The left half contains all the pertinent information for each sub-tab. The two halves can be resized by dragging the column dividing the view down the middle.

---

# Details

The Details sub-tab has three main sections  - `Image`, `Record`, and `OSC`. 

## Image

This section provides basic control over an image that you can upload to be able to overlay paths on top of. This is useful if you have a picture of a stage that you want to be able to position a source in a specific section, for example. The section provides basic position and scaling controls, as well as opacity. 

## Record

The record button will let you record paths for any objects that are record enabled in the `Sources` tab. Each time you start recording, it will generate a new path (found in the `Paths` sub tab) and automatically bind the object to that path. If you stop recording and start again, it will generate a new path. You can record enable several objects and move them all during the same time, but keep in mind that the time all starts at the same instant, so if you drag one object and then another, the second path will be delayed in starting (since the second object waited for the first object to be clicked and moved before it saw any input). 

## OSC

This provides a global OSC toggle for all OSC enabled sources in the element (useful for quickly pausing all OSC output when programming, for example). Note that these are *enabled* by default. 

---

# Sources

[[/images/Elements/Control/XY/ElementsControlXYSources.png]]

The sources tabs gives you a look at all the objects available on the XY panner and a quick way to bind them to paths. 

## Objects

Starting on the left, the first column is simply an index reference for each object. This auto updates as you add/remove objects. `Object Name` allows you to write in more convenient/logical name. This is done simply by double-clicking on the name of the object you wish to adjust. After inputting a name, that name will then appear on the XY grid to identify the object. 

`X/Y/X/Spread` (collectively referred to as XYZ(s)) controls the specific parameter. This also auto-updates after you drag an object then release it (note: it will not update while a path is running, nor after a path appears to stop; when a path finishes moving an object to the last point, it will hold the object in that spot until either a new path moves it, or the path is stopped through an action or by hitting panic [`esc`]). There is currently not a visualization for the z-axis, but the values are there and can be controlled/edited through the `Paths` sub-tab. The `Spread` value can be thought of as controlling the sphere of influence of the object, especially when tied to an audio object in various processors. 

By default, the grid only goes through floating point values from `0.0` to `1.0`, though it is worth noting that the grid will still output values outside of that. You will only lose the visual representation of the square. 

Clicking on the `Color` oval will open up a color picker where you can choose any color for the object (including inputting a hex value directly)

`Mute` and `Solo` (`M` and `S` respectively) function much the same way as Mute and Solo in an audio console or in a DAW. Muting one object will stop all of its output, both to any control pins it is connected to, and to OSC. Soloing the object will mute all the others *except* the one that is soloed. Muting and Soloing are additive, not exclusive, meaning you can mute/solo several objects at one. 

`Record Enable` lets a new path be created when the object is dragged after pressing the record button in the Details sub-tab. `Lock` prevents you from manually changing an objects XYZ(s) values or it’s color. Note that an object can still be moved when controlled by a path while locked.

`OSC In` and `OSC Out` are individual toggles for each object choosing whether will respond to osc input (`OSC In`) or generate osc output (`OSC Out`) when moved. When the input is enabled, you can control that specific object’s XYZ(s) values from an external OSC command. When the output is enabled, it will generate an OSC string as it is moved or changed (whether through dragging or following a path). Set up for both of these options are explained below in the section titled ‘Selected Object.’

The number of objects can be adjusted by using the `- +` buttons on the bottom right. 

## Selected Object

When you select an object, it will be highlighted by a blue square, indicating which object’s parameters you will be adjusting. There are two major parameters that can be adjusted, the path an object is bound to, and OSC Input/Output information. 

### Binding to Paths

An object itself contains no information about movement. Movement is encoded in a `Path`. A path is a series of points on the XY grid that it will move an object through. Paths are created in one of two ways: either recording a path as described above, or by manually inputting points and times as described below (in the sub-tab labeled `Paths`). Either way, once a path has been created, it appears in the list below the selected object as a path for the object to bind itself to. 

A path exists by itself and contains no information about what objects to move; rather, an object can bind itself to any number of paths and follow along those points when that path is run. An object attaches itself to a path by pressing `Bind` on the path you want it to follow. Once an object is bound to a path, you can preview it by pressing the `▶️` button to the left of that path. Normally, paths will get trigged through the [Action Menu](Elements-Actions)

### OSC Inputs/Outputs

[[/images/Elements/Control/XY/ElementsControlXYOSC_IO.png]]

The XY Element is able to receive OSC commands that can be used to move an object and control its spread, as well as generate OSC strings about that object’s movement as it moves. The first step in doing this is making sure that your OSC network is properly set up (as described in [OSC Preferences](Preferences-OSC)), enabling either `OSC In` or `OSC Out` for that object, then selecting which OSC patch to listen to/transmit out of. 

Canvas provides several options for formatting strings, which are shown here:

[[/images/Elements/Control/XY/ElementsControlXYOSCFormattingOptions.png]]

`Generic` provides you with text fields for formatting your own custom string for both `XYZ` and `Spread` values, useful for creating unique fields to be able to address specific objects. The other options provide presets for other common spatial processors, such as d&b audio’s Soundscape processor or New Audio Technology’s SAD-P. 

Canvas will take care of formatting the strings for you, but to give you an example of what the string would look like to move the Object 1 to its position in the picture immediately under the OSC Inputs/Outputs heading we have included that string here:

`/testingXYZ 0.14 0.16 0.00`

It is worth noting that the OSC Input and OSC Output strings do not have to be the same. An input could be built to receive an L-ISA command and then output a generic string, for example. It  is also worth mentioning that when an object moves (when assigned to a generic string) it will always output 2 strings, the first with the `XYZ` position (expressed as three floats between `0.0` and `1.0`), and the second with the S`pread` (also expressed as a float between `0.0` and `1.0`). 

---

# Targets
--This section is forthcoming--

<!-- TODO: Still need to write this section apparently  -->

---

# Paths

Paths are simply a collection of points that will move an object bound to it between points at the timing specified. The top half of the sub-tab lists all the paths available and gives you some options, and then the bottom half will show the points that make up each path that you select. 

## Generating Paths

[[/images/Elements/Control/XY/ElementsControlXYGeneratingPaths.png]]

There are several ways to create and manipulate paths. The first is by hitting the `Record` button in the `Details` sub-tab, which will generate paths for each object that is clicked. Those will appear automatically in this list. The second is by clicking on the `➕` button on the bottom right  which will produce the contextual menu seen below (right clicking will also reveal similar options). 

[[/images/Elements/Control/XY/ElementsControlXYPathOptions.png]]

`Add Path` works as expected, simply adding a new path with no points. `Add Path Group` creates a group that can hold and play several paths at once (more on that below). `Add Multiple Paths` will prompt you to enter how many paths you want to create at one time, and then generate that number for you. 

As you create new paths through Add (Multiple) Paths, their names will auto increment, tallying the total number of paths you have created across all XY elements. 

## Path Options

Starting at the left, the first column is simply the `Path Name`. As with most name fields, double click to edit, and then `Enter` to store the value. The `Color` works in the same way as the color field for objects. 

`Duration` will show the total time of all the individual points in the path. This particular field is not editable; it is just informational. `PreDelay` sets a time that will have to pass before the path begins to move. `Loop` adjusts how many times the path will run. Note that when the path finishes moving the object to the last point, it will jump *immediately* to the first point, so depending on how far that is, you could have a significant change in the data. This could be desirable in certain scenarios, but it something to be aware of. 

`Lock` will prevent you from making any changes to the points in the path, or any pre-delay values. `Revs` (short for Reverse) will cause the path to run itself backwards after reaching the final point. Note that when this is enabled, the duration doubles.

`Draw` allows you to click points in on the XY grid to the right of the sub-tab. They will all default to a time of .5 seconds, and are added to the bottom of the list. `Hide` toggles the visibility of that path on the XY grid. It doesn’t affect functionality of the path, but can be useful for cleaning it visually while working. `▶️` (`Play`) will run the selected path. After the path has finished running, it will keep the object at that spot until another path moves that object, it recieves a `Stop` command through an action, or you hit `Esc` to stop all cues. 

If you need to see more paths at a given time, or want to clean up the interface, you can press the `Hide` button on the bottom right (to the left of the `- +` buttons) to toggle the visibility of the points on a selected path portion of the sub-tab.

## Path Groups

A `Path Group` provides a convenient way to run several paths all at the same time. After a path group has been generated through one of the methods above, you can drag and drop paths into the group (the designated group will show a light grey box around it, indicating which group you are dragging it into). Alternatively, you can select several paths, then right click and select ‘Group Selected Paths’ to generate a new path group that contains those paths. 

Path groups have reduced options relative to a regular path. To the left of the name is a `Toggle` arrow that will collapse or expand the group. The `Name` can be adjusted same as a path. `Hide` will hide all of the paths within the group. `Play` will play all of the paths simultaneously. 

## Points on a Path

Each row in the table that is generated on the bottom half of the sub-tab represents one point, which can be seen on the XY grid on the right of the sub-tab. Points are generated automatically when you record a path, will be added one at a time when using the `draw` functionality described above, or can be created (and removed) through the `- +` buttons on the bottom right. 

The `Index` simply numbers the points. It is non-editable, and updates automatically as you add/remove points. `Time (sec)` tells you how long, in seconds, it will take to move to that point from the previous one. For the first point, the time tells you how long before that the object will move on from that point. This is technically different from a `PreDelay`, but is functionally the same. That time is skipped when looping. 

`X`, `Y`, `Z`, and `Spread` all let you change the values directly for precise control over the numbers. Generally, it is expected for the values to be a float between `0.0` and `1.0`, though you can technically input values outside of that range if you have a specific need for it. 

Apart from inputting values manually, you are also able to drag a point to reposition it. 

---

# XY

The final sub-tab, `XY`, simply provides a larger interface for interacting with objects and path points. 