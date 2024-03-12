Element Type: Audio

The panner element provides a way to move audio through discrete outputs smoothly. 

<!-- ##Picture -->

---

# Overview

At its core, a Panner element moves sources along paths through fields attached to destinations that are representative of speakers and outputs in the physical sound system. It provides a convenient way of having a sound appear to be moving in a physical space without the need for a complicated cueing sequence. An XY Grid on the right half of the options view provides an overview of all sources, destinations, and visible paths in the element. Scrolling and panning works the same as in the canvas workspace. 

The details tab provides all the information needed to set up the panner. `Envelope Type` describes whether a source moving from the edge to the center of a destination’s field will fade in a linear or logarithmic fashion. `Distance Type` changes the units of the XY Grid. `Sources` adjusts how many sound objects are available to pan. `Dests` (destinations) controls how many output channels the panner will have. `Invert Objects` is a toggle that flips the behavior of the sources and destinations; instead of sources moving through destinations, you will now move the destinations through various sources. This could be helpful if you wanted to set up four or five different ambiences, for example, and have one speaker ‘walk’ through all of them. Below that are image controls if you want to add a speaker plot or ground plan for reference (or a logo or whatever you’d like). 

# Sources

Source objects that are set up in the details sub-tab show up here. From this table, you will be able to adjust each source object’s name, type in an X/Y/Z value (as opposed to clicking and dragging the object on the grid), adjust the object’s spread (only used when Invert Objects is enabled), Mute or Solo the object, and Lock it to prevent further changes (the object will still follow any paths it is bound to even when locked). 

Below that is another table showing all the paths in the panner. `Binding` is the process that assigns an object to a path to follow. Objects themselves contains no movement information; instead this is stored in the path and then an object will listen to that path to know how and where to move. It will only follow a path when the `Bind` button is enabled. After binding to a path, the play button provides a convenient way of testing that path right there. 

# Destinations

Destination objects represent outputs from the panner into the system. The objects contain the same parameters as Source objects, but instead of getting their audio from an external source (i.e. a multitrack element feeding into the panner) Destination objects get their sound from Source objects that move through their field. The size of the field is determined by the `Spread` value. Same as Source objects, Destinations can be bound to a path (or multiple paths) to move them around inside the panner. 

# Paths

Paths contain a series of points that it will move objects between over a defined amount of time. The top table contains a list of all the paths in the element, and the bottom table will show all the points in the selected path. `Duration` is not an editable value, but instead shows the combined length of all the travel times for each of the points in the path. `PreDelay` adjusts how long the path will wait after being fired before moving the object. `Loops` controls how many times the path will run; typing in 0 or -1 will set the value to `inf` and will run indefinitely. Note that the path will immediately jump from the last point to the first point in the path, so that is something to be aware of if you need the transition through the loop to be seamless. `Reverse` will run the full length of the path, then immediately run it backwards. `Hide` will remove the path from being displayed on the grid, but doesn’t impact functionality (useful if you have several paths and need to focus on just a few at a time). `Draw` will enable you to click points into the grid, with each successive click being added to the bottom of the list.  

For each point, the `T` column controls the time it will take for the object to move from the previous point to that one. So point 2 with a T value of 1 will take 1 second to move from point 1 to point 2. Note that this also applies to the first point as well, effectively turning the time for point 1 into an additional form of PreDelay, but with the difference that it will move the object onto the path before waiting (whereas just PreDelay will wait that time before moving the object). The X/Y/X values control where on the grid the point is; these can be typed in or you can click and drag points on the grid. Note that while the Z value isn’t represented visually, it will still move the object through those points. 
