# Nametables

A Nametable is Void2D's representation of the tile make-up of [BackgroundLayers](https://github.com/Kirby0Louise/Void2D/wiki/BackgroundLayer) and [Sprites](https://github.com/Kirby0Louise/Void2D/wiki/Sprite).  They contain the majority of the necessary information to draw the object.

When constructing a new Nametable, you must provide it with a starting height and width.  Void2D will then automatically generate the necessary 2D arrays to hold the required info to draw the sprite.  It is your job to then fill those in.  See below for more information on how to properly fill in each array.

![Helpful Tip](https://github.com/Kirby0Louise/Void2D/blob/master/wiki%20images/helpful%20tip.png) **Helpful Tip:**  If you already know what you want to fill some or all of your fields with you may want to use one of the constructor overloads.

## Fields
Field Name | Data Type | Details
--- | --- | ---
`tileAttribs` | uint8_t[][] | Unsigned 8-bit integer array used to hold attributes of each tile.  Currently only bits 0 and 1 are used for horizontal reflection and vertical reflection respectively
`tileLayout` | uint32_t[][] | Unsigned 32-bit integer array used to determine what tiles make up the Nametable
`xSize` | uint32_t | Unsigned 32-bit integer representing the width in tiles of the Nametable
`ySize` | uint32_t | Unsigned 32-bit integer representing the height in tiles of the Nametable


## Methods
Method Name | Return Type | Arguments | Details
--- | --- | --- | ---
`getAttribs` | uint8_t | uint_32t _index_ | Returns the attributes of a specified tile in the Nametable
`getTileIndex` | uint_32t | uint_32t _index_ | Returns the value representing a pointer into the Tilemap of a specified tile in the Nametable
`setAttribs` | void | uint_32t _index_, uint8_t _attribs_ | Sets the attributes of a specified tile in the Nametable
`setTileIndex` | void | uint_32t _index_, uint_32t _indexTM_ | Sets the Tilemap index of a specified entry in the Nametable