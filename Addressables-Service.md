## Description

A Service providing helper functions for loading and releasing Addressable assets. 

## Setup

The Unity Addressables package should be installed with the RowbotTools Core package, as it is a dependency. The addressables package is initialized in the init of the AddressablesService, this is an async function so it is important to keep in mind addressables may not be immediately available on Boot of the project.
