## Description

The options tab of the Developer Console shows a variety of different actions and variables to help with testing in Builds. Options are added by developers and can also be disabled or removed to limit functionality during certain times. There are a variety of different types of options that can be added to this view which are listed below.

<p align="center">
  <img src="https://user-images.githubusercontent.com/43639001/219884339-69cef9cb-0386-4e98-8131-19c0ae3c4333.png">
</p>

## Sections

## Pin Button

The Pin Button will pin a selected option to the UI so that it shows when the Developer Console is closed. To pin an option first click the Pin button and then click on the option you want to pin. You can pin as many options as you want, and can remove pinned option by also selecting the Pin button and then clicking on an already pinned option. Pinned options will by default be displayed at the bottom of the screen and will be placed next to eachother horizontally. This can be changed in the Developer Console Settings.

## Options 

### Button Option

The Button Option provides a Button that will run a designated function when clicked. These functions cannot have any parameters, but the values of other options can be retrieved and used in the designated function. Alternatively, an Input Option can be used for actions with only one variable that needs to be given.

### Toggle Option

The Toggle Option works the same as a Unity Toggle and can be turned on and off, whenever the value is toggled an event will be called which can be subscribed to.

### Text Option

A Text Option simply displays some text, this can be useful for displaying the values of variables.

### Input Option

The Input Option allows you to edit a variable's value or give an input. On the Submit of the Input Option a designated function will be called with the given value. 