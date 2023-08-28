## Description

The Developer Console is a tool useful for debugging and testing. It works while in the Unity Editor and also in Builds. There are four sections to the developer console:

<p align="center">
[[Console]] | [[Options]] | [[System Information]] | [[Profiler]]
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/43639001/219883471-7a9bb035-d424-43d7-b121-bb179d13648c.png">
</p>

## Setup

To setup the Developer Console simple drag and drop the DeveloperConsole prefab into your Boot scene. The Developer Console will stay loaded between scenes and will begin to record logs as soon as is it created.

## System Structure

### Developer Console

The DeveloperConsoleManager handles the initialization of the Developer Console and the registering of events to Open/Close the console as well as to change tabs. 

Each tab derives from TabDisplay, an abstract class holding the references needed for each tab as well as virutal functions for OnConsoleOpen, OnConsoleClose, Select and Deselect. Each TabDisplay also has a TitleButtons list in the inspector, referencing which of the buttons along the top right should be activated when the tab is selected. The functionality of these button is handled within the derived tab classes separately.

### Console Tab

The ConsoleTabDisplay handles subscribing to the logMessageReceived event from Unity as well as populating the logs view. It also handles the stack trace display at the bottom when a log is clicked. 

The ConsoleLogDisplay class handles the display for each log, and handles firing of the OnLogDisplayClicked event. 

### Options Tab

The OptionsDisplayTab handles the correct storing of the different Option types and adding Options to the Tab. The AddOption call comes from the AddOption function in the DeveloperConsoleService. 

The OptionCategory class contains a number of Options and handles a toggle to display of hide the cateogry. If an Option is not given a cateogry when it is created, it will be placed in the 'Default' category, that persists at the top of the Options Tab list.

An Option is the base class for each option. Each Option type that dervives from Option needs it's own OptionData class as well. The OptionData class is what is used to populate the Option display and handle any subscriptions to the Option's events. Each new Option type also need to have a prefab set in the OptionTabsDisplay inspector. If this is not done, the option will not be able to be added to the Options Tab. 

The default Option types that come with the package are: Input, Action, Text and Toggle. Adding new Option types is as simple as creating the Option, OptionData scripts, creating the Prefab for the option and setting that Prefab in the corresponding field in the OptionsTabDisplay inspector.

<p align="center">
  <img src="https://user-images.githubusercontent.com/43639001/219885084-c1f455ce-16bd-4063-a80c-76c3eeec0888.png">
</p>