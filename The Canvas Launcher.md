Welcome to the Canvas Launcher. This is the first window you see when opening the Canvas application.

[[images/CanvasLauncher/BlankLauncher.png]]

*💡 In the bottom left you can change from Dark mode to Light mode and in the bottom right you can see your version number.* 

## Overview

There is a row of buttons at the top to do primary functions. Under `Recent Workspaces` you will see any local Canvas workspaces you have opened before. If you delete the workspace from your computer or remove the drive with the workspace on it, it will be removed from this list. There is also a `Shared Workspaces` section that will be summarized later on. 

## New/Open/Manage Workspace

There are three buttons to conduct primary functions in the window.
`New Workspace` will open a file dialogue to select a location for your Canvas Workspace. `Open Workspace` will open a file dialogue to allow you to navigate to an existing Canvas workspace which might not be available under `Recent Workspaces`. 

After creating or opening a workspace, you are prompted to select (or create) a `User`. The user is how you can identify which computer on a network is which, as well as serves a way to save preferences such as dark/light mode, or if you prefer to scroll to zoom. 

Once a user is selected, you are directed to the `Manage Workspaces` tab. This gives you an overview of all the information about your workspace, such as where files will be stored and showing you any users connected to your system. It is also where you select which of the two [Primary Layouts](Primary%20Layouts) you want to use, ``Basic`` or ``Advanced``. Selecting one of those options is not permamnent; you can adjust your layout at any time (see [Layouts](https://github.com/christopherbaine/Canvas-Public/wiki#layouts´) for more details) this just serves as a way to quickly get started. 
<!-- TODO: There should be a way to reference the section directly, and not through a URL link I would think, maybe not -->

## Shared Workspaces

[[images/CanvasLauncher/SharedWorkspaceAvailable.png]]

Canvas is built around a server-client model. This serves as an effective way to let collaborators all work together at once, or to distribute an audio system throughout a venue that would be otherwise ´difficult to make a cohesive design in, for example. The `Shared Workspaces` section automatically discovers any other instances of Canvas running on the local network. 

<!-- <aside> -->
💡 If you aren’t seeing a workspace that you think you should, we suggest adjusting the service order of your networks, or turning off/unplugging other networks until you find the network with the workspace you want to connect to, and then setting that as the highest priority network. To figure out how to do this, [see here for Macs](https://support.apple.com/guide/mac-help/change-order-network-services-mac-mchlp2711/mac), [here for Windows 10](https://www.windowscentral.com/how-change-priority-order-network-adapters-windows-10), and [here for Windows 11](https://answers.microsoft.com/en-us/windows/forum/all/how-to-set-the-priorty-of-different-network/ae709262-f00c-4341-b87e-65d3a41ae3b3).

<!-- QUESTION: Do we need to bother providing anything for Linux? If they're smart enough to make Linux work, they're smart enough to figure out a network service order.... -->

<!-- </aside> -->

<!-- <aside> -->
💡 If you are going to remotely connect to a workspace on another computer, it is *highly* recommended that you use a wired connection. 
<!-- </aside> -->

After selecting the workspace you want to connect to, you are presented with three options, `Launch as Client`, `New Additional`, and `Open Additional`. 

[[images/CanvasLauncher/SharedWorkspaceOptions.png]]

### Launch as Client

`Launch as Client` is the simplest of the three options, and simply connects your computer to the desired workspace. You won’t be able to pass any audio through your computer, but this provides an excellent way for a designer sitting at a tech table to connect to a computer in a booth, for example. You’ll be presented with a screen to select or create a user, and then will be directed to a workspace manager where you can select the layout you want to start with. 

### New Additional

`New Additional` will create another workspace on the local computer that works in tandem with the primary workspace. It provides a way to access another set of outputs from a different computer, while still providing control over the entire system. 
<!-- TODO: Once the server/client pages are written, it needs a link to that page -->
<!-- This is explained in much greater detail in ## Backlink needed ##.  -->

After selecting `New Additional`, you are presented with a save dialogue to choose where you want to save the new workspace. Audio files will be stored at that location, so usual considerations apply when choosing where to save (available space, read/write speeds, etc.). 

### Open Additional

`Open Additional` will open a previously created additional workspace. Additional workspaces are slightly different (under the hood) from normal workspaces, and cannot be run on their own. After connecting to a networked workspace, you will be directed to an open file dialogue to select the workspace. Instead of selecting a normal file (such as the .canvasx extension) you select *the entire folder* that was created. After that, select your user and you are good to go.