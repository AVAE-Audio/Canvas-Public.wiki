# Overview
[[images/States/statesImage00.png]]

When you have an element with an action that you want to be able to enable or disable at particular points in time, you can assign it a state. 

In the [Actions Tab](Elements-Tab-Actions) of any element, when you have an action selected, on the right side you have on the bottom the ability to control any applicable curve shape, and on the top is where you can configure the states.

[[images/States/statesImage01.png]]

If this is something you are looking to take advantage of, either select the arrow to be brought to the correct preferences page, or just navigate to the `States` sidebar of the `Preferences` window. 

# States Preferences

[[images/States/statesImage02.png]]

When you are ready to add your first state to your workspace, you can do that in the bottom right. States can be renamed by double clicking the text of the state name. 

[[images/States/statesImage03.png]]

States can also have children states. Using the example from the images: if my parent state keeps anything attached to it from firing, I can add children states which could individually restrict audio elements or control elements from firing. If the parent state is disabled, the children states will be disabled. If the parent state is enabled, it is then based on the children states if they are enabled or not. 

[[images/States/statesImage03A.png]]

## State Presets

[[images/States/statesImage03B.png]]

From the preferences window or the [States View](#states-view), you can create presets of enable/disable selections for all of your states. You can add a new state preset in the bottom right of the column, double click on the name of the preset to rename it, and hit `Save` to store the current States selections. Whenever you want to return to this saved state, select the `Load` button to recall. 

# States Element

[[images/States/statesImage07.png]]

The States Element exists to trigger state changes. You will opt partiular states into being set by the States Element when fired, and then set whether you will want the state to be enabled or disabled. The current state of the elements are reflected by the text color. White text signifies a currently enabled state, and grey text signifies a currently disabled state. 

[[images/States/statesImage08.png]]
[[images/States/statesImage09.png]]

# States in the Actions Tab

[[images/States/statesImage04.png]]

Back in the Actions Tab of an element we want to control with a state, we can select the action we want to control and see a different window on the right side. In the far top right, we can `Enable States for Action` to enable the menu. If we want to opt in a state, we can check the box next to that state. In order for that Action to now fire, *all* assigned States must be enabled. If any States assigned are disabled, the Action will do nothing. 

[[images/States/statesImage06.png]]

# States View

If you are looking to toggle state statuses manually or trigger State Presets without opening the preferences menu, you can do that here in the States View! It is also a great way of monitoring the current statuses of all of your states along side all of your other views. 

[[images/States/statesImage10.png]]