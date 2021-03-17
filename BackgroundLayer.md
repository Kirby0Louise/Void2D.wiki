A `BackgroundLayer` is one of the two types of images Void2D can draw. Background layers are intended to be used for backgrounds as well as static objects in the game world, particularly ones that scroll with the entirely of the screen (for example, if you were creating a Mario clone, question blocks would be well suited to be rendered on the background layers).

All backgrounds are composed of tiles from TVRAM.  The tile makeup of a background layer can be changed at any time, allowing for smooth animation.  The key difference between background layers and sprites is that background layers can be set to wrap infinitely (meaning that if they do not cover the entire screen, they will be tiled to fill the whole screen).

## Fields
Method Name | Data Type | Details
--- | --- | ---
`mode7Data` | Mode7cfg | Pointer to a structure containing the Mode 7 data for the background
`priority` | int64_t | Signed 64-bit integer used to determine when to draw the background
`namet` | Nametable | Pointer to a structure containing the Nametable for the background
`visible` | bool | Indicates whether or not to draw the background

## Methods
Method Name | Return Type | Arguments | Details
--- | --- | --- | ---
`getMode7cfg` | Mode7cfg | No arguments | Returns the Mode7cfg structure for the background
`getNametable` | Nametable | No arguments | Returns the Nametable structure for the background
`getPriority` | int64_t | No arguments | Returns the current value of the backgrounds's priority
`isVisible` | bool | No arguments | Returns whether or not the background is visible
`setMode7cfg` | void | Mode7cfg _newM7_ | Sets the backgrounds's Mode7cfg
`setNametable` | void | Nametable _newNT_ | Sets the background's Nametable
`setPriority` | void | int64_t _newPriority_ | Sets the backgrounds's priority value
`setVisible` | void | bool _newVisible_ | Sets the backgrounds's visibility