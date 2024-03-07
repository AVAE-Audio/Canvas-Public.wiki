Element Type: Audio

The Plugin element provides a way to introduce standard audio plugins into the Canvas workspace. It can provide additional processing and flexibility by providing live effects that can be further manipulated within Canvas. 

<!-- ##Picture -->

---

# Overview

The Plugin element serves as a host to both Audiounits and VST3 plugins inside a Canvas workspace. Each element is only able to host one plugin at a time, so if you need several plugins you will need to have several elements, each with their own plugin. On launch, Canvas will scan the computer for any plugins and make them available to you from inside the element. The `Plugins` tab in `Preferences` provides a complete list of all the plugins that Canvas found, in addition to options to both clear the memory and rescan for all the plugins. 

After selecting the element, you are presented with a simple interface showing all the plugin parameters as simple toggles and sliders, so values can be manipulated from any computer connected to the Canvas workspace without the plugin being installed on that computer. On the machine that’s hosting the plugin, you can press the `Show Window` button to see the normal GUI for the plugin. 
