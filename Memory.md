Void2D simulates a Void Machine's different types of memory.  The different types of memory are as follows:

WRAM (Work RAM) - Functions just like regular system memory in a computer

VRAM (Video RAM) - Simulated memory inside a Void Machine's GPU.  Has several parts to it

* TVRAM (Tile VRAM) - Responsible for holding all tile data used to make up sprites and background layers
* BGVRAM (BackGround VRAM) - Holds the composed images of each background layer for use in rendering
* BAVRAM (Background Attribute VRAM) - Holds data on the attributes of a background layer, such as tile makeup, translations, priority, etc...
* SVRAM (Sprite VRAM) - Holds the composed images of each sprite for use in rendering
* SAVRAM (Sprite Attribute VRAM) - Holds data on the attributes of a sprite, such as tile makeup, translations, priority, etc...
* RRVRAM (Render Result VRAM) - Holds images of any scenes created using render to texture
* Framebuffer - Holds the final image to be sent to the display.

ARAM (Audio RAM) - Simulated memory inside a Void Machine's audio processor