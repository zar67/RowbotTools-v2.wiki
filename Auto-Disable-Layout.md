## Description

This class disables the auto layout components (layout groups, content size fitters and layout elements) under a gameobject after a specified number of frames.

The auto layout components can take up processing power and should be disabled unless their children are constantly changing to improve performance.

There is an option in the inspector to also disable the layout elements in the object's children. If this is false, the script will just find any layout components on the gameobject itself.