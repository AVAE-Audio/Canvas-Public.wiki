# Canvas V 2.0 Documentation

# Welcome

Welcome to Canvas!! Canvas is a new node-centric audio and control playback system for live performance. 

We are currently in the Beta stage of development. During this stage the software is free; however, we do ask you join our discord community while you use Canvas. Once you join you will be DM’d the download links and they will also be available on the `📣 Welcome` channel. Join at: [https://avae.io/discord](https://avae.io/discord) 

---

---

# Installing Canvas

### MacOS

### Windows10

### Linux: Ubuntu

---

# Canvas: A Quick Start Guide

Canvas is a robust and flexible software that can create complicated and powerful designs, but also excels at helping you get up and running quickly for several common tasks typically found in live playback situations. What follows is a walkthrough of three examples of common use cases to get you ready for your next show. Because this is designed simply to help you start a show file, explanations of concepts will be brief, so we encourage you to check out the rest of the documentation!

[Quick Start #1: Playback from a Cue List](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6.md)

[Quick Start #2: Panning Between Several Speakers](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Quick%20Start%20#2%20Panning%20Between%20Several%20Speakers%2004b4ece47aa34bc79682ae25acf98060.md)

[Quick Start #3: External Control Through MIDI & OSC](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Quick%20Start%20#3%20External%20Control%20Through%20MIDI%20&%20OSC%20103c814c57704f3f821a651649664b17.md)

---

# The Canvas Workspace

[The Canvas Workspace](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/The%20Canvas%20Workspace%208fc58d07ca3e4ca0853dcf18491d9516.md)

---

# The Canvas Launcher

[The Canvas Launcher](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/The%20Canvas%20Launcher%207513147b5ce64d83befd332a948b0494.md)

---

# Views

Canvas’ interface is built around windows that each provide specific functionality. Each window can be resized, adjusted, and manipulated in a variety of ways. For many, this provides the flexibility needed to craft their interface to the specific needs of their particular production. For others, getting up and running quickly is of more importance. To this end, Canvas includes two ‘primary’ views, `Basic` and `Advanced`. A brief overview of those follows before a more in-depth discussion of the possibilities that Canvas’ view system provides. 

## Basic Vs Advanced

[Basic View](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Basic%20View%202a390c56420e48fdbda61b03c46bd4f5.md)

[Advanced View](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Advanced%20View%202af0c2125d944faeaa0783c5bcdf266c.md)

## Working With Views

Tabs

Docking

A Word on view-dependent shortcuts (need to mention somewhere that keyboard shortcuts will only work on the actively selected view)

## List of Views

[List of Views](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/List%20of%20Views%20568a3720ef024ef88a54056bd8d18aad.csv)

## Production View

---

# Elements

Elements are the core of what Canvas can do. Elements are what play back audio, manipulate control parameters or playback, and allow Canvas to communicate with machines. Elements can be added to a workspace in a variety of ways. `Right clicking` on the workspace will reveal a menu with an `Add Element` option at the top, or the same menu can be found in the menu bar under `Elements`. Shortcuts can also be modified to create hotkeys for adding elements, which can be found and changed in the `Keyboard` section of the preferences page. 

Elements fall under 1 of 3 categories, `Control`, `Audio`, and `External`. `Control` elements are used to control various aspects of the workspace; things like creating triggers, generating XY values, or time-of-day triggers. `Audio` elements all manipulate audio in some way, such as playing back tracks or routing audio through a panner. `External` elements allow Canvas to interact with hardware and software outside of the Canvas workspace. This could be things like receiving MIDI control information from a keyboard controller, or sending timecode to a video playback device. When adding elements, you are presented with the 3 different categories first to help you navigate to your desired element quickly (rather than having to sift through all of them alphabetically. 

Selecting an element will populate the `Details` view with information about that element. All elements share three common tabs in the details view, `Basic`, `Actions`, and `Connections`. While some specifics might change between elements (like default actions that are automatically populated), the tabs and general behavior are all the same, and are described here.

<aside>
💡 You can switch between the tabs by pressing the numbers across the top of your keyboard; `1` will navigate to the Basic tab, `2` will navigate to Actions, `3` will go to Connections, and so forth (depending on how many extra tabs the element has in the Details view).

</aside>

## Element Basics

[Basics](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Basics%20fb940462c3454e12bdbc3afb67b3b8e4.md)

## Actions

[Actions](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Actions%2045a86a9b1b08460182511723a90bf091.md)

## Connections

[Connections](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Connections%20bbbecded70df4f4489f1bccd156d892d.md)

## List of Elements

[Untitled Database](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Untitled%20Database%20d1cade660c3c46e1998f37812edda6c9.csv)

## Element Templates

---

# Preferences

## General

[General Preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/General%20Preferences%200d9cb8d41ca8482590508840185beb5c.md)

## Audio

One of the powerful features of Canvas is its ability to run a distributed audio system across several computers, while all being able to be controlled and edited from one central place. It does this by abstracting out the `Audio System` from the `User System`. Think of the Audio Systems as virtual systems that reside within Canvas to create logical systems (side rooms, front fills, etc.) where User Systems are linked with physical computers (users) connected to an audio interface. 

[Audio System](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Audio%20System%2036c70b0249f54697b32b7b2e7c2ddc6d.md)

[User System](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/User%20System%20472dbec90d4641d5be8a54f238bf3c7e.md)

In summary, there are several steps that audio will take after leaving the final element in a workspace. It can be helpful to think of the signal flow in this order: The element connects to an Audio System (or its subsystem) which is patched to a User System, which interfaces with the physical output on the computer running Canvas. 

## Keyboard

The `Keyboard` section allows you to adjust any of the hotkeys that are built into Canvas. By pressing the `x` at the far right of the row, you can remove a hotkey to disable it. Double clicking the keystroke it has listed (or a blank space if you’ve removed the option) will allow you to type in whatever combination you’d like to use for that particular action. 

## OSC

[OSC Preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/OSC%20Preferences%2089a619a4855e442ba40f30176dcdc42f.md)

## Network

[Network preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Network%20preferences%203fc54ac68dc749b28f40235ef482cf5b.md)

## MIDI

[MIDI Preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/MIDI%20Preferences%20ff7fe7ef05b5433d8a465928c7ebb1d3.md)

## Ableton Link

## Timecode

[Timecode Preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Timecode%20Preferences%20c2594f8f1efc47d5873e70c33f40ab4a.md)

## Plugins

The `Plugins` section simply provides a list of all the plugins that Canvas found on your computer. You have the option to re-scan or clear the list to help with troubleshooting. 

## States

## Users

[Users Preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Users%20Preferences%20f851cf5c81954a5a8dd0a29505ebec6b.md)

## Playheads

[Playheads Preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Playheads%20Preferences%20d95d2f4b6f514365aab4addec47e1bdc.md)

## Templates

[Templates Preferences](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Templates%20Preferences%20908a948c7b8d4420843235c6e32873b9.md)

# Server/Client

## Client Only

## Additional Systems

# Cue Lists

## Playheads

## Control Buttons

# States

##Should include something about these in the ‘Actions’ page 

# Globals

---

- Previous things
    
    # Canvas Features
    
    [Canvas Features](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/Canvas%20Features%20458051b081444521addeb6aaa41f9755.csv)
    
    [List of Elements](Canvas%20V%202%200%20Documentation%203ff38d9313494aa7b72aef1d0bc7f45e/List%20of%20Elements%20e01ac55c367c41d792117adb00ccfc99.csv)