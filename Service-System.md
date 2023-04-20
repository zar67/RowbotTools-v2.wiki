## Description

Services provide a static place to put essential data and logic for your project. Services are accessable anywhere and persist between scenes. Data in Services does not persist between instances of the project.

## Setup

To setup the Services, add the ServicesManager script to your Boot scene. When the project is played, the Services will be created and initialized. 

Whenever a new Service is created, you will need to go to your Boot scene and enable the Service by making sure the checkbox is ticked. If you don't do this, the Service will not be created or initialized. 

## System Structure

The Services System is made up of two classes, ServicesManager and Service. 

The Service class is a abstract base class that can be inherited from to create custom services in your project. Each Service has an Init and a CleanUp virtual function that can be overridden. 

The ServicesManager is responsible for creating and destroying the Services at runtime. In the inspector each Service found in the project is listed and the custom Services can be enabled or disabled with the checkbox. Services are created in the Awake function and Initialized in the Start function.

Services can be accessed by the static GetService<T>() function in the ServicesManager. While this function uses a dictonary to fetch the right Service, it is a good idea to cache this in your script if the Service is used multiple times.

## Default Services

These Services are added by the RowbotTools Core package and will always be enabled. In the inspector you cannot turn these off as they are required for parts of the Core Package. 

- [[Addressables Services]]