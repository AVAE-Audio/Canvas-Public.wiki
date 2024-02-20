# Quick Start #1: Playback from a Cue List

After opening Canvas, create a new workspace and select where you want to save your workspace. It is important to note that Canvas automatically makes a copy of all audio into a local directory, so make sure that wherever you save your workspace, it has enough space to hold all the audio files that you will use (for more information, see [The Canvas Workspace](The%20Canvas%20Workspace%208fc58d07ca3e4ca0853dcf18491d9516.md)). 

![Screen Shot 2023-07-01 at 10.17.18 PM.png](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Screen_Shot_2023-07-01_at_10.17.18_PM.png)

After creating a user, you are presented with [The Canvas Launcher](The%20Canvas%20Launcher%207513147b5ce64d83befd332a948b0494.md). For this demonstration, click on `Open Basic View.` You will be presented with the following set of views, referred to as a `Basic Layout`. 

![Screen Shot 2023-07-01 at 10.21.45 PM.png](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Screen_Shot_2023-07-01_at_10.21.45_PM.png)

The layout has two main sections: The Cue List (## Needs a backlink) and The Detail Section (## Needs a backlink). Before continuing, it is important to check that your `Audio Playback Device` is set correctly. Start by opening the preferences for your workspace; on Mac, click on `Canvas-Beta` in the menu bar, and then preferences. On Windows, it is under File → Preferences. On Linux, ##.

<aside>
💡 Alternatively, you can use the keyboard shortcuts `cmd+,` on Mac, `ctrl+,` on Windows, and `##` on Linux.

</aside>

With the preferences window open, you now select the `Audio` tab, which presents you with the an overview of the entire system that will be used. It is important to note that Canvas abstracts the `Audio System` from the actual hardware that is used to play back the audio, since you can have several computers all working together on the same ‘system.’ For more information, see [Audio System](Audio%20System%2036c70b0249f54697b32b7b2e7c2ddc6d.md). For our purposes, click on the `Users` sub-tab on the top, which will let you select the audio interface to use. In the example below, the Focusrite 4i4 was used, and thus selected to be the `output device`. The `Input Device` can be left as whatever the default value was. 

![Selecting the interface.gif](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Selecting_the_interface.gif)

Now with the proper audio interface selected, we can begin building our showfile! To get started, we will take the audio files that we have already sourced, and simply drag them into the cue list. 

![Drag 'n Drop.gif](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Drag_n_Drop.gif)

After dragging the files onto the cue list, you’ll notice that you are presented with an option to import as a `Single` element or as `Multiple` elements. For a cue list like this, select `Multiple` (`Single` comes in handy when importing several stems for a piece of music, or layers to a sound effect, for example). 

An important thing to understand about the cue list in Canvas is that you can select a different cue to edit than what is queued up to be the next cue fired (also known as the `playhead`). If that sounds confusing, don’t worry! It is explained more in ## and is typically more helpful when you have more than one person working on a Canvas Workspace. To simplify things, it is recommended that you select the lock icon in the bottom right of the Cue List (holding over the icon will reveal that it says `Lock Queued to Selected`). 

<aside>
💡 There is also an option for this in the `General` settings tab of the System Preferences page.

</aside>

![Lock Queued to Selected.gif](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Lock_Queued_to_Selected.gif)

Now, you are ready to play your first cue in Canvas! Simply select your first cue, then press the big green `Go` button (or press `spacebar`) to play the cue. Whatever is encircled by the green square shows where the playhead is, and is the cue that will be played next. After starting that cue, you will notice the playhead advances to the next cue in the list, and that the timer in the `fired` column begins advancing, show you how much time has elapsed since the start of the cue. Pressing `Stop` (or hitting `Escape`) will stop all the cues in the playlist that are playing. 

![Pressing Go.gif](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Pressing_Go.gif)

So now that you’ve played your awesome cues, you’ve discovered it is too loud. The easiest way to adjust the level would be by adjusting the `Main Volume` slider in the `Mixer` tab for the selected cue. For more information on what other ways you can adjust volume, we recommend checking out ##Multitrack Element and ##Mixer. 

<aside>
💡 `Right clicking` on the slider will toggle between unity (+0.0 dB) and off (-inf dB) quickly.

</aside>

![Adjusting Volume.gif](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Adjusting_Volume.gif)

Another task that is commonly required is fading out a cue. Canvas has several built in cues that make this easy to accomplish. While you can create several types of custom fades, Canvas includes, by default, a `Fade In` and `Fade Out` for you to use. If you want to fade in your cue, click the carrot (drop down menu?) under the `Action` column for the cue you wish to fade in. You will notice that you have two additional options, `Fire: Fade In` and `Fire: Fade Out`. Select the first option. 

To fade out the cue later on in the stack, start by duplicating the cue (accessed by `Right clicking` then selecting `duplicate cue`). Then, simply click on the same menu and under the `Action` column, and select `Fire: Fade Out`. By default, the fade out cue will stop the cue when the fade is done. 

![Fade in and out.gif](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Fade_in_and_out.gif)

If you want to adjust how long the fade takes, select the cue you want to adjust and then go to the `Fades` tab at the bottom. Select the fade you want to adjust, and then type in your desired length in the box labeled `Full Duration`. 

<aside>
💡 The `Fades` tab can also be selected by simply pressing `5` on your keyboard.

</aside>

![Adjusting Fade Time.gif](Quick%20Start%20#1%20Playback%20from%20a%20Cue%20List%202be73af95de7430a8e0c599f5b7444c6/Adjusting_Fade_Time.gif)

Made with Canvas v0.9.1