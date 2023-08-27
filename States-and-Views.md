## Description

States and Views provide a central way to show and change the UI in the game. States handle different sections of the UI and can manage multiple Views. Views are part of a state and will handle a piece of the UI, or an entire screen. Elements of the UI that are used across multiple parts of the UI should be separated into their own Views so can be used in multiple states. 

There is a StateService and ViewService to handle the changing and display of States/Views. More information on Services can be found in [[Service System]].

## Setup

To setup the States and Views, add the ViewsManager script to your Boot scene. When the project is played, the Views will be created and initialized. The States will be created and initialized as part of the StateService, so make sure you also have the [[Service System]] setup correctly. 

The ViewsManager script has a value for the stating state, the main canvas and the view assets label. These should all be set for the View System to work correctly. 
* Starting State Name: The string name of the class of the starting state.
* Main Canvas: Reference to the main canvas, where all the View prefabs will be instantiated under.
* View Assets Label: The addessables label to recognise Views. All view prefabs should be addressables and should be labelled with this view asset label.

In the Init of the ViewService, all addressable assets with the view label will be instantiated and loaded. In the base View Init the view will be closed. 

## System Structure

The States and View system is made up of a series of classes and a base Animator. 

### States

The StateService handles the initialization and cleaup of all the States in the game, it is also where the current State can be changed through the ChangeState function. 

State is an abstract base class that can be inherited from to create custom States for your project. Each State has an Init and a CleanUp virtual function that can be overriden, as well as Enter, Update and Exit functions. Any Views the state should show, should be Opened/Closed in the Enter/Exit functions. 

### Views

The ViewService handles the initialization and cleaup of all the Views in the project, it is also where the Views can be opened or closed through the Open and Close functions. Specific Views can be fetched with the Get function; while the view service uses a dictionary to fetch the views, if a View is used multiple times in the same script it is a good idea to cache it as a variable. 

The ViewsManager is where the references needed for the ViewService are found, including the Canvas to place the instantiated views under and the intital State to start the game with.

Each View has a ViewState to determine whether it is currently open or closed, or transitioning. There are also virtual functions for OpenStarted, OpenComplete, CloseStarted, CloseComplete, Init and Cleanup. The View will stay in a transition state until the Animator is in the determined Open or Close state. 

The ViewAnimatorReferences transitions between Views with the Animator and determines whether Views are currently in transition. There is a BaseViewAnimator which has the transitions and triggers setup already, this can overrided with an AnimatorOverrideController if different animations are needed for the Views animation states. An entirely new animator can also be created for a View if needed, as long as the ViewAnimatorReferences are setup with the state names and trigger names. 