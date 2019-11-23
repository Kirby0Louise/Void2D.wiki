# Introduction

FrameFX is Void2D's powerful frame-buffer effect and post processing engine.  FrameFX enables you to create beautiful, dynamic effects on your rendered image before sending it out to the screen.  On top of that, it is implemented using an assembly-like language that allows for precise control over each and every pixel in however you want.

# Using FrameFX

To use FrameFX in your game, you will need to load its compiled FrameFX shader (.v2s) into memory at startup.  This is done by calling `FrameFX.registerShader` and passing the path to the compiled shader, as well as a string you want to use as an unique identifier.  Then during the game loop when you wish to enable FrameFX, call `FrameFX.setShader` and pass it the string of the unique identifier of the desired shader.  To disable FrameFX, you can call the method with an empty string.  Note that the shader will stay enabled until it is either turned off or another shader replaces it.

# Writing FrameFX Shaders

It is strongly recommended that developers have at least a basic understanding of assembly language programming before  they attempt to write FrameFX shaders.  For those without the knowledge, the SNES and Genesis are great places to start.

Download [TranslationMagic](https://github.com/Kirby0Louise/TranslationMagic), open it and create a new shader.  From there you can use the reference guide below to code your desired shader.  When you are finished, save your work and then compile it.  Move the compiled .v2s file to where you want it.

# FrameFX Registers

#### Address Registers - A0, A1, A2, A3, A4, A5, A6, A7
#### Data Registers - D0, D1, D2, D3. D4, D5. D6, D7

# FrameFX Opcode Table

Mnemonic | Hex | Length | Syntax | Details
--- | --- | --- | --- | ---
ADD | $01 | 5 | ADD address, register | Adds the value at the address specified to the target register
ADDI | $02 | 5 | ADD value, register | Adds the value specified to the target register
SUB | $03 | 5 | SUB address, register | Subtracts the value at the address specified from the target register
SUBI | $04 | 5 | SUB value, register | Subtracts the value specified from the target register
MUL | $05 | 5 | MUL address, register | Multiplies the value at the address specified to the target register
MULI | $06 | 5 | MUL value, register | Multiplies the value specified to the target register
DIV | $07 | 5 | DIV address, register | Divides the register specified by the value at the address specified
DIVI | $08 | 5 | DIV value, register | Divides the register specified by the value specified
